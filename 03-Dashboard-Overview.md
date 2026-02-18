## 3. Dashboard Overview

### Main Interface

![Main Dashboard](screenshots/03-main-dashboard-clean.png)

When you first open AgentNate with no models loaded, you see the clean dashboard. The chat area displays a welcome message prompting you to load a model:

![Empty Chat Tab](screenshots/30-chat-tab-empty.png)

Once models are loaded and services are running, the dashboard fills in with live status indicators:

![Dashboard with Active Models](screenshots/01-main-dashboard.png)

The AgentNate interface consists of three main areas:

#### Sidebar (Left)

The sidebar provides quick access to core system controls:

- **Quick Load** - Dropdown of saved model presets for one-click model loading. Presets are saved server-side and polled every 2 seconds on page load (5-minute timeout)
- **Models** - Currently loaded models with status indicators (green circle = loaded, spinner = loading). Click **+** to open the Load Model modal
- **Providers** - Status of all configured providers (green = online, red = offline). Providers are auto-detected on startup and polled periodically
- **n8n Workflows** - n8n instance status with Start/Stop control. Shows "Running on port 5678" when active
- **Settings** button (gear icon) - Opens the configuration modal with 7 categories
- **Shutdown** button (red) - Gracefully unloads all models, stops n8n, ComfyUI, TTS, and Music servers

#### Tab Bar (Top)

Nine main tabs organize all features:

| Tab | Purpose |
|-----|---------|
| **Chat** | Primary AI conversation interface with agent mode |
| **LLM Lab** | Compare and debate models side-by-side |
| **Workflows** | n8n marketplace and deployed workflow management |
| **Executions** | Workflow execution history and debugging |
| **ComfyUI** | AI image, video, and media generation |
| **TTS** | Text-to-speech interface |
| **Music** | AI music generation interface |
| **GPU** | Real-time GPU monitoring dashboard |
| **Logs** | Application log viewer |

#### Content Area (Center)

The main content area changes based on the selected tab. By default, it shows the Chat tab.

### Tab Visual Tour

Each tab provides a focused interface for its feature area. Here's what each major tab looks like:

**ComfyUI Tab** — Manages AI media generation instances, models, and gallery:

![ComfyUI Tab](screenshots/10-comfyui-tab.png)

**TTS Tab** — Text-to-speech model management, generation, and audio library:

![TTS Tab](screenshots/11-tts-tab.png)

**Music Tab** — AI music generation with model workers and output library:

![Music Tab](screenshots/12-music-tab.png)

**GPU Tab** — Real-time GPU metrics with utilization charts and model mapping:

![GPU Tab](screenshots/13-gpu-tab.png)

**Logs Tab** — Live application logs with level filtering and auto-scroll:

![Logs Tab](screenshots/14-logs-tab.png)

The Chat, LLM Lab, Workflows, and Executions tabs are covered in detail in their respective sections below.

---
