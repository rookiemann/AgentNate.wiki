## 5. Chat & Agent System

### Basic Chat

The Chat tab is the primary interaction interface. It supports both simple chat and full agent mode.

**Sending Your First Message:**

1. Ensure at least one model is loaded (the input will be disabled until a model is available)
2. Type your message in the input area at the bottom
3. Press Enter or click **Send**

![Typing a Message](screenshots/33-chat-typing-message.png)

4. The response streams in real-time via WebSocket — you'll see tokens appear as they're generated:

![Response Streaming](screenshots/34-chat-streaming-response.png)

5. Once complete, the full response renders with formatted markdown (headers, bold, lists, code blocks):

![Complete Chat Response](screenshots/35-chat-complete-response.png)

![Response Header Detail](screenshots/36-chat-response-top.png)

6. Here's what a multi-turn conversation looks like with full message history:

![Full Conversation](screenshots/37-chat-full-conversation.png)

**Chat features:**
- **System Prompt** selector - Choose from a library of 40+ system prompts organized by category
- **Persona** selector - Switch between different AI personas
- **Model** selector - Choose which loaded model to use
- **Conversation history** - Messages persist within the session
- **Save/Load** - Save conversations to disk and reload them later
- **PDF attachment** - Attach PDF documents for the model to analyze (text is extracted via PyMuPDF, chunked into ~500-token segments with overlap, and injected into the conversation context for RAG-style Q&A — supports up to 200 pages)

### System Prompts Library

Click the persona button (top-left of chat area) to open the System Prompts Library:

![System Prompts Library](screenshots/38-system-prompts-library-open.png)

The library contains **40+ system prompts** organized into categories:
- **General** — Default Assistant, Concise, Detailed Explainer, Socratic Teacher, Devil's Advocate
- **Documents** — Document Q&A, Summarizer, Analyst, Contract Reviewer, Research Assistant
- **Coding** — Code Assistant, Python Expert, JavaScript/TypeScript, Code Reviewer, Debugger, Algorithm Designer, System Architect, DevOps Engineer
- **Writing** — Writing Coach, Copywriter, Technical Writer, Editor, Storyteller, Academic Writer
- **Business** — Business Analyst, Product Manager, Marketing Strategist, Sales Coach, Startup Advisor
- **Creative** — Creative Director, Worldbuilder, Character Designer, Brainstorm Partner, Game Designer
- **Education** — Tutor, Language Teacher, Math Mentor, Science Explainer
- **Productivity** — Task Planner, Meeting Facilitator, Decision Helper, Goal Coach
- **Specialized** — Legal Assistant, Data Analyst, UX Designer, Research Assistant, Translator

### Agent Mode

Agent mode transforms the AI from a simple chatbot into an autonomous agent with access to 187+ tools.

**Activating Agent Mode:**

Click the **Agent** checkbox in the chat header. The interface transforms to show agent capabilities:

![Agent Mode Activated](screenshots/39-agent-mode-activated.png)

The agent mode panel shows:
- **Available capabilities** — Web search, code execution, file management, n8n automation, ComfyUI media generation, model management
- **Quick action buttons** — "What can you do?", "Web search", "System check", "Quick setup"
- **Auto mode toggle** — When enabled, the agent chains tools automatically without asking permission for each step
- **Advanced settings gear** — Configure agent behavior, tool limits, and delegation

**Example: System Status Check**

Here's what happens when you ask the agent to check system status:

1. The agent determines it needs the `get_full_status` tool and executes it. While running, the tool card shows a spinner:

![Agent Tool Executing](screenshots/40-agent-tool-executing.png)

2. Once complete, each tool call appears as a numbered card with a green checkmark on success. The card header shows the tool name:

![Agent Tool Results](screenshots/41-agent-tool-results.png)

![Agent Tool Card Header](screenshots/43-agent-tool-card-top.png)

3. Click **View Details** on any tool card to expand and see the raw JSON input/output:

![Agent Tool Details Expanded](screenshots/44-agent-tool-expanded.png)

4. The agent interprets the tool results and provides a human-readable summary. A **Plan** section at the bottom shows the agent's reasoning:

![Agent Response with Plan](screenshots/45-agent-response-with-plan.png)

5. The complete agent interaction — from request through tool execution to final response:

![Agent Full Interaction](screenshots/46-agent-full-interaction.png)

6. The agent's final formatted response with all the information synthesized from tool results:

![Agent Complete Response](screenshots/42-agent-complete-response.png)

**What agents can do:**
- Search the web and browse websites
- Read, write, and manipulate files
- Execute Python, JavaScript, and shell commands
- Send messages via Discord, Slack, email, Telegram
- Create and deploy n8n workflows
- Generate images via ComfyUI
- Generate speech and music
- Spawn sub-agents for parallel work

### Sub-Agent System

The agent can spawn independent sub-agents that work in parallel:

- **spawn_agent** - Create a new sub-agent with a specific persona and task
- **check_agents** - Monitor sub-agent progress
- **get_agent_result** - Collect completed sub-agent results

Sub-agents appear as dedicated panels with their own tool call history and status.

### Model Routing

When multiple models are loaded, you can configure automatic routing that maps personas to specific models:

1. **recommend_routing** - The system analyzes loaded models and suggests optimal mapping
2. **save_routing_preset** - Save the routing configuration (auto-activates)
3. **activate_routing** - Switch between saved routing presets

Example: Route the "Coder" persona to a code-specialized model, while "Researcher" uses a general model.

### Multi-Panel Chat

AgentNate supports concurrent chat panels:

- Click **+** in the panel tab bar to create a new panel
- Each panel has independent model selection, persona, and conversation history
- Run multiple conversations simultaneously with different models
- The tab bar shows at the top when 2+ panels are open (hidden with 1 panel for backward compatibility)

### Smart Delegation

When using agent mode, the system intelligently classifies your request:

- **Simple queries** (GPU status, model lists, system health) - Handled directly by the head agent
- **Complex tasks** (build workflows, generate images, research topics) - Automatically delegated to a specialized worker agent

### Conversation Management

- **Save** - Save the current conversation to disk with full message history
- **Load** - Browse and restore previous conversations
- **Clear** - Clear the current panel's message history

### Agent in Action: Interactive Demos

The following walkthroughs show AgentNate's agent mode handling real tasks end-to-end, demonstrating the Worker panel system, Plan display, and tool card progression.

#### Web Search Demo

When you ask the agent to research a topic, the system delegates to a specialized Worker and executes a multi-step plan:

1. **Type your request** in the chat panel with Agent mode enabled. For example: "Research the latest AI trends for 2026."

![Agent Request Typed](screenshots/60-agent-image-request-typed.png)

2. **A Worker tab spawns** automatically. The agent creates a Plan and begins executing tools. Here, tool #1 (Web Search) completes and the agent moves on to fetching additional URLs:

![Web Search Working](screenshots/68-agent-web-search-working.png)

3. **The response streams in** with structured content — headings, bullet points, and source citations. The Worker panel shows intermediate results as URLs are fetched:

![Web Search Results](screenshots/69-agent-web-search-result.png)

4. **The agent synthesizes findings** into a comprehensive summary with analysis and source URLs:

![Web Search Summary](screenshots/70-agent-web-search-summary.png)

5. **The Worker finishes** with a polished conclusion and formatted citations:

![Web Search Final](screenshots/71-agent-web-search-final.png)

6. **The final response** in the Worker panel shows the complete chain of tool cards and the polished report:

![Web Search Complete](screenshots/72-agent-web-search-complete.png)

6. **Back in the Head panel**, the complete response is delivered with formatted markdown, including key trends, analysis, and source URLs at the bottom:

![Web Search Head Panel](screenshots/73-agent-web-search-head-top.png)

The entire workflow — from request to fully cited research report — happens autonomously. The agent decides which search engines to use, which URLs to fetch, and how to synthesize the information.

#### Code Execution Demo

The agent can write and execute code on your machine, showing both the code and its output:

1. **Ask the agent** to write and run a program. For example: "Write a Python script to calculate and display the first 20 Fibonacci numbers in a formatted table."

2. **The agent writes the code, executes it**, and presents a summary of what it did, including the approach and output:

![Code Execution Working](screenshots/74-agent-code-exec-working.png)

3. **The full output** shows a cleanly formatted table with all 20 Fibonacci numbers (0 through 4181):

![Code Execution Output](screenshots/75-agent-code-exec-output.png)

The agent uses the `run_python` tool to execute code in the embedded Python environment. It can also run JavaScript (`run_javascript`), shell commands (`run_shell`), and PowerShell (`run_powershell`).

#### Image Generation Demo

For creative tasks, the agent orchestrates ComfyUI to generate images:

1. **Type your image request**. For example: "Generate an image of a cyberpunk city at night with neon lights and flying cars."

![Image Request](screenshots/60-agent-image-request-typed.png)

2. **The Worker spawns and executes a multi-step plan**. The Plan panel shows the strategy (4 steps), and tool cards track progress -- listing available models, checking instance status, submitting the generation job:

![Image Processing](screenshots/61-agent-image-processing.png)

3. **The agent provides a detailed summary** of the generation: which model was used, instance status, generation settings (steps, CFG, sampler, seed), and the job ID for tracking:

![Image Generation Summary](screenshots/62-agent-image-tools-running.png)

The agent handles the entire pipeline: verifying ComfyUI is running, selecting the right model, configuring optimal generation parameters, submitting the job, and polling for the result. If ComfyUI is not running, it will start it automatically. If a model is not loaded, it will load one.

4. **The generation completes** and the agent summarizes the full result with metadata — model, seed, dimensions, file path:

![Image Generation Complete Summary](screenshots/63-agent-image-gen-summary.png)

5. **The result arrives** and the agent checks the generated output:

![Image Result Check](screenshots/64-agent-image-result-check.png)

6. **The final result** in the Worker panel with all details confirmed:

![Image Result Complete](screenshots/65-agent-image-result-complete.png)

7. **Back in the Head panel**, the complete image generation result with metadata is delivered:

![Head Panel Image Result](screenshots/66-agent-head-panel-result.png)

#### Tool Chain View

Here's what a complete tool chain looks like in the Worker panel — each numbered card represents one tool call in sequence:

![Agent Tool Chain](screenshots/67-agent-tool-chain.png)

The chain shows the agent's decision-making: checking system status, listing models, selecting the right checkpoint, building the workflow, submitting the job, polling for results, and preparing the output. Each card is expandable to reveal the full JSON input/output.

#### Understanding the Worker Panel System

When the agent delegates work, the interface splits into panels:

- **Head Panel** -- Your main conversation. Shows the final response and a summary of delegated work.
- **Worker Panel** -- The specialized sub-agent's workspace. Shows the Plan, tool call cards (numbered, with expand/collapse), and streaming response.
- **Tab Bar** -- Switches between Head and Worker panels. Shows status indicators (spinner while working, checkmark on completion).
- **Tool Cards** -- Each tool call gets a numbered card with the tool name, a green checkmark or red X for status, and a "View Details" button to inspect the raw JSON input/output.
- **Plan Section** -- At the top of the Worker panel, shows the agent's step-by-step strategy before it begins executing.

### Conversation Management

Conversations can be saved, loaded, and managed:

![Saved Conversations](screenshots/95-saved-conversations-dialog.png)

- **Save** — Click the 💾 button in the chat toolbar. Saves the entire conversation (messages, agent tool calls, model info) to disk
- **Load** — Click the 📂 button to browse saved conversations. Loading restores the full conversation into the active panel
- **Clear** — Click the 🗑️ button to clear the current conversation without saving
- **Auto-naming** — Saved conversations are auto-named from the first user message
- **Clear Untitled** — One-click cleanup of unnamed conversations

Each saved conversation shows:
- **Title** — Auto-generated from the first message (editable via the rename button)
- **Type badge** — CHAT or AGENT mode
- **Message count** — Total messages in the conversation
- **Date** — When it was saved
- **Persona badge** — For agent conversations, shows which persona was active (e.g., POWER_AGENT, CODEBASE_GUIDE)
- **Actions** — Rename (pencil icon) and Delete (trash icon) per conversation

Conversations are stored as JSON files in `data/conversations/` and persist across restarts. The conversation store (`backend/conversation_store.py`) handles serialization, listing, searching, and deletion.

### Ask-User Tool

When running in agent mode, the AI can ask you questions directly using the **ask_user** tool. This appears as an interactive prompt in the chat:

- The agent poses a question (e.g., "Which database format would you prefer: SQLite or PostgreSQL?")
- You type your answer in the provided input field
- The agent continues its work using your response

This enables interactive workflows where the agent needs clarification or approval before proceeding, rather than guessing.

### Browser Automation

The agent can control a full Chromium browser via Playwright for web scraping, form filling, and interactive browsing. Eight browser tools provide a complete lifecycle:

1. **`browser_open`** — Navigate to a URL (waits for page load, DOM ready, or network idle)
2. **`browser_screenshot`** — Capture the current page (full page or visible viewport)
3. **`browser_click`** — Click elements by CSS selector
4. **`browser_type`** — Type into input fields with optional Enter key press
5. **`browser_extract`** — Extract text, HTML, or attributes from elements (single or multiple matches)
6. **`browser_get_text`** — Get all visible body text (strips scripts/styles, 50KB limit)
7. **`browser_scroll`** — Scroll up, down, to top, or bottom
8. **`browser_close`** — Clean up browser resources

The browser launches headless (invisible) on first use with a 1920x1080 viewport. The agent typically chains these tools: open a page → extract data or screenshot → interact with forms → extract results → close. For example:

> "Go to HuggingFace, find the top trending model this week, and tell me about it"
>
> The agent opens the URL, extracts the page content, identifies the top model, and summarizes it — all without you leaving the chat.

### Vision & Image Analysis

When a vision-capable model is loaded (e.g., LLaVA, Qwen-VL, Moondream), the agent gains six vision tools:

1. **`analyze_image`** — Describe or answer questions about an image (file path, URL, or base64)
2. **`analyze_screenshot`** — Screenshot the current browser page and analyze it
3. **`extract_text_from_image`** — OCR text extraction (plain, structured, or markdown output)
4. **`describe_ui`** — Identify UI elements (buttons, links, forms) with location and CSS selector hints
5. **`compare_images`** — Describe differences between two images (useful for regression testing)
6. **`find_element`** — Locate a specific element by description with confidence score

Vision tools work with local files, URLs, and even live browser screenshots. The agent can combine browser automation with vision analysis — for instance, navigating to a page, screenshotting it, and then using vision to understand the layout.

---
