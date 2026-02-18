## 28. Acknowledgments

AgentNate stands on the shoulders of an incredible open-source community. Every feature in this platform exists because talented people around the world chose to share their work freely. From the inference engines that power local AI to the generative models that create images, speech, and music — none of this would be possible without them. This section is a heartfelt thank-you to every project and team that makes AgentNate what it is.

### Core Infrastructure

| Project | Role in AgentNate | Link |
|---------|-------------------|------|
| **n8n** | The backbone — workflow automation engine, instance management, marketplace. The "Nate" in AgentNate | [github.com/n8n-io/n8n](https://github.com/n8n-io/n8n) |
| **FastAPI** | Backend web framework powering the REST API and WebSocket streaming | [github.com/tiangolo/fastapi](https://github.com/tiangolo/fastapi) |
| **Uvicorn** | ASGI server running the FastAPI application | [github.com/encode/uvicorn](https://github.com/encode/uvicorn) |
| **Pydantic** | Data validation and serialization for all API models | [github.com/pydantic/pydantic](https://github.com/pydantic/pydantic) |
| **Python** | Embedded runtime (3.14.2 main, 3.10.6 for vLLM) | [python.org](https://python.org) |
| **Node.js** | Embedded runtime for n8n | [nodejs.org](https://nodejs.org) |

### LLM Inference Engines

| Project | Role in AgentNate | Link |
|---------|-------------------|------|
| **llama.cpp** | Local GGUF model inference via subprocess workers | [github.com/ggerganov/llama.cpp](https://github.com/ggerganov/llama.cpp) |
| **llama-cpp-python** | Python bindings for llama.cpp | [github.com/abetlen/llama-cpp-python](https://github.com/abetlen/llama-cpp-python) |
| **vLLM** | High-throughput inference with PagedAttention and continuous batching | [github.com/vllm-project/vllm](https://github.com/vllm-project/vllm) |
| **Ollama** | Managed local LLM serving with automatic model downloads | [github.com/ollama/ollama](https://github.com/ollama/ollama) |
| **LM Studio** | Desktop LLM application with SDK and API | [lmstudio.ai](https://lmstudio.ai) |
| **OpenRouter** | Cloud API aggregating 100+ models from multiple providers | [openrouter.ai](https://openrouter.ai) |

### Image Generation

| Project | Role in AgentNate | Link |
|---------|-------------------|------|
| **ComfyUI** | Node-based image/video generation framework — instance pool, model registry, gallery | [github.com/comfyanonymous/ComfyUI](https://github.com/comfyanonymous/ComfyUI) |
| **ComfyUI-Manager** | Custom node pack manager for ComfyUI | [github.com/ltdrdata/ComfyUI-Manager](https://github.com/ltdrdata/ComfyUI-Manager) |
| **Stable Diffusion** | SD 1.5, SD 2.1, SDXL, SDXL Turbo — core image generation architectures | [github.com/CompVis/stable-diffusion](https://github.com/CompVis/stable-diffusion) |
| **Stability AI** | Stable Diffusion XL, SD3, Stable Video Diffusion, Stable Audio Open | [stability.ai](https://stability.ai) |
| **Black Forest Labs** | Flux.1 and Flux 2 image generation models | [blackforestlabs.ai](https://blackforestlabs.ai) |
| **HunyuanVideo** | Tencent video generation model | [github.com/Tencent/HunyuanVideo](https://github.com/Tencent/HunyuanVideo) |

### Text-to-Speech Models

| Project | Creator | Link |
|---------|---------|------|
| **Kokoro 82M** | hexgrad | [huggingface.co/hexgrad/Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) |
| **XTTS v2** | Coqui AI | [github.com/coqui-ai/TTS](https://github.com/coqui-ai/TTS) |
| **Dia 1.6B** | Nari Labs | [huggingface.co/nari-labs/Dia-1.6B-0626](https://huggingface.co/nari-labs/Dia-1.6B-0626) |
| **Bark** | Suno | [github.com/suno-ai/bark](https://github.com/suno-ai/bark) |
| **Fish Speech** | Fish Audio | [github.com/fishaudio/fish-speech](https://github.com/fishaudio/fish-speech) |
| **Chatterbox** | Resemble AI | [huggingface.co/ResembleAI/chatterbox](https://huggingface.co/ResembleAI/chatterbox) |
| **F5-TTS** | SWivid | [github.com/SWivid/F5-TTS](https://github.com/SWivid/F5-TTS) |
| **Qwen2-Audio** | Alibaba Qwen Team | [huggingface.co/Qwen/Qwen2-Audio](https://huggingface.co/Qwen/Qwen2-Audio) |
| **Whisper** (verification) | OpenAI | [github.com/openai/whisper](https://github.com/openai/whisper) |

### Music Generation Models

| Project | Creator | Link |
|---------|---------|------|
| **ACE-Step** | ACE-Step Team | [github.com/ace-step/ACE-Step](https://github.com/ace-step/ACE-Step) |
| **MusicGen** | Meta (AudioCraft) | [github.com/facebookresearch/audiocraft](https://github.com/facebookresearch/audiocraft) |
| **Riffusion** | Riffusion | [github.com/riffusion/riffusion](https://github.com/riffusion/riffusion) |
| **Stable Audio Open** | Stability AI | [github.com/Stability-AI/stable-audio-tools](https://github.com/Stability-AI/stable-audio-tools) |
| **HeartMuLa** | HeartLib | [github.com/heartlib/HeartMuLa](https://github.com/heartlib/HeartMuLa) |
| **DiffRhythm** | ASLP Lab | [github.com/ASLP-lab/DiffRhythm](https://github.com/ASLP-lab/DiffRhythm) |
| **YuE** | Multimodal Art Projection | [github.com/multimodal-art-projection/YuE](https://github.com/multimodal-art-projection/YuE) |
| **LAION CLAP** (scoring) | LAION | [github.com/LAION-AI/CLAP](https://github.com/LAION-AI/CLAP) |

### Deep Learning & ML Frameworks

| Project | Role in AgentNate | Link |
|---------|-------------------|------|
| **PyTorch** | Deep learning framework powering all local models | [pytorch.org](https://pytorch.org) |
| **HuggingFace Transformers** | Model architectures and tokenizers | [github.com/huggingface/transformers](https://github.com/huggingface/transformers) |
| **HuggingFace Diffusers** | Diffusion model pipelines | [github.com/huggingface/diffusers](https://github.com/huggingface/diffusers) |
| **HuggingFace Hub** | Model downloads and management | [github.com/huggingface/huggingface_hub](https://github.com/huggingface/huggingface_hub) |
| **tiktoken** | Token counting for context management | [github.com/openai/tiktoken](https://github.com/openai/tiktoken) |

### Web, Search & Scraping

| Project | Role in AgentNate | Link |
|---------|-------------------|------|
| **aiohttp** | Async HTTP client for provider communication | [github.com/aio-libs/aiohttp](https://github.com/aio-libs/aiohttp) |
| **httpx** | Modern HTTP client for ComfyUI pool, GGUF downloads, and APIs | [github.com/encode/httpx](https://github.com/encode/httpx) |
| **Playwright** | Browser automation for web scraping agent tools | [github.com/microsoft/playwright-python](https://github.com/microsoft/playwright-python) |
| **BeautifulSoup4** | HTML parsing for web content extraction | [crummy.com/software/BeautifulSoup](https://www.crummy.com/software/BeautifulSoup/) |
| **Trafilatura** | Web page content extraction | [github.com/adbar/trafilatura](https://github.com/adbar/trafilatura) |
| **DuckDuckGo Search** | Free web search without API keys | [github.com/deedy5/duckduckgo_search](https://github.com/deedy5/duckduckgo_search) |

### Audio Processing

| Project | Role in AgentNate | Link |
|---------|-------------------|------|
| **FFmpeg** | Audio/video format conversion | [ffmpeg.org](https://ffmpeg.org) |
| **noisereduce** | Spectral gating denoising for TTS/music pipeline | [github.com/timsainb/noisereduce](https://github.com/timsainb/noisereduce) |
| **pyloudnorm** | LUFS loudness normalization | [github.com/csteinmetz1/pyloudnorm](https://github.com/csteinmetz1/pyloudnorm) |
| **pydub** | Audio processing and silence detection | [github.com/jiaaro/pydub](https://github.com/jiaaro/pydub) |
| **scipy** | Highpass filters, compression, EQ | [scipy.org](https://scipy.org) |
| **NumPy** | Array processing for audio and ML | [numpy.org](https://numpy.org) |
| **espeak-ng** | Phoneme synthesis for DiffRhythm | [github.com/espeak-ng/espeak-ng](https://github.com/espeak-ng/espeak-ng) |

### Community & Workflow Resources

| Project | Contribution | Link |
|---------|-------------|------|
| **Zie619/n8n-workflows** | 4,300+ curated n8n workflow templates — key inspiration for the marketplace integration | [github.com/Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows) |
| **n8n Community** | Official workflow template marketplace | [n8n.io/workflows](https://n8n.io/workflows) |

### Utilities

| Project | Role | Link |
|---------|------|------|
| **tqdm** | Progress bars for downloads | [github.com/tqdm/tqdm](https://github.com/tqdm/tqdm) |
| **PyYAML** | Configuration parsing | [github.com/yaml/pyyaml](https://github.com/yaml/pyyaml) |
| **GitPython** | Git operations for model cloning | [github.com/gitpython-developers/GitPython](https://github.com/gitpython-developers/GitPython) |
| **lxml** | XML/HTML processing | [github.com/lxml/lxml](https://github.com/lxml/lxml) |

---

*Thank you to every contributor, maintainer, and community member behind these projects. AgentNate is a love letter to the open-source AI ecosystem — built by one person with an AI assist, made possible by thousands.*

---

*AgentNate v2.0 — Local AI Orchestration Platform*
*Built with FastAPI, n8n, ComfyUI, and vanilla JavaScript*
*89 screenshots | 28 sections (26 + Quick Reference + Acknowledgments) | ~4,010 lines*
