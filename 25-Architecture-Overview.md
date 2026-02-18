## 25. Architecture Overview

### System Architecture

```
                    +------------------+
                    |    Browser UI    |
                    |  (HTML/CSS/JS)   |
                    +--------+---------+
                             |
                    WebSocket + REST API
                             |
                    +--------+---------+
                    |  FastAPI Server   |
                    |  (backend/server) |
                    +--------+---------+
                             |
          +------------------+------------------+
          |                  |                  |
   +------+------+  +-------+-------+  +-------+-------+
   | Orchestrator |  |  Tool Router  |  |  Route Layer  |
   |  (providers) |  |  (187 tools)  |  | (REST + WS)   |
   +------+------+  +-------+-------+  +-------+-------+
          |                  |                  |
   +------+------+  +-------+-------+  +-------+-------+
   |  Providers   |  |  Tool Modules |  |   Managers    |
   | llama.cpp    |  | model_tools   |  | n8n_manager   |
   | lm_studio    |  | workflow_tools|  | comfyui_mgr   |
   | ollama       |  | system_tools  |  | tts_manager   |
   | openrouter   |  | agent_tools   |  | music_manager |
   | vllm         |  | comfyui_tools |  | comfyui_pool  |
   +--------------+  | web_tools     |  +---------------+
                     | file_tools    |
                     | code_tools    |
                     | + 10 more...  |
                     +---------------+
```

### Key Components

- **FastAPI Server** (`backend/server.py`) - Main application server, handles lifecycle, routes, and static files
- **Model Orchestrator** (`orchestrator/orchestrator.py`) - Manages model loading/unloading across providers, health monitoring, request queuing
- **Tool Router** (`backend/tools/tool_router.py`) - Central dispatcher for all 187+ agent tools, handles persona-based filtering
- **Agent Loop** (`backend/agent_loop.py`) - Reusable agent execution loop with tool calling, loop detection, and race execution
- **Persona Manager** (`backend/personas.py`) - Manages 15 built-in + custom personas with tool group access control
- **n8n Manager** (`backend/n8n_manager.py`) - n8n process lifecycle, instance management, queue workers
- **ComfyUI Manager** (`backend/comfyui_manager.py`) - ComfyUI installation, instance management, model downloads
- **ComfyUI Pool** (`backend/comfyui_pool.py`) - Smart multi-instance routing with model affinity scoring
- **TTS Manager** (`backend/tts_manager.py`) - TTS server lifecycle, model loading, speech generation proxy
- **Music Manager** (`backend/music_manager.py`) - Music server lifecycle, model loading, generation proxy
- **Conversation Store** (`backend/conversation_store.py`) - Save/load chat conversations to disk
- **Agent Memory** (`backend/agent_memory.py`) - Persistent memory across conversations (remember/recall)
- **Routing Presets** (`backend/routing_presets.py`) - Model-to-persona routing configurations
- **Race Executor** (`backend/race_executor.py`) - Tool-level race execution for creative tasks
- **Settings Manager** (`settings/settings_manager.py`) - Persistent application settings

### Frontend Architecture

The frontend is a single-page application built with vanilla JavaScript (no framework):

```
ui/
  index.html          # Main HTML structure
  styles.css          # All CSS styles
  js/
    app.js            # Entry point, imports all modules
    state.js          # Global state management
    panels.js         # Multi-panel chat system
    chat.js           # Chat message handling
    agent.js          # Agent mode, tool cards, sub-agents, race UI
    conversations.js  # Save/load conversations
    models.js         # Model loading/unloading
    arena.js          # LLM Lab (compare + debate)
    workflows.js      # n8n workflows + marketplace
    comfyui.js        # ComfyUI management
    gpu.js            # GPU monitoring
    logs.js           # Log viewer
    settings.js       # Settings modal
    presets.js        # Model presets
    media.js          # Media catalog
    tts.js            # TTS interface
    music.js          # Music interface
    websocket.js      # WebSocket connection management
    utils.js          # Shared utilities
```

### Data Flow

1. **User sends message** -> WebSocket to FastAPI
2. **FastAPI** routes to orchestrator or agent loop
3. **Orchestrator** forwards to appropriate provider (llama.cpp, LM Studio, etc.)
4. **Provider** returns streaming tokens
5. **Tokens** stream back via WebSocket to browser
6. **Agent mode**: Agent loop parses tool calls, executes tools, feeds results back to model

### Signal/Callback System

Internal pub/sub system (`core/signals.py`) for decoupled event handling:
- `connect(signal_name, handler)` — Subscribe to events
- `disconnect(signal_name, handler)` — Unsubscribe
- `emit(signal_name, data)` — Publish events

### Codebase Manifest

The **Codebase Manifest** (`backend/codebase_manifest.py`) is a live index of the entire AgentNate codebase, stored at `data/codebase_manifest.json`. It enables the Codebase Guide persona and related tools to answer questions about the project without re-scanning files each time.

**What it indexes:**
- All Python files — AST-parsed for classes, functions, constants, docstrings
- All API endpoints — Method, path, handler, route file
- All tools — Name, description, parameters per category
- All personas — ID, name, tools, temperature, system state flag
- All providers — Name and type enum
- Tool groups — Mapping of group names to tool lists
- Route prefixes — API mount points

**Key classes:**
- `ManifestGenerator` — Walks the codebase, AST-parses `.py` files, extracts endpoints via regex
- `ManifestCache` — Disk persistence + in-memory caching with staleness detection (checks if any `.py` file was modified since generation)

**Querying:**
```python
manifest.query("tools", filter_field="name", filter_value="slack")  # Find Slack tools
manifest.query("endpoints", filter_field="route_file", filter_value="tts.py")  # TTS routes
manifest.build_summary()  # High-level stats overview
```

**Auto-refresh:** The manifest checks file modification times and regenerates when stale. Excluded directories: `__pycache__`, `.git`, `node_modules`, `python`, `envs`, `modules`, `vllm-source`.

### Process Registry

The **Process Registry** (`backend/n8n_manager.py`) tracks spawned subprocess PIDs to prevent orphaned processes across server restarts.

**Storage:** `{data_dir}/process_registry.json`

**What it tracks:**
```json
{
  "server_pid": 12345,
  "processes": {
    "5678": {"pid": 67890, "type": "main", "port": 5678, "started": "2026-02-18T..."}
  }
}
```

**Key operations:**
- `register(port, pid, type)` — Record a spawned process (type: `main`, `legacy`, or `queue`)
- `unregister(port)` — Remove when process stops normally
- `kill_orphans()` — Called on startup; kills processes from a dead previous server (safe: checks if old server PID is alive first)
- `kill_all_registered()` — Intentional shutdown: kills all tracked processes

**Orphan detection on Windows:**
- Uses `tasklist` to check if PID is alive
- Uses `taskkill /F /T` to kill process trees (with `wmic` fallback)
- Port-based orphan scan via `netstat` for LISTENING ports in range 5678-5778

### Debug Logging

The **Debug Logger** (`backend/middleware/debug_logger.py`) captures detailed request/response logs for all HTTP traffic. TTS and Music managers also maintain their own debug logs:

| Log File | Content |
|----------|---------|
| `.n8n-instances/debug.log` | Main n8n proxy request/response logs |
| `.n8n-instances/tts-debug.log` | TTS proxy requests + subprocess stdout/stderr |
| `.n8n-instances/music-debug.log` | Music proxy requests + subprocess stdout/stderr |

Each log entry includes: timestamp, method, path, status code, response size. Subprocess stdout/stderr are captured via background pipe-reader threads.

---
