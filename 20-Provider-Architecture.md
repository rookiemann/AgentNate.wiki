## 20. Provider Architecture

### Overview

AgentNate's provider system is a **pluggable adapter layer** that presents a uniform interface across fundamentally different LLM backends. Whether you're running a local GGUF model via llama.cpp, connecting to LM Studio's SDK, pulling from Ollama, spinning up a vLLM server, or calling OpenRouter's cloud API — the rest of AgentNate sees the same `BaseProvider` interface.

All providers live in `providers/` and inherit from `BaseProvider` (defined in `providers/base.py`).

### Core Data Structures

**ModelInstance** — Represents a loaded model:
| Field | Description |
|-------|-------------|
| `id` | UUID, auto-generated |
| `provider_type` | Enum: `LLAMA_CPP`, `LM_STUDIO`, `OLLAMA`, `VLLM`, `OPENROUTER` |
| `model_identifier` | File path (local) or model ID (API) |
| `status` | `UNLOADED` → `LOADING` → `READY` → `BUSY` → `ERROR` |
| `display_name` | Human-readable name shown in UI |
| `context_length` | Token context window size |
| `gpu_index` | GPU assignment (`None`=auto, `-1`=CPU, `0+`=specific GPU) |
| `request_count` | Lifetime inference count |

**InferenceRequest** — Standardized request with:
- `messages` — List of `ChatMessage` objects (role + content + optional images for vision)
- Generation params: `max_tokens`, `temperature`, `top_p`, `top_k`
- Penalty params: `repeat_penalty`, `presence_penalty`, `frequency_penalty`
- Mirostat sampling: `mirostat` (0/1/2), `mirostat_tau`, `mirostat_eta`
- Advanced: `typical_p`, `tfs_z`, `stop` sequences, `draft_model_id` (speculative decoding)
- Queue: `priority` (higher = processed first)

**InferenceResponse** — Streaming response:
- `text` — Accumulated text (grows with each token)
- `done` — `True` on final response
- `usage` — `{prompt_tokens, completion_tokens, total_tokens}`
- Timing: `time_to_first_token`, `total_time`, `tokens_per_second`

### BaseProvider Interface

Every provider implements these abstract methods:

| Method | Description |
|--------|-------------|
| `load_model(model_identifier, **kwargs)` | Load a model, return `ModelInstance` with `READY` status |
| `unload_model(instance_id)` | Unload and free resources |
| `chat(instance_id, request)` | Stream chat completions as `AsyncIterator[InferenceResponse]` |
| `list_models()` | List available models for this provider |
| `health_check()` | Check provider connectivity, return status dict |
| `get_status(instance_id)` | Get `ModelStatus` of a specific instance |
| `close()` | Clean shutdown, unload all instances |

Helper methods (non-abstract):
- `get_instance(id)` — Lookup by UUID
- `get_all_instances()` / `get_ready_instances()` — Bulk listing
- `find_instance_by_model(identifier)` — Find existing instance for a model

### Provider: llama.cpp

**File:** `providers/llama_cpp_provider.py`

The llama.cpp provider runs models via **subprocess isolation** — each loaded model gets its own `llama-server` process. This provides true multi-model support with independent GPU/memory management.

**Key features:**
- GPU assignment via `CUDA_VISIBLE_DEVICES` environment variable per subprocess
- Multiple models per GPU (memory-aware allocation)
- CPU-only fallback when no GPU available
- Model family auto-detection (Llama, Mistral, Phi, Qwen, DeepSeek, etc.)
- Per-worker request queuing
- Vision model support (LLaVA, Moondream, MiniCPM-V, etc.)

**Load options:**
```python
await provider.load_model(
    "models/qwen2.5-32b-q4_k_m.gguf",
    n_ctx=8192,          # Context length
    n_gpu_layers=-1,     # -1 = all layers on GPU
    gpu_index=0,         # GPU to load on (0, 1, etc.)
    n_batch=512,         # Batch size
    flash_attn=True,     # Flash attention
    n_threads=8           # CPU threads for partial offload
)
```

Each subprocess binds to a random free port and communicates via the llama.cpp HTTP API internally. AgentNate manages the lifecycle (start, health check, stop, cleanup).

### Provider: LM Studio

**File:** `providers/lm_studio_provider.py`

Connects to LM Studio v4 via both the **Python SDK** (for model management) and the **OpenAI-compatible API** (for inference).

**Key features:**
- GPU isolation via SDK — load models on specific GPUs
- Multiple simultaneous model instances
- Parallel inference with continuous batching on a single model
- JIT loading — request any model and LM Studio loads it automatically
- Vision model support

**Two operating modes:**
1. **SDK mode** (when `lmstudio` package available) — Full control over model loading, GPU placement, context length
2. **API-only mode** — Uses OpenAI-compatible `/v1/chat/completions` endpoint, relies on LM Studio's own model management

**Default endpoint:** `http://localhost:1234/v1`

### Provider: Ollama

**File:** `providers/ollama_provider.py`

Connects to Ollama's local API. Ollama manages its own model downloads, loading, and GPU allocation internally.

**Key features:**
- Automatic model downloading on first request
- Configurable `keep_alive` duration (default 5 minutes) to keep models warm
- Vision model support (LLaVA, etc.)
- Simplest setup — just install Ollama and go

**Default endpoint:** `http://localhost:11434`

Ollama is the easiest provider to get started with — models are identified by name (e.g., `llama3:8b`, `codellama:13b`) and downloaded automatically.

### Provider: vLLM

**File:** `providers/vllm_provider.py`

High-throughput inference via subprocess vLLM servers. Designed for maximum concurrent request handling.

**Key features:**
- **PagedAttention** for efficient GPU memory management
- **Continuous batching** for high concurrent throughput
- GPU assignment via `CUDA_VISIBLE_DEVICES`
- Subprocess isolation per model
- Broad model format support (HuggingFace, AWQ, GPTQ quantizations)
- OpenAI-compatible HTTP API per instance

**Ideal for:** High-concurrency scenarios where multiple agents or users need to query the same model simultaneously. vLLM's paged attention means it can handle many more concurrent requests than llama.cpp for the same VRAM.

**Note:** vLLM requires a separate Python environment (`E:\AgentNate\envs\vllm\`) with Python 3.10.6 and custom Windows build patches (see `memory/vllm-windows-build.md`).

### Provider: OpenRouter

**File:** `providers/openrouter_provider.py`

Cloud provider connecting to [OpenRouter](https://openrouter.ai), which aggregates 100+ models from various providers (OpenAI, Anthropic, Google, Meta, etc.) behind a single API.

**Key features:**
- Access to 100+ models (GPT-4, Claude, Gemini, Llama, Mixtral, etc.)
- No local GPU required
- Automatic retry with exponential backoff for rate limits
- Pay-per-token pricing

**Rate limits:**
- Free models: 20 req/min, 50-1000 req/day
- Paid models: $1 balance = 1 RPS, up to 500 RPS max

**Setup:** Requires an API key from OpenRouter, configured in Settings.

### Provider Selection Guide

| Need | Best Provider |
|------|--------------|
| Maximum control, GGUF models | **llama.cpp** |
| Easy GUI + model management | **LM Studio** |
| Simplest setup, auto-download | **Ollama** |
| High concurrent throughput | **vLLM** |
| Cloud models, no GPU needed | **OpenRouter** |
| Multi-model on one GPU | **llama.cpp** or **LM Studio** |
| Vision/multimodal | **llama.cpp**, **LM Studio**, or **Ollama** |

### How Providers Connect to the System

The **Orchestrator** (`orchestrator/orchestrator.py`) holds references to all provider instances and routes requests:

1. UI sends chat request with `instance_id`
2. Orchestrator looks up which provider owns that instance
3. Calls `provider.chat(instance_id, request)`
4. Streams `InferenceResponse` tokens back to the UI via WebSocket

The **Tool Router** can also invoke providers directly when agents need LLM inference (e.g., sub-agent loops, race execution).

---
