## 13. n8n Workflow Integration

### Why "AgentNate"?

The name **AgentNate** is a play on **n8n** (pronounced "n-eight-n" → "nate"). This isn't just a naming coincidence — n8n workflow automation is the **core backbone** of the platform. AgentNate wraps n8n with an AI-powered orchestration layer: agents can spin up workflows from natural language, deploy them to live n8n instances, execute them concurrently across isolated worker processes, and tear them down — all without touching the n8n editor.

### Overview

![Workflows Tab](screenshots/08-workflows-tab.png)

AgentNate deeply integrates with [n8n](https://n8n.io), an open-source workflow automation platform. Every n8n instance is managed as a subprocess — AgentNate starts, stops, monitors, and cleans up n8n processes automatically. The integration includes:

- **72 node types** built into the template engine (triggers, HTTP, AI/LLM, databases, messaging, cloud services, and more)
- **19 agent tools** for building, deploying, monitoring, and managing workflows
- **4 workflow bridge patterns** that generate complete multi-node workflows from a single command
- **100+ concurrent worker instances** with isolated databases (no SQLite lock contention)
- **Full credential management** — create, update, delete, and sync credentials across instances
- **Marketplace access** — search, preview, and deploy community workflows
- **Flash workflows** — one-shot deploy-trigger-collect-delete cycles for ephemeral automation

### n8n Instance Architecture

AgentNate manages n8n through a **dual-manager system** with separate roles for administration and execution:

#### Main Instance (Admin)

The **Main Instance** runs on port **5678** and serves as the central administration hub:

- Hosts the n8n web editor UI (accessible via sidebar "Open n8n" button)
- Stores the master workflow and credential database in `.n8n-instances/main/`
- Used for editing workflows visually, configuring credentials, and managing variables
- Can be "adopted" — if an existing n8n process is already running on port 5678, AgentNate detects and connects to it without spawning a new one
- Started via the sidebar **Start** button or the `POST /api/n8n/main/start` endpoint

#### Worker Instances (Execution)

**Worker instances** are the execution backbone. Each workflow that needs to run gets its own isolated n8n process:

- **Port range**: 5679–5778 (100 available worker slots)
- **Isolated databases**: Each worker gets its own SQLite database in `.n8n-instances/workers/wf-{id}-{port}/`, eliminating SQLite write-lock contention that plagues shared-database setups
- **One workflow per worker**: Clean separation ensures workflows don't interfere with each other
- **Credential sync**: Credentials are copied from the main instance database to each worker on spawn, and re-synced every 30 seconds in the background
- **Execution modes**:

| Mode | Behavior |
|------|----------|
| `once` | Run the workflow once, then stand by |
| `loop` | Run N times (configurable `loop_target`), auto-deactivate when done |
| `standby` | Keep alive, await external activation (webhook, schedule) |

**Spawning a worker:**
```bash
POST /api/n8n/workers/spawn
{
  "workflow_id": "abc123",
  "mode": "loop",
  "loop_target": 10
}
```

The worker process starts, copies the workflow + credentials from main, activates triggers, and begins execution. A background monitor polls every 10 seconds, updating execution counts and detecting completion.

#### Concurrent Execution

This architecture means AgentNate can run **100+ workflows simultaneously** without the database locking issues that cripple single-instance n8n deployments:

```
Main Instance (port 5678)          ← Admin UI, credential management
  ├── Worker 1 (port 5679)         ← RSS-to-Discord workflow (standalone DB)
  ├── Worker 2 (port 5680)         ← Email digest pipeline (standalone DB)
  ├── Worker 3 (port 5681)         ← API monitoring workflow (standalone DB)
  ├── Worker 4 (port 5682)         ← Flash workflow (ephemeral)
  └── ... up to Worker 100 (port 5778)
```

Each worker uses approximately **~300 MB RAM**. On a 32 GB system, you can comfortably run 20-30 concurrent workers alongside your LLM models.

#### Process Registry & Orphan Cleanup

AgentNate tracks every n8n process in `process_registry.json`:

```json
{
  "server_pid": 12345,
  "processes": {
    "5678": {"pid": 1234, "type": "main", "port": 5678, "started": "2026-02-18T10:30:00"},
    "5679": {"pid": 1235, "type": "worker", "port": 5679, "workflow_id": "abc123"}
  }
}
```

On startup, AgentNate:
1. Detects if the previous server crashed (different `server_pid`)
2. Kills all orphaned n8n processes from the previous session
3. Scans ports 5678–5778 for any stray `node.exe` processes and terminates them
4. Uses `wmic process call terminate` as a fallback when `taskkill /F` fails (common on Windows)

This means you never end up with zombie n8n processes consuming ports and memory after a crash.

#### Environment Configuration

Every n8n instance (main and workers) is launched with a carefully tuned environment:

```
N8N_PORT={port}                        # Assigned port
N8N_USER_FOLDER={data_folder}          # Isolated DB path
N8N_AUTH_EXCLUDE_ENDPOINTS=*           # Disable auth (API-only access)
N8N_USER_MANAGEMENT_DISABLED=true      # No user accounts needed
N8N_SKIP_OWNER_SETUP=true             # Skip first-run wizard
N8N_PYTHON_ENABLED=true               # Enable Python Code nodes
N8N_DIAGNOSTICS_ENABLED=false          # No telemetry
N8N_TEMPLATES_ENABLED=false            # Templates handled by AgentNate
```

### Building Workflows via Agent

The most powerful way to create workflows is through the agent. In agent mode, ask:

> "Create a workflow that monitors an RSS feed and sends new items to Discord"

The agent will:
1. Discover required node parameters with `describe_node`
2. Build the workflow with `build_workflow` (72 node types available)
3. Deploy and activate it automatically — all in one tool call

**Available node categories (72 types):**

| Category | Node Types |
|----------|------------|
| **Triggers** | manual_trigger, webhook, schedule, email_trigger, error_trigger |
| **HTTP** | http_request, http_request_file |
| **Files** | write_file, read_file |
| **AI/LLM** | local_llm, llm_summarize, llm_classify, openai, anthropic |
| **Data** | set_field, code, parse_json, html_extract, filter, sort, aggregate, and more |
| **Flow** | if, switch, merge, split_in_batches, wait, loop, execute_workflow |
| **Database** | mysql, postgres, mongodb, sqlite, redis |
| **Cloud** | google_sheets, google_drive, aws_s3, dropbox, notion, airtable |
| **Dev** | github, gitlab, jira |
| **Messaging** | discord_webhook, slack_webhook, telegram, email_send, twilio |
| **Utility** | debug, rss_feed, ftp, ssh, compression, pdf |

Each node type has a schema in the `NODE_REGISTRY` defining its parameters (type, required, default, options, description) and a builder function that produces valid n8n node JSON.

#### Build + Deploy in One Step

The `build_workflow` tool defaults to `deploy=true`, meaning the agent builds and deploys in a single call. This is critical for smaller models (8B parameters) that struggle to pass large workflow JSON between tool calls.

**Example: what the agent sends to `build_workflow`:**
```json
{
  "name": "RSS to Discord",
  "nodes": [
    {"type": "schedule", "cron": "0 */6 * * *"},
    {"type": "rss_feed", "url": "https://news.ycombinator.com/rss"},
    {"type": "discord_webhook", "webhook_url": "https://discord.com/api/webhooks/..."}
  ],
  "deploy": true,
  "activate": true
}
```

**What happens behind the scenes:**
1. Each node spec is looked up in `NODE_REGISTRY` and its builder function is called
2. Parameters nested under `"parameters"` are auto-flattened to the top level (agent resilience)
3. Node names with underscores and spaces are normalized for matching
4. Connections are built (linear by default, or custom for branching workflows)
5. If a `respond_webhook` node is present, the webhook's `responseMode` is auto-set to `"responseNode"`
6. The workflow JSON is deployed to n8n via `POST /rest/workflows`
7. If `activate=true`, a follow-up `PATCH` activates the workflow's triggers
8. The response includes the `workflow_id` and `webhook_url` for immediate use

#### Custom Connections for Branching

For non-linear workflows (IF branches, parallel paths, merge nodes), pass explicit connections:

```json
{
  "name": "Conditional Router",
  "nodes": [
    {"type": "webhook", "path": "router"},
    {"type": "if", "field": "priority", "operation": "equals", "compare_value": "high"},
    {"type": "slack_webhook", "webhook_url": "https://hooks.slack.com/..."},
    {"type": "email_send", "to": "team@example.com", "subject": "Low Priority Item"},
    {"type": "respond_webhook", "respond_with": "json"}
  ],
  "connection_mode": "custom",
  "custom_connections": [
    {"from": "Webhook", "to": "IF"},
    {"from": "IF", "to": "Slack Webhook", "output": 0},
    {"from": "IF", "to": "Send Email", "output": 1},
    {"from": "Slack Webhook", "to": "Respond to Webhook"},
    {"from": "Send Email", "to": "Respond to Webhook"}
  ]
}
```

The `output: 0` is the "true" branch of the IF node, and `output: 1` is the "false" branch.

### The 19 Workflow Tools

AgentNate provides 19 tools for complete workflow lifecycle management:

#### Discovery (3 tools)

| Tool | Purpose |
|------|---------|
| `describe_node` | Get parameter schemas for node types. Pass `["all"]` for the complete 72-type catalog, or specific types like `["webhook", "http_request"]` |
| `list_credentials` | List all credentials configured in n8n (returns ID, name, type) |
| `describe_credential_types` | Get field schemas for credential types (e.g., `openAiApi` needs `apiKey`) |

#### Build & Deploy (4 tools)

| Tool | Purpose |
|------|---------|
| `build_workflow` | Build workflow from node specs, auto-deploy and activate. The primary workflow creation tool |
| `deploy_workflow` | Deploy pre-built workflow JSON to n8n (for manual or imported workflows) |
| `update_workflow` | Replace an existing workflow's definition (preserves ID and execution history) |
| `activate_workflow` / `deactivate_workflow` | Toggle workflow triggers on/off |

#### Lifecycle (3 tools)

| Tool | Purpose |
|------|---------|
| `list_workflows` | List all deployed workflows with ID, name, and active status |
| `delete_workflow` | Delete a workflow (3-step: deactivate → archive → delete, required by n8n) |
| `delete_all_workflows` | Batch delete (requires `confirm=true` safety flag) |

#### Credentials (3 tools)

| Tool | Purpose |
|------|---------|
| `create_credential` | Create a new credential (type + data, e.g., API keys, database passwords) |
| `update_credential` | Update credential name or data |
| `delete_credential` | Remove a credential |

#### Execution & Monitoring (4 tools)

| Tool | Purpose |
|------|---------|
| `trigger_webhook` | Fire a webhook trigger with POST/GET data. Supports test mode (`/webhook-test/`) |
| `list_executions` | List execution history filtered by workflow, status (success/error/crashed/waiting), limit |
| `get_execution_result` | Full execution details with per-node results: status, output count, data, errors |
| `flash_workflow` | One-shot: deploy → activate → trigger → collect results → delete (see below) |

#### Variables (2 tools)

| Tool | Purpose |
|------|---------|
| `set_variable` | Create or update an n8n variable (accessible as `$vars.key` in workflow expressions) |
| `list_variables` | List all configured variables |

### Flash Workflows

For one-shot automation that doesn't need to persist, the `flash_workflow` tool provides a complete deploy-trigger-collect-delete cycle. The agent builds a workflow, runs it once, gets the output, and cleans up — no stale workflows left behind.

**The flash lifecycle:**

```
Agent builds workflow JSON
    ↓
Deploy to n8n → activate triggers
    ↓
POST to webhook with payload
    ↓
Poll for completion (12 attempts, 5s each = 60s max)
    ↓
Collect execution output
    ↓
Delete workflow (always, even on error — runs in `finally` block)
    ↓
Return results to agent
```

This is ideal for:
- **Ephemeral multi-LLM tasks** — Fan out a question to 3 personas, merge answers, return the best
- **One-off data processing** — Transform, filter, and aggregate data through a temporary pipeline
- **Agent-orchestrated automation** — The agent decides it needs a workflow, builds one, uses it, discards it

**Patterns available:** `swarm` (parallel personas), `pipeline` (sequential stages), `multi_coder` (N coders + reviewer), `image_pipeline` (LLM prompt → ComfyUI image). See Section 14 for full details.

**API example:**
```bash
curl -X POST http://127.0.0.1:8000/api/tools/agent/chat \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Flash a swarm workflow with researcher and coder personas to analyze: best practices for REST API design",
    "conversation_id": "flash-demo",
    "persona_id": "system_agent"
  }'
```

### Marketplace

AgentNate includes a built-in workflow marketplace that lets you browse, preview, configure, and deploy pre-built n8n workflow templates without leaving the app.

#### Workflow Sources

**Official n8n Templates API** — The marketplace fetches from `https://api.n8n.io/api/templates` with tiered caching (categories: 60 min, workflow lists: 15 min, individual workflows: 60 min, search results: 10 min). Each workflow is transformed into a standardized format with auto-detected complexity (Low/Medium/High based on node count) and trigger type (webhook/schedule/chat/manual). Response data is sanitized to handle broken UTF-8 surrogate characters.

**Community Workflows — [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows)** — Special thanks to the **Zie619** community project, which maintains a curated collection of **4,300+ production-ready n8n workflows** spanning **365+ integrations** and **29,000+ nodes**. This project was a key inspiration for AgentNate's marketplace integration and demonstrates the massive breadth of what's possible with n8n automation. The collection is browsable at [zie619.github.io/n8n-workflows](https://zie619.github.io/n8n-workflows) and provides its own searchable API with categories, full-text search, and individual workflow retrieval. Workflow JSON files from this collection (or any n8n export) can be imported directly into AgentNate via the **Batch Import** feature on the Deployed Workflows sub-tab.

#### Browsing & Deploying

- **Search** for workflows by keyword or category (returns up to 100 results)
- **Preview** workflow details in a modal: full description, node list, integrations, complexity badge, trigger type, view count
- **Inspect** to analyze credential requirements and placeholder parameters before deploying
- **Configure** to fill in credential IDs and parameter overrides via an interactive panel
- **Deploy** directly to your local n8n instance with one click

#### Smart Deploy Flow

When you click **Run** on a marketplace workflow, AgentNate doesn't blindly deploy. It runs a smart inspection pipeline:

```
Click "Run" on workflow card
    ↓
Fetch complete workflow JSON from marketplace API
    ↓
POST /api/workflows/inspect → analyze credential & placeholder needs
    ↓
┌── All credentials available? → Fast-path: deploy immediately
│
└── Issues found? → Show Inspection Panel (modal)
    ├── Credential dropdowns (maps to your existing n8n credentials)
    ├── Placeholder text inputs (YOUR_API_KEY, REPLACE_ME, etc.)
    └── "Configure & Deploy" button
         ↓
    POST /api/workflows/configure → merge credentials + params
         ↓
    Deploy to n8n worker → open in n8n UI
```

The inspection system automatically detects placeholder patterns (`YOUR_`, `REPLACE_`, `TODO`, `sk-`, `xoxb-`) and maps credential types across **90+ integrations** (Slack, Discord, GitHub, Google Sheets, AWS, databases, AI APIs, etc.). If you already have matching credentials in n8n, they're auto-suggested in the dropdowns.

If configuration gets complex, click **"Ask Agent for Help"** — this switches to the Chat tab with a pre-filled prompt containing the workflow details, missing credentials, and placeholder values, using the Workflow Builder persona in autonomous mode.

#### Via Agent Tools (4 tools)

| Tool | Description |
|------|-------------|
| `search_marketplace` | Search by keyword + optional category, returns workflow summaries with ID, name, description, complexity, integrations, view count |
| `get_marketplace_workflow` | Fetch complete workflow JSON + metadata by ID for deployment |
| `inspect_workflow` | Analyze credential needs (pre-configured/available/missing) + detect placeholder params. Cross-references with locally configured n8n credentials |
| `configure_workflow` | Fill in credential IDs and parameter values, then return deployment-ready JSON. Maps 90+ credential types automatically |

**Example agent interaction:**

> "Search the marketplace for Slack notification workflows, inspect the top result, and deploy it using my existing Slack credentials"

The agent chains: `search_marketplace("slack notification")` → `get_marketplace_workflow(id)` → `inspect_workflow(json)` → `configure_workflow(json, credential_map)` → `deploy_workflow(json)`

### Deployed Workflows

View and manage workflows deployed to your n8n instance:

- **Active/inactive toggle** — Enable or disable workflow triggers with one click
- **Edit in n8n** — Open the workflow in the n8n visual editor for manual adjustments
- **Delete** — Remove workflows (3-step: deactivate → archive → delete, as required by n8n's API)
- **Execution count** — See how many times each workflow has run
- **Batch import** — Upload multiple workflow JSON files at once (max 10 MB each) with progress tracking

### Active Workers

Monitor currently running n8n worker instances:

- **Worker list** — Port, workflow name, mode (once/loop/standby), status, execution count
- **Queue state** — Queued total, completed, remaining, paused, processing
- **Per-worker controls** — Activate/deactivate triggers, change mode, stop worker
- **Bulk controls** — Stop all workers at once

Worker execution data is polled every 10 seconds in the background and cached — the UI never makes blocking HTTP calls to workers directly.

### Executions

![Executions Tab](screenshots/09-executions-tab.png)

The Executions tab shows the history of all workflow executions across all workers:

- **Status** — Success (green), error (red), crashed, running, or waiting
- **Duration** — How long the execution took
- **Workflow name** — Which workflow ran
- **Worker port** — Which worker instance ran it
- **Mode** — How it was triggered (once, loop, webhook, schedule)
- **Timestamp** — When it executed

Click any execution to inspect node-level input/output data and debug errors. The `get_execution_result` tool returns per-node breakdowns:

```json
{
  "node_results": {
    "Webhook": {"status": "success", "output_count": 1},
    "HTTP Request": {"status": "success", "output_count": 5},
    "Filter": {"status": "success", "output_count": 3},
    "Send Email": {"status": "error", "error": "SMTP connection refused"}
  }
}
```

**Execution history persistence:** When a worker stops, its execution history is aggregated into `history.sqlite` for long-term storage. You can query history filtered by workflow ID, status, date range, and limit.

### n8n Instance Management

The sidebar shows n8n status. Click **Start** to launch the n8n admin interface:

- n8n runs on port **5678** by default
- The admin UI opens in a new browser tab via the "Open n8n" link
- Auth is disabled for API access — AgentNate manages all authentication internally via cached auth cookies
- You can manage credentials, variables, and workflows through both the n8n UI and AgentNate's agent tools
- The sidebar shows a green indicator when n8n is running and the number of active workflows

### REST API Endpoints

AgentNate exposes a full REST API for programmatic n8n management:

**Main Instance:**

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/n8n/main/start` | POST | Start the main admin n8n instance |
| `/api/n8n/main/stop` | DELETE | Stop the main instance |
| `/api/n8n/main/status` | GET | Get main instance status (running, port, URL) |
| `/api/n8n/workflows` | GET | List all workflows from the main database |
| `/api/n8n/workflow/{id}` | GET/PUT/DELETE | Get, update, or delete a specific workflow |

**Workers:**

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/n8n/workers/spawn` | POST | Spawn a new worker for a workflow |
| `/api/n8n/workers` | GET | List all active workers |
| `/api/n8n/workers/{port}` | GET | Get worker details and queue state |
| `/api/n8n/workers/{port}/activate` | POST | Enable workflow triggers on a worker |
| `/api/n8n/workers/{port}/deactivate` | POST | Disable workflow triggers |
| `/api/n8n/workers/{port}/mode` | PATCH | Change execution mode (once/loop/standby) |
| `/api/n8n/workers/{port}/stop` | DELETE | Stop and clean up a worker |

---
