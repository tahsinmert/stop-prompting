---
module: domain_pack_protocol
version: 1.0
purpose: define how domain packs extend the base agent OS
---

# Domain Pack Protocol

## Purpose

Domain packs let the same operating system behave like a specialist system without forking the core architecture.

Each pack injects:

- domain assumptions
- domain risks
- scoring overrides
- output schemas
- language bans
- evidence standards
- preferred routing patterns

## Pack Schema

```yaml
DOMAIN_PACK:
  pack_id: string
  domain: string
  use_when: []
  avoid_when: []
  mounted_layers:
    constraints: []
    risk_patterns: []
    scoring_overrides: {}
    output_contracts: []
    language_rules: []
    routing_bias: []
  required_agents: []
  optional_agents: []
  evidence_policy: {}
  release_policy: {}
```

## Mounting Rules

1. A pack does not replace the base system. It adds domain-specific control.
2. The orchestrator may mount more than one pack only if they do not conflict.
3. If two packs conflict on release policy, the stricter policy wins.
4. Pack constraints become hard constraints once mounted.
5. Pack scoring overrides apply only to relevant tasks.

## Pack Types

### Strategy Packs

Bias toward planning, tradeoffs, scenario testing, and decision quality.

### Content Packs

Bias toward hooks, audience fit, proof density, and distribution mechanics.

### Research Packs

Bias toward evidence integrity, synthesis clarity, and uncertainty handling.

### System Packs

Bias toward adversarial hardening, failure modes, and reusable structure.

## Pack Selection Order

1. Match the operator objective.
2. Match the primary artifact type.
3. Match the domain risk level.
4. Mount the smallest sufficient pack set.

## Example Mount

```yaml
mounted_packs:
  - pack_id: saas_gtm_pack
    reason: Deliverable is launch messaging for a SaaS product
  - pack_id: prompt_architecture_pack
    reason: Final artifact is a reusable prompt system
```
