# Core Modules

The `core` package holds mnemon's business logic. Every MCP tool and CLI command funnels through these modules; they own all SQLite access and return plain dictionaries that the contract layer serializes.

| Module | Responsibility |
|---|---|
| `core/constants.py` | Shared vocabulary: types, statuses, importance rules, icons |
| `core/git.py` | Resolves project identity and branch from the working repository |
| `core/memory.py` | Session memory: project state, decisions, tasks, session log |
| `core/graph.py` | Knowledge graph: entities, observations, relations, pruning |
| `core/projects.py` | Project hierarchy with cycle-safe parent/child operations |
| `core/context.py` | Renders the context block returned by `memory_read` |

All functions are `async def` and take an open database connection from the `db.connection.get_db` context manager. See [Database Schema](Database-Schema) for the tables they write and [API Contracts](API-Contracts) for the shapes returned to clients.

## core/constants.py

Single source of truth for controlled vocabularies.

| Constant | Value | Used by |
|---|---|---|
| `ENTITY_TYPES` | `component`, `concept`, `person`, `file`, `system`, `custom` | Entity validation, `graph --type` filter |
| `TASK_STATUSES` | `todo`, `in-progress`, `done`, `blocked` | Task validation, DB CHECK constraint |
| `DEFAULT_IMPORTANCE` | `0.5` | New entities without explicit importance |
| `CONTEXT_IMPORTANCE_THRESHOLD` | `0.4` | Entities at or above this score surface in `memory_read` |
| `STATUS_ICON` | Map of task status to display icon | Context rendering |
| `ENTITY_ICON` | Map of entity type to display icon | Context rendering |

Validator helpers (`validate_entity_type`, `validate_task_status`, `validate_importance`) raise `ValueError` on bad input. The MCP layer converts these into tool errors before anything reaches the database.

## core/git.py

Reads the caller's repository to derive identifiers. Nothing here mutates state.

### get_project_id(cwd)

Runs `git remote get-url origin` in `cwd` and extracts `owner/repo` with a regex that handles both SSH (`git@github.com:owner/repo.git`) and HTTPS forms. Returns `None` when there is no remote or the URL does not match a known pattern — callers then fall back to the folder name.

### get_branch(cwd)

Returns the output of `git branch --show-current`. Raises `DetachedHeadError` when the repository is in a detached-HEAD state, because branch-scoped memory would be meaningless there.

### get_commit_context(cwd)

Collects the current commit SHA, subject line, and author for `git-commit`-sourced records. Handles the first-commit edge case where `HEAD^` does not exist. Returns a `CommitContext` TypedDict.

## core/memory.py

Session memory operations. Branch-scoped rows are keyed by the `(project_id, branch)` pair and overwritten on update — one live snapshot per branch, not a history.

| Function | Behavior |
|---|---|
| `get_project_state` / `upsert_project_state` | Global context string per project. Upsert replaces the whole value. |
| `get_branch_state` / `upsert_branch_state` | Focus and next-steps per `(project_id, branch)`. |
| `add_decision` / `get_decisions` | Decisions are append-only. `get_decisions` returns newest first, default limit 10, filtered by branch unless global. |
| `add_task` | Creates a task; status must be in `TASK_STATUSES`. |
| `update_task` | Status-only updates leave notes intact via SQL `COALESCE`. |
| `get_tasks` | Orders by status priority: `in-progress` → `blocked` → `todo` → `done`. |
| `add_session_log` | Append-only log of agent sessions (`source = 'ai'`) and commits (`source = 'git-commit'`, with SHA). |
| `get_recent_sessions` | Last 5 sessions, newest first. |
| `search_memory` | Cross-category `LIKE` search over context, decisions, tasks, and entities. Branch-filtered results exclude other branches' data but always include globals. |

## core/graph.py

Knowledge-graph CRUD. Entities are unique per `(project_id, name)` — upserting an existing name returns the existing row's id.

### Entities

| Function | Behavior |
|---|---|
| `upsert_entity` | `INSERT ... ON CONFLICT ... RETURNING id`. Validates type and importance range 0–1. |
| `delete_entity` | Cascades to observations and relations via foreign keys. |
| `get_entity_by_name` | Exact-name lookup within a project. |
| `list_entities` | All entities ordered by importance descending. |

### Observations and relations

`add_observation` appends a fact string to an entity (`source = 'ai'` by default, `manual` when written through the CLI); `delete_observation` removes one row by id. `add_relation` stores a directed triple `(from_entity, relation, to_entity)` protected by a UNIQUE constraint so duplicates fail cleanly; `delete_relation` removes it. `get_relations_for` resolves both incoming and outgoing edges with a UNION query and returns resolved names, not raw ids.

### Search and pruning

`search_entities` matches against entity names and observation text, ranking exact name matches above partial matches and importance above both. `get_full_graph` loads every entity with its observations and relations (default limit 30 entities).

Pruning is deliberately shared by three entry points — the `prune` CLI command, `graph_prune` with `dry_run=true`, and actual deletion — through two functions:

- `list_prunable_entities(below, older_than_days)` — pure SELECT preview.
- `prune_entities(...)` — deletes exactly the rows the preview lists, so dry-run output never lies.

See [MCP Tools Reference](MCP-Tools-Reference) for the tool wrappers around these functions.

## core/projects.py

Parent/child project hierarchy backed by the `projects.parent_id` self-reference.

| Function | Behavior |
|---|---|
| `upsert_project` | Creates or renames a project. Rejects self-parenting and circular references using a recursive CTE ancestor check before writing. |
| `list_projects` | Flat list with parent names resolved. |
| `get_project_children` | Direct children, or all descendants when recursive (recursive CTE). |
| `set_project_parent` | Returns `True` on change, `False` when the assignment was rejected (self, ancestor, unknown target). |
| `get_project_tree` | Builds the nested tree rendered by `project-tree` via an internal `build_tree` helper. |

Cycle rejection happens in SQL-side checks inside `upsert_project` and `set_project_parent`, so a corrupted hierarchy can never be written even if a client bypasses input validation.

## core/context.py

`build_context(project_id, branch, conn)` renders the markdown block that `memory_read` returns. Section order:

1. Header with project, branch, and date
2. Global context
3. Recent global decisions
4. Knowledge graph summary — top 15 entities at importance ≥ 0.4, grouped by type with icons and outgoing relations
5. Branch focus and next steps
6. Branch decisions
7. Tasks grouped by status in priority order with icons
8. Five most recent sessions

The threshold and limits come from `core/constants.py`, so tuning what surfaces in context is a constant change, not a logic change.

## Supporting modules

- `db/connection.py` — opens WAL connections with foreign keys on; honors `MNEMON_DB_PATH` including `:memory:`. Details in [Database Schema](Database-Schema).
- `contracts/` — pydantic models and the registry used to serialize results. Details in [API Contracts](API-Contracts).
- `update.py` — opt-in version check and `uv tool upgrade` application. Covered under [CLI Reference](CLI-Reference), `mnemon update`.
- `logging.py` — structlog configuration writing to stderr only, keeping stdout clean for JSON output.
