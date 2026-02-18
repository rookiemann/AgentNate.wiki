## 4. Model Management

### Loading a Model

There are two ways to load a model:

**Method 1: Quick Load Presets** — Select a saved preset from the "Quick Load" dropdown in the sidebar. The model loads immediately with pre-configured settings. This is the fastest path from zero to chatting.

**Method 2: Load Model Dialog** — Click the **+** button in the sidebar Models section to open the Load Model modal with full configuration options.

![Load Model - llama.cpp](screenshots/04-load-model-modal-llama.png)

AgentNate supports multiple providers, each with its own configuration:

#### llama.cpp (Local)

The built-in llama.cpp provider runs GGUF models directly on your GPU.

**Configuration:**
- **Model Path** - Path to a `.gguf` file on disk
- **Context Size** - Token context window (default: 4096, max varies by model)
- **GPU Layers** - Number of layers to offload to GPU (`-1` = all layers)
- **GPU Device** - Which GPU to use (0, 1, etc.)
- **Threads** - CPU threads for computation

> **Tip**: If you have multiple GPUs, load models on your highest-VRAM GPU. Use the **GPU Device** selector to choose which GPU receives the model. The GPU tab shows live VRAM usage to help you decide.

#### LM Studio

![Load Model - LM Studio](screenshots/05-load-model-lmstudio.png)

Connect to a running LM Studio server:

- **Host** - LM Studio server address (default: `http://127.0.0.1`)
- **Port** - LM Studio port (default: `1234`)
- **Model Name** - The model identifier as shown in LM Studio

#### OpenRouter (Cloud)

![Load Model - OpenRouter](screenshots/06-load-model-openrouter.png)

Access cloud models via OpenRouter API:

- **API Key** - Your OpenRouter API key
- **Model** - Select from available cloud models (GPT-4, Claude, Mixtral, etc.)

#### Other Providers

- **Ollama** - Connect to a running Ollama server
- **vLLM** - High-throughput inference server (requires separate vLLM environment)

### Model Presets

Save frequently-used model configurations as presets for one-click loading:

1. Load a model with your preferred settings
2. Click **Save as Preset** and give it a name (e.g., "Fast Coding Setup")
3. The preset appears in the **Quick Load** dropdown in the sidebar
4. Use the gear icon next to Quick Load to manage, rename, or delete presets

**What's saved in a preset:**
- Provider type (llama.cpp, LM Studio, OpenRouter, etc.)
- Model identifier (file path or model ID)
- Context length (`n_ctx`)
- GPU layers (`n_gpu_layers`, -1 = all)
- GPU index (which GPU to load on)
- Display name

Presets persist server-side and load instantly. The sidebar Quick Load dropdown shows the model name and key parameters as a tooltip (e.g., "granite-3.3-8b-instruct (ctx: 25088, layers: -1)").

### Model Loading

When you load a model, a loading indicator appears:

![Model Loading](screenshots/31-model-loading.png)

Local models (llama.cpp, vLLM) may take 30-120 seconds depending on model size and storage speed. Cloud models (OpenRouter) connect in 1-2 seconds. The preset loader polls every 2 seconds until the model is ready, with a 5-minute timeout.

### Model Loaded State

Once a model loads successfully, it appears in the sidebar Models section with its provider tag and control buttons:

![Model Loaded in Sidebar](screenshots/32-model-loaded-sidebar.png)

Each loaded model shows:
- **Model name** (e.g., "OpenRouter: Z.ai: GLM 4.7")
- **Provider badge** (e.g., "openrouter")
- **Settings gear** — adjust parameters for this instance
- **X button** — unload the model

You can load multiple models simultaneously. Here's the sidebar with two models loaded:

![Two Models Loaded](screenshots/47-two-models-loaded-sidebar.png)

### Unloading Models

Click the **X** next to any loaded model in the sidebar to unload it and free GPU memory.

### GGUF Model Search & Download

Don't have any local models yet? AgentNate includes a built-in **GGUF model browser** that searches HuggingFace directly from the Load Model dialog — no need to visit external websites, use `git clone`, or manually download files.

#### Finding Models

When you select **llama.cpp** as the provider in the Load Model dialog, a search bar appears:

1. Type a model name (e.g., "Llama 3.1 8B", "Qwen2.5 Coder", "Mistral")
2. Click **Search** or press Enter
3. Results show matching GGUF repositories with download counts and authors

The search queries the HuggingFace API filtered to GGUF-format models. Results are sorted by download count, so popular quantized models from well-known publishers (bartowski, unsloth, QuantFactory, TheBloke, mradermacher) appear first.

#### Choosing a Quantization

Click a result to see all available GGUF files in that repository. Each file shows:

- **Filename** — includes the quantization level (e.g., `Q4_K_M`, `Q8_0`, `IQ4_XS`)
- **File size** — in GB
- **Quantization badge** — extracted from the filename
- **Recommended** badge — marks `Q4_K_M` as the best balance of quality and size

**Quantization guide:**

| Level | Quality | Size | Best for |
|-------|---------|------|----------|
| Q8_0 | Highest | ~8 GB per 8B model | Maximum quality, plenty of VRAM |
| Q6_K | Very high | ~6.5 GB | Near-lossless, moderate VRAM |
| **Q4_K_M** | **Good (recommended)** | **~5 GB** | **Best quality/size balance** |
| Q4_K_S | Good | ~4.5 GB | Slightly smaller than Q4_K_M |
| Q3_K_M | Acceptable | ~3.5 GB | Tight VRAM budgets |
| IQ4_XS | Good | ~4 GB | Importance-weighted, efficient |
| Q2_K | Low | ~3 GB | Minimum viable quality |

Files are sorted by quality (best first) so the top options are always the highest fidelity.

#### Downloading

Click the **Download** button next to any file. The download starts immediately with:

- **Progress bar** — real-time percentage
- **Speed indicator** — MB/s (rolling 10-second average)
- **ETA** — estimated time remaining
- **Cancel button** — stop the download at any time

Downloads use HTTP streaming with **resume support** — if a download is interrupted (network drop, app restart), restarting the same download continues from where it left off rather than starting over. This is important for large files (7B models are typically 4-8 GB, 70B models can be 40+ GB).

**Concurrent downloads** are limited to 2 at a time. Additional downloads queue automatically.

#### After Download

Downloaded models are saved to the `models/gguf/` directory inside your AgentNate folder. Once a download completes:

- If the llama.cpp provider is currently selected, the **model list auto-refreshes** so the new model appears immediately
- The model file path is ready to use — select it and click Load
- No manual path entry needed

#### Agent-Driven Downloads

In agent mode, the AI can search for and download models on your behalf using 5 dedicated tools:

1. **`gguf_search`** — Search HuggingFace for GGUF models by name
2. **`gguf_list_files`** — List available files and quantizations in a repository
3. **`gguf_download`** — Start downloading a specific GGUF file
4. **`gguf_download_status`** — Check download progress (percentage, speed, ETA)
5. **`gguf_cancel_download`** — Cancel an active download

The tools include hint chains so the agent follows the natural workflow: search → list files → download → poll status → load model. When the download completes, the status hint includes the exact `load_model` call with the correct file path and GPU assignment.

**Example agent interaction:**
> **You:** "Download a good coding model around 8B parameters"
>
> **Agent:** *Searches for "coder 8B GGUF" → finds Qwen2.5-Coder-7B-Instruct-GGUF → lists files → recommends Q4_K_M (4.7 GB) → starts download → polls until complete → loads the model*

#### GGUF Download REST API

For programmatic access, 8 REST endpoints are available under `/gguf/`:

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/gguf/search?query=...&limit=20` | Search HuggingFace for GGUF repos |
| GET | `/gguf/files/{owner}/{repo}` | List GGUF files in a repository |
| POST | `/gguf/download` | Start a download (body: `repo_id`, `filename`) |
| GET | `/gguf/downloads` | List all active and recent downloads |
| GET | `/gguf/downloads/{id}` | Get status of a specific download |
| DELETE | `/gguf/downloads/{id}` | Cancel an active download |
| GET | `/gguf/directory` | Get models directory info |
| POST | `/gguf/directory/ensure` | Create models directory if missing |

---
