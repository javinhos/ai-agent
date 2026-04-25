# 🤖 Personal AI Agent — n8n + Claude + Notion

An automated personal productivity system that generates a daily plan every morning and a closing summary whenever you decide to end your day. Built with n8n, Claude (Anthropic), and Notion as the single source of truth.

No SaaS subscriptions. No recurring costs beyond API usage. Runs on your own infrastructure.

---

## How it works

The system consists of two n8n workflows:

**Morning workflow** — triggers at 08:30 every day:
1. Reads all pending tasks and ideas from a Notion database
2. Builds a structured prompt with full personal context
3. Calls Claude via HTTP (Anthropic API) to generate a prioritized daily plan + idea evaluation
4. Creates a new dated subpage inside a `Progreso 2026` Notion page, organized by month

**Night workflow** — triggers manually, whenever you're done for the day:
1. Reads completed and pending tasks from Notion
2. Calls Claude to generate an honest day summary + top 3 priorities for tomorrow
3. Appends the summary to the same daily subpage created in the morning

The result is a living productivity journal in Notion — each day has its own page with the morning plan and the night recap.

---

## Stack

| Layer | Tool |
|---|---|
| Orchestration | [n8n](https://n8n.io) (self-hosted) |
| AI | Claude Sonnet via [Anthropic API](https://docs.anthropic.com) |
| Storage / UI | [Notion](https://notion.so) |
| Runtime | Any Linux/Windows machine or Raspberry Pi |

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│  MORNING WORKFLOW (08:30)                               │
│                                                         │
│  Schedule Trigger                                       │
│       │                                                 │
│       ▼                                                 │
│  Notion — Get all DB records (tasks + ideas)            │
│       │                                                 │
│       ▼                                                 │
│  Code node — Filter, format, build prompt               │
│       │                                                 │
│       ▼                                                 │
│  HTTP Request → Anthropic API (Claude Sonnet)           │
│       │                                                 │
│       ▼                                                 │
│  Code node — Extract text, split into 1900-char blocks  │
│       │                                                 │
│       ▼                                                 │
│  Code node — Build Notion block children array          │
│       │                                                 │
│       ▼                                                 │
│  HTTP Request → Notion API (create dated subpage)       │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│  NIGHT WORKFLOW (manual trigger)                        │
│                                                         │
│  Manual Trigger                                         │
│       │                                                 │
│       ▼                                                 │
│  Notion — Get all DB records                            │
│       │                                                 │
│       ▼                                                 │
│  Code node — Separate completed / pending, build prompt │
│       │                                                 │
│       ▼                                                 │
│  HTTP Request → Anthropic API (Claude Sonnet)           │
│       │                                                 │
│       ▼                                                 │
│  Code node — Extract + split into blocks                │
│       │                                                 │
│       ▼                                                 │
│  Code node — Build block children with heading          │
│       │                                                 │
│       ▼                                                 │
│  Notion — Search today's page                           │
│       │                                                 │
│       ▼                                                 │
│  Code node — Find correct page ID                       │
│       │                                                 │
│       ▼                                                 │
│  HTTP Request → Notion API (append blocks to page)      │
└─────────────────────────────────────────────────────────┘
```

---

## Notion structure

The system uses two Notion elements:

**`📋 Tareas e Ideas` database** — the input source. Each record has:
- `Nombre` (title)
- `Tipo` — `Tarea` or `Idea`
- `Estado` — `Pendiente`, `En progreso`, `Completada`, `Para el futuro`, `Descartada`
- `Prioridad` — `Alta`, `Media`, `Baja`
- `Proyecto` — `ConFisEsp`, `LeadRadar`, `Personal`, `Formación`, `General`
- `Fecha límite` (date)
- `Notas del agente` (rich text — written by the agent after idea evaluation)

**`📈 Progreso 2026` page** — the output journal. Structure:
```
📈 Progreso 2026
└── 📅 Abril 2026
    └── 📄 sábado, 26 de abril de 2026
        ├── ## 🌅 Plan del día
        ├── ## 🧠 Evaluación de ideas
        ├── ## 📝 Notas personales  ← you write here
        └── ## 🌙 Resumen de noche — cerrado a las HH:MM
```

---

## Why direct HTTP instead of n8n's native Anthropic node

n8n's native Anthropic node fails credential validation on self-hosted instances due to an incompatible verification endpoint. Using a plain HTTP Request node with Header Auth (`x-api-key`) and a manual `anthropic-version` header bypasses this completely and works on any n8n version.

Similarly, Notion page creation uses direct HTTP to the Notion API instead of the n8n Notion node, to work around n8n's 2000-character block limit per paragraph — the code nodes split Claude's output into ≤1900-char chunks before building the `children` array.

---

## Setup

### Prerequisites

- n8n self-hosted (tested on v2.8.4)
- Anthropic API key — [console.anthropic.com](https://console.anthropic.com)
- Notion internal integration token — [notion.so/my-integrations](https://www.notion.so/my-integrations)
- Notion workspace with the database structure described above

### 1. Clone the repo

```bash
git clone https://github.com/YOUR_USERNAME/personal-ai-agent
cd personal-ai-agent
```

### 2. Set up environment variables

```bash
cp .env.example .env
# Edit .env with your actual keys
```

### 3. Install and run n8n

```bash
npm install -g n8n
# Linux/Mac
N8N_SECURE_COOKIE=false n8n start
# Windows (PowerShell)
$env:N8N_SECURE_COOKIE="false"; n8n start
```

Access n8n at `http://localhost:5678`

### 4. Configure credentials in n8n

Go to **Settings → Credentials** and create:

| Name | Type | Config |
|---|---|---|
| `Notion account` | Notion API | Your `secret_...` token |
| `Anthropic API Key` | Header Auth | Name: `x-api-key` / Value: `sk-ant-...` |
| `Notion API Key` | Header Auth | Name: `Authorization` / Value: `Bearer secret_...` |

### 5. Import workflows

In n8n: **`...` menu → Import from file**

Import both files from the `workflows/` folder:
- `agente_manana_final_v2.json`
- `agente_noche_final.json`

Assign the credentials created above to each node, then **Publish** the morning workflow.

### 6. Update Notion IDs

In the workflow JSON files, replace these IDs with your own (get them from your Notion URLs):

```
ABRIL_PAGE_ID   → ID of your "Abril 2026" page (parent for daily pages)
DATABASE_URL    → URL of your "Tareas e Ideas" database
```

---

## Prompt design

The agent receives full context about the user on every run — projects, goals, working philosophy, and current task list. It does not rely on conversation history or memory between executions.

The morning prompt instructs Claude to:
- Build a realistic plan for 6 tasks max, with time estimates and a concrete "how to start" for each
- Evaluate every idea in the bank with one of three verdicts: `✅ EJECUTABLE AHORA`, `🔄 AJUSTAR ANTES`, `🌙 PARA EL FUTURO`
- Be direct and honest — no motivational filler, no empty praise

The night prompt instructs Claude to:
- Give an honest assessment of what was completed vs planned
- Avoid condescension if the day was unproductive
- Surface the 3 highest-priority tasks for tomorrow

---

## Cost

Approximate monthly cost for daily use:

| Service | Usage | Cost |
|---|---|---|
| Anthropic API (Claude Sonnet) | ~60 calls/month, ~2000 tokens each | ~$1–3/month |
| n8n | Self-hosted | $0 |
| Notion | Free plan | $0 |

---

## Environment variables

```bash
# Required
ANTHROPIC_API_KEY=sk-ant-api03-...
NOTION_API_TOKEN=secret_...

# n8n config
N8N_SECURE_COOKIE=false        # Required for HTTP access (no HTTPS)
N8N_HOST=localhost              # Change to your IP/domain if remote
N8N_PORT=5678
```

---

## Roadmap / ideas

- [ ] Add voice trigger via Whisper API (Jarvis-style)
- [ ] Weekly summary workflow — Friday recap of the full week
- [ ] Telegram/WhatsApp notification instead of Notion-only output
- [ ] Idea evaluation feedback loop — update Notion `Notas del agente` field automatically
- [ ] Multi-project context switching (ConFisEsp vs LeadRadar focus modes)

---

## License

MIT
