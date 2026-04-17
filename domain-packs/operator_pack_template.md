---
pack_id: custom_operator_pack_template
domain: template
type: template
---

# Operator Pack Template

## Purpose

Use this template to create a custom domain pack without altering the base OS.

## Fill This Structure

```yaml
DOMAIN_PACK:
  pack_id: your_pack_id
  domain: your_domain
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
