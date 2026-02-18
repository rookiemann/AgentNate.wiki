## 2. Installation & Getting Started

### Overview

AgentNate is **100% portable** — zero system-level installs required. The auto-installer downloads and configures everything into a single self-contained directory. No admin rights needed, no PATH modifications, no registry entries.

### Quick Start (New Install)

1. Clone or extract AgentNate to any directory (e.g., `E:\AgentNate\`)
2. Double-click **`launcher.bat`** — it auto-installs on first run, then starts the app
3. Open `http://127.0.0.1:8000` in your browser

That's it. The launcher detects missing dependencies and runs `install.bat` automatically.

### Auto-Installer (`install.bat`)

The installer handles everything in 7 stages:

| Stage | Component | Size | What it does |
|-------|-----------|------|-------------|
| 1 | Python 3.14.2 | ~20 MB | Downloads embedded Python from python.org |
| 2 | pip | ~3 MB | Bootstraps pip via get-pip.py, configures `._pth` for site-packages |
| 3 | Python packages | ~180 MB | Installs 65+ packages from `requirements.txt` (llama-cpp filtered out) |
| 4 | Playwright Chromium | ~150 MB | Downloads Chromium for browser automation tools |
| 5 | Node.js 24.12.0 | ~70 MB | Downloads portable Node.js from nodejs.org |
| 6 | n8n workflow engine | ~1 GB | Installs n8n and all npm dependencies |
| 7 | llama-cpp-python | ~250 MB | Pre-built CUDA 13.1 wheel for local LLM inference |

**Total install size: ~1.5 GB** (including all runtimes and dependencies)

**Usage:**
```bash
install.bat              # Full install (all 7 stages)
install.bat --no-llama   # Skip CUDA llama-cpp-python (stages 1-6 only)
```

**Idempotent stages** — Each stage checks for marker files before running. Re-running `install.bat` skips already-completed stages. To force a stage to re-run, delete the corresponding marker:

| Marker file | Stage |
|-------------|-------|
| `python\python.exe` | Stage 1 (Python) |
| `python\Scripts\pip.exe` | Stage 2 (pip) |
| `python\.packages-installed` | Stage 3 (Python packages) |
| `python\.playwright-installed` | Stage 4 (Playwright) |
| `node\node.exe` | Stage 5 (Node.js) |
| `node_modules\n8n\bin\n8n` | Stage 6 (n8n) |
| `python\.llama-cuda-installed` | Stage 7 (llama-cpp CUDA) |

### Launcher (`launcher.bat`)

The launcher is the recommended way to start AgentNate. It checks 5 dependency markers and runs `install.bat` automatically if any are missing:

```bash
launcher.bat              # Auto-install + start (browser mode, default)
launcher.bat --server     # API server only (no browser auto-open)
launcher.bat --browser    # Start and open in default browser
launcher.bat --desktop    # Start in PyWebView desktop window
launcher.bat --no-llama   # Pass to install.bat if install is needed
```

### Updater (`update.bat`)

Selectively updates installed components without reinstalling everything:

```bash
update.bat                # Update all (Python packages + n8n + Playwright)
update.bat --python       # Update Python packages only
update.bat --node         # Update n8n only
update.bat --playwright   # Update Playwright Chromium only
update.bat --cuda         # Reinstall CUDA llama-cpp-python wheel
update.bat --python --cuda  # Combine flags
```

### Manual Start (without launcher)

```bash
cd E:\AgentNate
python\python.exe run.py --mode server
```

**Launch modes:**

| Mode | Command | Description |
|------|---------|-------------|
| Server | `--mode server` | API only (open browser manually) |
| Browser | `--mode browser` | Starts server and opens browser automatically |
| Desktop | `--mode desktop` | Launches in a PyWebView desktop window |

**Additional flags:**

- `--host 0.0.0.0` - Bind to all interfaces (LAN access)
- `--port 9000` - Use a different port
- `--reload` - Auto-reload on code changes (development)

### Directory Structure

```
E:\AgentNate\
  install.bat           # Auto-installer (7 stages)
  launcher.bat          # Auto-install + start
  update.bat            # Selective updater
  run.py                # Python server launcher
  requirements.txt      # Python package list
  package.json          # n8n npm dependency
  python\               # Embedded Python 3.14.2 (created by installer)
    python.exe          #   Python interpreter
    Scripts\pip.exe     #   pip package manager
    Lib\site-packages\  #   Installed packages
    .playwright-browsers\  # Chromium (portable, not in AppData)
    .packages-installed #   Stage 3 marker
    .playwright-installed  # Stage 4 marker
    .llama-cuda-installed  # Stage 7 marker
  node\                 # Embedded Node.js 24.12.0 (created by installer)
    node.exe            #   Node.js runtime
    npm.cmd             #   npm package manager
  node_modules\         # n8n and npm dependencies (~1 GB)
  backend\              # FastAPI backend server
  ui\                   # Web frontend (HTML/CSS/JS)
  providers\            # LLM provider adapters
  orchestrator\         # Model orchestrator
  settings\             # Settings manager
  models\               # Downloaded GGUF models (auto-created by downloader)
    gguf\               #   GGUF model files (.gguf)
  data\                 # Persistent data (conversations, memory, manifests)
  workflows\            # Pre-built workflow templates
  modules\              # Optional modules (ComfyUI, TTS, Music)
  envs\                 # Virtual environments (vLLM)
  manual\               # This manual and screenshots
```

### Portability

AgentNate can be copied to a USB drive, another machine, or a different directory and will work immediately. Everything is self-contained:

- **Python** — Embedded distribution with `._pth` file pointing to local `Lib\site-packages`
- **Node.js** — Standalone portable binary
- **Playwright browsers** — Stored in `python\.playwright-browsers\` (not system-level `%LOCALAPPDATA%`)
- **No system PATH changes** — launcher.bat sets PATH locally per session
- **No registry entries** — Nothing written outside the app directory
- **No admin rights** — Everything runs in user space

### Troubleshooting

**Windows Defender warnings during npm install** — You may see `TAR_ENTRY_ERROR` warnings during Stage 6. This is Windows Defender real-time scanning interfering with npm file extraction. The install completes successfully despite the warnings. To speed up the install, temporarily add the AgentNate directory to Defender exclusions.

**Playwright browser install fails** — Stage 4 is non-critical. Browser automation tools won't work, but everything else functions normally. Retry later with: `python\python.exe -m playwright install chromium`

**Force full reinstall** — Delete the `python\` and `node\` directories, then run `launcher.bat` or `install.bat` again.

### First Launch

On first launch, you'll see the welcome modal with quick-start guidance:

![Welcome Modal](screenshots/02-welcome-modal.png)

The modal guides you through the initial setup: loading your first model, choosing a provider, and understanding the interface.

---
