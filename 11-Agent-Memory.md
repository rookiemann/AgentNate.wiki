## 11. Agent Memory

AgentNate includes a persistent memory system that allows agents to remember facts, user preferences, and decisions across conversations and restarts.

### How It Works

The agent has these memory tools:

| Tool | Description |
|------|-------------|
| `remember` | Store a fact with a key, value, and optional category |
| `recall` | Search memories by keyword (searches key, value, and category) |

### What Gets Remembered

The agent automatically remembers:
- User preferences ("I prefer Python over JavaScript")
- Important decisions ("We decided to use PostgreSQL")
- Learned facts ("The production server is at 192.168.1.100")
- Task-specific knowledge ("The deploy script is at scripts/deploy.sh")

### Memory Categories

Each memory can be tagged with a category for organization:
- `preference` — User preferences and defaults
- `fact` — Learned information
- `decision` — Design or architectural decisions
- `general` — Default category if none specified
- Any custom string you define

### Memory Injection

The **5 most recent memories** (by update time) are automatically injected into every agent's system prompt as a markdown section:

```markdown
