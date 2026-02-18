## 26. Troubleshooting

### Common Issues

#### "No models loaded"
- Click **+** in the sidebar to load a model
- Ensure your chosen provider is online (green dot in Providers section)
- Check GPU memory - you may need to unload other models first

#### Server won't start
- Ensure no other process is using port 8000: `netstat -ano | findstr :8000`
- Check the terminal output for error messages
- Verify Python path: `E:\AgentNate\python\python.exe`
- If port is in use, kill the occupying process or change the port

#### Model loading fails
- **llama.cpp**: Verify the `.gguf` file path exists and isn't corrupted. Check VRAM — a 32B Q4 model needs ~20GB
- **LM Studio**: Ensure LM Studio is running first. Check the LM Studio port (default 1234) in Settings
- **Ollama**: Ensure Ollama is running (`ollama serve`). Models download automatically on first request
- **OpenRouter**: Verify your API key is valid and has credits. Check Settings → Providers → OpenRouter
- **vLLM**: Requires the vLLM environment at `E:\AgentNate\envs\vllm\`. Check Python 3.10.6 is available
- **GPU memory**: Check the GPU tab — unload other models to free VRAM before loading a large one

#### n8n won't start
- Check if port 5678 is already in use by another n8n instance
- Look at the Logs tab for error details
- Try stopping and restarting from the sidebar
- If orphaned processes remain, restart AgentNate — the ProcessRegistry will auto-kill orphans on startup

#### ComfyUI generation fails
- Verify the instance is running (green status in Instances tab)
- Check that the checkpoint model is downloaded and selected
- Monitor VRAM usage — Flux models need 17+ GB, SDXL needs ~6GB, SD1.5 needs ~4GB
- Check ComfyUI instance logs for detailed error messages
- If the API reports "not running" but the instance responds, restart the API (Stop → Start) to refresh the process reference

#### TTS generation fails
- Ensure the TTS server is started (port 8100): TTS tab → Start TTS Server
- Verify the model is loaded: Workers tab should show an active worker
- Check model installation: `tts_get_model_info` must show `env_installed=true` AND `weights_downloaded=true`
- If environment is missing, install it first: TTS tab → Overview → click the model's Install button
- Text limit: keep individual generations under ~500 characters

#### Music generation fails
- Ensure the Music server is started (port 9150): Music tab → Start Music Server
- Verify the model is loaded: Workers tab should show an active worker
- Check installation status: Models tab shows env_installed and weights_installed per model
- Generation is slow — ACE-Step can take 2-10 minutes per track. Don't close the browser tab
- VRAM: HeartMuLa needs ~12GB, ACE-Step needs ~8GB, MusicGen/Riffusion need ~4GB

#### Agent gets stuck in a loop
- The system has built-in 3-tier loop detection:
  - **Tier 1**: 3 consecutive identical tool calls → warning
  - **Tier 2**: Last 6 calls use ≤2 unique tools (ping-pong) → warning
  - **Tier 3**: Last 8 calls use ≤3 unique tools (saturation) → warning
  - **Hard stop**: After 2 warnings, the agent is forced to summarize and stop
- Polling tools (`comfyui_await_result`, `comfyui_get_result`) are exempt from loop detection
- If the agent still loops: rephrase your request more specifically, or try a different model (some models are better at tool calling than others)

#### Agent doesn't use the right tools
- The agent's tool access depends on the **persona**. The `general_assistant` and `code_assistant` personas have no tools — switch to `system_agent` or `power_agent` for full access
- Check that the model supports tool/function calling. Smaller models (3B-8B) may hallucinate tool names or pass invalid JSON. Use larger models (32B+) or cloud models (Grok, Claude, GPT-4) for complex tool chains
- Ensure Agent Mode is enabled (toggle in chat toolbar) with Auto mode checked for autonomous tool chaining

#### WebSocket disconnects
- A connection banner will appear at the top of the screen
- The server may have crashed — check the terminal for stack traces
- Restart with: `python\python.exe run.py --mode server`
- If frequent disconnects occur, check your system resources (RAM, CPU) — the server may be running out of memory

#### Worker panel shows "Done" but no response
- This can happen when the worker's `agent_done` event races with the SSE `done` event
- Check the Worker tab (if still open) for the full response
- Try the same request again — this is a timing edge case that occurs rarely

#### VRAM management
- Always check the GPU tab before loading models
- **12 GB VRAM** (e.g., RTX 3060): Can run SD1.5, SDXL Turbo, or one 7B LLM
- **24 GB VRAM** (e.g., RTX 3090/4090): Can run Flux 1 Dev (17GB), or SDXL + 8B LLM, or one 32B Q4 LLM
- Unload unused models before loading new ones — VRAM doesn't auto-release
- If CUDA OOM errors occur, restart the provider process (unload all models from that provider, then reload)

### Logs

![Logs Tab](screenshots/81-logs-tab-active.png)

The Logs tab shows real-time application logs including:
- API requests and responses
- Model loading/unloading events
- Agent tool execution results with timing
- ComfyUI generation events
- TTS/Music generation progress
- Error traces with full stack details

**Debug log files** (for deep investigation):
| File | Content |
|------|---------|
| Terminal output | Main server logs (FastAPI, uvicorn) |
| `.n8n-instances/debug.log` | n8n proxy request/response logs |
| `.n8n-instances/tts-debug.log` | TTS server subprocess output + proxy logs |
| `.n8n-instances/music-debug.log` | Music server subprocess output + proxy logs |

### Port Reference

| Service | Default Port | Configurable |
|---------|-------------|-------------|
| AgentNate Server | 8000 | Via `run.py --port` |
| n8n Admin | 5678 | Via Settings |
| ComfyUI Instances | 8188+ | Per-instance |
| ComfyUI API | 5000 | Via config |
| TTS Gateway | 8100 | In tts_manager |
| Music Gateway | 9150 | In music_manager |
| LM Studio | 1234 | LM Studio settings |
| Ollama | 11434 | Ollama config |

### Getting Help

- **GitHub Issues**: [github.com/rookiemann/AgentNate/issues](https://github.com/rookiemann/AgentNate/issues)
- **Codebase Guide**: Switch to the Codebase Guide persona and ask questions about how the system works
- **API Docs**: Visit `http://127.0.0.1:8000/docs` for interactive Swagger API documentation
- **ReDoc**: Visit `http://127.0.0.1:8000/redoc` for an alternative API documentation format
- **This Manual**: `E:\AgentNate\manual\AgentNate-Manual.md` — the document you're reading now

---
