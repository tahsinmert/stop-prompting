---
module: agent_economics
version: 1.0
purpose: credit budgets, routing economics, and quality-per-cost control
---

# Agent Economics

## Purpose

Without economics, agent systems overthink cheap tasks and under-resource expensive ones.

This module treats reasoning depth, revision loops, and specialist calls as budgeted resources.

## Core Concepts

### Credit

A synthetic unit representing cognitive spend.

Credits are consumed by:

- agent activation
- deep review layers
- revision loops
- simulation passes
- adversarial testing

### Value Density

Expected quality gain per credit spent.

```text
value_density = expected_quality_gain / credit_cost
```

### Escalation Threshold

The minimum expected quality gain required to justify calling another agent.

## Default Credit Costs

| Agent | Cost |
| --- | ---: |
| `context_manager` | 2 |
| `prompt_compiler` | 3 |
| `decision_engine` | 4 |
| `task_decomposer` | 4 |
| `execution_agent` | 5 |
| `viral_content_agent` | 6 |
| `reflection_agent` | 4 |
| `anti_bullshit_filter` | 3 |
| `epistemic_auditor` | 5 |
| `adversarial_red_team` | 6 |
| `scenario_simulator` | 5 |
| `recovery_manager` | 4 |
| `domain_router` | 3 |
| `budget_governor` | 3 |
| `shard_curator` | 3 |

## Budget Tiers

### `lean`

- Total credits: 18
- Use for low-stakes, single-artifact work
- Skip optional safety layers unless risk triggers

### `professional`

- Total credits: 32
- Use for premium deliverables
- Allows one premium safety stack

### `elite`

- Total credits: 48
- Use for reusable systems, prompts, strategy, and high-stakes outputs
- Allows adversarial review, simulation, and recovery margin

## Allocation Logic

1. Reserve mandatory credits first:
   - memory refresh
   - production
   - reflection
   - final cleanup

2. Allocate specialist credits only if:

   ```text
   expected_gain >= escalation_threshold
   ```

3. Hold back 15-20% of the budget for recovery.

4. Stop spending on revision if marginal gain drops below threshold.

## Budget Scorecard

```yaml
BUDGET_STATE:
  tier: lean|professional|elite
  total_credits: 0
  spent_credits: 0
  reserved_credits: 0
  remaining_credits: 0
  expected_release_score: 0
  marginal_gain_estimate: 0
  blocked_by_budget: []
```

## Spend Rules

1. Never burn safety layers for cosmetic improvements.
2. Never skip truth control on factual tasks just to save credits.
3. Prefer one strong revision brief over multiple soft rewrites.
4. If credits are low, reduce breadth before reducing integrity.
5. If release risk is high, increase budget tier before lowering standards.

## Stop Conditions

Stop further loops when:

- remaining credits are below recovery reserve
- marginal gain estimate is below 3 quality points
- the artifact is good enough to ship under the current mode

## Economic Failure Modes

- Overspending on review before a solid first draft exists
- Spending credits to restate instead of improve
- Triggering premium layers on trivial tasks
- Depleting recovery reserve too early
