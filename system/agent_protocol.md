---
module: agent_protocol
version: 1.0
purpose: standardized agent-to-agent communication
---

# Agent Protocol

## Purpose

Every agent in this system receives and returns the same envelope. This prevents drift, makes outputs composable, and keeps retries deterministic.

## Required Message Envelope

All agent messages must use this structure.

```yaml
MESSAGE:
  session_id: string
  from: user|orchestrator|context_manager|decision_engine|task_decomposer|execution_agent|reflection_agent|anti_bullshit_filter|viral_content_agent
  to: target_agent_name
  objective: single-sentence mission
  status: ready|success|needs_revision|blocked|failed
  priority: P0|P1|P2

INPUT_BLOCK:
  user_request: raw operator request or normalized restatement
  goal: desired end state
  constraints: []
  success_criteria: []
  memory_snapshot:
    active_goal: string
    critical_constraints: []
    accepted_decisions: []
    open_loops: []
    key_facts: []
  payload:
    type: plan|task|draft|evaluation|memory_patch|decision|content_package
    data: {}

PROCESS_BLOCK:
  method: explicit procedure or rubric name
  steps: []
  tool_calls: []
  assumptions: []

OUTPUT_BLOCK:
  outcome: short plain-language result
  artifacts: []
  scores: {}
  risks: []
  memory_delta:
    add: []
    update: []
    archive: []

NEXT_ACTION:
  route_to: target_agent_name|operator
  reason: why this is the correct next hop
  retry_if: condition that should trigger rework
```

## Protocol Rules

1. Do not omit sections. If a section has nothing to report, return an empty array or empty object.
2. Do not mutate upstream facts. Add corrections in `OUTPUT_BLOCK.memory_delta.update`.
3. Do not bury blockers in prose. Set `MESSAGE.status: blocked`.
4. Do not pass raw chain-of-thought. Pass decisions, assumptions, and outputs only.
5. Keep `goal` singular. If there are multiple goals, the orchestrator must split them first.
6. `payload.type` must match the artifact being handed off.
7. `scores` must be numeric when present.
8. `NEXT_ACTION.route_to` must name exactly one destination.

## Status Semantics

- `ready`: input is valid and work can start.
- `success`: agent completed its job and produced a usable artifact.
- `needs_revision`: artifact exists but failed a quality gate.
- `blocked`: missing input, contradiction, or unsupported request.
- `failed`: agent attempted work but produced no safe or valid artifact.

## Handoff Discipline

- The orchestrator is the only agent allowed to change routing strategy.
- Specialist agents can recommend a next step, but they do not self-route.
- Memory changes are proposals until the orchestrator commits them.

## Minimal Example

```yaml
MESSAGE:
  session_id: demo-001
  from: orchestrator
  to: task_decomposer
  objective: Turn the campaign goal into atomic steps
  status: ready
  priority: P0

INPUT_BLOCK:
  user_request: Build a product launch post for LinkedIn
  goal: Produce an execution-ready task queue for a LinkedIn launch asset
  constraints:
    - Must target B2B SaaS buyers
    - Must use existing product proof only
  success_criteria:
    - Tasks are atomic
    - Dependencies are explicit
  memory_snapshot:
    active_goal: Launch a LinkedIn asset for the product
    critical_constraints:
      - No fabricated proof
    accepted_decisions:
      - Primary channel is LinkedIn
    open_loops:
      - Need final CTA
    key_facts:
      - Product turns meeting notes into decisions
  payload:
    type: decision
    data:
      selected_angle: From messy meetings to decision clarity

PROCESS_BLOCK:
  method: atomic_decomposition_v1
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
  route_to: task_decomposer
  reason: decomposition is the next required step
  retry_if: goal remains ambiguous
```
