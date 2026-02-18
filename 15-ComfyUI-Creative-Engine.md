## 15. ComfyUI Creative Engine

### Overview

![ComfyUI Overview](screenshots/56-comfyui-overview-detail.png)

AgentNate includes a full ComfyUI integration for AI-powered **image generation, video creation, upscaling, inpainting, ControlNet-guided composition**, and more. ComfyUI is a node-based generative AI framework, and AgentNate wraps it with instance management, a 101-model registry with one-click downloads, smart multi-GPU routing, and agent tools so the AI can drive the entire pipeline from natural language.

The Overview panel shows the module status at a glance: **Downloaded**, **Bootstrapped**, **Installed**, **API Running**, and the number of active instances. Below the status indicators you'll find the feature list, installation steps, and Quick Action buttons for common operations.

The ComfyUI tab has five sub-sections: **Overview**, **Instances**, **Models**, **Nodes**, and **Gallery**.

![ComfyUI Tab with Nodes](screenshots/55-comfyui-overview-running.png)

### Instances

![ComfyUI Instances](screenshots/21-comfyui-instances.png)

The Instances sub-tab lists all configured ComfyUI instances with their status, GPU assignment, and port:

![ComfyUI Instances Running](screenshots/57-comfyui-instances-running.png)

Manage ComfyUI instances -- each instance runs on a specific GPU:

- **Add Instance** - Create a new ComfyUI instance on a chosen GPU with configurable port and VRAM mode
- **Start/Stop** - Control individual instances with one click
- **Bulk Control** - Start All / Stop All buttons for multi-instance setups
- **Status** - Shows running state (green = running), GPU assignment, port number
- **VRAM Mode** - Normal, lowvram, or novram (for limited GPU memory)

In the screenshot above, an instance is running on its assigned GPU with a dedicated port. The Add Instance controls at the bottom allow you to spin up additional instances on different GPUs.

### Model Registry (101 Models)

![ComfyUI Models Tab](screenshots/22-comfyui-models.png)

![ComfyUI Model Registry](screenshots/76-comfyui-model-registry.png)

The built-in model registry provides one-click access to **101 models** across every major architecture:

- **Checkpoints**: SD 1.5, SD 2.1, SDXL, SDXL Turbo, Flux Schnell, Flux Dev, SD3 Medium, LTX Video, SVD XT, HunyuanVideo, Wan 2.1, Z-Image, HiDream, Chroma
- **VAEs**: SD 1.5 VAE, SDXL VAE, Flux VAE, SD3 VAE, TAESDXL (tiny)
- **CLIP Encoders**: CLIP-L, CLIP-G, T5-XXL (FP8 and FP16 variants), Flux 2 Mistral
- **ControlNets**: Canny, Depth, OpenPose, Tile, Inpaint, SoftEdge, Scribble, Line Art, QR Code, IP-Adapter, InstantID, and more
- **Upscalers**: RealESRGAN x4, ESRGAN x4, SwinIR, 4x-UltraSharp
- **Embeddings**: EasyNegative, BadDream, UnrealisticDream

Each model shows its file size, and a **Download** button fetches it directly to the correct ComfyUI directory. The category dropdown and HuggingFace search bar let you filter and find models quickly:

![ComfyUI Models Search](screenshots/58-comfyui-models-tab.png)

**VRAM recommendations:**

| Model Type | VRAM Required | Output |
|------------|--------------|--------|
| SD 1.5 | ~4 GB | 512x512 image |
| SDXL / SDXL Turbo | ~6 GB | 1024x1024 image |
| Flux Schnell/Dev FP8 | ~12-18 GB | 1024x1024 image |
| Flux Dev FP32 | ~24 GB | 1024x1024 image |
| SVD XT | ~6 GB | 1024x576 video (25 frames) |
| LTX Video 2 | ~12 GB | 768x512 video (97 frames) |
| WAN 2.1 | ~14 GB | 1024x576 video (81 frames) |
| Qwen Image Edit | ~10 GB | 640x640 image edit |

### Nodes

![ComfyUI Nodes](screenshots/23-comfyui-nodes.png)

Manage custom node packs that extend ComfyUI's capabilities:

- **Browse** the curated node pack registry
- **Install** custom nodes (ControlNet, IP-Adapter, AnimateDiff, etc.)
- **Update** installed packs to latest versions
- **Remove** unused node packs

### Gallery

![ComfyUI Gallery](screenshots/77-comfyui-gallery.png)

The Gallery tab provides a searchable archive of all your generations — images, videos, upscaled outputs, and more. In the screenshot above, **119 generations** totaling **66.8 MB** are displayed as thumbnails. Features include:

- **Search** by prompt text, checkpoint name, or tags
- **Sort** by newest, oldest, or other criteria
- **Pagination** for browsing large collections
- **Click any thumbnail** to view the full image with generation metadata (model, seed, steps, CFG, sampler)
- **Ratings & favorites** — Rate outputs 0-5 stars and mark favorites for quick filtering
- **Lineage tracking** — For img2img chains, view the parent→child history of how an output was created
- **Orphan detection** — Retroactively discovers and catalogs files generated outside AgentNate

The gallery is backed by the **Media Catalog** (`backend/media_catalog.py`), a SQLite database that indexes every generation with full metadata: prompt, seed, steps, CFG, sampler, scheduler, checkpoint, dimensions, file size, and media type. It automatically parses image headers (PNG, JPEG, WebP, GIF) and video containers (MP4) for dimensions and duration.

### Generating Content

The most natural way to create content is through the agent (see the Image Generation Demo in Section 5). In agent mode, simply describe what you want:

> "Generate a beautiful sunset over mountains in oil painting style"

> "Create a 3-second video of ocean waves from this photo"

> "Upscale this image to 4x resolution"

The agent handles the entire pipeline: starting ComfyUI if needed, downloading missing models automatically, selecting the right workflow, configuring parameters, submitting the job, and polling for the result.

Here is an actual 1024x1024 image generated by AgentNate using SDXL Turbo (4 steps, cfg 1.0, seed 42) -- a golden hour mountain landscape with lake reflection:

![Generated Mountain Landscape](screenshots/59-generated-mountain-landscape.png)

#### What Can ComfyUI Create?

AgentNate's ComfyUI integration goes far beyond basic image generation. It can detect and use all of ComfyUI's built-in workflow templates plus custom node workflows:

**Images:**
- **Text-to-Image** — Generate images from text descriptions (SD 1.5, SDXL, Flux, SD3)
- **Image-to-Image** — Transform existing images with new prompts
- **Inpainting** — Edit specific masked regions of an image
- **Upscaling** — Enhance resolution with RealESRGAN, ESRGAN, SwinIR, or UltraSharp
- **ControlNet** — Guide generation with pose, depth, canny edges, scribbles, or line art
- **Hires Fix** — Two-pass generation for high-resolution output without artifacts

**Video:**
- **SVD XT** — Stable Video Diffusion: animate a still image into a 25-frame video (~3 sec)
- **LTX Video 2** — Image-to-video with up to 97 frames at 25fps (~4 sec)
- **WAN 2.1** — First-to-last frame video: morph between two keyframes (81 frames)

**And More:**
- **Image Editing** — Qwen-based instruction-driven image editing
- **Flux 2** — Next-gen text-to-image with Mistral 3 text encoder
- **Any Custom Workflow** — Import and execute any ComfyUI workflow JSON, including workflows from the 4,000+ custom node ecosystem

#### Workflow Templates

Ready-made templates that the agent can invoke by name:

| Template | Type | Description |
|----------|------|-------------|
| `txt2img` | Image | Text to image (basic generation) |
| `img2img` | Image | Image to image transformation |
| `upscale` | Image | Upscale with ESRGAN models |
| `inpaint` | Image | Inpaint masked regions |
| `txt2img_hires` | Image | Two-pass high-resolution generation |
| `controlnet_pose` | Image | ControlNet pose-guided generation |
| `svd_img2video` | Video | SVD XT image-to-video (25 frames, ~6 GB VRAM) |
| `ltxv_img2video` | Video | LTX Video 2 image-to-video (97 frames at 25fps) |
| `wan_first_last_video` | Video | WAN 2.1 frame-to-frame morphing transition |
| `flux2_txt2img` | Image | Flux 2 with Mistral 3 text encoder |
| `qwen_image_edit` | Image | Instruction-based image editing |

Beyond these templates, ComfyUI's native workflow templates are also auto-detected. The `comfyui_list_templates` tool shows all available templates including those from installed custom node packs.

#### Automatic Model Downloads

You don't need to manually hunt for model files. When the agent selects a workflow that requires a model you don't have, it can:

1. **Detect the missing model** — The `comfyui_analyze_workflow` tool extracts all required models from any workflow
2. **Search for it** — The `comfyui_search_models` tool browses the 101-model curated registry or searches HuggingFace directly
3. **Download it** — The `comfyui_download_model` tool fetches the file to the correct ComfyUI directory with progress tracking
4. **Auto-provision** — The ComfyUI Pool can automatically download missing checkpoints before starting a generation job

This means you can go from "generate a Flux image" to a finished result even if you don't have the Flux checkpoint yet — the agent handles the entire download-and-generate pipeline.

### Instance Pool

The ComfyUI Pool provides smart multi-instance routing:

- **Model Affinity** - Jobs are automatically routed to instances that already have the model loaded (+100 affinity score)
- **Load Balancing** - Distributes work across available instances by queue depth and idle status
- **Auto-Provisioning** - Automatically downloads missing models before generation
- **Batch Jobs** - Submit multiple prompts and distribute them across the pool with weighted round-robin
- **VRAM Filtering** - Automatically excludes instances without enough VRAM for the requested model

---
