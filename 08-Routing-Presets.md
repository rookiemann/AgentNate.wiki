## 8. Routing Presets

Routing presets define how sub-agents are assigned to specific loaded models. They enable **persona-aware model routing** -- where a coder agent uses one model while a researcher agent uses another.

![Agent Settings with Routing](screenshots/93-agent-settings-manual-override.png)

The Agent Settings panel (gear icon in chat header) provides three controls: **Persona** selection (15 personas + Auto mode), **Model** override (per-panel model selection), and **Routing** preset selection. The screenshot shows two routing presets configured: "Auto-image_generation" and "code-specialist".

### What They Do

Without routing presets, all agents use the same model. With routing presets:
- The `coder` persona routes to a local coding model (e.g., DeepSeek)
- The `researcher` routes to a cloud model (e.g., GPT-4)
- The `image_creator` routes to a vision-capable model
- Unmatched personas fall back to the default model

### Creating a Routing Preset

1. Load 2+ models in the sidebar
2. Open the **Agent Settings** (gear icon in agent mode header)
3. Click **Routing Presets**
4. Click **Create New Preset**
5. Name your preset (e.g., "Fast Coding Setup")
6. For each persona you want to route, select the target model
7. Save

### Preset Format

Each preset contains routes mapping persona IDs to model targets:

```json
{
  "id": "rp-1708123456789",
  "name": "Fast Coding Setup",
  "routes": {
    "coder": { "provider": "llama_cpp", "model_match": "deepseek" },
    "researcher": { "provider": "openrouter", "model_match": "gpt" },
    "image_creator": { "instance_id": "uuid-of-loaded-model" }
  }
}
```

### Route Resolution Modes

Routes are resolved in three ways:

1. **Direct Instance ID** - Route contains `"instance_id"`: matches exactly to a loaded model instance
2. **Provider + Pattern** - Route contains `"provider"` + `"model_match"`: finds any loaded model from that provider whose name contains the match string
3. **Model Name** - Route contains `"model"`: matches by name substring against all loaded models

### Auto-Recommend

Click **Auto-Recommend** to have the system analyze your currently loaded models and suggest optimal persona-to-model routes based on model characteristics (coding models -> coder, large models -> researcher, etc.).

### Using Presets

- **Per-panel**: Select a routing preset in the panel dropdown -- sub-agents spawned from that panel will use the preset
- **Global**: Set `agent.active_routing_preset_id` in Settings
- **Per-spawn**: The `spawn_agent` tool accepts a `routing_preset_id` parameter

### Workflow Integration

Routing presets are also used by the Workflow Bridge (Section 14) to generate n8n workflows where each stage uses a different model via preset-based routing.

---
