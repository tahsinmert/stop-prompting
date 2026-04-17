# Architecture

## Purpose

This document explains the technical architecture of `stop-prompting` as a documentation-native agent operating system.

## Core Architectural Claim

The repository treats Markdown documents as runtime modules with explicit responsibilities, data contracts, and release behavior.

The system is therefore closer to a control-plane specification than to a normal prompt collection.

## Architectural Layers

### 1. Control Plane

Responsible for routing, lifecycle control, revision logic, release gating, and recovery.

Primary files:

- `system/orchestrator.md`
- `system/agent_registry.md`
- `system/workflow_state_machine.md`
- `system/operator_modes.md`

### 2. Protocol Plane

Responsible for stable inter-agent message structure and handoff compatibility.

Primary files:

- `system/agent_protocol.md`
- `system/handoff_patterns.md`

### 3. State Plane

Responsible for context compression, shard segmentation, archival, and working-memory discipline.

Primary files:

- `system/memory.md`
- `system/memory_shards.md`
- `memory-shards/`

### 4. Production Plane

Responsible for planning and artifact creation.

Primary files:

- `agents/core/task_decomposer.md`
- `agents/core/execution_agent.md`
- `agents/growth/viral_content_agent.md`

### 5. Review Plane

Responsible for critique, specificity enforcement, truth control, exploit resistance, and scenario stress-testing.

Primary files:

- `agents/core/reflection_agent.md`
- `agents/core/anti_bullshit_filter.md`
- `agents/safety/epistemic_auditor.md`
- `agents/safety/adversarial_red_team.md`
- `agents/meta/scenario_simulator.md`

### 6. Recovery Plane

Responsible for loop diagnosis and controlled re-entry into the runtime after stalls or contradictions.

Primary files:

- `agents/meta/recovery_manager.md`

### 7. Specialization Plane

Responsible for mounting domain-native constraints, risk patterns, and scoring overrides.

Primary files:

- `system/domain_pack_protocol.md`
- `agents/meta/domain_router.md`
- `domain-packs/`

### 8. Economics Plane

Responsible for cost-to-quality control through synthetic credit budgeting.

Primary files:

- `system/agent_economics.md`
- `agents/meta/budget_governor.md`

### 9. Product Packaging Plane

Responsible for edition-based distribution, install defaults, and workflow loadouts.

Primary files:

- `system/install_profiles.md`
- `system/starter_bundles.md`
- `system/packaged_editions.md`
- `install-profiles/`
- `starter-bundles/`
- `packaged-editions/`

## Runtime Lifecycle

Canonical lifecycle:

1. compile request
2. mount domain behavior if required
3. allocate budget
4. synchronize shard memory
5. refresh active context
6. choose path
7. decompose work
8. produce artifact
9. critique artifact
10. audit truth
11. red-team if reusable or attackable
12. clean low-signal language
13. simulate realistic failure
14. release or recover

## Determinism Mechanisms

The repository avoids loose agent behavior using:

- explicit schemas
- routing table semantics
- state-machine transitions
- hard review thresholds
- domain-mounted constraints
- credit-based escalation logic
- shard-scoped memory retrieval

## Why This Architecture Scales

This structure scales without collapsing into chaos because new capabilities enter through bounded extension points:

- new agent
- new domain pack
- new profile
- new bundle
- new edition

Each extension point has an existing control surface and does not require rewriting the entire runtime.
