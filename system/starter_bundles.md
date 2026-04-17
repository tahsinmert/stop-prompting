---
module: starter_bundles
version: 1.0
purpose: curated workflow-oriented module bundles
---

# Starter Bundles

## Purpose

Starter bundles are curated working sets.

They are not full products. They are the fastest sane way to get a high-quality workflow running.

## Bundle Schema

```yaml
STARTER_BUNDLE:
  bundle_id: string
  use_case: string
  system_modules: []
  agents: []
  packs: []
  memory_mode: flat|sharded|hybrid
  budget_tier: lean|professional|elite
  review_stack: []
  boot_sequence: []
```

## Bundle Design Rules

1. One bundle should target one dominant workflow shape.
2. Keep bundles opinionated.
3. Do not stuff every possible module into one bundle.
4. A bundle should be useful with minimal editing.

## Recommended Bundles

- `rapid_content_bundle`
- `research_synthesis_bundle`
- `prompt_system_bundle`
- `launch_war_room_bundle`
- `offer_design_bundle`
