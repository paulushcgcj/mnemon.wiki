# API Contracts

Every JSON output in the CLI is shaped by a Pydantic model from `src/mnemon/contracts/`. The models guarantee stable, validated output for scripts and IDEs: fields serialize with camelCase aliases regardless of Python naming, defaults are explicit, and the `registry` module exposes programmatic lookup.

Three modules group the models; a registry indexes them all.

## Memory Contracts (`memory_contracts.py`)

| Model | Purpose | Key fields |
|---|---|---|
| `EntityResult` | One knowledge-graph entity | `id`, `projectId`, `name`, `entityType`, `importance`, `branch?`, timestamps, `observations[]`, `relations[]` |
| `KnowledgeGraph` | Entity collection for a project/branch | `projectId`, `branch?`, `entities[]`, `totalCount` |
| `ObservationResult` | One fact about an entity | `id`, `entityId`, `content`, `source`, `createdAt` |
| `TaskResult` | One task | `id`, `projectId`, `title`, `status`, `notes?`, `branch?`, timestamps |
| `TaskList` | Tasks plus rollup | `tasks[]`, `total`, `byStatus` map |
| `DecisionResult` | One decision record | `id`, `projectId`, `title`, `rationale`, `branch?`, `createdAt` |
| `SessionInfo` | One history entry | `sessionId`, `projectId`, `branch`, `summary`, `source`, `sha?`, `createdAt` |
| `SessionList` | Sessions wrapper | `sessions[]`, `total` |

## Project Contracts (`project_contracts.py`)

| Model | Purpose | Key fields |
|---|---|---|
| `ProjectInfo` | One project row | `id`, `parentId?`, `context?`, `entityCount`, `decisionCount`, `taskCount`, `createdAt`, `updatedAt` |
| `ProjectList` | `mnemon projects --format json` body | `projects[]`, `total` |
| `ProjectContext` | Full project bundle | `project`, plus raw dict lists: `branches[]`, `decisions[]`, `tasks[]`, `sessions[]`, `knowledgeGraph` |

## Graph Contracts (`graph_contracts.py`)

| Model | Purpose | Key fields |
|---|---|---|
| `GraphEntity` | Entity with resolved relations | `id`, `projectId`, `name`, `entityType`, `importance`, `branch?`, `observations[]`, `relations[]`, timestamps |
| `GraphRelation` | One directed edge | `id`, `projectId`, `fromId`, `toId`, `relation`, `createdAt` |
| `GraphResult` | Entities + relations + counts | `projectId`, `branch?`, both lists, `entityCount`, `relationCount` |
| `EntitySearchResult` | Search envelope | `query`, `projectId`, `results[]`, `total`, `limit` |
| `GraphPruneResult` | `mnemon prune` output (both modes) | `projectId`, `prunedCount`, `belowImportance`, `olderThanDays`, `dryRun`, `candidates[]` when dry-run |

The CLI's `graph --format json` intentionally bypasses `GraphResult`: it adds a `filteredBy` object (`importanceMin`, `entityType`) so consumers can see what filters produced the payload — an ad-hoc dict documented in [CLI Reference](CLI-Reference).

## Registry (`registry.py`)

All 16 models are indexed by category (`memory`, `project`, `graph`) for discovery and runtime validation of contract usage:

```python
from mnemon.contracts import get_contract, list_contracts, get_all_contracts

list_contracts("graph")                  # ['GraphEntity', 'GraphRelation', ...]
get_contract("project", "ProjectList")   # → the Pydantic class
```

Unknown categories or names raise `KeyError` listing what *is* available. Re-exported names on the package root (`mnemon.contracts`) cover every model, so callers never import submodules directly.

## Conventions

- Serialization uses `model_dump_json(by_alias=True)` everywhere — always camelCase on the wire.
- Optional relations default to empty lists, never null, so consumers can iterate unconditionally.
- Timestamps pass through as ISO strings from SQLite.
