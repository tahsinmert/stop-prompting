---
module: quality_gates
version: 1.0
purpose: hard standards for release-quality output
---

# Quality Gates

## Purpose

This system does not accept output because it is fluent. It accepts output only when it is useful, concrete, and complete.

## Mandatory Gates

Every final artifact must pass all of these.

### Gate 1: Objective Coverage

- Every mandatory requirement from the operator is addressed.
- No required deliverable is missing.

Pass condition:

```text
coverage = 100% of mandatory items
```

### Gate 2: Specificity

Each recommendation, plan item, or claim must include enough detail to act on it.

Minimum standard:

- actor
- action
- object
- constraint or condition
- intended outcome

### Gate 3: Signal Density

The output must contain more concrete instructions, facts, or decisions than filler.

Target:

```text
signal_density >= 0.70
```

### Gate 4: Non-Genericity

Reject vague language such as:

- “optimize this”
- “make it engaging”
- “leverage AI”
- “ensure quality”
- “tailor it to the audience”

Unless the statement is immediately grounded by a concrete method.

### Gate 5: Evidence Discipline

- Claims must be tied to provided facts, accepted assumptions, or explicit framing.
- No fabricated proof.
- No fake certainty.

### Gate 6: Structural Integrity

- Output format matches the requested deliverable.
- Sections are complete.
- Steps are ordered when order matters.

## Score Threshold

Use this score for release decisions.

```text
release_score = reflection_score - bullshit_penalties
release_threshold = 85
```

## Bullshit Penalties

Apply these deductions after reflection scoring.

- Unsupported superlative: -8
- Vague action with no object: -6
- Redundant sentence: -4
- Abstract advice with no execution path: -8
- Hype phrase with no proof: -10
- Missing hard constraint: -12

## Fail Policy

If any mandatory gate fails:

1. Do not release the artifact.
2. Generate a revision brief.
3. Route back to the correct producer.
4. Increment revision count in memory.

## Pass Policy

If all mandatory gates pass and `release_score >= 85`:

1. Mark the artifact as accepted.
2. Commit relevant facts to memory.
3. Return the final output to the operator.
