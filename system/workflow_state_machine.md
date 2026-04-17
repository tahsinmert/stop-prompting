---
module: workflow_state_machine
version: 1.0
purpose: explicit runtime states and legal transitions
---

# Workflow State Machine

## Purpose

This module prevents the orchestrator from jumping randomly between agents.

## Runtime States

```yaml
states:
  - intake
  - compile
  - domain_mount
  - budgeting
  - shard_sync
  - context_refresh
  - decision
  - planning
  - production
  - reflection
  - epistemic_audit
  - red_team
  - signal_cleanup
  - simulation
  - release_check
  - recovery
  - done
  - blocked
```

## Legal Transitions

```yaml
transitions:
  intake: [compile, domain_mount, context_refresh]
  compile: [domain_mount, budgeting, context_refresh, blocked]
  domain_mount: [budgeting, shard_sync, context_refresh, blocked]
  budgeting: [shard_sync, context_refresh, blocked]
  shard_sync: [context_refresh, decision, planning, blocked]
  context_refresh: [decision, planning, production, blocked]
  decision: [planning, blocked]
  planning: [production, blocked]
  production: [reflection, blocked]
  reflection: [epistemic_audit, signal_cleanup, recovery]
  epistemic_audit: [red_team, signal_cleanup, recovery]
  red_team: [signal_cleanup, simulation, recovery]
  signal_cleanup: [simulation, release_check, recovery]
  simulation: [release_check, recovery]
  release_check: [done, production, planning, recovery, blocked]
  recovery: [decision, planning, production, blocked]
```

## Transition Rules

1. `compile` is optional but recommended for broad or premium requests.
2. `domain_mount` is recommended when specialized quality rules are needed.
3. `budgeting` is recommended before premium or loop-prone workflows.
4. `shard_sync` is recommended when memory is non-trivial or reusable across loops.
5. `epistemic_audit` is mandatory when factual or decision-heavy outputs are involved.
6. `red_team` is mandatory for prompts, strategies, persuasion assets, and policy-like outputs.
7. `simulation` is mandatory for plans that interact with real-world uncertainty.
8. `recovery` is required after repeated failure, contradiction, or loop exhaustion.

## State Exit Conditions

- Leave `reflection` only after a scored review exists.
- Leave `epistemic_audit` only after unsupported claims are either downgraded or removed.
- Leave `red_team` only after critical exploits are fixed or explicitly accepted.
- Leave `release_check` only if release score, truth integrity, and constraint coverage all pass.

## Minimal Release Gate

```text
done requires:
- release_score >= threshold
- unsupported_claims = 0
- critical_exploits = 0
- mandatory_items_missing = 0
```
