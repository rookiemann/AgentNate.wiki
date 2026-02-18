## 19. Settings & Configuration

Access settings via the **Settings** button in the sidebar footer. Settings are stored as JSON at `%APPDATA%/AgentNate/settings.json` (Windows) or `~/.config/AgentNate/settings.json` (Linux/Mac) and persist across restarts.

### Providers Tab

![Settings - Providers](screenshots/15-settings-modal.png)

Configure connection details for each LLM provider:

| Provider | Key Settings | Defaults |
|----------|-------------|----------|
| **llama.cpp** | Models directory, default context size, GPU layers, flash attention | ctx: 4096, layers: 99, flash_attn: true |
| **LM Studio** | Base URL, default GPU index | `http://localhost:1234/v1` |
| **Ollama** | Base URL, keep_alive duration | `http://localhost:11434`, 5 min |
| **OpenRouter** | API key, default model, site URL, app name | Model: `openrouter/auto` |
| **vLLM** | Environment path, models directory, port range, GPU memory utilization | Port: 8100+, util: 0.6 |

Each provider can be individually enabled/disabled.

### Inference Defaults

Default generation parameters used when not overridden per-request:

| Parameter | Default | Range |
|-----------|---------|-------|
| `max_tokens` | 1024 | 1-32768 |
| `temperature` | 0.7 | 0.0-2.0 |
| `top_p` | 0.95 | 0.0-1.0 |
| `top_k` | 40 | 0-100 |
| `repeat_penalty` | 1.1 | 1.0-2.0 |
| `presence_penalty` | 0.0 | -2.0-2.0 |
| `frequency_penalty` | 0.0 | -2.0-2.0 |
| `mirostat` | 0 (disabled) | 0, 1, 2 |
| `typical_p` | 1.0 | 0.0-1.0 |

### UI Settings

![Settings - UI](screenshots/16-settings-ui.png)

Customize the interface:

| Setting | Default | Description |
|---------|---------|-------------|
| `theme` | dark | Color scheme |
| `auto_scroll` | true | Auto-scroll on new messages |
| `show_timestamps` | true | Show message timestamps |
| `code_highlighting` | true | Syntax highlighting in code blocks |
| `window_width` | 1400 | Desktop mode window width |
| `window_height` | 900 | Desktop mode window height |

### GPU Settings

![Settings - GPU](screenshots/17-settings-gpu.png)

Configure GPU-related preferences:

- **Default GPU** — Which GPU to use for new model loads
- **VRAM thresholds** — Warning levels for VRAM usage
- **Monitoring interval** — How often to refresh GPU stats

### n8n Settings

![Settings - n8n](screenshots/18-settings-n8n.png)

Configure the n8n integration:

- **n8n Port** — Port for the n8n admin interface (default: 5678)
- **Auto-start** — Whether to start n8n on AgentNate launch
- **Worker configuration** — Queue worker settings

### Agent Settings

Agent behavior configuration (also accessible via the gear icon in agent mode):

| Setting | Default | Description |
|---------|---------|-------------|
| `max_sub_agents` | 4 | Maximum concurrent sub-agents |
| `sub_agent_timeout` | 300s | Timeout before killing a stuck worker |
| `delegate_all` | true | Always delegate complex tasks to workers |
| `tool_race_enabled` | true | Enable race execution for creative tools |
| `tool_race_candidates` | 3 | Number of parallel race candidates |
| `batch_workers` | 3 | Default batch spawn count |
| `pin_head_to_openrouter` | false | Force head agent to use cloud model |

### Search Engine Settings

Configure web search providers:

| Engine | Default State | Requirements |
|--------|--------------|-------------|
| **DuckDuckGo** | Enabled | No API key needed |
| **Google** | Disabled | Custom Search API key + CX ID |
| **Serper** | Disabled | Serper.dev API key |

Multiple API keys can be configured per provider for load balancing.

### Orchestrator Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `max_concurrent_inferences` | 4 | Max parallel LLM requests |
| `health_check_interval` | 30s | Provider health check frequency |
| `request_timeout` | 300s | Max time per inference request |
| `jit_loading_enabled` | true | Auto-load models on demand |
| `auto_unload_idle_minutes` | 0 | Auto-unload after idle (0=never) |

### Startup Settings

![Settings - Startup](screenshots/19-settings-startup.png)

Control what happens when AgentNate launches:

- **Auto-load preset** — Automatically load a saved model preset on startup
- **Auto-start services** — Start n8n, ComfyUI, TTS, or Music servers automatically
- **Default persona** — Which persona to activate on launch

### System Prompts Library

![System Prompts](screenshots/20-system-prompts-library.png)

Manage reusable system prompts:

- **Create** custom system prompts for specific use cases
- **Edit** existing prompts
- **Apply** prompts to chat sessions
- **Import/Export** prompt collections

### Settings API

Settings can also be managed programmatically:

```bash
# Get all settings
curl http://127.0.0.1:8000/api/settings

# Update a specific setting
curl -X POST http://127.0.0.1:8000/api/settings \
  -H "Content-Type: application/json" \
  -d '{"agent.tool_race_enabled": false}'
```

Settings use **dot notation** for nested access: `providers.openrouter.api_key`, `agent.max_sub_agents`, `ui.theme`.

---
