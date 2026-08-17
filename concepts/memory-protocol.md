---
type: Reference
title: Memory Protocol
description: Use when the user wants to save, store, or record something for future sessions (e.g. 'remember this', 'save this', 'don't forget'), at session start to load project context, or at session end to summarize the session.
tags: [memory, protocol, mnemon, mcp, session]
timestamp: 2026-08-17T00:00:00Z
---

# Memory Protocol

Durable protocol for persisting and reading project memory across sessions. Use it when the user wants to save, store, or record something for future sessions (e.g. "remember this", "save this", "don't forget"), at session start to load project context, or at session end to summarize the session.

> [!NOTE]
> This page replaces the bundled `src/mnemon/skill/SKILL.md`, which no longer ships in the repository. It is a protocol reference, not an install guide.

## Required setup

- Verify the Mnemon MCP server is connected.
- If `memory_read` fails, tell the user and stop.

## Trigger phrases

Apply this protocol when the user says any of the following:

- "remember this"
- "save this"
- "don't forget"
- "add to memory"
- "store this decision"
- "log this task"
- "make a note of"
- "add this to the knowledge graph"

Also apply it at session start (load project context) and at session end (summarize).

## Step 1 — Get context

1. Resolve `project_id` from `git remote get-url origin` → `owner/repo` slug. Fallback: workspace folder name. **NEVER fabricate `project_id` or `branch`.**
2. Resolve `branch` from `git branch --show-current`. If HEAD is detached, ask the user.
3. Seed an empty project with `memory_project_set_context`.
4. If `memory_read` fails, stop.

## Step 2 — Classify the input

| Category | Input type | Store via |
|---|---|---|
| Session memory | Architectural decision | `memory_summarize` `decisions[]` |
| Session memory | Task / feature | `memory_task_create` or `tasks_new[]` |
| Session memory | General context | `memory_project_set_context` |
| Session memory | What happened | `memory_summarize` `summary` |
| Session memory | Task done | `memory_task_update` `status: 'done'` |
| Knowledge graph | Component | `graph_entity_upsert` `entity_type: 'component'` |
| Knowledge graph | Concept | `graph_entity_upsert` `entity_type: 'concept'` |
| Knowledge graph | Person | `graph_entity_upsert` `entity_type: 'person'` |
| Knowledge graph | New fact | `graph_observe` |
| Knowledge graph | Relation | `graph_relate` |
| Knowledge graph | Search | `memory_search` — cross-category: entities / decisions / sessions / tasks |

## Step 3 — Determine scope

- Choose `branch_scoped` or `is_global`.
- Default to global when unsure.

## Step 4 — Store it

```python
# Session memory — memory_summarize
memory_summarize(
    project_id=...,
    branch=...,
    summary=...,
    current_focus=...,
    next_steps=...,
    decisions=[{"title": ..., "rationale": ..., "branch_scoped": ...}],
    tasks_done=[task_id, ...],
    tasks_new=[{"title": ..., "status": ..., "is_global": ...}, ...],
)
```

Notes:

- `completed_tasks` / `new_tasks` are aliases. Canonical `tasks_done` / `tasks_new` win if both are supplied.
- `memory_task_create(project_id, title, branch=None, notes=None, status='todo')` — `branch=None` means a global task.

```python
# Knowledge graph
graph_entity_upsert(name=..., entity_type=..., observations=[...], importance=...)
graph_observe(project_id=..., entity_name=..., observation=...)
graph_relate(from_entity=..., relation='calls', to_entity=...)
```

## Step 5 — Set importance correctly

| Importance | Meaning |
|---|---|
| 0.9 | Core architectural |
| 0.7 | Important |
| 0.5 | Default |
| 0.3 | Minor |
| 0.1 | Rarely relevant |

- Start new entities at 0.5, core at 0.7+, peripheral 0.2–0.3.
- Entities ≥ 0.4 appear automatically in `memory_read` context.

Housekeeping: `graph_prune(project_id, importance_below=0.2, older_than_days=30, dry_run=True)` removes entities that are BOTH below the importance threshold AND untouched for the age window. Dry-run first.

## Step 6 — Session end

`memory_summarize` is MANDATORY at session end, even if the user doesn't ask.

## Step 7 — Confirm

Tell the user exactly what was stored, one line per item:

> ✓ **Decision** (global): ...
> ✓ **Entity** `WasteVolumeController` [component, importance: 0.8]
> ✓ **Relation**: WasteVolumeForm —[calls]→ WasteVolumeController

## File-based fallback

When the Memory MCP is unavailable:

- Session summaries: `~/.memories/session/<project_id>/<YYYY-MM-DD>.md`
- Repo knowledge: `~/.memories/repo/<project_id>.md`

## Rules / boundaries

- Never store secrets, tokens, or passwords.
- Multiple things → store all.
- Say if something fails.
- When in doubt, global vs branch-scoped → choose global.
- Batch related stores into one `memory_summarize` call.
- NEVER dump or narrate `memory_read` output back to the user.
- Treat Mnemon as private working memory.
- Never fabricate `project_id` / `branch`.

# Citations

[1] [Open Knowledge Format (OKF) spec](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md)