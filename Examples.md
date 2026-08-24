# Examples

Realistic workflows against a live store. Commands run from inside a git repository; agent tool calls are shown as pseudocode. Setup basics live in [Getting Started](Getting-Started).

## First Session on a New Project

```bash
mnemon init          # writes .github/copilot-instructions.md with your project ID
```

Connect the server to your MCP client, then the agent's first session looks like:

```text
memory_read(project_id="paulushcgcj/mnemon", branch="main")
→ "## paulushcgcj/mnemon | branch: main"
   "*No session recorded for this branch yet.*"

memory_project_set_context(
    project_id="paulushcgcj/mnemon",
    context="Python 3.12+ MCP server. uv-only workflow. SQLite storage at ~/.agent-memory/mnemon.db."
)

graph_entity_upsert(project_id="paulushcgcj/mnemon", name="MCP Server",
    entity_type="component", importance=0.8,
    observations=["FastMCP app over stdio", "exposes 20 tools in three groups"])

memory_summarize(project_id="paulushcgcj/mnemon", branch="main",
    summary="Initialized project memory; documented core architecture.",
    current_focus="Wiki revamp",
    next_steps="Write CLI reference and examples pages.",
    decisions=[{"title": "uv-only toolchain", "rationale": "single lockfile, no pip drift"}])
```

The second session's `memory_read` now returns the stored context, the `MCP Server` entity (importance 0.8 ≥ 0.4), the decision, and last session's summary — orientation without re-explanation.

## Building Out the Knowledge Graph

As work uncovers structure, record it incrementally:

```text
graph_entity_upsert(name="SessionStore", entity_type="component", importance=0.7,
    observations=["persists branch state and decisions"])
graph_entity_upsert(name="SQLite WAL mode", entity_type="concept", importance=0.5,
    observations=["concurrent readers with one writer"])

graph_relate(from_entity="SessionStore", relation="uses", to_entity="SQLite WAL mode")
graph_observe(entity_name="SessionStore",
    observation="runs idempotent CREATE IF NOT EXISTS migrations on every open")
```

Find things later by name or by anything an observation mentions:

```text
memory_search(project_id="paulushcgcj/mnemon", query="WAL")
→ Search results for 'WAL':
  Entities:
  - **SQLite WAL mode** [concept] (importance: 0.5)
```

From the terminal:

```bash
mnemon graph --type component --min 0.6
```

## Monorepo Project Hierarchy

Model a monorepo and its services as a tree so each subproject keeps separate memory:

```text
project_set_parent(project_id="org/api", parent_id="org/main-repo")
project_set_parent(project_id="org/frontend", parent_id="org/main-repo")
```

```bash
$ mnemon project-tree
- org/main-repo
  - org/api
  - org/frontend
```

Each child still gets its own `owner/repo` identity, its own graph, and its own branch state.

## Housekeeping: Pruning Stale Knowledge

Low-importance entities accumulate as exploration happens. Preview before deleting — both interfaces share the same query, so results always match:

```text
graph_prune(project_id="paulushcgcj/mnemon", dry_run=true)
→ Would prune 3 stale entities:
  - temp-note [custom] (importance: 0.10)
```

```bash
mnemon prune --dry-run            # same preview from the CLI
mnemon prune                      # default: importance < 0.2 and untouched for 30+ days
# ✓  Pruned 3 entities (importance < 0.2, not updated in 30+ days)
```

Tighten either knob as needed:

```bash
mnemon prune --below 0.3 --days 60
```

## Scripting and Exports

Every command that prints can emit machine-readable JSON through the contract models in [API Contracts](API-Contracts) and write straight to a file:

```bash
mnemon projects --format json --out projects.json
mnemon graph --format json --out graph.json
mnemon read --format json | jq -r '.context' > context.md
```

JSON is stable output shaped by Pydantic models with camelCase aliases — safe to consume in CI scripts.

## Logging Commits Automatically

`memory_log_commit` exists for git hooks. A minimal post-commit hook enriches the session history with real commit events:

```bash
#!/usr/bin/env bash
# .git/hooks/post-commit
SHA=$(git rev-parse HEAD)
MSG=$(git log -1 --pretty=%s)
FILES=$(git diff-tree --no-commit-id --name-only -r HEAD | wc -l | tr -d ' ')
echo "memory_log_commit called with sha=$SHA files=$FILES" # forward to your MCP client
```

Commit entries appear in `memory_read` under **Recent Sessions** tagged `[git-commit]`, interleaved with AI session summaries.

## Reading What the Agent Sees

Before debugging "the agent ignored X", look at exactly what it was shown:

```bash
mnemon read --branch feature/auth
```

If something is missing from the block, check its importance — only entities at 0.4 or above make the cut. Raise it:

```text
graph_entity_upsert(name="AuthMiddleware", entity_type="component",
    importance=0.7, observations=["guards all /api routes"])
```
