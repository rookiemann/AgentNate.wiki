## 9. Agent Intelligence

![Agent Persona Selection](screenshots/92-agent-settings-persona-dropdown.png)

The Agent Settings panel provides fine-grained control over agent behavior. The **Persona** dropdown lists all 15 personas with their tool group counts (e.g., "AI Creative Director (8 tool groups)") and descriptions. The "Auto (Recommended)" option lets the system choose the best persona based on your request.

AgentNate's agents are enhanced with six intelligence features that make them more capable, resilient, and efficient than a simple tool-calling loop.

### 1. Planning

Before executing tools, the agent generates a lightweight plan:
- **Complexity assessment**: SIMPLE (1-2 tools), MODERATE (3-5), COMPLEX (6+)
- **Step-by-step strategy**: What tools to call in what order
- **Category selection**: Which tool categories are needed

The plan is displayed in the Worker panel as a collapsible section showing the strategy before execution begins. Simple greetings and questions skip planning entirely.

### 2. Tool Category Selection

Instead of presenting all 187+ tools to the model (which would overwhelm smaller models), the system selects only relevant tool categories:

- **Fast path**: Keyword matching (e.g., "generate image" -> comfyui tools, "search the web" -> web tools)
- **LLM fallback**: If keywords don't match, the LLM analyzes the request to select categories
- **Always included**: The persona's base tool groups are always available

This means an 8B model handling an image request only sees ~36 ComfyUI tools instead of all 187+.

### 3. Working Memory

A scratchpad that tracks progress within a single agent turn:

- **Goal**: What the agent is trying to accomplish
- **Completed steps**: What has been done so far (max 20)
- **Gathered facts**: Key information discovered during execution (max 30)
- **Remaining steps**: What still needs to be done
- **Failed approaches**: What was tried and didn't work (max 10)

Working memory is injected into the system prompt, giving the agent context about where it is in a multi-step task. This prevents the agent from repeating steps or forgetting what it already learned.

### 4. Error Handling & Retries

When a tool call fails, the system categorizes the error and decides what to do:

| Error Type | Examples | Action |
|-----------|----------|--------|
| **Transient** | Timeout, connection reset | Retry same tool (up to 2 times) |
| **Wrong Args** | Invalid parameter, type error | Fix arguments and retry |
| **Capability** | Tool not found, permission denied | Try fallback tool |
| **Fatal** | Auth failed, out of memory | Give up, report error |

**Fallback tools** provide alternatives when the primary tool fails. For example, if `web_search` fails, the system tries `google_search`, then `duckduckgo_search`.

### 5. Context Management

For long conversations that approach the model's context limit:

- **Summarization**: Old messages are compressed into a summary while recent messages are kept verbatim
- **Tool result truncation**: Large JSON results are intelligently truncated while preserving structure
- **Token budget**: Triggers summarization when conversation exceeds ~6000 tokens

### 6. Thinking Model Support

Special handling for reasoning models like DeepSeek-R1, QwQ, and o1:

- **Auto-detection**: Identifies thinking models by name pattern
- **Think block extraction**: Parses `<think>...</think>` blocks from output
- **Separate display**: Thinking content is shown in a collapsible "Thinking" section in the UI, separate from the main response
- **Supported patterns**: deepseek-r1, qwq, qwen-qwq, qwen3, o1-, o1mini

### Codebase Self-Awareness

AgentNate includes 11 tools that let the agent explore and explain its own codebase. This is useful for developers extending the platform, or for the agent itself to understand its capabilities:

- **`scan_codebase`** — Recursive directory tree with file descriptions
- **`explain_file`** — Read and analyze any source file (uses Python AST for class/function extraction)
- **`find_feature`** — Locate where a feature is implemented (smart search + grep)
- **`get_architecture`** — Generate a component-level architecture overview
- **`list_api_endpoints`** — Extract all REST routes with methods and handlers
- **`list_tools`** — List all agent tools by category
- **`explain_concept`** — Explain AgentNate concepts (21 built-in: orchestrator, provider, persona, tool, etc.)
- **`get_capabilities`** — Friendly capability overview organized by use case
- **`get_quick_start`** — Goal-specific quick-start guides (research, automation, coding)
- **`generate_manifest`** — Rebuild the structured codebase index
- **`query_codebase`** — Query the manifest for files, endpoints, tools, personas, or providers with filtering

These tools are backed by a **codebase manifest** (`data/codebase_manifest.json`) — a structured index of every file, endpoint, tool, and persona in the project. The manifest is generated on demand and cached, allowing fast queries without re-scanning the filesystem.

---
