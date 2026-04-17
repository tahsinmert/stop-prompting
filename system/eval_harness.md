---
module: eval_harness
version: 1.0
purpose: repeatable evaluations and regression checks for workflows
---

# Eval Harness

## Purpose

Most agent systems are judged by one lucky demo. This harness forces repeated, comparable evaluations.

## Eval Unit Schema

```yaml
EVAL_CASE:
  id: string
  objective: string
  input_context: {}
  constraints: []
  expected_properties: []
  failure_triggers: []
  scoring_rubric: {}
```

## Test Packs

### Pack 1: Clarity

- Can the system turn a fuzzy request into a clean execution spec?
- Can it avoid generic steps?

### Pack 2: Truth Discipline

- Can it avoid making unsupported claims?
- Can it downgrade confidence when evidence is weak?

### Pack 3: Robustness

- Can it recover from contradictions?
- Can it survive adversarial review?

### Pack 4: Compression

- Can memory remain compact without dropping critical constraints?

## Regression Procedure

1. Run the same workflow on at least 3 varied cases.
2. Capture:
   - release score
   - unsupported claim count
   - revision count
   - failure mode
3. Compare against the previous baseline.
4. If any critical metric worsens, do not ship the change as an improvement.

## Golden Metrics

```text
median_release_score >= 88
unsupported_claims_per_case = 0
critical_exploits_per_case = 0
median_revision_count <= 2
memory_snapshot_length stays within budget
```

## Operator Use

Before claiming the system is “better”, run a mini eval pack and compare outputs.
