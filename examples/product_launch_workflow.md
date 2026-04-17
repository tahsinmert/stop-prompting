---
example: product_launch_workflow
version: 1.0
purpose: demonstrate an end-to-end multi-agent run
---

# Example Workflow: Product Launch Content

## Use Case

Objective:

Create a LinkedIn launch post for a B2B SaaS product called `Briefcase AI`.

Provided facts:

- Audience: Heads of Product at 20-200 person SaaS companies
- Product: turns messy meeting notes into decision records with owners and deadlines
- Known pain: teams lose decisions in docs and Slack
- Proof: beta users said standups got shorter
- CTA: join the waitlist
- Constraint: no hype, no fabricated metrics

Requested deliverables:

- 1 final LinkedIn post
- 3 alternate hooks
- 1 CTA line

## Step 1: Orchestrator Boot

```yaml
MESSAGE:
  session_id: launch-001
  from: user
  to: orchestrator
  objective: Create a launch-ready LinkedIn post package
  status: ready
  priority: P0

INPUT_BLOCK:
  user_request: Create a LinkedIn launch post for Briefcase AI using only the provided facts
  goal: Deliver a launch-ready LinkedIn content package
  constraints:
    - no hype
    - no fabricated metrics
    - audience is Heads of Product at 20-200 person SaaS companies
  success_criteria:
    - one final post
    - three alternate hooks
    - one CTA line
  memory_snapshot: {}
  payload:
    type: content_package
    data:
      platform: LinkedIn

PROCESS_BLOCK:
  method: orchestration_v1
  steps: []
  tool_calls: []
  assumptions: []

OUTPUT_BLOCK:
  outcome: ""
  artifacts: []
  scores: {}
  risks: []
  memory_delta:
    add: []
    update: []
    archive: []

NEXT_ACTION:
  route_to: context_manager
  reason: Memory must be initialized before routing
  retry_if: ""
```

## Step 2: Context Manager Refresh

```yaml
OUTPUT_BLOCK:
  outcome: Updated working memory snapshot prepared
  artifacts:
    - updated_memory_snapshot:
        active_goal: Create a LinkedIn launch post package for Briefcase AI
        critical_constraints:
          - No hype
          - No fabricated metrics
          - Use only provided facts
        accepted_decisions:
          - Primary channel is LinkedIn
        open_loops:
          - Select strongest content angle
        key_facts:
          - Product turns meeting notes into decision records with owners and deadlines
          - Teams lose decisions in docs and Slack
          - Beta users said standups got shorter
  scores:
    memory_density_score: 91
```

## Step 3: Decision Engine Selects The Angle

Options evaluated:

1. Feature-heavy announcement
2. Problem-solution narrative
3. Contrarian anti-meeting angle

```yaml
OUTPUT_BLOCK:
  outcome: Decision resolved
  artifacts:
    - ranked_options:
        - option: Problem-solution narrative
          score: 89
          why: Strongest fit for audience pain and available proof
        - option: Contrarian anti-meeting angle
          score: 78
          why: Strong hook but weaker proof support
        - option: Feature-heavy announcement
          score: 58
          why: Reads like product marketing and lacks tension
    - selected_option: Problem-solution narrative
    - kill_criteria:
        - If the draft becomes feature-led instead of pain-led, revise
        - If proof is stretched beyond the provided facts, reject
```

## Step 4: Task Decomposer Creates The Queue

```yaml
OUTPUT_BLOCK:
  artifacts:
    - plan_summary: Build a pain-led LinkedIn post anchored to one clear mechanism and one grounded proof point
    - tasks:
        - id: T1
          action: Define the tension map
          input:
            - audience
            - pain
            - mechanism
            - proof
          output: one tension map
          done_when: pain, desired outcome, friction, proof, and CTA are all explicit
          dependencies: []
          risk: weak hook
          owner: viral_content_agent
        - id: T2
          action: Draft the LinkedIn post
          input:
            - tension map
          output: one primary post draft
          done_when: first line creates tension and every claim is grounded
          dependencies:
            - T1
          risk: generic phrasing
          owner: viral_content_agent
        - id: T3
          action: Generate alternates and CTA
          input:
            - primary post draft
          output: three alternate hooks and one CTA line
          done_when: hooks are distinct and CTA is low-friction
          dependencies:
            - T2
          risk: repetitive hooks
          owner: viral_content_agent
```

## Step 5: Viral Content Agent Produces Draft

```yaml
OUTPUT_BLOCK:
  outcome: Content package prepared
  artifacts:
    - primary_asset: |
        Most product teams do not lose decisions in meetings.
        They lose them the hour after the meeting.

        One decision sits in a doc.
        Another gets buried in Slack.
        A third becomes "didn't we already agree on this?"

        Briefcase AI turns call notes into decision records with an owner and a deadline attached.

        Beta teams told us one thing first:
        standups got shorter because fewer decisions had to be recovered from memory.

        If your team is still treating notes like decisions, that is the gap.

        Join the waitlist.
    - alternate_hooks:
        - Product teams do not have a meeting problem. They have a decision recovery problem.
        - Most roadmap confusion starts after the meeting ends.
        - Notes are not decisions. That is why teams keep relitigating the same call.
    - test_variants:
        - Open with the Slack/doc contrast earlier
        - Cut the final explanatory line and end directly on the CTA
    - cta: Join the waitlist if your team wants decisions captured with owners and deadlines, not buried in notes.
  scores:
    top_angle_score: 87
```

## Step 6: Reflection Agent Critiques

```yaml
OUTPUT_BLOCK:
  outcome: Artifact evaluated
  artifacts:
    - review_summary: Strong mechanism and audience fit. Hook is solid but the middle section can be tighter.
    - defect_list:
        - severity: major
          issue: The phrase "that is the gap" is abstract and weaker than the rest of the post.
        - severity: minor
          issue: The line "one thing first" is filler and does not add proof.
    - revision_brief:
        - Replace the abstract closing observation with a sharper consequence for the audience
        - Remove filler around the proof line
  scores:
    reflection_score: 84
```

Result:

The artifact does not pass because the reflection score is below threshold.

## Step 7: Anti Bullshit Filter Cleans The Draft

```yaml
OUTPUT_BLOCK:
  outcome: Artifact cleaned and re-scored
  artifacts:
    - cleaned_artifact: |
        Most product teams do not lose decisions in meetings.
        They lose them the hour after the meeting.

        One decision sits in a doc.
        Another gets buried in Slack.
        A third comes back next week as a debate nobody remembers settling.

        Briefcase AI turns call notes into decision records with an owner and a deadline attached.

        Beta teams said standups got shorter because fewer decisions had to be reconstructed from memory.

        If decisions still disappear after the call ends, your team is paying for the same conversation twice.

        Join the waitlist.
    - removed_or_rewritten_items:
        - Removed filler phrase: "one thing first"
        - Replaced abstract line: "that is the gap"
  scores:
    signal_density: 0.89
    bullshit_penalties: 0
```

The filter improved sharpness, but the orchestrator still routes one more check because the original reflection score was below 88.

## Step 8: Revision Loop

The orchestrator sends the cleaned artifact plus the revision brief back to `viral_content_agent` for a targeted rewrite only.

```yaml
NEXT_ACTION:
  route_to: viral_content_agent
  reason: Apply the revision brief without changing the selected angle
  retry_if: hook weakens or proof is stretched
```

## Step 9: Final Pass

After the targeted revision, the output scores:

```yaml
OUTPUT_BLOCK:
  scores:
    reflection_score: 91
    release_score: 91
  risks: []
```

## Final Released Artifact

### Final LinkedIn Post

```text
Most product teams do not lose decisions in meetings.
They lose them the hour after the meeting.

One decision sits in a doc.
Another gets buried in Slack.
A third comes back next week as a debate nobody remembers settling.

Briefcase AI turns call notes into decision records with an owner and a deadline attached.

Beta teams said standups got shorter because fewer decisions had to be reconstructed from memory.

If decisions still disappear after the call ends, your team is paying for the same conversation twice.

Join the waitlist.
```

### Alternate Hooks

```text
1. Product teams do not have a meeting problem. They have a decision recovery problem.
2. Most roadmap confusion starts after the meeting ends.
3. Notes are not decisions. That is why teams keep relitigating the same call.
```

### CTA

```text
Join the waitlist if your team wants decisions captured with owners and deadlines instead of buried in notes.
```

## What This Example Proves

- The system routes by need, not by static sequence.
- The decision engine chooses the angle before generation.
- The reflection loop improves the draft with targeted revisions.
- The anti-bullshit filter strips weak language before release.
- Memory stays compact and useful throughout the workflow.
