## 17. Music Generation

### Overview

![Music Tab Initial View](screenshots/80-music-tab.png)

The Music tab before any models are loaded. After starting the music server and loading a model:

![Music Overview](screenshots/87-music-tab-overview.png)

AgentNate integrates a full **Portable Music Server** ([github.com/rookiemann/portable-music-server](https://github.com/rookiemann/portable-music-server)) with 8 AI music generation models, a Gateway + Worker architecture, and an 8-stage audio mastering pipeline. The music module runs as a subprocess on port **9150**.

**Architecture:**
- **Gateway server** — FastAPI on port 9150, routes to model workers
- **Workers** — One per loaded model, isolated virtual environments
- **Mastering Pipeline** — 8 stages: denoise, high-pass filter, compress, stereo widen, EQ, trim, LUFS normalize, peak limiter
- **CLAP scoring** — Audio-text similarity scoring for quality assurance
- **Output library** — Persistent storage with metadata (prompt, model, duration, tags)

### Sub-tabs

| Tab | Purpose |
|-----|---------|
| **Overview** | Module status, installation, quick actions |
| **Models** | Installation status per model (env + weights) with install/uninstall buttons |
| **Workers** | Running model workers with GPU assignment |
| **Generate** | Prompt input, model/preset/format selection, duration, model-specific parameters |
| **Library** | All generated music with playback, download, metadata, and CLAP scores |

### Available Models

![Music Models](screenshots/88-music-models-installed.png)

| Model | Type | VRAM | Best For |
|-------|------|------|----------|
| **ACE-Step v1.5** | Lyrics-to-Song | ~8 GB | Best quality full songs with structured lyrics |
| **ACE-Step v1** | Lyrics-to-Song | ~8 GB | Previous version, proven quality |
| **HeartMuLa 3B** | Full Song | ~12 GB | Complete songs with vocals, heaviest model |
| **DiffRhythm** | Lyrics+Melody | Medium | Melody-conditioned structured compositions |
| **YuE** | Lyrics-to-Song | Medium | Full songs from text lyrics |
| **MusicGen** (Meta) | Prompt-to-Music | ~4 GB | Instrumentals from text descriptions |
| **Riffusion** | Prompt-to-Music | ~4 GB | Fast loops, spectogram-based |
| **Stable Audio Open** | Prompt-to-Music | ~4 GB | Quality instrumentals from text |

**Model categories:**
- **Lyrics-to-Song** (ACE-Step, YuE, DiffRhythm) — Provide structured lyrics with section tags, outputs full songs with vocals
- **Prompt-to-Music** (MusicGen, Riffusion, Stable Audio) — Provide text description, outputs instrumentals
- **Full Song** (HeartMuLa) — Most capable but heaviest, produces complete songs with vocals

### Using Music Generation via the UI

![Music Generate Form](screenshots/89-music-generate-form-filled.png)

1. Navigate to the **Music** tab
2. Click **Start Music Server** if not running (starts gateway on port 9150)
3. Go to **Models** tab — install any model that shows "not_installed" (downloads env + weights)
4. Go to **Workers** tab — load a model onto a GPU
5. Switch to **Generate** tab:
   - Select the loaded model
   - Choose a preset (if available)
   - Select output format (WAV, MP3, OGG, FLAC, M4A)
   - Enter your prompt or lyrics
   - Set duration (1-600 seconds, default 30s)
   - Adjust model-specific advanced options
   - Click **Generate Music**
6. Check **Library** tab for generated music with playback and CLAP quality scores

### Using Music Generation via Agent Mode

Select the **Music Producer** persona and ask:

> "Create an upbeat electronic dance track, 30 seconds, with synth leads and a driving bass using ACE-Step"

The agent will:
1. Check `music_status` and `music_install_status`
2. Call `music_load_model` if needed
3. Call `music_get_presets` to discover parameters
4. Call `music_generate` with the prompt and parameters

**12 Agent Tools:**
`music_status`, `music_start_server`, `music_stop_server`, `music_list_models`, `music_list_workers`, `music_load_model`, `music_unload_model`, `music_generate`, `music_get_presets`, `music_install_model`, `music_install_status`, `music_list_outputs`

### Lyrics Format (ACE-Step)

For the best results with ACE-Step, use structured lyrics with section tags:
```
[verse]
Walking down the street today
Watching all the world go by
Every face a story told
Underneath the morning sky

[chorus]
We are the champions of the night
Dancing underneath the neon lights
Feel the rhythm, feel the beat
Moving to the sound so sweet

[bridge]
And when the morning comes we'll find
The music never leaves our mind
```

Add style tags as the prompt prefix: `"pop, upbeat, female vocal, 120bpm, synth, catchy"`

### Generation Times

Music generation is significantly slower than TTS. Typical times on a 24 GB GPU:

| Model | 30s Track | 60s Track |
|-------|-----------|-----------|
| ACE-Step v1.5 | ~2-4 min | ~4-8 min |
| MusicGen | ~1-2 min | ~2-4 min |
| Riffusion | ~30s-1 min | ~1-2 min |
| HeartMuLa | ~5-10 min | ~10-20 min |

---
