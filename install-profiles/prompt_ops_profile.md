---
profile_id: prompt_ops_profile
purpose: prompt-system design, hardening, and release management
operator_type: studio
default_mode: ship
memory_mode: sharded
budget_tier: elite
starter_bundle: prompt_system_bundle
packaged_edition: black_edition
---

# Prompt Ops Profile

## Required System Modules

- `agent_protocol.md`
- `memory.md`
- `memory_shards.md`
- `quality_gates.md`
- `tool_simulation.md`
- `orchestrator.md`
- `agent_registry.md`
- `workflow_state_machine.md`
- `domain_pack_protocol.md`
- `agent_economics.md`
- `handoff_patterns.md`

## Required Agents

- `prompt_compiler`
- `context_manager`
- `decision_engine`
- `task_decomposer`
- `execution_agent`
- `reflection_agent`
- `anti_bullshit_filter`
- `epistemic_auditor`
- `adversarial_red_team`
- `scenario_simulator`
- `domain_router`
- `budget_governor`
- `shard_curator`
- `recovery_manager`

## Default Domain Packs

- `prompt_architecture_pack`

## Required Review Layers

- `reflection_agent`
- `epistemic_auditor`
- `adversarial_red_team`
- `anti_bullshit_filter`
- `scenario_simulator`

## Activation Order

1. Mount prompt-system bundle
2. Mount prompt architecture pack
3. Start sharded memory
4. Allocate elite credits with recovery reserve
5. Run full ship path
