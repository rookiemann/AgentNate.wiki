## 14. Workflow Bridge Patterns

### Overview

The **Workflow Bridge** (`backend/workflow_bridge.py`) is a code generation layer that produces complete n8n workflow JSON from high-level pattern descriptions. Rather than manually wiring nodes in the n8n editor, you describe what you want — "3 personas working in parallel" or "a sequential pipeline" — and the bridge generates a ready-to-deploy workflow.

Every generated workflow follows the same skeleton:
1. **Webhook trigger** — Accepts POST requests with a task payload
2. **Resolve Routes** — A Code node that calls `/api/routing/resolve/{persona}` for each persona, translating persona names into live model instance IDs via the routing preset system
3. **Processing nodes** — LLM calls via HTTP to `/api/chat/completions` using the resolved instance IDs
4. **Respond to Webhook** — Returns the combined results as JSON

### Pattern 1: Swarm (Parallel Personas)

The **Swarm** pattern fans out a single input to multiple personas simultaneously, then merges their outputs.

```
Webhook → Resolve → ┬─ LLM Researcher ─┬─ Merge → Respond
                     ├─ LLM Coder      ─┤
                     └─ LLM Reviewer   ─┘
```

**Use cases:**
- Get multiple perspectives on a problem (researcher + coder + reviewer)
- Multi-language translation (one persona per language)
- Ensemble answers where you want the best of N responses

**Configuration:**
```json
{
  "pattern": "swarm",
  "config": {
    "name": "Research Swarm",
    "personas": [
      {"id": "researcher", "system_prompt": "You are a research analyst.", "max_tokens": 2048},
      {"id": "coder", "system_prompt": "You are a senior developer.", "max_tokens": 4096},
      {"id": "reviewer", "system_prompt": "You are a technical reviewer.", "max_tokens": 2048}
    ],
    "task_field": "task",
    "webhook_path": "research-swarm"
  }
}
```

**Invocation:**
```bash
curl -X POST http://localhost:5678/webhook/research-swarm \
  -H "Content-Type: application/json" \
  -d '{"task": "Explain the pros and cons of microservices architecture"}'
```

**Response** includes each persona's output: `researcher_response`, `coder_response`, `reviewer_response`.

### Pattern 2: Pipeline (Sequential Stages)

The **Pipeline** pattern chains personas sequentially — each stage receives the previous stage's output as its input.

```
Webhook → Resolve → Stage 1: Researcher → Stage 2: Writer → Stage 3: Editor → Respond
```

**Use cases:**
- Research → Draft → Edit writing pipeline
- Analyze → Plan → Implement coding pipeline
- Extract → Transform → Summarize data processing

**Configuration:**
```json
{
  "pattern": "pipeline",
  "config": {
    "name": "Writing Pipeline",
    "stages": [
      {"persona_id": "researcher", "system_prompt": "Research the topic thoroughly.", "output_field": "research"},
      {"persona_id": "coder", "system_prompt": "Write a detailed article based on the research.", "output_field": "draft"},
      {"persona_id": "reviewer", "system_prompt": "Edit and polish the article.", "output_field": "final_article"}
    ],
    "webhook_path": "write-pipeline"
  }
}
```

Each stage's `output_field` becomes the input for the next stage. The first stage receives the original webhook payload.

### Pattern 3: Multi-Coder (N Coders + Reviewer)

The **Multi-Coder** pattern spawns N parallel coders working on the same task with different approach variations, then feeds all solutions to a reviewer who selects or synthesizes the best answer.

```
Webhook → Resolve → ┬─ Coder 1 (straightforward) ─┬─ Collect → Reviewer → Respond
                     ├─ Coder 2 (different angle)  ─┤
                     └─ Coder 3 (creative approach) ─┘
```

**Use cases:**
- Code generation with quality assurance (the reviewer picks the best solution)
- Algorithm comparison (each coder tries a different approach)
- Any scenario where you want competitive solutions with expert review

**Configuration:**
```json
{
  "pattern": "multi_coder",
  "config": {
    "name": "Code Competition",
    "coder_count": 3,
    "coder_persona": "coder",
    "reviewer_persona": "coder",
    "coder_system_prompt": "Write clean, correct code for the given task.",
    "reviewer_system_prompt": "Review all solutions. Pick the best or synthesize the best parts.",
    "webhook_path": "code-review"
  }
}
```

Each coder automatically gets a variation prompt ("straightforward approach", "different angle", etc.) to encourage diverse solutions. The reviewer receives all solutions side-by-side and produces a final polished output.

### Pattern 4: Image Pipeline (LLM → ComfyUI)

The **Image Pipeline** connects an LLM persona to ComfyUI — the LLM generates an optimized Stable Diffusion prompt from a natural-language description, then ComfyUI generates the image.

```
Webhook → Resolve → LLM (prompt engineer) → Prepare Request → ComfyUI Generate → Poll Result → Respond
```

**Use cases:**
- Natural language to image generation ("a sunset over mountains" → optimized SD prompt → image)
- Automated illustration generation for articles or stories
- Batch image generation with intelligent prompt engineering

**Configuration:**
```json
{
  "pattern": "image_pipeline",
  "config": {
    "name": "Smart Image Generator",
    "prompt_persona": "coder",
    "instance_id": "gpu1_8188",
    "checkpoint": "sd_xl_turbo_1.0_fp16.safetensors",
    "webhook_path": "smart-image"
  }
}
```

The LLM acts as a prompt engineer, adding quality tags, style descriptors, and composition details. The output includes positive and negative prompts. The workflow then POSTs to ComfyUI's generate endpoint and polls for completion (up to 60 seconds).

### Generating and Deploying Bridge Workflows

Bridge workflows can be generated programmatically via the API:

```python
# Python example
import requests

workflow = requests.post("http://127.0.0.1:8000/api/workflows/generate", json={
    "pattern": "swarm",
    "config": {
        "name": "My Swarm",
        "personas": ["researcher", "coder"],
        "webhook_path": "my-swarm"
    }
}).json()

# Deploy to n8n
requests.post("http://127.0.0.1:8000/api/workflows/deploy", json={
    "workflow": workflow,
    "activate": True
})
```

Or use the agent tool `build_workflow` which accepts a pattern and config, generates the workflow JSON, and deploys it to n8n in a single call.

### How Route Resolution Works at Runtime

When a bridge workflow executes, the **Resolve Routes** Code node calls the AgentNate API for each persona:

```
GET /api/routing/resolve/researcher  →  {"instance_id": "abc-123", "model": "qwen2.5-32b"}
GET /api/routing/resolve/coder       →  {"instance_id": "def-456", "model": "deepseek-coder-v2"}
```

This means changing which model a persona uses requires no workflow modification — just update the routing preset. The same workflow adapts to whatever models are currently loaded.

---
