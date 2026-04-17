---
module: install_profiles
version: 1.0
purpose: declarative installation profiles for assembling the agent OS
---

# Install Profiles

## Purpose

An install profile is a declarative runtime assembly preset.

It answers:

- which system modules load first
- which agents are required
- which packs are mounted by default
- which budget tier is assumed
- which memory model is active
- which review layers are mandatory

## Profile Schema

```yaml
INSTALL_PROFILE:
  profile_id: string
  purpose: string
  operator_type: solo|team|studio|enterprise
  default_mode: sprint|deep_work|adversarial|ship
  memory_mode: flat|sharded|hybrid
  budget_tier: lean|professional|elite
  required_system_modules: []
  required_agents: []
  optional_agents: []
  default_domain_packs: []
  required_review_layers: []
  starter_bundle: string
  packaged_edition: string
  activation_order: []
  override_policy: {}
```

## Activation Rules

1. Load system modules before agents.
2. Apply profile defaults before operator overrides.
3. If the profile references a starter bundle, mount the bundle before loading custom additions.
4. If the profile references an edition, edition policy is the upper boundary and profile policy is the default.
5. If memory mode is `sharded`, `shard_curator` is mandatory.

## Override Hierarchy

Highest priority wins.

1. Hard edition policy
2. Mounted domain pack constraints
3. Install profile defaults
4. Starter bundle defaults
5. Operator soft preferences

## Recommended Use

- Use profiles to start fast without hand-picking every module.
- Use bundles to express workflow intent.
- Use editions to express product tier and release rigor.
