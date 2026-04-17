---
module: handoff_patterns
version: 1.0
purpose: standardized payload patterns between agents
---

# Handoff Patterns

## Purpose

The protocol defines the envelope. This file defines common payload shapes so agents do not invent a new structure every time.

## Pattern: Execution Spec

Used after `prompt_compiler`.

```yaml
payload:
  type: execution_spec
  data:
    primary_goal: ""
    explicit_deliverables: []
    hidden_subgoals: []
    hard_constraints: []
    soft_preferences: []
    success_definition: []
    risk_flags: []
```

## Pattern: Revision Brief

```yaml
payload:
  type: revision_brief
  data:
    artifact_id: ""
    keep: []
    fix_now: []
    do_not_change: []
    rejection_reasons: []
```

## Pattern: Claim Map

```yaml
payload:
  type: claim_map
  data:
    claims:
      - text: ""
        tier: verified|supported_inference|weak_inference|unsupported
        evidence: []
        action: keep|soften|delete
```

## Pattern: Attack Report

```yaml
payload:
  type: attack_report
  data:
    attack_vectors:
      - vector: skeptical_reader|hostile_reviewer|misuse_case|edge_case
        exploit: ""
        severity: critical|major|minor
        fix: ""
```

## Pattern: Scenario Results

```yaml
payload:
  type: scenario_results
  data:
    scenarios:
      - name: best_case|likely_case|failure_case
        outcome: ""
        breakpoint: ""
        adaptation: ""
```
