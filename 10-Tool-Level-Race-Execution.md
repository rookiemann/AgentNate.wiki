## 10. Tool-Level Race Execution

For creative and generative tasks, AgentNate can race multiple LLM inferences in parallel and pick the best result. This dramatically improves output quality for tasks like workflow building and image prompt generation.

### How It Works

1. When the agent calls a **raceable tool** (e.g., `build_workflow`, `comfyui_build_workflow`), instead of running once, the system launches 3 parallel inferences
2. Each candidate runs with a slightly different temperature:
   - Candidate 1: Base temperature (e.g., 0.7)
   - Candidate 2: Base + 0.1 (e.g., 0.8)
   - Candidate 3: Base + 0.2 (e.g., 0.9)
3. The **first valid result wins** -- it's validated (checks for `success: true`), and the losers are immediately cancelled
4. The winner is re-executed with full side effects (deploy, activate, etc.)

### Side-Effect Safety

During the race, all candidates run with side effects disabled:
- `deploy=False` - Workflows aren't deployed
- `activate=False` - Workflows aren't activated
- `execute=False` - ComfyUI workflows aren't queued

Only the winning candidate is re-run with side effects enabled. This prevents duplicate deployments or wasted GPU time.

### Race UI

The race progress is displayed in the chat panel:
- A race container shows all candidates side by side
- Each candidate streams its tokens in real-time
- Status indicators: inferring -> executing -> winner/canceled/failed
- The winning candidate is highlighted in green

### Configuration

| Setting | Default | Description |
|---------|---------|-------------|
| `agent.tool_race_enabled` | `true` | Enable/disable race execution |
| `agent.tool_race_candidates` | `3` | Number of parallel candidates |

### Raceable Tools

Currently, these tools support racing:
- `build_workflow` — n8n workflow generation
- `comfyui_build_workflow` — ComfyUI workflow generation

These are the tools where output quality varies most with temperature, making racing most beneficial.

### How Candidates Differ

Each candidate runs the same user request with a slightly different temperature to encourage diverse outputs:

| Candidate | Temperature Offset | Example (base 0.7) |
|-----------|-------------------|---------------------|
| 1 | +0.0 (base) | 0.7 |
| 2 | +0.1 | 0.8 |
| 3 | +0.2 | 0.9 (capped at 1.0) |

Each candidate gets a minimal system prompt containing only the tool being raced (not the full agent prompt), with a suffix enforcing JSON output format. This keeps inference fast and focused.

### Validation & Winner Selection

1. Candidates run in parallel using `asyncio.wait(FIRST_COMPLETED)`
2. As each completes, the result is validated:
   - `build_workflow`: checks `result.success == True`
   - `comfyui_build_workflow`: checks `result.success == True`
3. **First valid result wins** — all other candidates are immediately cancelled
4. If the model outputs raw JSON (no tool call wrapper), the system extracts it automatically via markdown fence stripping and truncated JSON recovery
5. The winner is re-executed with side effects enabled (deploy, activate, execute)
6. If **all candidates fail**, a `race_failed` event fires with failure reasons for each

### SSE Event Flow

The race emits these events in sequence:

```
race_started          →  {race_id, tool, candidates: 3}
race_candidate_status →  {candidate_id: 1, status: "inferring"}
race_candidate_token  →  {candidate_id: 1, token: "..."}     (streaming)
race_candidate_status →  {candidate_id: 1, status: "executing"}
race_candidate_evaluated → {candidate_id: 1, is_valid: true, elapsed: 4.2s}
race_winner_selected  →  {winner_id: 1}
race_candidate_status →  {candidate_id: 2, status: "canceled"}
race_candidate_status →  {candidate_id: 3, status: "canceled"}
race_completed        →  {race_id, winner: 1, total: 3, valid_count: 1}
```

---
