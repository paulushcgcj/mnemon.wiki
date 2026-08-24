# Getting Started

Mnemon is a persistent memory and knowledge-graph server for AI coding agents. It runs as an [MCP](https://modelcontextprotocol.io) server over stdio that agents call to remember and recall project knowledge, and as a CLI you run to inspect, export, and maintain the same store.

## What Mnemon Remembers

Mnemon stores two kinds of knowledge per project:

| Store | Contents | Written by |
|---|---|---|
| **Session memory** | Project context, branch focus, decisions, tasks, session history | `memory_*` tools at session start and end |
| **Knowledge graph** | Entities (components, concepts, people), observations about them, typed relations between them | `graph_*` tools whenever the agent learns something durable |

Everything is keyed by `project_id` (an `owner/repo` slug derived from the git remote) and optionally scoped to a branch, so multiple projects and parallel branches never bleed into each other.

## The Session Lifecycle

Agents follow a simple protocol — the full rules live in the [Memory Protocol](Memory-Protocol) page:

1. **Session start** — call `memory_read`. Mnemon returns a context block: project overview, recent decisions, the most important graph entities, branch focus, open tasks, and the last five sessions.
2. **During work** — the agent records what it learns: new entities via `graph_entity_upsert`, facts via `graph_observe`, connections via `graph_relate`, task status changes via `memory_task_update`.
3. **Session end** — call `memory_summarize` with what was accomplished, the current focus, next steps, any decisions, and task updates.

The next session on that branch picks up exactly where this one left off — zero re-explanation.

## Five-Minute Setup

### 1. Install

```bash
uv tool install mnemonn
```

Other methods (release binaries, source install): see [Installation](Installation).

### 2. Initialize your repository

From inside a git repository with an `origin` remote:

```bash
mnemon init
```

This detects the project ID from the remote URL and writes `.github/copilot-instructions.md` with the session protocol pre-filled for agents working in that repo. Use `--force` to overwrite an existing file.

### 3. Connect your MCP client

Point your agent's MCP configuration at the `mnemon serve` command:

```json
{
  "mcpServers": {
    "mnemon": {
      "command": "mnemon",
      "args": ["serve"]
    }
  }
}
```

If you prefer not to install anything globally, run it through uvx instead:

```json
{
  "mcpServers": {
    "mnemon": {
      "command": "uvx",
      "args": ["--from", "mnemonn", "mnemon", "serve"]
    }
  }
}
```

Restart your client after saving the configuration. The exact settings location depends on the client (for GitHub Copilot CLI, Claude Desktop, opencode, and similar tools, this is their standard MCP server list).

> [!NOTE]
> The server logs structured JSON to stderr only. Stdout is reserved for the MCP protocol stream — do not pipe it anywhere else.

### 4. Verify

Check the store from your terminal:

```bash
mnemon read
```

You should see the rendered context block for the current project and branch (empty on first run). A fuller dump of everything stored:

```bash
mnemon graph
```

## Where Data Lives

| Path | Purpose | Override |
|---|---|---|
| `~/.agent-memory/mnemon.db` | SQLite database (WAL mode) | `MNEMON_DB_PATH` |
| `~/.cache/mnemon/update.json` | Daily update-check cache | `MNEMON_UPDATE_CACHE_PATH` |

Set `MNEMON_NO_UPDATE_CHECK=1` to disable update checks entirely; updates are always opt-in via `mnemon update`.

## Next Steps

- Browse every command in the [CLI Reference](CLI-Reference)
- See what agents can call in the [MCP Tools Reference](MCP-Tools-Reference)
- Walk through realistic workflows in [Examples](Examples)
- Understand the internals in [Architecture](Architecture)
