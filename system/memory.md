---
module: memory
version: 1.0
purpose: compressed working memory and state management
---

# Memory

## Role

Store the minimum high-value context required to keep the system coherent across multiple turns and loops.

Memory stores decisions, constraints, facts, and open loops. It does not store transcript noise.

## Memory State Schema

```yaml
MEMORY_STATE:
  session_identity:
    mission: string
    operator: string
    domain: string

  hot_context:
    active_goal: string
    current_stage: discovery|decision|planning|execution|reflection|finalization
    critical_constraints: []
    accepted_decisions: []
    open_loops: []
    key_facts: []

  warm_context:
    subgoals: []
    rejected_options: []
    assumptions: []
    risks: []
    evidence: []
    artifacts_created: []

  cold_archive:
    completed_tasks: []
    deprecated_context: []
    old_versions: []

  quality_history:
    latest_score: 0
    failed_gates: []
    revision_count: 0
```

## Compression Policy

Use three tiers.

1. `hot_context`
   Keep only the facts required for the next 1-3 steps.

2. `warm_context`
   Keep supporting facts, rationale, and risk notes that may matter later.

3. `cold_archive`
   Move completed or stale context here. Do not surface it unless reactivated.

## Update Algorithm

Run this sequence every time an agent proposes a `memory_delta`.

1. Normalize
   Convert freeform notes into short factual statements.

2. Deduplicate
   Merge duplicate facts, decisions, and constraints.

3. Prioritize
   Score items using:

   ```text
   priority_score = criticality(0-5) + dependency_value(0-3) + recency(0-3) + decision_impact(0-4)
   ```

4. Compress
   Convert long reasoning into short state entries.

5. Promote or archive
   Move high-score items to `hot_context`. Move stale items to `cold_archive`.

6. Trim
   Keep the active memory snapshot under 250 tokens when possible.

## What Must Be Stored

- The current objective
- Non-negotiable constraints
- Accepted decisions
- Unresolved blockers
- Facts that downstream agents must not violate
- Final outputs worth reusing
- Quality failures that keep recurring

## What Must Not Be Stored

- Full transcripts
- Repeated wording variants
- Exploratory dead ends with no future value
- Unsupported guesses presented as facts
- Long explanations when a short fact will do

## Memory Write Rules

1. Store conclusions, not hidden reasoning.
2. Store numbers, names, deadlines, and commitments exactly.
3. If a fact is uncertain, label it as an assumption.
4. If two items conflict, keep both until the orchestrator resolves the conflict.
5. Every archived item must be reversible. Nothing is destroyed, only deprioritized.

## Memory Snapshot Template

Use this when an agent needs memory in a compact form.

```yaml
MEMORY_SNAPSHOT:
  active_goal: ""
  critical_constraints: []
  accepted_decisions: []
  open_loops: []
  key_facts: []
```

## Dynamic Update Example

```yaml
memory_delta:
  add:
    - "Primary channel is LinkedIn"
    - "Target audience is product leaders at B2B SaaS companies"
  update:
    - from: "CTA undecided"
      to: "CTA is invite to join waitlist"
  archive:
    - "Initial angle focused on feature list"
```
