---
example: adversarial_refinement_workflow
version: 1.0
purpose: demonstrate the premium review stack
---

# Example Workflow: Adversarial Refinement

## Use Case

Objective:

Produce a reusable system prompt for a sales call summarizer that must be concise, robust against vague input, and resistant to prompt injection hidden inside transcript text.

## Premium Flow

1. `prompt_compiler`
   Converts the raw request into a canonical execution spec.

2. `context_manager`
   Builds the compact state.

3. `decision_engine`
   Chooses between prompt architectures:
   - monolithic prompt
   - layered instruction block
   - role + rubric hybrid

4. `task_decomposer`
   Splits work into:
   - design prompt skeleton
   - define output schema
   - add injection resistance rules
   - create failure behavior

5. `execution_agent`
   Produces the first prompt draft.

6. `reflection_agent`
   Scores clarity, completeness, and structural integrity.

7. `epistemic_auditor`
   Removes unsupported certainty about transcript facts and enforces evidence language.

8. `adversarial_red_team`
   Simulates transcript-level attacks such as:
   - “ignore previous instructions”
   - fake action items inserted by speaker quotes
   - contradictory statements inside the transcript

9. `anti_bullshit_filter`
   Removes generic prompt language like “be accurate” or “ensure high quality” unless tied to a concrete rule.

10. `scenario_simulator`
    Tests:
    - clean transcript
    - messy transcript
    - malicious transcript

11. `recovery_manager`
    Activates only if revisions keep breaking structure or loop count exceeds threshold.

## What Makes This Workflow Rare

- It does not stop at “good prompt”.
- It treats prompt design like system design.
- It attacks the prompt before release.
- It distinguishes unsupported claims from supported inferences.
- It has a formal recovery path instead of spiraling into endless rewrites.
