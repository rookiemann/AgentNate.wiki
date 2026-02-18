## 22. API & Developer Reference

### REST API

AgentNate exposes a full REST API at `http://127.0.0.1:8000`. Interactive API documentation is available at:

- **Swagger UI**: `http://127.0.0.1:8000/docs`
- **ReDoc**: `http://127.0.0.1:8000/redoc`

![Swagger API Documentation](screenshots/94-swagger-api-docs.png)

The Swagger UI provides an interactive reference for all REST endpoints with request/response schemas, parameter descriptions, and a "Try it out" button for live API testing directly in the browser.

### OpenAI-Compatible API (`/v1`)

AgentNate exposes an **OpenAI-compatible API** so external tools can connect using standard OpenAI client libraries — no custom integration needed.

**Base URL:** `http://127.0.0.1:8000/v1`

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/v1/models` | List all loaded models (OpenAI format) |
| GET | `/v1/models/{id}` | Get specific model details |
| POST | `/v1/chat/completions` | Chat completion (streaming & non-streaming) |

**Compatible with:**
- **Continue.dev** — AI coding assistant (set base URL to `http://127.0.0.1:8000/v1`)
- **Open WebUI** — Chat interface (configure as OpenAI provider)
- **LangChain / LlamaIndex** — Use the OpenAI client pointed at AgentNate
- **n8n AI nodes** — Connect n8n's LLM nodes to AgentNate's loaded models
- **Any OpenAI SDK** — Python `openai` package, Node.js `openai`, curl, etc.

**Usage example:**
```python
from openai import OpenAI

client = OpenAI(
    base_url="http://127.0.0.1:8000/v1",
    api_key="not-needed"  # Local models don't require auth
)

response = client.chat.completions.create(
    model="",  # Empty string = first loaded model
    messages=[{"role": "user", "content": "Hello!"}],
    stream=True
)
for chunk in response:
    print(chunk.choices[0].delta.content, end="")
```

**Model resolution:** The `model` field accepts an empty string (first loaded model), a UUID instance ID, or a name substring match. All standard parameters are supported: `temperature`, `top_p`, `max_tokens`, `frequency_penalty`, `presence_penalty`, `stop`, and `stream`.

### Key API Endpoints

#### Models
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/models/loaded` | List currently loaded models |
| GET | `/api/models/available` | List available models per provider |
| POST | `/api/models/load` | Load a model |
| POST | `/api/models/unload` | Unload a model |
| GET | `/api/presets` | List saved model presets |

#### Chat
| Method | Endpoint | Description |
|--------|----------|-------------|
| WS | `/ws/chat` | WebSocket for streaming chat |
| POST | `/api/tools/agent/chat` | Agent mode chat (tools enabled) |
| GET | `/api/tools/agent/workers/{id}/stream` | SSE stream for worker events |

#### Workflows
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/n8n/workflows` | List deployed workflows |
| POST | `/api/n8n/workflows` | Deploy a workflow |
| POST | `/api/n8n/workflows/{id}/activate` | Activate a workflow |
| GET | `/api/n8n/executions` | List execution history |

#### ComfyUI
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/comfyui/status` | ComfyUI module status |
| POST | `/api/comfyui/instances` | Add a new instance |
| POST | `/api/comfyui/instances/{id}/start` | Start an instance |
| POST | `/api/comfyui/generate` | Submit a generation |
| GET | `/api/comfyui/jobs/{id}` | Get job status |

#### ComfyUI Pool
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/comfyui/pool/status` | Pool status and metrics |
| POST | `/api/comfyui/pool/submit` | Submit a pool job |
| POST | `/api/comfyui/pool/batch` | Submit a batch job |
| GET | `/api/comfyui/pool/job/{id}` | Get pool job result |

#### TTS
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/tts/status` | TTS module status (downloaded, bootstrapped, installed, API running, workers, models, devices) |
| POST | `/api/tts/server/start` | Start TTS gateway server (port 8100) |
| POST | `/api/tts/server/stop` | Stop TTS gateway and all workers |
| GET | `/api/tts/model-info` | Installation status per model (env_installed, weights_downloaded) |
| POST | `/api/tts/environments/{env}/install` | Install a model's virtual environment |
| POST | `/api/tts/model-weights/{model}/download` | Download model weights from HuggingFace |
| GET | `/api/tts/models` | List available TTS models |
| POST | `/api/tts/models/{model}/load` | Load model (body: `{"device": "cuda:1"}`) |
| POST | `/api/tts/models/{model}/unload` | Unload model and kill worker |
| GET | `/api/tts/workers` | List running workers |
| POST | `/api/tts/generate/{model}` | Generate speech (body: `{"text": "...", "voice": "...", "output_format": "wav"}`) |
| GET | `/api/tts/voices/{model}` | List available voices for a model |
| GET | `/api/tts/library` | List all generated audio in library |
| GET | `/api/tts/library/{job_id}/audio` | Download generated audio file |

#### Music
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/music/status` | Music module status |
| POST | `/api/music/server/start` | Start music gateway server (port 9150) |
| POST | `/api/music/server/stop` | Stop music gateway and all workers |
| GET | `/api/music/models` | List available music models |
| GET | `/api/music/install/status` | Installation status per model |
| POST | `/api/music/install/{model_id}` | Install a music model (env + weights) |
| POST | `/api/music/models/{model}/load` | Load model (body: `{"device": "cuda:1"}`) |
| POST | `/api/music/models/{model}/unload` | Unload model |
| GET | `/api/music/workers` | List running workers |
| GET | `/api/music/models/{model}/presets` | Get parameter presets for a model |
| POST | `/api/music/generate/{model}` | Generate music (body: `{"prompt": "...", "duration": 30}`) |
| GET | `/api/music/outputs` | List generated music in output library |
| GET | `/api/music/outputs/{id}/audio` | Download generated music file |

#### Routing
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/routing/presets` | List all routing presets |
| POST | `/api/routing/presets` | Save a new routing preset |
| GET | `/api/routing/resolve/{persona}` | Resolve persona to instance_id via active preset |
| POST | `/api/routing/activate/{preset_id}` | Activate a routing preset |

#### Conversations
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/conversations` | List saved conversations |
| GET | `/api/conversations/{id}` | Load a specific conversation |
| POST | `/api/conversations` | Save a conversation |
| DELETE | `/api/conversations/{id}` | Delete a conversation |

#### System
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/health` | System health check |
| GET | `/api/gpu` | GPU status (per-GPU VRAM, utilization, temperature) |
| POST | `/api/shutdown` | Shutdown all services |
| GET | `/api/settings` | Get current settings |
| POST | `/api/settings` | Update settings |

### OpenAI-Compatible API

AgentNate provides an OpenAI-compatible API at the `/v1` prefix (`backend/routes/openai_compat.py`), allowing you to use AgentNate as a drop-in replacement for OpenAI in existing tools:

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/v1/models` | List all loaded models (OpenAI format) |
| POST | `/v1/chat/completions` | Chat completion with streaming support |

**Example — using the OpenAI Python SDK:**
```python
from openai import OpenAI

client = OpenAI(
    base_url="http://127.0.0.1:8000/v1",
    api_key="not-needed"  # AgentNate doesn't require API keys for local models
)

response = client.chat.completions.create(
    model="your-model-instance-id",
    messages=[{"role": "user", "content": "Hello!"}],
    stream=True
)

for chunk in response:
    print(chunk.choices[0].delta.content or "", end="")
```

**Example — using curl:**
```bash
# List loaded models
curl http://127.0.0.1:8000/v1/models

# Chat completion (streaming)
curl http://127.0.0.1:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer not-needed" \
  -d '{
    "model": "your-model-instance-id",
    "messages": [{"role": "user", "content": "Hello!"}],
    "stream": true,
    "temperature": 0.7
  }'
```

**Compatible with:** Continue (VS Code), Cursor, Open WebUI, LangChain, LlamaIndex, AutoGen, and any tool that supports an OpenAI-compatible endpoint.

**Configuration in external tools:** Set the base URL to `http://127.0.0.1:8000/v1` and use any string as the API key. The model name should be the instance ID of a loaded model (visible in the Models sidebar or via `GET /v1/models`).

### WebSocket Protocol

The chat WebSocket at `/ws/chat` uses JSON messages:

**Send:**
```json
{
  "model_id": "model-name",
  "messages": [{"role": "user", "content": "Hello"}],
  "temperature": 0.7,
  "max_tokens": 2048
}
```

**Receive (streaming):**
```json
{"type": "token", "content": "Hello"}
{"type": "token", "content": " there"}
{"type": "done", "usage": {"prompt_tokens": 10, "completion_tokens": 5}}
```

---
