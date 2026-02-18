## 6. Multi-Panel Chat

AgentNate supports running multiple independent chat sessions simultaneously in separate panels. Each panel maintains its own conversation, model selection, persona, and routing preset.

![Multi-Panel Tab Bar](screenshots/91-multi-panel-with-conversation.png)

The screenshot shows two panels open: "Chat 1" (active, with agent conversation) and "Chat 9", with the **+** button to add more panels. The tab bar appears below the main navigation tabs.

### Creating Panels

- Click the **+** button in the tab bar to create a new panel
- Each panel gets a default name ("Chat 1", "Chat 2", etc.) that you can rename
- The tab bar appears automatically when 2+ panels are open, and hides with only 1 panel for a clean interface

![New Empty Panel](screenshots/90-multi-panel-tab-bar.png)

A freshly created panel shows the AgentNate welcome screen with setup instructions, while the tab bar at the top lets you switch between panels. Each panel's close button (x) removes it — the last panel cannot be closed.

### Per-Panel Configuration

Each panel operates independently:

- **Model Override** - Select a different model for each panel. If not set, the panel uses the globally selected model from the sidebar
- **Persona** - Choose a different persona per panel (e.g., "Coder" in one panel, "Researcher" in another)
- **Routing Preset** - Assign a routing preset per panel so sub-agents spawned from that panel use specific model routing
- **Agent Mode** - Toggle agent mode independently per panel. One panel can be in chat mode while another runs agent tools
- **Auto Mode** - Enable/disable autonomous tool chaining per panel

### Worker Panels

When an agent delegates work to a sub-agent, a **Worker panel** automatically appears:

- Worker panels are minimal display-only panels (no input box or controls)
- They show the sub-agent's Plan, tool cards, and streaming response
- The tab bar shows a spinner while the worker is active, and a checkmark when done
- Worker panels auto-close when the sub-agent completes, delivering its result back to the head panel

### Tab Bar Status Indicators

| Icon | Meaning |
|------|---------|
| Spinner | Panel is generating or agent is working |
| Checkmark | Generation complete |
| Red X | Error occurred |
| No icon | Idle |

### Panel State

Each panel tracks:
- Its own `conversationId` (separate conversation history)
- Its own `messages` array (independent chat log)
- Its own `agentMode` and `autonomous` flags
- A `workerPanelMap` linking sub-agent IDs to their worker panel IDs

---
