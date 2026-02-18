## 12. LLM Lab

![LLM Lab](screenshots/07-llm-lab-tab.png)

The LLM Lab provides two modes for evaluating and comparing models:

### Compare Mode

Send the same prompt to two models simultaneously and compare their responses side-by-side.

**Step-by-step walkthrough:**

1. Select **Model 1** and **Model 2** from the dropdowns (only loaded models appear)
2. Optionally select a **System Prompt** from the 40+ available prompts
3. Type your comparison prompt and click **Compare**:

![LLM Lab Setup](screenshots/48-llm-lab-setup.png)

4. Both models begin streaming their responses simultaneously. You can see them generating in real-time, side by side:

![LLM Lab Streaming](screenshots/49-llm-lab-streaming.png)

5. When both finish, each panel shows the model name and response time:

![LLM Lab Comparison Complete](screenshots/50-llm-lab-comparison-complete.png)

In this example, GLM 4.7 took 29.5 seconds while Grok 4.1 Fast responded in just 4.3 seconds — a 7x speed difference that's immediately visible.

5. Use the **Auto-Judge** button to have a third model evaluate which response is better:

![LLM Lab Auto-Judge](screenshots/51-llm-lab-auto-judge.png)

**Auto-Judge** uses a loaded model to analyze both responses and declare a winner based on quality, accuracy, and helpfulness.

### Debate Mode

Set up a multi-round structured debate between two models:

1. Switch to **Debate** mode using the mode toggle
2. Enter a debate topic (e.g., "AI will benefit humanity more than harm it")
3. Configure:
   - **Rounds** — 2 to 5 rounds of back-and-forth (default 3)
   - **Position** — Which model argues FOR vs AGAINST (the other takes the opposite)
4. Click **Start Debate**
5. The models take turns arguing their positions, each round building on previous arguments

The debate transcript displays in real-time with clear speaker labels, round numbers, and positions (FOR/AGAINST). Each turn streams via SSE with events: `debate_start`, `turn_start`, `token`, `turn_end`, `complete`.

After the debate concludes, a **voting panel** appears where you can declare a winner or vote "tie."

### Compare Mode Features

- **Speed comparison** — The faster model is automatically highlighted as the "winner" (by response time)
- **10-item history** — Past comparisons are tracked in a history panel for reference
- **Keyboard shortcut** — Press `Enter` in the prompt field to start a comparison
- **Cancel** — Stop both streams mid-generation if needed

### Auto-Judge

After a comparison, click **Auto-Judge** to have a third model evaluate which response was better. The judge model (any loaded model) analyzes both responses and provides a structured evaluation covering quality, accuracy, and helpfulness.

```
POST /api/chat/judge
{
  "prompt": "original prompt",
  "response_a": "Model 1's response",
  "response_b": "Model 2's response",
  "model_a_name": "GLM 4.7",
  "model_b_name": "Grok 4.1 Fast"
}
```

---
