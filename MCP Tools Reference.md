# MCP Tools Reference

Mnemon exposes 20 tools to connected agents through the MCP server (`mnemon serve`). All tools accept plain JSON parameters and return human-readable markdown or text. Every call is logged with the tool name and project scope.

Identifier conventions used across all tools:

- `project_id` — GitHub-style `owner/repo` slug, e.g. `paulushcgcj/mnemon`. Never fabricate it; resolve it from the git remote.
- `branch` — current git branch. Omitting it usually means "project-wide".
- Statuses are one of `todo`, `in-progress`, `done`, `blocked`; invalid values are rejected.
- Importance runs 0.0–1.0 (default 0.5). Entities at 0.4+ surface automatically in `memory_read` context.

## Session Memory Tools

### memory_read

**Call at the START of every session, before anything else.**

| Parameter | Type | Notes |
|---|---|---|
| `project_id` | string | required |
| `branch` | string | required |

Returns the full context block: global project state, global decisions, knowledge-graph entities at importance ≥ 0.4 (top 15), branch focus and next steps, branch decisions, open tasks sorted by priority, and the five most recent sessions. Also registers the project if unseen.

### memory_summarize

**Call at the END of every session — always, even unprompted.**

| Parameter | Type | Notes |
|---|---|---|
| `project_id` | string | required |
| `branch` | string | required |
| `summary` | string | What was accomplished |
| `current_focus` | string | Active work right now |
| `next_steps` | string | What comes next |
| `decisions` | DecisionInput[] | Optional; each has `title`, `rationale`, `branch_scoped` (default false) |
| `tasks_done` | string[] | Task IDs to mark done |
| `tasks_new` | TaskInput[] | Optional new tasks: `title`, `status`, `notes`, `is_global` |
| `completed_tasks` / `new_tasks` | — | Aliases for the two lists above; canonical names win if both are supplied |

Persists branch state, appends a session-log entry, records decisions and task changes in one call. Batch everything here rather than making many small calls.

### memory_task_create

Creates a task. `branch` omitted → global task; set → branch-scoped.

```text
memory_task_create(project_id="org/repo", title="Add retry policy", status="todo")
```

### memory_task_update

Updates a task's status mid-session; optionally replaces notes. Task IDs appear in backticks in `memory_read` output — use them exactly.

```text
memory_task_update(task_id="a1b2c3d4", status="done")
```

### memory_project_set_context

Sets or replaces the global context text for a project (stack, conventions, overview). Seed an empty project with this on first contact.

### memory_search

Cross-category search over entities, decisions, sessions, and tasks. Results are branch-filtered with global rows always included, capped at `limit` (default 10) per category.

### memory_log_commit

Logs a git commit into session history. Intended for git hooks, not for agents: pass `sha`, `message`, optional `author` and `files`; Mnemon derives the summary line and tags it `git-commit`.

## Project Hierarchy Tools

Projects form a tree — useful for monorepos and multi-service estates. Cycles are rejected server-side.

| Tool | Parameters | Purpose |
|---|---|---|
| `memory_project_list` | `parent_id?` | List known projects, optionally under a parent |
| `project_set_parent` | `project_id`, `parent_id?` | Attach/detach a parent (`null` clears it) |
| `project_list_children` | `project_id`, `recursive?=false` | Direct children or all descendants |
| `project_list_tree` | `project_id?` | Nested tree from a root, or all roots when omitted |

## Knowledge Graph Tools

Entities are unique per project by name. Observations are append-only facts. Relations are typed, directed edges.

### graph_entity_upsert

Creates an entity or updates its type/importance.

| Parameter | Type | Notes |
|---|---|---|
| `name` | string | Unique within the project, e.g. `WasteVolumeController` |
| `entity_type` | string | `component` \| `concept` \| `person` \| `file` \| `system` \| `custom` (default `concept`) |
| `observations` | string[] | Facts recorded on create |
| `importance` | float | 0.0–1.0, default 0.5; use 0.8+ for core architecture |
| `branch` | string? | Omit for project-wide knowledge |

### graph_observe

Adds a single fact to an existing entity — the mid-session workhorse:

```text
graph_observe(project_id="org/repo", entity_name="AuthFilter", observation="validates JWTs against Vault-issued keys")
```

### graph_relate

Connects two existing entities with a directed relation. Common types: `calls`, `implements`, `depends_on`, `owns`, `uses`, `extends`, `triggers`.

```text
graph_relate(project_id="org/repo", from_entity="LoginForm", relation="calls", to_entity="AuthController")
```

Duplicate edges collapse onto one row per `(from, to, relation)` triple.

### graph_read

Full graph dump grouped by entity type, ordered by importance. `importance_min` filters (default 0.0); `branch` scopes results; output caps at 100 entities.

### graph_search

Finds entities by name **or** observation content (SQL `LIKE` matching), ranked by importance, with observations and outgoing relations attached. Filterable by `entity_type`, capped by `limit` (default 10).

### graph_forget

Deletes one observation (`observation_id`) or an entire entity (`entity_name`). Deleting an entity cascades to its observations and relations. Observation IDs are visible in `graph_search` results.

> [!WARNING]
> Entity deletion is immediate and unscoped to branches — prefer `graph_prune` for bulk housekeeping so thresholds apply.

### graph_prune

Removes entities that are both below `importance_below` (default 0.2) and older than `older_than_days` (default 30). Always preview first:

```text
graph_prune(project_id="org/repo", dry_run=true)
```

The preview uses exactly the same query as the deletion and as the CLI's `mnemon prune --dry-run`.

## Input Models

| Model | Fields |
|---|---|
| `DecisionInput` | `title`, `rationale`, `branch_scoped=false` |
| `TaskInput` | `title`, `status="todo"`, `notes?`, `is_global=false` — status validated against the allowed set |

## Error Behavior

Tools return descriptive text instead of throwing: unknown tasks/entities report "not found", invalid statuses/types/importances raise validation errors before touching the database, and relation endpoints must already exist. See [Memory Protocol](Memory-Protocol) for how agents are expected to sequence these calls.
