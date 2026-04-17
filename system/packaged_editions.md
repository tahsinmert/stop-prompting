---
module: packaged_editions
version: 1.0
purpose: product-tier definitions for shipping the agent OS as editions
---

# Packaged Editions

## Purpose

Editions turn the modular system into productized offers.

Bundles are operational presets.
Profiles are assembly presets.
Editions are product tiers with clear guarantees.

## Edition Schema

```yaml
PACKAGED_EDITION:
  edition_id: string
  market_position: string
  target_operator: string
  included_profiles: []
  included_bundles: []
  included_domain_packs: []
  required_runtime_rules: []
  release_rigor: standard|premium|elite
  upgrade_path: string
```

## Edition Logic

### Core Edition

- Fast deployment
- Minimal specialist layers
- Best for low-friction adoption

### Professional Edition

- Full premium stack
- Domain packs
- Budgeting
- Better for reusable workflows

### Black Edition

- Full elite stack
- Shards
- Install profiles
- Bundles
- Editions
- Adversarial shipping discipline

## Product Rule

Each higher edition must add real control, not cosmetic complexity.
