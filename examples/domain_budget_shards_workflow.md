---
example: domain_budget_shards_workflow
version: 1.0
purpose: demonstrate domain packs, credit budgets, and shard memory working together
---

# Example Workflow: Domain + Budget + Shards

## Use Case

Objective:

Design a reusable prompt system and launch messaging for a SaaS research assistant without wasting cycles and while preserving reusable memory across revisions.

## Runtime

Mode: `ship`

Budget tier selected: `elite`

Mounted packs:

- `saas_gtm_pack`
- `prompt_architecture_pack`

## Flow

1. `prompt_compiler`
   Produces the execution spec.

2. `domain_router`
   Mounts the SaaS GTM and prompt architecture packs because the workflow mixes reusable prompt design with GTM messaging.

3. `budget_governor`
   Allocates elite credits, reserves recovery budget, and approves:
   - prompt compilation
   - planning
   - production
   - reflection
   - epistemic audit
   - red-team
   - anti-bullshit cleanup
   - scenario simulation

4. `shard_curator`
   Creates:
   - goal shard
   - constraint shard
   - domain shard
   - budget shard

5. `context_manager`
   Refreshes hot state from only the relevant shards.

6. `decision_engine`
   Selects the best system architecture.

7. `task_decomposer`
   Splits the mixed objective into two artifact branches:
   - reusable prompt system
   - launch messaging layer

8. `execution_agent` and `viral_content_agent`
   Produce branch-specific artifacts.

9. `reflection_agent`
   Scores both artifacts.

10. `epistemic_auditor`
    Deletes unsupported promise language and softens weak inference.

11. `adversarial_red_team`
    Finds one critical injection vulnerability in the prompt branch and one major ambiguity in the messaging branch.

12. `shard_curator`
    Writes both failures into failure shards.

13. `budget_governor`
    Approves one more revision cycle because expected gain is high and recovery reserve remains intact.

14. Revised production pass
    Applies only the hardening brief, not a full rewrite.

15. `scenario_simulator`
    Confirms likely-case resilience.

16. Release
    Artifact shards are marked accepted, and deprecated drafts are archived.

## What This Adds

- domain-native behavior without forking the whole system
- spend control instead of infinite loops
- reusable memory slices instead of one bloated memory blob
