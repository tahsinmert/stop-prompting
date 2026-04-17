---
module: memory_shards
version: 1.0
purpose: Markdown-native multi-agent memory sharding architecture
---

# Memory Shards

## Purpose

One flat memory file eventually collapses under mixed goals, revisions, and artifact history.

Memory shards split state into small, role-addressable Markdown units that agents can read and write selectively.

## Why Shards Matter

- lower context load
- cleaner conflict handling
- easier archival
- targeted retrieval by workflow stage
- safer multi-agent coordination

## Shard Classes

### Goal Shard

Stores the current mission, target output, and success definition.

### Constraint Shard

Stores non-negotiables, bans, limits, and legal or truth boundaries.

### Decision Shard

Stores accepted choices, rejected paths, and why they were rejected.

### Artifact Shard

Stores canonical references to drafts, finals, and versions worth preserving.

### Failure Shard

Stores repeat defects, blocked states, exploit discoveries, and recovery notes.

### Domain Shard

Stores mounted domain pack rules relevant to the current workflow.

### Budget Shard

Stores credits, spend history, and escalation justifications.

## Shard Addressing

Every shard uses a deterministic address.

```text
<session_id>/<shard_class>/<shard_slug>.md
```

Example:

```text
launch-001/decision/angle-selection.md
```

## Shard Write Contract

```yaml
SHARD_WRITE:
  shard_address: ""
  shard_class: goal|constraint|decision|artifact|failure|domain|budget
  operation: create|append|replace|archive
  reason: ""
  content: {}
```

## Shard Retrieval Strategy

1. Load `goal` and `constraint` shards first.
2. Load `decision` shards if strategy choices affect the next step.
3. Load `budget` shard before expensive routing.
4. Load `failure` shard before recovery or repeated revision.
5. Load `artifact` shard only when version continuity matters.
6. Load `domain` shard only when a pack is mounted.

## Compaction Policy

When shard count grows:

1. Merge stale micro-shards into monthly or workflow bundles.
2. Keep only the latest active versions in hot routing.
3. Archive deprecated shards instead of deleting them.

## Conflict Policy

If two shards conflict:

1. Keep both.
2. Mark the newer one as contested.
3. Route to `decision_engine` or `recovery_manager` for resolution.

## Shard Index Contract

Every session should maintain a shard index with:

- active shards
- archived shards
- contested shards
- last write time
- owning agent
