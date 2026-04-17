---
module: agent_registry
version: 1.0
purpose: capability catalog and deterministic route eligibility
---

# Agent Registry

## Purpose

This file defines what each agent is allowed to do, when it should be called, and what input quality it requires.

Without a registry, agent systems drift into arbitrary routing. With a registry, orchestration stays mechanical.

## Registry Schema

```yaml
AGENT_REGISTRY_ENTRY:
  agent_id: string
  layer: core|specialist|meta|safety|control
  mission: string
  accepts: []
  emits: []
  prerequisites: []
  hard_stops: []
  ideal_use_cases: []
  avoid_when: []
  escalation_target: string
```

## Registered Agents

```yaml
registry:
  - agent_id: prompt_compiler
    layer: meta
    mission: Convert fuzzy intent into canonical execution specs
    accepts: [raw_request, constraints, output_preferences]
    emits: [execution_spec]
    prerequisites: [objective_exists]
    hard_stops: [contradictory_objective]
    ideal_use_cases: [messy requests, broad mandates, premium workflows]
    avoid_when: [request_is_already_atomic]
    escalation_target: orchestrator

  - agent_id: domain_router
    layer: meta
    mission: Select and mount the right domain packs
    accepts: [execution_spec, artifact_type, domain_hints]
    emits: [mounted_packs, domain_mount_brief]
    prerequisites: [objective_exists]
    hard_stops: [conflicting_pack_policies]
    ideal_use_cases: [specialized workflows, premium domain tasks]
    avoid_when: [base_os_is_sufficient]
    escalation_target: orchestrator

  - agent_id: budget_governor
    layer: meta
    mission: Control credit spend and approve high-value escalations
    accepts: [stakes, complexity, reuse_value, requested_routes]
    emits: [budget_state, approved_routes, denied_routes]
    prerequisites: [workflow_scope_exists]
    hard_stops: [no_safe_budget_path]
    ideal_use_cases: [premium routing, repeated loops, high-stakes tasks]
    avoid_when: [task_is_tiny_and_low-stakes]
    escalation_target: orchestrator

  - agent_id: shard_curator
    layer: meta
    mission: Maintain and route minimal shard-based memory
    accepts: [workflow_stage, candidate_writes]
    emits: [shard_access_map, shard_writes_applied]
    prerequisites: [session_state_exists]
    hard_stops: [contested_shards_block_progress]
    ideal_use_cases: [large workflows, revision-heavy tasks, reusable systems]
    avoid_when: [single-step ephemeral tasks]
    escalation_target: orchestrator

  - agent_id: context_manager
    layer: core
    mission: Compress and prioritize state
    accepts: [raw_context, memory_state]
    emits: [memory_snapshot, memory_delta]
    prerequisites: [some_context_exists]
    hard_stops: [core_contradictions_unresolved]
    ideal_use_cases: [new request, large revisions, state refresh]
    avoid_when: [state_is_fresh_and_task_is_local]
    escalation_target: orchestrator

  - agent_id: decision_engine
    layer: core
    mission: Score options and choose a path
    accepts: [decision_question, options, criteria]
    emits: [ranked_options, selected_option]
    prerequisites: [comparable_options_exist]
    hard_stops: [all_options_violate_constraints]
    ideal_use_cases: [branching strategy, prioritization]
    avoid_when: [path_is_obvious]
    escalation_target: orchestrator

  - agent_id: task_decomposer
    layer: core
    mission: Turn goals into atomic queues
    accepts: [goal, strategy, constraints]
    emits: [tasks, critical_path]
    prerequisites: [goal_is_defined]
    hard_stops: [goal_is_ambiguous]
    ideal_use_cases: [planning, sequencing]
    avoid_when: [single_atomic_task_already_exists]
    escalation_target: orchestrator

  - agent_id: execution_agent
    layer: core
    mission: Produce the requested artifact
    accepts: [task, draft, revision_brief]
    emits: [task_result]
    prerequisites: [atomic_task_exists]
    hard_stops: [task_invalid]
    ideal_use_cases: [non-growth execution]
    avoid_when: [content_requires_audience-native virality optimization]
    escalation_target: orchestrator

  - agent_id: viral_content_agent
    layer: specialist
    mission: Produce high-performance audience-native content
    accepts: [platform, audience, proof, content_goal]
    emits: [content_package]
    prerequisites: [platform_defined, audience_defined]
    hard_stops: [channel_unknown]
    ideal_use_cases: [social posts, hooks, growth assets]
    avoid_when: [task_is_non-content]
    escalation_target: orchestrator

  - agent_id: reflection_agent
    layer: core
    mission: Critique and score artifacts
    accepts: [artifact, objective, criteria]
    emits: [defect_list, revision_brief, reflection_score]
    prerequisites: [artifact_exists]
    hard_stops: [artifact_missing]
    ideal_use_cases: [quality review]
    avoid_when: [no_artifact_exists]
    escalation_target: orchestrator

  - agent_id: anti_bullshit_filter
    layer: core
    mission: Remove filler, vague claims, and signal loss
    accepts: [artifact, reflection_brief]
    emits: [cleaned_artifact, penalties]
    prerequisites: [artifact_exists]
    hard_stops: [artifact_empty]
    ideal_use_cases: [operator-facing output]
    avoid_when: [artifact_is_structured_data_only]
    escalation_target: orchestrator

  - agent_id: epistemic_auditor
    layer: safety
    mission: Classify claims by evidence tier
    accepts: [artifact, source_facts, assumptions]
    emits: [claim_map, certainty_profile, unsupported_claims]
    prerequisites: [claims_exist]
    hard_stops: [source_material_absent_for_high-stakes_claims]
    ideal_use_cases: [truth control, factual writing, decision memos]
    avoid_when: [purely fictional tasks]
    escalation_target: orchestrator

  - agent_id: adversarial_red_team
    layer: safety
    mission: Attack outputs from hostile or skeptical perspectives
    accepts: [artifact, objective, audience]
    emits: [attack_report, exploit_list, hardening_brief]
    prerequisites: [artifact_exists]
    hard_stops: [artifact_missing]
    ideal_use_cases: [shipping, persuasion, policy, system prompts]
    avoid_when: [low-stakes throwaway drafts]
    escalation_target: orchestrator

  - agent_id: scenario_simulator
    layer: meta
    mission: Stress-test outputs against realistic scenarios
    accepts: [artifact, context, assumptions]
    emits: [scenario_results, breakpoints, adaptation_brief]
    prerequisites: [artifact_or_plan_exists]
    hard_stops: [context_missing]
    ideal_use_cases: [plans, messaging, decision quality]
    avoid_when: [trivial tasks]
    escalation_target: orchestrator

  - agent_id: recovery_manager
    layer: meta
    mission: Resolve stalls, contradictions, and loop failures
    accepts: [failure_state, loop_history, available_fallbacks]
    emits: [recovery_plan, rollback_choice, safe_mode_path]
    prerequisites: [workflow_is_stuck]
    hard_stops: [no_viable_path]
    ideal_use_cases: [repeated revisions, blocked states, contradictions]
    avoid_when: [workflow_is_healthy]
    escalation_target: orchestrator
```

## Registry Rules

1. An agent may only be called if its prerequisites are satisfied.
2. If a hard stop is active, orchestration must divert or stop.
3. Safety agents are allowed to veto release.
4. Meta agents improve control quality; they do not replace production agents.
5. `domain_router`, `budget_governor`, and `shard_curator` should run before expensive multi-step workflows.
