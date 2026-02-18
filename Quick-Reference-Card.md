## Quick Reference Card

### Essential Commands

```bash
# Start AgentNate
cd E:\AgentNate && python\python.exe run.py --mode server

# Start with browser auto-open
python\python.exe run.py --mode browser

# Start on custom port with LAN access
python\python.exe run.py --mode server --host 0.0.0.0 --port 9000
```

### Key URLs

| URL | Purpose |
|-----|---------|
| `http://127.0.0.1:8000` | AgentNate main UI |
| `http://127.0.0.1:8000/docs` | Swagger API docs |
| `http://127.0.0.1:8000/redoc` | ReDoc API docs |
| `http://127.0.0.1:8000/v1/models` | OpenAI-compatible model list |
| `http://127.0.0.1:5678` | n8n admin UI |

### Common API Calls

```bash
# Load a model
curl -X POST http://127.0.0.1:8000/api/models/load \
  -H "Content-Type: application/json" \
  -d '{"provider": "openrouter", "model": "grok-4.1-fast"}'

# List loaded models
curl http://127.0.0.1:8000/api/models/loaded

# Check system health
curl http://127.0.0.1:8000/api/health

# GPU status
curl http://127.0.0.1:8000/api/gpu

# Agent chat (single request)
curl -X POST http://127.0.0.1:8000/api/tools/agent/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "What tools do you have?", "conversation_id": "demo"}'

# Generate speech
curl -X POST http://127.0.0.1:8000/api/tts/generate/xtts \
  -H "Content-Type: application/json" \
  -d '{"text": "Hello world", "voice": "Daisy Studious", "output_format": "wav"}'

# Generate music
curl -X POST http://127.0.0.1:8000/api/music/generate/ace_step_v1.5 \
  -H "Content-Type: application/json" \
  -d '{"prompt": "upbeat electronic track", "duration": 30}'
```

### Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Enter` | Send message (chat) / Start comparison (LLM Lab) |
| `Shift+Enter` | New line in message input |

---
