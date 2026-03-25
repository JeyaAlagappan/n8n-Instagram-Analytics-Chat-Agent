# 📊 n8n Instagram Analytics Chat Agent

A two-workflow n8n system that lets you query your Instagram analytics database in plain English through a chat interface. Ask questions like "Which post got the most likes last week?" and get instant answers — no SQL knowledge required.

---

## How It Works

You type a natural language question into the n8n chat widget. The **parent workflow** (Instagram Analytics Chat Agent) receives the message, delegates it to the **child workflow** (MySQL Schema Fetch and SQL Generation) which dynamically reads your database schema, generates a SQL query via GPT-4o-mini, executes it, and returns the results. The parent agent then translates the raw data into a human-readable response — all within a conversational interface that remembers context across messages.

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│  PARENT WORKFLOW — Instagram Analytics Chat Agent            │
│                                                             │
│  Chat Widget                                                │
│       │                                                     │
│       ▼                                                     │
│  ┌──────────┐    ┌────────────────┐    ┌───────────────┐   │
│  │ AI Agent │◄──►│ OpenAI Model   │    │ Simple Memory │   │
│  │ (GPT-4o- │    │ (GPT-4o-mini)  │    │ (Buffer       │   │
│  │  mini)   │◄──►│                │    │  Window)      │   │
│  └────┬─────┘    └────────────────┘    └───────────────┘   │
│       │                                                     │
│       │  Calls as tool                                      │
│       ▼                                                     │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │  CHILD WORKFLOW — MySQL Schema Fetch & SQL Generation   │ │
│ │                                                         │ │
│ │  ┌─────────────┐   ┌──────────────┐   ┌─────────────┐  │ │
│ │  │Fetch Schema │──►│Format Schema │──►│Generate SQL │  │ │
│ │  │(INFORMATION │   │(JS: tables + │   │(LangChain + │  │ │
│ │  │ _SCHEMA)    │   │ relations +  │   │ GPT-4o-mini)│  │ │
│ │  └─────────────┘   │ question)    │   └──────┬──────┘  │ │
│ │                     └──────────────┘          │         │ │
│ │                                               ▼         │ │
│ │  ┌─────────────┐   ┌──────────────┐   ┌─────────────┐  │ │
│ │  │Execute SQL  │◄──│Has Valid SQL?│◄──│Clean SQL    │  │ │
│ │  │(MySQL)      │   │  ├─No─►Error │   │(strip md,   │  │ │
│ │  └──────┬──────┘   └──────────────┘   │ trim)       │  │ │
│ │         │                              └─────────────┘  │ │
│ │         ▼                                               │ │
│ │    Return results                                       │ │
│ └─────────────────────────────────────────────────────────┘ │
│       │                                                     │
│       ▼                                                     │
│  Plain English answer in chat                               │
└─────────────────────────────────────────────────────────────┘
```

---

## Workflow 1 — Instagram Analytics Chat Agent (Parent)

The conversational front-end that users interact with directly.

### Nodes

| Node | Type | Purpose |
|---|---|---|
| **When chat message received** | Chat Trigger | Provides the embedded chat widget; captures the user's question |
| **AI Agent** | LangChain Agent | Orchestrates the conversation; delegates every question to the SQL sub-workflow tool; translates raw results into plain English |
| **OpenAI Chat Model** | GPT-4o-mini | Powers the agent's language understanding and response generation |
| **Simple Memory** | Buffer Window Memory | Maintains conversation history so the agent understands follow-up questions like "What about last month?" |
| **Call MySQL Schema Fetch and SQL Generation** | Tool Workflow | Invokes the child workflow, passing the user's question as the `query` parameter |

### Agent Behavior

The system prompt enforces a strict tool-first pattern: the agent must always call the DB sub-workflow before answering — it never generates SQL itself or answers from memory alone. This ensures every response is grounded in live database results.

---

## Workflow 2 — MySQL Schema Fetch and SQL Generation (Child)

The data engine that handles all database interactions.

### Nodes

| Node | Type | Purpose |
|---|---|---|
| **When Executed by Another Workflow** | Execute Workflow Trigger | Receives the `query` parameter from the parent |
| **Fetch Schema** | MySQL | Queries `INFORMATION_SCHEMA` to retrieve all table names, columns, data types, and foreign key relationships for the current database |
| **Format Schema** | JavaScript | Separates schema and relationship rows into structured text; bundles them with the user question |
| **Generate SQL** | LangChain Agent + GPT-4o-mini | Receives the full schema context via system prompt; generates a SQL query following strict rules (no hallucination, JOINs where relationships exist, plain SQL only) |
| **OpenAI Model** | GPT-4o-mini (temp: 0) | Powers the SQL generation with deterministic output |
| **Clean SQL** | JavaScript | Strips markdown fences, converts escaped newlines, and trims whitespace |
| **Has Valid SQL?** | IF | Routes to execution if no error; routes to error handler otherwise |
| **Execute SQL** | MySQL | Runs the generated query and returns the result set |
| **Handle Error** | JavaScript | Returns a user-friendly error message when SQL generation fails |

### SQL Generation Rules (enforced via system prompt)

The LLM operates under these constraints: only use tables and columns from the live schema, use JOINs where foreign key relationships exist, never hallucinate or assume names, return "Schema insufficient" if the question can't be answered, output plain SQL with no markdown formatting, and place each SQL clause on a new line.

---

## Key Design Decisions

**Two-workflow separation** — The SQL generation logic lives in a standalone sub-workflow, making it reusable from any parent (chatbot, Slack bot, API endpoint, scheduled report). The parent is a thin conversational layer.

**Dynamic schema introspection** — The child workflow queries `INFORMATION_SCHEMA` at runtime, so it automatically adapts when your database schema changes — no hardcoded table names or manual updates needed.

**Tool-first agent pattern** — The parent agent is explicitly instructed to always call the tool before responding, preventing it from guessing answers or generating SQL on its own.

**Conversation memory** — The buffer window memory enables multi-turn conversations, so users can ask follow-ups like "Sort that by date" or "Show only the top 5" without restating context.

**Zero-temperature SQL generation** — GPT-4o-mini runs at temperature 0 in the child workflow for deterministic, reproducible SQL output.

---

## Prerequisites

### API Keys & Credentials

| Service | Purpose | Credential in n8n |
|---|---|---|
| **MySQL** | Schema introspection + query execution | `MySQL account` |
| **OpenAI** | Agent reasoning + SQL generation | `OpenAi account` |

### MySQL Permissions

The MySQL user needs at minimum:
- `SELECT` on `INFORMATION_SCHEMA` (for schema introspection)
- `SELECT` on your Instagram analytics tables (for query execution)

---

## Setup Instructions

1. **Import both workflows** — In your n8n instance, go to *Workflows → Import from File* and import both JSON files:
   - `MySQL_Schema_Fetch_and_SQL_Generation.json` (import this first)
   - `Instagram_Data_Analytics_Agent.json`

2. **Configure MySQL credentials** — Create a MySQL credential in *Settings → Credentials* pointing to your Instagram analytics database. Apply it to both MySQL nodes in the child workflow (`Fetch Schema` and `Execute SQL`).

3. **Configure OpenAI credentials** — Add your OpenAI API key as a credential. Apply it to the `OpenAI Chat Model` in the parent workflow and the `OpenAI Model` in the child workflow.

4. **Link the child workflow** — Open the parent workflow, click the *Call MySQL Schema Fetch and SQL Generation* tool node, and verify it points to the correct child workflow ID. Re-select it from the list if needed.

5. **Activate both workflows** — Toggle the child workflow to *Active* first, then the parent. Open the parent workflow's chat widget URL to start asking questions.

---

## Usage Examples

| You ask… | What happens behind the scenes |
|---|---|
| "How many posts did I publish this month?" | Generates `SELECT COUNT(*) FROM posts WHERE ...` → returns count |
| "Which post got the most likes?" | Generates `SELECT ... ORDER BY likes DESC LIMIT 1` → returns top post |
| "Show me engagement rate by day of week" | Generates aggregation query with `DAYOFWEEK()` → returns breakdown |
| "What about just Reels?" | Uses conversation memory to refine the previous query with a filter |

---

## Customization

- **Swap the database** — Point the MySQL credentials to any database (not just Instagram analytics); the dynamic schema fetch adapts automatically.
- **Change the LLM** — Replace GPT-4o-mini with GPT-4o or any compatible model in both workflows for better reasoning on complex queries.
- **Add a Slack/Discord front-end** — Replace the Chat Trigger in the parent with a Slack or Discord trigger to deploy as a team bot.
- **Enable write operations** — Modify the child workflow's system prompt to allow `INSERT`/`UPDATE`/`DELETE` (use with caution and proper access controls).
- **Limit table access** — Add a `WHERE c.TABLE_NAME IN (...)` filter in the Fetch Schema node to restrict which tables the LLM can query.
- **Add query logging** — Insert a node in the child workflow after Clean SQL to log every generated query for auditing.

---

## Error Handling

| Scenario | Behavior |
|---|---|
| Question can't be answered with available schema | LLM returns "Schema insufficient"; error handler sends friendly message |
| LLM returns malformed or empty SQL | Detected by IF node; routed to error handler |
| SQL execution fails (syntax, permissions) | MySQL node returns error to parent agent, which explains the issue in plain English |
| No data found | Agent responds conversationally that no matching data was found |

---

## File Structure

```
├── Instagram_Data_Analytics_Agent.json         # Parent workflow (chat interface + agent)
├── MySQL_Schema_Fetch_and_SQL_Generation.json  # Child workflow (schema fetch + SQL engine)
└── README.md                                   # This file
```

---

## License

These workflows are provided as-is for personal and educational use. Respect the terms of service of each third-party API.
