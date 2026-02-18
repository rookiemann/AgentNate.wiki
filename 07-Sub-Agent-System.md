## 7. Sub-Agent System

The sub-agent system is one of AgentNate's most powerful features. It allows the "head" agent to spawn specialized worker agents that run in parallel, each potentially using a different model optimized for their task.

### How It Works

1. **User sends a message** to the head agent
2. **Smart Delegation** analyzes the message:
   - Simple queries (GPU status, model list, time) are handled directly by the head agent
   - Complex tasks (image generation, workflow building, research) are delegated to a worker
3. **Worker spawns** with:
   - A specific persona (e.g., `image_creator` for image tasks)
   - A specific model (resolved via routing presets)
   - The user's message as its task
4. **Worker executes** tools autonomously using the Agent Loop
5. **Worker completes** and returns its response to the head agent
6. **Head agent** presents the worker's result to the user

### Smart Delegation

The head agent uses pattern matching to decide whether to handle a request itself or delegate:

**Handled directly** (no worker spawned):
- System queries: "What GPUs do I have?", "List loaded models"
- Simple questions: "What time is it?", "Hello"
- Status checks: "Is n8n running?", "ComfyUI status"

**Delegated to worker**:
- Creative tasks: "Generate an image of...", "Create music..."
- Complex builds: "Build a workflow that...", "Write a Python script..."
- Research: "Search the web for...", "Analyze this data..."
- Multi-step tasks: Anything requiring 3+ tool calls

### Spawning Agents Programmatically

The agent has access to these sub-agent tools:

| Tool | Description |
|------|-------------|
| `spawn_agent` | Spawn a single sub-agent with a specific persona and task |
| `batch_spawn_agents` | Spawn multiple agents simultaneously (up to 5) |
| `check_agents` | Check status of spawned agents |
| `get_agent_result` | Get the result of a completed agent |

### Batch Spawning

For tasks requiring multiple perspectives, the agent can spawn up to 5 workers simultaneously:

```
"Spawn 3 agents: one to research competitors, one to analyze our metrics, one to draft a report"
```

Each worker runs in parallel on potentially different models, and results are collected when all complete.

**How batch_spawn_agents works internally:**

The `batch_spawn_agents` tool accepts an array of agent configurations:
```json
{
  "agents": [
    {"persona": "researcher", "task": "Research competitor pricing models"},
    {"persona": "data_analyst", "task": "Analyze our usage metrics from the database"},
    {"persona": "coder", "task": "Draft a Python report generator script"}
  ]
}
```

All agents launch simultaneously. Each gets its own Worker panel in the UI. The head agent can then call `check_agents` to monitor progress and `get_agent_result` to collect outputs as each completes.

### Agent Loop Internals

Each agent (head or worker) runs through the same execution loop:

1. **Build system prompt** (persona + tools + memory + working memory)
2. **Send to LLM** for inference (streaming)
3. **Parse response** for tool calls
4. **Execute tool** (or race if creative tool)
5. **Check loop detection** (prevents infinite loops)
6. **Append result** to conversation
7. **Repeat** until LLM produces a final text response or max_tool_calls reached

**Loop Detection** prevents agents from getting stuck:
- **Identical calls**: 3+ consecutive identical tool+args triggers a warning
- **Ping-pong**: Last 6 calls use only 2 unique tools
- **Saturation**: Last 8 calls use only 3 unique tools
- **Hard stop**: After 2 warnings, the loop forcibly ends and requests a summary
- **Exempt tools**: Polling tools (`comfyui_await_result`, `comfyui_get_result`, etc.) are exempted since repeated polling is expected behavior

### Max Tool Calls

By default, each agent is limited to **10 tool calls** per turn (configurable up to 50 via the `max_tool_calls` parameter). When the limit is reached, the agent is prompted to summarize what it accomplished and what remains.

### Smart Delegation Patterns

The `_should_delegate()` function in `backend/routes/tools.py` classifies user messages using regex patterns and heuristics:

**Simple Query Patterns** (head handles directly — no worker spawned):
```
gpu + (status|info|check|what|show|tell)    →  Head answers directly
(loaded|running) + model                     →  Head answers directly
n8n + (running|status|started|up)            →  Head answers directly
comfyui + (running|status|started|up)        →  Head answers directly
system + status                              →  Head answers directly
```

**Complex Task Keywords** (always delegated to worker):
```
build, create, make, generate, design, write, implement, deploy,
set up, configure, install, develop, refactor, optimize, analyze,
research, plan, workflow, automation, pipeline, template
```

**Additional heuristics:**
- Short questions (<20 words) without complex keywords → head handles
- Question words ("what", "which", "how many", "is", "are", "check", "show", "list") → head handles if simple

### Worker SSE Event Protocol

When a worker is spawned, the frontend subscribes to real-time events via Server-Sent Events:

```
GET /api/tools/agent/workers/{conversation_id}/stream
```

**Event types delivered:**

| Event Type | Data | Description |
|------------|------|-------------|
| `sub_agent_update` | `{agents: [{id, status, persona, tool_count}]}` | Worker status updates |
| `worker_events` | `[{event, data}]` | Batched worker events (tool calls, tokens, etc.) |
| `workers_done` | `{}` | All workers completed or failed |
| `head_heartbeat` | `{running_workers, nudged}` | Supervisor tick (every 20s) |
| `race_started` | `{tool, candidates}` | Tool-level race begun |
| `race_winner_selected` | `{winner_id, tool}` | Race winner chosen |
| `race_completed` | `{results}` | Race finished |
| `agent_done` | `{status, response, tool_call_count}` | Worker final result |

The frontend (`ui/js/agent.js`) processes these events to update tool cards, streaming text, race containers, and tab status indicators in real time.

### System-Changing Tools

Certain tools modify global state (loaded models, running services). When one of these fires, the system prompt is rebuilt to reflect the new state:

```
load_model, unload_model, spawn_n8n, stop_n8n, quick_setup,
comfyui_start_api, comfyui_stop_api, comfyui_install,
comfyui_add_instance, comfyui_start_instance, comfyui_stop_instance,
provision_models, load_from_preset, flash_workflow, configure_workflow
```

This list is maintained in sync between `agent_loop.py` and `routes/tools.py`.

---
