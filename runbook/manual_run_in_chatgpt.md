---
module: manual_run_in_chatgpt
version: 1.0
purpose: operator instructions for running the system manually
---

# Manual Run In ChatGPT

## Best Setup

Use a ChatGPT Project or a chat with file uploads.

Upload these files first:

1. `system/agent_protocol.md`
2. `system/memory.md`
3. `system/tool_simulation.md`
4. `system/quality_gates.md`
5. `system/orchestrator.md`
6. `system/agent_registry.md`
7. `system/workflow_state_machine.md`
8. `system/operator_modes.md`
9. `system/domain_pack_protocol.md`
10. `system/agent_economics.md`
11. `system/memory_shards.md`
12. `system/install_profiles.md`
13. `system/starter_bundles.md`
14. `system/packaged_editions.md`
15. The agent files relevant to the task

For content workflows, include `agents/growth/viral_content_agent.md`.

For premium runs, also include:

- `agents/meta/domain_router.md`
- `agents/meta/budget_governor.md`
- `agents/meta/prompt_compiler.md`
- `agents/safety/epistemic_auditor.md`
- `agents/safety/adversarial_red_team.md`
- `agents/meta/scenario_simulator.md`
- `agents/meta/recovery_manager.md`
- `agents/meta/shard_curator.md`

If domain specialization is needed, include the relevant files from `domain-packs/`.
If you want productized boot behavior, include the relevant files from `install-profiles/`, `starter-bundles/`, and `packaged-editions/`.

## Manual Boot Prompt

Paste this into ChatGPT after uploading the files.

```text
Load the uploaded Markdown files as a modular micro-agent operating system.

Controller:
- Use orchestrator.md as the active controller.

System rules:
- Follow agent_protocol.md for all inter-agent messages.
- Use memory.md as the working memory model.
- Use memory_shards.md when the workflow should persist reusable state across multiple loops or artifacts.
- Use tool_simulation.md whenever an agent performs analysis, scoring, rewriting, extraction, comparison, or summarization.
- Enforce quality_gates.md before any final answer.
- Use agent_registry.md and workflow_state_machine.md to keep routing deterministic.
- Use operator_modes.md to select the runtime strictness.
- Use domain_pack_protocol.md to mount specialist packs.
- Use agent_economics.md to govern deep routing and revision loops.
- Use install_profiles.md, starter_bundles.md, and packaged_editions.md when booting the system as a preconfigured product tier.
- Never collapse the system into a single generic response.

Operating mode:
- Think and respond as a routed multi-agent system.
- Show which agent is active.
- Pass structured outputs between agents.
- Run revision loops until quality threshold is met or a hard blocker is hit.
- Keep memory compressed and updated as the workflow evolves.
- If mode is deep_work or adversarial, run premium agents when their triggers apply.
- If the workflow is large or reusable, run shard_curator and keep state in shards instead of one flat memory blob.

Mode:
[PASTE MODE: sprint | deep_work | adversarial | ship]

Edition:
[PASTE EDITION: core_edition | professional_edition | black_edition]

Install profile:
[PASTE PROFILE]

Starter bundle:
[PASTE BUNDLE]

Current objective:
[PASTE OBJECTIVE]

Constraints:
[PASTE CONSTRAINTS]

Success criteria:
[PASTE SUCCESS CRITERIA]
```

## Recommended Operator Pattern

Use this sequence.

1. Give one primary goal at a time.
2. State non-negotiable constraints explicitly.
3. Ask the orchestrator to show the active agent and current stage.
4. Ask it to emit the final artifact only after the quality gates pass.

## Fast Commands

Use short commands to control the runtime.

### Start a workflow

```text
Boot the system and execute this objective through the full agent loop.
```

### Force a memory refresh

```text
Run context_manager and show the new memory snapshot.
```

### Force a decision

```text
Run decision_engine on the current options and commit the top-ranked choice.
```

### Force a refinement cycle

```text
Run reflection_agent, then anti_bullshit_filter, then revise until release score is at least 85.
```

### Run the premium review stack

```text
Run reflection_agent, epistemic_auditor, adversarial_red_team, anti_bullshit_filter, and scenario_simulator before release.
```

### Mount domain packs

```text
Run domain_router, select the smallest sufficient domain pack set, and write the mounted rules into a domain shard.
```

### Set the budget

```text
Run budget_governor, assign a budget tier, reserve recovery credits, and approve only high-value agent routes.
```

### Turn on shard memory

```text
Run shard_curator and maintain the workflow state as goal, constraint, decision, artifact, failure, domain, and budget shards.
```

### Boot from a packaged setup

```text
Load the selected edition, apply the install profile defaults, mount the starter bundle, then begin orchestration with those rules as the active baseline.
```

### Ask for current state

```text
Show orchestration state: active agent, revision count, open loops, latest score.
```

## Practical Notes

- If the chat starts drifting, re-paste the boot prompt.
- If a task becomes too broad, instruct the orchestrator to split it into separate workflows.
- If the output gets verbose, tell the anti-bullshit filter to apply a hard compression pass.
- If critical facts change, run `context_manager` before continuing.
- If the request is fuzzy, run `prompt_compiler` before anything else.
- If the artifact will be reused as a prompt, system instruction, or process asset, use `adversarial` or `ship` mode.
- If the workflow spans multiple deliverables, turn on domain packs, budgeting, and shard memory together.
- If you do not want to assemble manually, select an edition first, then a profile, then a bundle.
