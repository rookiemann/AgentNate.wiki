## 23. Personas Reference

AgentNate includes 15 predefined personas, each with specialized capabilities and temperature tuning:

| # | ID | Name | Tools | Temp | Description |
|---|-----|------|-------|------|-------------|
| 1 | `system_agent` | System Agent | All (187+) | 0.7 | Full system control - models, workflows, everything |
| 2 | `general_assistant` | General Assistant | None (chat only) | 0.7 | Pure conversation, no tools |
| 3 | `code_assistant` | Code Assistant | None (chat only) | 0.5 | Code review and programming advice |
| 4 | `workflow_builder` | Workflow Builder | workflow, marketplace, n8n | 0.6 | n8n workflow automation specialist |
| 5 | `power_agent` | Power Agent | All (187+) | 0.7 | Full-featured agent with all tools |
| 6 | `researcher` | Research Agent | web, data, utility, vision | 0.5 | Web research and data gathering |
| 7 | `coder` | Code Agent | code, files, utility | 0.3 | Write, execute, and debug code |
| 8 | `automator` | Automation Agent | workflow, marketplace, n8n, code, communication, data, agents | 0.5 | Workflow and script automation |
| 9 | `data_analyst` | Data Analyst | data, files, code, utility | 0.4 | Data analysis and database queries |
| 10 | `vision_agent` | Vision Agent | vision, web, files | 0.3 | Image analysis and OCR |
| 11 | `codebase_guide` | Codebase Guide | codebase, files | 0.5 | AgentNate codebase explorer |
| 12 | `image_creator` | Image Creator | comfyui, comfyui_pool, web, files | 0.6 | ComfyUI media generation specialist (images, video, upscaling) |
| 13 | `ai_creative` | AI Creative Director | comfyui, comfyui_pool, tts, music, workflow, web, files, agents | 0.6 | GPU-aware creative director |
| 14 | `voice_creator` | Voice Creator | tts, files, web | 0.5 | Text-to-speech specialist |
| 15 | `music_producer` | Music Producer | music, files, web | 0.6 | Music generation specialist |

**Temperature tuning:** Lower temperatures (0.3) produce more deterministic output for code and vision tasks. Higher temperatures (0.6-0.7) allow more creativity for content generation and creative direction.

### Tool Groups

Each persona's tools are composed from **18 tool groups** — collections of related tools that can be mixed and matched:

| Group | Count | Tools |
|-------|-------|-------|
| `system` | 6 | GPU/health/provider status, quick setup, suggest actions |
| `model` | 8 | Load, unload, list available/loaded, presets, status |
| `workflow` | 20 | Build, deploy, activate, delete, trigger, credentials, variables |
| `n8n` | 4 | Spawn, stop, list, status of n8n instances |
| `web` | 13 | Search (DDG/Google/Serper), fetch URL, browser automation |
| `files` | 9 | Read, write, list, search, info, delete, move, copy |
| `code` | 4 | Python, JavaScript, Shell, PowerShell execution |
| `communication` | 5 | Discord, Slack, email, Telegram, webhooks |
| `data` | 5 | HTTP requests, JSON/HTML parse, convert, DB query |
| `utility` | 8 | Date/time, math, UUID, encode/decode, hash, regex, text, random |
| `vision` | 6 | Image analysis, screenshot, OCR, UI describe, compare, find |
| `codebase` | 11 | Scan, explain, find, architecture, endpoints, tools, concepts |
| `comfyui` | 39 | Full ComfyUI lifecycle, generation, templates, gallery |
| `comfyui_pool` | 4 | Pool status, generate, batch, results |
| `agents` | 12 | Spawn, check, get_result, remember, recall, ask_user, routing |
| `marketplace` | 4 | Search, get, inspect, configure marketplace workflows |
| `tts` | 12 | Server lifecycle, model management, generation, voices |
| `music` | 11 | Server lifecycle, model management, generation, presets |

### Custom Personas

You can create custom personas with specific tool access, system prompts, and temperature:

**Creating a custom persona:**
1. Open the Agent Settings (gear icon in agent mode)
2. Navigate to persona management
3. Configure:
   - **Name** and **ID** — Unique identifier
   - **Description** — What this persona specializes in
   - **System Prompt** — Custom instructions for the AI
   - **Tool Groups** — Select which tool groups to include (from the 18 above)
   - **Temperature** — 0.0 (deterministic) to 1.0 (creative)
   - **Include System State** — Whether to inject live system info into the prompt

Custom personas are stored in:
- **Windows**: `%APPDATA%/AgentNate/custom_personas.json`
- **Linux/Mac**: `~/.config/AgentNate/custom_personas.json`

They persist across restarts and appear alongside built-in personas in the dropdown.

---
