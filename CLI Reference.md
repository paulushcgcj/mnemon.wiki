# CLI Reference

The `mnemon` CLI inspects and maintains the memory store from a terminal. Agents use the [MCP Tools](MCP-Tools-Reference) instead; both read the same database.

## Global Behavior

- `mnemon --version` prints the installed version.
- `mnemon --help` lists all commands.
- Before any command except `update`, Mnemon checks PyPI for a newer release (at most once per day) and prints a notice to stderr when one exists. See [Installation](Installation) for disabling this.
- Errors exit with code `1` and print `Error: <message>` to stderr.

## Common Options

Most commands accept these:

| Option | Values | Description |
|---|---|---|
| `--db-path` | filesystem path | Database location. Default: `~/.agent-memory/mnemon.db` or `MNEMON_DB_PATH`. |
| `--format` | `text` \| `json` | Output format. JSON shapes are defined by the models in [API Contracts](API-Contracts). |
| `--out` | file path | Write output to a file instead of stdout. Parent directories are created as needed. |

Commands that resolve the current project accept project overrides instead of requiring you to be inside a repo:

| Option | Description |
|---|---|
| `--cwd` | Repository path. Default: current directory. |
| `--project` | Explicit `owner/repo` project ID, overriding git detection. |

---

## serve

Starts the MCP server over stdio. This is what your AI client config points at; it is not meant for interactive use.

```bash
mnemon serve
```

Takes no options. Logging goes to stderr only — stdout carries the MCP protocol.

## init

Detects the project ID from the git remote and writes `.github/copilot-instructions.md` containing the agent session protocol pre-filled with that ID.

| Option | Description |
|---|---|
| `--cwd` | Repo path (default: current directory) |
| `--force` | Overwrite an existing instructions file |
| `--format`, `--out` | Common options |

```bash
mnemon init
# ✓  Created .github/copilot-instructions.md
#    project_id: paulushcgcj/mnemon
```

Fails cleanly when the target exists without `--force`, or when no `origin` remote can be resolved.

## read

Prints the full context block — exactly what an agent receives from `memory_read` at session start: global context, decisions, top knowledge-graph entities, branch focus, tasks, recent sessions.

| Option | Description |
|---|---|
| `--project` | Override project ID (`owner/repo`) |
| `--branch` | Override branch name — required when HEAD is detached |
| `--db-path`, `--format`, `--out` | Common options |

```bash
mnemon read
mnemon read --project bcgov/nr-waste-plus --branch main
mnemon read --format json --out context.json
```

With `--format json` the rendered markdown block is wrapped as `{"context": "..."}`.

## graph

Prints the knowledge graph for a project, grouped by entity type, ordered by importance, including observations and outgoing relations.

| Option | Description |
|---|---|
| `--min FLOAT` | Show entities at or above this importance, 0.0–1.0 (default 0.0) |
| `--type TEXT` | Filter by entity type: `component`, `concept`, `person`, `file`, `system`, `custom` |
| `--db-path`, `--format`, `--out` | Common options |

```bash
mnemon graph --min 0.6 --type component
mnemon graph --format json --out graph.json
```

The JSON shape includes the applied filters under `filteredBy`.

## prune

Removes stale entities — those that are **both** below an importance threshold **and** untouched for longer than an age window.

| Option | Description |
|---|---|
| `--below FLOAT` | Importance threshold (default 0.2) |
| `--days INT` | Age window in days (default 30) |
| `--dry-run` | Preview candidates without deleting |
| `--db-path`, `--format`, `--out` | Common options |

```bash
mnemon prune --dry-run
mnemon prune --below 0.3 --days 60
```

> [!IMPORTANT]
> The dry-run preview and the real deletion share the same query helper as the MCP `graph_prune` tool, so what you preview is exactly what gets removed.

## projects

Lists every known project with optional parent annotations.

```bash
mnemon projects
mnemon projects --format json
```

## project-set-parent

Sets or removes a project's parent in the hierarchy. Circular references are rejected (a project cannot become its own ancestor).

| Option | Description |
|---|---|
| `--project` | Required. Project ID to update. |
| `--parent` | Parent project ID. Omit to remove the current parent. |

```bash
mnemon project-set-parent --project org/api --parent org/main-repo
```

## project-children

Lists child projects of a parent.

| Option | Description |
|---|---|
| `--project` | Required. Parent project ID. |
| `--recursive` | Include all descendants, not just direct children |

```bash
mnemon project-children --project org/main-repo --recursive
```

## project-tree

Renders the hierarchy as an indented tree. Without `--project`, shows all root projects.

```bash
mnemon project-tree
mnemon project-tree --project org/main-repo
```

Sample output:

```text
- org/main-repo
  - org/api
  - org/frontend
- other/standalone
```

## update

Checks PyPI for a newer stable release and optionally applies it.

| Option | Description |
|---|---|
| `--apply` | Run `uv tool upgrade mnemonn` when an update exists |
| `--format`, `--out` | Common options |

```bash
$ mnemon update
Update available: 0.1.0 → 0.2.0.
Run `mnemon update --apply` to update explicitly.
If installed with uv, run: uv tool upgrade mnemonn
If using uvx, run: uvx mnemonn@latest
If using the standalone mnemon binary, download a newer release from GitHub.
```

Results are cached for a day; offline or blocked network access degrades to "check skipped", never to a failure. `MNEMON_NO_UPDATE_CHECK=1` silences both this command and the startup notice.

## Exit Codes

| Code | Meaning |
|---|---|
| `0` | Success |
| `1` | Error — expected failures (unknown project, existing file, invalid format) print `Error: ...`; anything else reports as an unexpected error |
