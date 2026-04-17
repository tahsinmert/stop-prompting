---
module: operator_modes
version: 1.0
purpose: explicit runtime modes for different work styles
---

# Operator Modes

## Purpose

The same agent stack should not behave the same way in every context. Modes change routing strictness and review depth.

## Modes

### `sprint`

Use for fast output under moderate risk.

- Skip optional simulation
- One reflection pass
- No red-team unless requested

### `deep_work`

Use for premium deliverables.

- Run prompt compilation
- Run reflection
- Run epistemic audit if factual
- Run anti-bullshit cleanup
- Run simulation for plans

### `adversarial`

Use when failure is costly or attackable.

- Mandatory prompt compilation
- Mandatory epistemic audit
- Mandatory red-team
- Mandatory recovery path if critical exploit appears

### `ship`

Use right before release.

- Run full quality gates
- Run regression mindset
- Reject if any unresolved critical issue remains

## Default Recommendation

If the operator does not specify a mode:

- use `deep_work` for premium tasks
- use `adversarial` for prompts, systems, strategy, safety, and policy-like outputs
- use `sprint` only for low-stakes tasks
