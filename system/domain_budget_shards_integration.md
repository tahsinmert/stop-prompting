---
module: domain_budget_shards_integration
version: 1.0
purpose: how domain packs, budget control, and memory shards work together
---

# Domain + Budget + Shards Integration

## Purpose

These three layers are strongest when combined, not when treated as separate add-ons.

## Combined Runtime Order

1. Compile the request.
2. Route and mount domain packs.
3. Set the budget tier and reserve recovery credits.
4. Create or update shard memory.
5. Run normal orchestration using:
   - mounted pack rules
   - approved budget routes
   - minimal shard retrieval

## Interaction Rules

### Domain Packs x Budget

- High-risk packs justify higher default budgets.
- Trivial tasks under a specialist pack still do not earn premium routing by default.

### Budget x Shards

- Shards reduce read overhead and protect credits by shrinking context load.
- Repeatedly loading irrelevant context counts as economic waste.

### Domain Packs x Shards

- Mounted pack rules should be written into a domain shard.
- Domain shards should be read before planning, production, and release.

## Release Ideal

The best run is not the one with the most agent calls.

It is the one that:

- mounted the right packs
- spent the right credits
- loaded the right shards
- shipped the right artifact
