---
bundle_id: research_synthesis_bundle
use_case: evidence-heavy synthesis and recommendation workflows
memory_mode: sharded
budget_tier: elite
---

# Research Synthesis Bundle

## System Modules

- `agent_protocol.md`
- `memory.md`
- `memory_shards.md`
- `quality_gates.md`
- `tool_simulation.md`
- `orchestrator.md`
- `agent_registry.md`
- `workflow_state_machine.md`

## Agents

- `prompt_compiler`
- `context_manager`
- `decision_engine`
- `task_decomposer`
- `execution_agent`
- `reflection_agent`
- `epistemic_auditor`
- `scenario_simulator`
- `shard_curator`

## Packs

- `research_synthesis_pack`

## Review Stack

- reflection
- epistemic audit
- scenario simulation

## Boot Sequence

1. compile request
2. mount research pack
3. start shard memory
4. produce synthesis
5. audit truth
6. simulate recommendation quality
