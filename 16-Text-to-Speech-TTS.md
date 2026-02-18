## 16. Text-to-Speech (TTS)

### Overview

![TTS Tab Initial View](screenshots/79-tts-tab.png)

The TTS tab before any models are loaded. Once you start the server and load a model, it populates with worker info:

![TTS Overview with XTTS Loaded](screenshots/82-tts-tab-xtts-loaded.png)

AgentNate integrates a full **Portable TTS Server** ([github.com/rookiemann/portable-tts-server](https://github.com/rookiemann/portable-tts-server)) with 10 voice synthesis models, a Gateway + Worker architecture, and a 7-stage audio processing pipeline. The TTS module runs as a subprocess on port **8100** and is managed entirely through AgentNate.

**Architecture:**
- **Gateway server** — FastAPI on port 8100, routes requests to workers
- **Workers** — One per loaded model, each in its own Python virtual environment
- **Audio Pipeline** — 7 stages: de-reverb, high-pass filter, de-ess, tempo adjustment, trim silence, normalize, peak limiter
- **Whisper verification** — Optional quality assurance via speech-to-text comparison
- **Multi-GPU** — Each worker can target a specific GPU via device assignment

### Sub-tabs

The TTS tab has 5 sub-tabs:

| Tab | Purpose |
|-----|---------|
| **Overview** | Module status, installation steps, quick actions (start/stop server) |
| **Workers** | Running model workers with GPU assignment, VRAM usage, request counts |
| **Generate** | Text input, model/voice/format selection, model-specific parameters |
| **Jobs** | Active and recent generation jobs with progress tracking |
| **Library** | All generated audio files with playback, download, and metadata |

### Available Models

| Model | Size | VRAM | Voices | Special Features |
|-------|------|------|--------|-----------------|
| **Kokoro** | 82M | ~1 GB | 54 built-in | Fastest, lightweight, ideal for batch |
| **XTTS v2** | 500M | ~3 GB | 58 built-in | 16 languages, voice cloning via reference audio |
| **Dia 1.6B** | 1.6B | ~6 GB | Speaker tags | Multi-speaker dialogue with [S1]/[S2] tags |
| **Bark** | 1B | ~5 GB | Expressive | [laughter], [sighs], [music], [gasps] tokens |
| **Fish Speech** | 500M | ~1 GB | Cloning | Fast generation, voice cloning from short samples |
| **Chatterbox** | 500M | ~2 GB | Emotion control | Emotion-controlled voice cloning |
| **F5-TTS** | 300M | ~2 GB | Diffusion cloning | Reference audio cloning via diffusion |
| **Qwen Omni** | 7B | Heavy | Multimodal | Speech output from multimodal model |
| **VibeVoice** | 1.5B | Medium | Speaker-conditioned | Speaker embedding control |
| **Higgs Audio** | 3B | Medium | ChatML format | CPU supported, conversational |

Each model has its own isolated virtual environment (e.g., `coqui_env` for XTTS/Bark, `unified_env` for Kokoro/Dia/Fish).

### Using TTS via the UI

![TTS Generate Form](screenshots/85-tts-generate-form-filled.png)

1. Navigate to the **TTS** tab
2. Click **Start TTS Server** if not running (starts gateway on port 8100)
3. Go to **Workers** tab and load a model (select model + GPU device)
4. Switch to **Generate** tab:
   - Select the loaded model from the dropdown
   - Choose a voice (XTTS shows 58 voices, Kokoro shows 54)
   - Select output format (WAV, MP3, OGG, FLAC, M4A)
   - Type your text (max ~500 characters per generation)
   - Adjust model-specific parameters (speed, temperature, language for XTTS)
   - Click **Generate Speech**
5. Check **Library** tab for the generated audio with playback controls

![TTS Workers](screenshots/83-tts-workers-xtts-loaded.png)

The Workers view shows each loaded model with its GPU assignment, worker ID, and status.

![TTS Generation Result](screenshots/86-tts-generation-complete.png)

### Audio Library

The Library tab stores all generated audio files with inline playback, download buttons, and metadata (model, voice, duration, format, timestamp):

![TTS Audio Library](screenshots/84-tts-library-generated-speech.png)

Each entry shows the text that was synthesized, the model and voice used, file size, and provides audio playback directly in the browser. Files persist across server restarts.

### Using TTS via Agent Mode

Select the **Voice Creator** persona and ask naturally:

> "Generate speech saying 'Hello, welcome to AgentNate' using the XTTS model with the Daisy Studious voice"

The agent will:
1. Check `tts_status` to verify the server is running
2. Call `tts_get_model_info` to check installation status
3. Call `tts_load_model` to spawn a worker if needed
4. Call `tts_list_voices` to find the requested voice
5. Call `tts_generate` to produce the audio

**12 Agent Tools:**
`tts_status`, `tts_start_server`, `tts_stop_server`, `tts_list_models`, `tts_list_workers`, `tts_load_model`, `tts_unload_model`, `tts_generate`, `tts_list_voices`, `tts_get_model_info`, `tts_install_env`, `tts_download_weights`

### Voice Cloning

Models supporting voice cloning (XTTS, F5-TTS, Fish Speech, Chatterbox):
1. In the Generate tab, switch Mode from "Built-in voice" to **"Cloned (reference)"**
2. Upload a reference audio sample (5-30 seconds of clean speech)
3. The model synthesizes new speech matching that voice

### Dialogue Generation

The **Dia** model supports multi-speaker dialogue with speaker tags:
```
[S1] Hello, how are you today?
[S2] I'm doing great, thanks for asking!
[S1] Wonderful to hear! Let me tell you about AgentNate.
```

### Expressive Speech (Bark)

Bark supports special tokens for expressive speech:
```
Hello there! [laughter] That's really funny.
[sighs] I suppose we should get started.
♪ La la la ♪ [music]
[gasps] I can't believe it!
```

---
