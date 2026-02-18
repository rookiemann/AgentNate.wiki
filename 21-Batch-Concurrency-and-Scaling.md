## 21. Batch Concurrency & Scaling

AgentNate is designed to handle many things at once. Every layer of the stack — from the HTTP server to the inference engine to the agent system to n8n workers — is built for concurrent execution. This section explains how batch concurrency works at each level and how the system scales.

### The Concurrency Stack

Requests flow through five concurrent layers, each with its own capacity:

```
Layer 1: FastAPI Server (asyncio event loop — unlimited concurrent connections)
    ↓
Layer 2: Request Queue (priority heap — 4 concurrent inference slots, configurable)
    ↓
Layer 3: Provider Engine (depends on provider — 1 to 64+ concurrent sequences)
    ↓
Layer 4: Agent System (up to 4 parallel sub-agents, each with own inference stream)
    ↓
Layer 5: Service Workers (100 n8n workers, N ComfyUI instances, TTS/Music workers)
```

### Layer 1: The Request Queue

The **Request Queue** (`orchestrator/request_queue.py`) is the central traffic controller for all LLM inference. Every chat message, agent tool call, sub-agent inference, and race candidate goes through this queue.

**How it works:**

1. A request arrives (from WebSocket, agent loop, race executor, or OpenAI-compatible API)
2. The request is pushed onto a **priority heap** with a priority value and timestamp
3. A background `_process_queue()` loop continuously dequeues the highest-priority request
4. The request is forwarded to the appropriate provider for inference
5. Streaming tokens flow back to the caller via the request's `asyncio.Future`

**Concurrent inference limit:**

```
orchestrator.max_concurrent_inferences = 4  (default, configurable in Settings)
```

This means up to **4 LLM inference requests** execute simultaneously across all providers. When all 4 slots are occupied, new requests wait in the priority queue until a slot frees up. The `_capacity_available` event signals when a slot opens.

**Priority ordering:**

Higher priority values are processed first (the queue uses a max-heap via negated values). Within the same priority level, requests are processed FIFO by timestamp. This means:
- Agent tool calls can be prioritized over regular chat messages
- Race candidates run at equal priority (first-come, first-served)
- The queue never starves — completed requests free slots for waiting ones

**Auto-cleanup:** Completed requests are tracked for result retrieval, then automatically cleared after 5 minutes or when 100+ accumulate.

### Layer 2: Provider-Level Concurrency

Each provider handles concurrent requests differently. This is where the real throughput differences emerge:

| Provider | Concurrency Model | Per-Model Capacity | Batching | Throughput |
|----------|-------------------|-------------------|----------|------------|
| **vLLM** | HTTP server + PagedAttention | **64 concurrent sequences** | Continuous batching | 100–500 tok/s |
| **LM Studio** | SDK + OpenAI HTTP API | **Unlimited** (engine-managed) | Continuous batching | 20–80 tok/s |
| **Ollama** | HTTP API | **Unlimited** (server-managed) | Internal batching | 5–20 tok/s |
| **llama.cpp** | Subprocess pool | **1 per worker** (pool for N) | None (sequential) | 10–30 tok/s |
| **OpenRouter** | Cloud API + retry | **Rate-limited** (~50 concurrent) | None (cloud) | Varies by plan |

#### vLLM: The High-Throughput Provider

vLLM is purpose-built for batch concurrency and is the recommended provider when you need multiple agents, users, or services querying the same model simultaneously.

**How it achieves high throughput:**

1. **PagedAttention** — Instead of pre-allocating a fixed KV cache per request, vLLM pages the cache like virtual memory. This means 64 concurrent requests share GPU memory efficiently — each request only uses the VRAM it actually needs at that moment, not its maximum possible allocation.

2. **Continuous Batching** — Traditional inference engines process one request at a time or in fixed batches. vLLM dynamically adds new requests to the running batch on every `engine.step()` call. A request that arrives mid-generation is immediately fused into the current batch without waiting for others to finish.

3. **No Idle VRAM** — With PagedAttention, a request generating 10 tokens and a request generating 1000 tokens can coexist without the short request wasting VRAM on empty KV cache slots.

**What this means in practice:**

With llama.cpp, if 4 agents each need an LLM call, they wait in a serial queue — agent 2 waits for agent 1, agent 3 waits for agent 2, and so on. Total time = sum of all inference times.

With vLLM, all 4 agents submit requests simultaneously, and the engine processes them as a fused batch. Total time ≈ longest single inference (not the sum). For agent workloads with many short tool-calling queries, this is a **3–10x throughput improvement**.

**vLLM configuration in AgentNate:**

```python
# Key launch parameters (workers/vllm_launcher.py)
--max-num-seqs 64           # Max concurrent sequences (default, primary batch control)
--gpu-memory-utilization 0.9 # Use 90% of VRAM for KV cache + model weights
--enforce-eager              # Required on Windows (no Triton/CUDA graphs)
--tensor-parallel-size 1     # Multi-GPU tensor parallelism (1 = single GPU)
```

Each loaded vLLM model runs as its own subprocess server with an OpenAI-compatible API at a dedicated port. AgentNate's provider connects via `aiohttp` and streams responses via SSE (`text/event-stream`).

**Server pool with round-robin:**

If you load the same model on multiple GPUs, vLLM creates a `ServerPool` that distributes requests via round-robin:

```
vLLM Server 1 (GPU 0, port 8100) ← Request 1, 3, 5, 7...
vLLM Server 2 (GPU 1, port 8101) ← Request 2, 4, 6, 8...
```

This doubles throughput linearly with GPU count — two 3090s running the same 7B model can handle ~128 concurrent sequences.

#### llama.cpp: Pool-Based Parallelism

llama.cpp processes one request per worker subprocess. Concurrency comes from the **worker pool** — load the same model on N GPUs (or N copies on one GPU if VRAM allows), and you get N parallel inference slots:

```
Worker 1 (GPU 0) → Request A (busy)
Worker 2 (GPU 1) → Request B (busy)
Worker 3 (GPU 1) → [waiting — GPU 1 worker 2 is busy]
```

Best for: Multi-model setups where you want different models on different GPUs, each handling one request at a time. The subprocess isolation ensures one model crash doesn't affect others.

#### LM Studio: Transparent Batching

LM Studio v4 includes its own continuous batching engine. AgentNate uses the SDK for model loading (with GPU control) and the OpenAI-compatible HTTP API for inference. LM Studio handles request fusion internally — AgentNate just fires concurrent HTTP requests and they're batched automatically.

### Layer 3: WebSocket Token Batching

Between the provider and the browser, there's another batching layer. Raw LLM output can generate tokens faster than the network and browser can render them. The WebSocket streaming layer batches tokens into **16ms frames** (~60 FPS):

```python
BATCH_INTERVAL = 0.016  # 16ms = one display frame at 60fps

# Accumulate tokens, flush every 16ms
if token_buffer and (now - last_flush) >= BATCH_INTERVAL:
    await websocket.send_text(json.dumps({
        "type": "token",
        "content": "".join(token_buffer)  # Batched tokens
    }))
    token_buffer.clear()
```

This reduces WebSocket frame overhead by 5–20x (instead of one frame per token, you get one frame per 16ms window containing all tokens generated in that window). On a fast model generating 100 tok/s, this means ~1.6 tokens per frame instead of 100 individual WebSocket messages per second.

### Layer 4: Agent Concurrency

The agent system runs multiple inference streams in parallel through three mechanisms:

#### Sub-Agents (4 concurrent workers)

When the head agent spawns sub-agents, each gets its own `asyncio.Task` running an independent `run_agent_loop()`. All sub-agents execute concurrently:

```
Head Agent (Panel 1)
  ├── Worker Agent 1 (researcher, GPU 1 model A) — running
  ├── Worker Agent 2 (coder, GPU 1 model B)      — running
  ├── Worker Agent 3 (reviewer, GPU 1 model A)    — running
  └── Worker Agent 4 (blocked — max_sub_agents=4) — queued
```

- **Default limit:** 4 concurrent sub-agents (configurable via `agent.max_sub_agents`)
- **Timeout:** 300 seconds per agent (configurable via `agent.worker_timeout`)
- **Model failover:** If a worker stalls for 75+ seconds, the supervisor can switch it to a different loaded model
- **Batch spawning:** The `batch_spawn_agents` tool spawns multiple agents in a single tool call — each fires off a background task and returns immediately, so all agents start nearly simultaneously

Each sub-agent independently dequeues inference requests through the Request Queue, so they share the same concurrent inference limit. With 4 sub-agents and 4 inference slots, all agents can infer simultaneously. With vLLM's continuous batching, all 4 agents hitting the same model get fused into one batch.

#### Race Execution (3 parallel candidates)

For creative/generative tools (workflow building, image workflow composition), the race executor runs **3 parallel LLM inferences** with different temperature variants:

```
Race Start
  ├── Candidate 1 (temp +0.0) → asyncio.Task → LLM inference → parse → validate
  ├── Candidate 2 (temp +0.1) → asyncio.Task → LLM inference → parse → validate
  └── Candidate 3 (temp +0.2) → asyncio.Task → LLM inference → parse → validate
      ↓
  asyncio.wait(FIRST_COMPLETED) — first valid candidate wins
      ↓
  Cancel losers → re-execute winner with side effects
```

All 3 candidates run truly in parallel via `asyncio.create_task()`. The race uses `asyncio.wait(return_when=FIRST_COMPLETED)` to return as soon as any candidate produces a valid result. Remaining candidates are immediately cancelled (`task.cancel()`), freeing their inference slots.

With vLLM, all 3 candidates are fused into a single batch — the GPU processes them simultaneously rather than sequentially. This means racing 3 candidates takes roughly the same wall-clock time as a single inference.

#### Multi-Panel Chat

Each chat panel can run its own inference independently. With 3 panels open, all 3 can generate simultaneously (subject to the Request Queue's concurrent limit):

```
Panel 1 (Chat mode, model A)    → Request Queue slot 1
Panel 2 (Agent mode, model B)   → Request Queue slot 2
Panel 3 (Agent mode, model A)   → Request Queue slot 3
                                   Slot 4 available for sub-agents
```

### Layer 5: Service Worker Concurrency

Beyond LLM inference, AgentNate runs concurrent workers across all service modules:

#### n8n Workers (100 concurrent)

As detailed in Section 13, n8n workflows execute on isolated worker instances:
- **100 worker slots** (ports 5679–5778), each with its own SQLite database
- Workers run truly in parallel — no shared database locks
- Flash workflows (deploy → trigger → collect → delete) can run concurrently with persistent workflows
- Each worker costs ~300 MB RAM

#### ComfyUI Instance Pool

The ComfyUI pool distributes generation jobs across multiple GPU instances:
- **Model affinity scoring** routes jobs to instances that already have the right checkpoint loaded (+100 affinity)
- **Weighted round-robin** for batch jobs — instances with loaded models get 2x the job share
- **Connection pooling** — single `httpx.AsyncClient` with max 20 concurrent connections, 10 keepalive
- **Stampede lock** on instance refresh — only one poller fetches status at a time, others wait

Batch image generation example — 10 images across 3 instances:

```
Instance 1 (SD 1.5 loaded, idle)     → 4 images (2x weight for model affinity)
Instance 2 (SDXL loaded, 2 queued)   → 3 images (1x weight, model not matching)
Instance 3 (SD 1.5 loaded, 1 queued) → 3 images (2x weight, slight queue penalty)
```

#### TTS & Music Workers

Both TTS and Music servers use a Gateway + Worker architecture:
- **Gateway** receives requests, routes to the right model worker
- **Workers** — one per loaded model, each in its own Python environment
- Multiple models can run simultaneously on different GPUs
- The gateway handles concurrent requests by routing to the correct worker

### Scaling Guide

Here's how to tune AgentNate for your workload:

| Scenario | Recommended Config |
|----------|--------------------|
| **Single user, casual chat** | 1 model (any provider), default settings |
| **Single user, heavy agent use** | vLLM or LM Studio, `max_concurrent_inferences=4`, `max_sub_agents=4` |
| **Multi-panel power user** | vLLM, `max_concurrent_inferences=8`, 2+ models loaded |
| **Multi-user via OpenAI API** | vLLM with `max-num-seqs=64`, `max_concurrent_inferences=8` |
| **Workflow automation farm** | n8n workers (10-50), llama.cpp or vLLM for LLM nodes |
| **Image generation pipeline** | 2-3 ComfyUI instances, pool routing, batch jobs |
| **Full production stack** | vLLM (inference) + n8n workers (automation) + ComfyUI pool (images) + TTS/Music workers |

**Key settings to tune:**

```
orchestrator.max_concurrent_inferences: 4    # Inference queue slots (increase for multi-user)
agent.max_sub_agents: 4                       # Parallel sub-agent limit
agent.tool_race_candidates: 3                 # Race parallelism
agent.worker_timeout: 300                     # Sub-agent timeout (seconds)
```

**vLLM-specific scaling:**

```
--max-num-seqs 64              # Concurrent sequences (lower = less VRAM, higher = more throughput)
--gpu-memory-utilization 0.9   # VRAM budget (lower for multi-model, higher for single-model throughput)
```

**Rule of thumb:** With vLLM on a 24 GB GPU, a 7B model can handle ~32 concurrent sequences comfortably. A 13B model can handle ~16. A 32B quantized model can handle ~8. Scale proportionally for different VRAM sizes. The `max-num-seqs` parameter is the primary knob.

---
