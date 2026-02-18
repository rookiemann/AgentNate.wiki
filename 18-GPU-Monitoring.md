## 18. GPU Monitoring

### GPU Dashboard

The GPU Dashboard provides comprehensive real-time monitoring of all your graphics cards:

![GPU Dashboard](screenshots/78-gpu-dashboard-with-comfyui.png)

The screenshot above shows real metrics with an SDXL model loaded. Each GPU card displays temperature, power draw, VRAM usage, and utilization percentage. The GPU running the model shows higher power and VRAM consumption from the loaded checkpoint.

![GPU Dashboard Bottom](screenshots/53-gpu-tab-bottom.png)

The bottom section shows utilization and memory history charts plus the "Loaded Models by GPU" summary.

### Per-GPU Cards

Each GPU gets a detailed card showing:

| Metric | Description | Display |
|--------|-------------|---------|
| **GPU Name** | Hardware identifier | "NVIDIA GeForce RTX 3090" |
| **Temperature** | Current temp in Celsius | Color-coded (green/yellow/red) |
| **Power Draw** | Current wattage | "114W" vs power limit |
| **Fan Speed** | Fan percentage | "45%" |
| **Memory Used** | VRAM consumption | "6.8 GB / 24.0 GB" |
| **Memory Bar** | Visual percentage | "28% (6800/24576 MB)" |
| **Utilization** | Compute load | Percentage with progress bar |
| **P-State** | Power state | Performance level indicator |
| **Models Loaded** | Active models | Name chips with busy indicators |

### Auto-Refresh

The dashboard refreshes every **2 seconds** when the GPU tab is active. It pauses when you switch to another tab to avoid unnecessary API calls. The auto-refresh toggle in the header lets you pause/resume manually.

**Data persistence:** GPU history is cached in `localStorage` with a 5-minute expiry. If you refresh the browser, up to 5 minutes of history survives.

### History Graphs

Two canvas-based real-time charts track the **last 2 minutes** of activity:

- **GPU Utilization History** — Line graph showing compute utilization per GPU (green for GPU 0, cyan for GPU 1)
- **Memory Usage History** — Line graph showing VRAM consumption per GPU (blue for GPU 0, purple for GPU 1)

Each chart has 5 gridlines (0%, 25%, 50%, 75%, 100%) and labels the last data point with a circle marker and GPU name.

### Loaded Models by GPU

![GPU Models Map](screenshots/52-gpu-tab-with-models.png)

A summary section shows which models are loaded on each GPU with status chips. Models show a "busy" indicator when actively processing an inference request. This section helps you plan VRAM allocation before loading additional models.

### Logs Tab

The Logs tab provides a real-time view of all application events with color-coded entries:

![Application Logs](screenshots/54-logs-tab-active.png)

Log entries include:
- **Startup events** — server initialization, WebSocket connection, provider detection
- **Model loading/unloading** — with success/failure status and timing (green = success)
- **Agent tool calls** — every tool execution with tool name and result summary
- **ComfyUI operations** — instance start/stop, job submission, generation completion
- **Preset loading** — which presets are loaded and routing configurations applied
- **Timestamps** for every event with color-coded severity levels

Use the **Clear** button to reset the log view.

---
