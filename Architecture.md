# Architecture

Mnemon is a single Python package (~3,700 lines) organized as four strict layers plus two cross-cutting concerns. Data flows one direction: CLI/MCP entry points → validation contracts → core logic → SQLite.

## Layer Map

```mermaid
flowchart TD
    subgraph Entry["Entry Points"]
        CLI["cli.py + commands/*<br/>Click group"]
        MCP["server.py<br/>FastMCP over stdio"]
    end
    subgraph Logic["Business Logic"]
        CORE["core/<br/>context, memory, graph, projects, git, constants"]
    end
    subgraph Data["Data Access"]
        DB["db/connection<br/>db/migrations"]
    end
    CTX["contracts/*<br/>Pydantic JSON output models"]
    STORE[("SQLite (WAL)<br/>~/.agent-memory/mnemon.db")]

    CLI --> CORE
    MCP --> CORE
    CLI --> CTX
    CORE --> DB
    DB --> STORE
```

| Layer | Modules | Responsibility |
|---|---|---|
| **CLI** | `cli.py`, `commands/{setup,sessions,graph,projects}.py` | Argument parsing, output formatting, exit codes |
| **MCP server** | `server.py` | 20 tools, input models, call logging |
| **Contracts** | `contracts/` | Pydantic models defining every JSON output shape |
| **Core** | `core/{context,memory,graph,projects,git,constants}.py` | All business rules; pure async functions over a connection |
| **DB** | `db/{connection,migrations}.py` | Connection lifecycle and schema |

Cross-cutting: `logging.py` (structlog JSON to stderr) and `update.py` (opt-in release checks).

## Module Map

```text
src/mnemon/
├── cli.py              # Click group; deferred command registration
├── server.py           # FastMCP app; tool definitions
├── update.py           # PyPI check w/ daily cache; uv upgrade
├── logging.py          # structlog JSON → stderr only
├── commands/
│   ├── setup.py        # init, update
│   ├── sessions.py     # serve, read
│   ├── graph.py        # graph, prune
│   ├── projects.py     # projects, project-set-parent/-children/-tree
│   └── _utils.py       # CLIError, cli_guard, run_async, write_output
├── contracts/
│   ├── memory_contracts.py   # EntityResult, KnowledgeGraph, TaskResult, ...
│   ├── project_contracts.py  # ProjectInfo, ProjectList, ProjectContext
│   ├── graph_contracts.py    # GraphEntity, GraphResult, GraphPruneResult, ...
│   └── registry.py           # get_contract / list_contracts lookup
├── core/
│   ├── context.py      # build_context — the session-start block renderer
│   ├── memory.py       # project/branch state, decisions, tasks, sessions, search
│   ├── graph.py        # entities, observations, relations, search, prune
│   ├── projects.py     # hierarchy upsert/list/tree with cycle protection
│   ├── git.py          # project_id / branch / commit resolution
│   └── constants.py    # valid value sets, validators, icons
└── db/
    ├── connection.py   # get_db context manager; WAL + FK pragmas
    └── migrations.py   # idempotent schema script
```

Detailed function docs live in [Core Modules](Core-Modules); the storage layout in [Database Schema](Database-Schema); JSON shapes in [API Contracts](API-Contracts).

## Session Data Flow

```mermaid
sequenceDiagram
    participant A as Agent
    participant S as MCP Server
    participant C as core.context
    participant D as SQLite

    A->>S: memory_read(project_id, branch)
    S->>D: run_migrations (idempotent)
    S->>D: upsert_project
    S->>C: build_context(db, project_id, branch)
    C->>D: state + decisions + top-15 entities ≥0.4 + tasks + sessions
    C-->>A: markdown context block

    Note over A: ...work session...

    A->>S: memory_summarize(summary, decisions[], tasks[])
    S->>D: branch_state upsert + session_log insert + decision/task writes
```

## Design Decisions

**Stderr-only logging.** The MCP transport is JSON-RPC over stdio. Any log line on stdout would corrupt the protocol stream, so `configure_logging` pins every structlog sink to stderr.

**One query for preview and delete.** `list_prunable_entities` backs the MCP `graph_prune` dry-run, the destructive prune, *and* the CLI's `mnemon prune --dry-run`. Three surfaces can never disagree about what qualifies as stale.

**Importance as a routing signal.** Entities carry a 0.0–1.0 importance score; `CONTEXT_IMPORTANCE_THRESHOLD = 0.4` decides what enters the session-start block. This keeps context bounded while letting agents promote what matters (`graph_entity_upsert` with a higher score).

**Idempotent migrations.** The entire schema is a single `CREATE TABLE IF NOT EXISTS` script executed on every connection open. No migration version table, no upgrade path to get wrong — a fresh database and a mature one converge to the same shape. See [Database Schema](Database-Schema).

**Cycle-safe hierarchies.** Setting a project parent runs a recursive-CTE ancestor check first, so `a → b → a` loops are rejected before any write.

**Opt-in updates.** The update checker caches its result for 24 hours (`~/.cache/mnemon/update.json`), tolerates offline operation, honors `MNEMON_NO_UPDATE_CHECK=1`, and never upgrades without an explicit `mnemon update --apply` — which shells out to `uv tool upgrade mnemonn` from a temp directory so a local checkout cannot shadow the install.

**Sync-over-async bridge.** Click handlers are synchronous; core logic is async. `run_async` uses `asyncio.run`, or a one-worker thread pool when a loop is already running (keeps commands testable under pytest-asyncio).

**Errors as values at the tool boundary.** MCP tools return "not found" style messages instead of raising, keeping agent loops simple; genuine misuse (bad status, bad entity type) raises before touching the database.
