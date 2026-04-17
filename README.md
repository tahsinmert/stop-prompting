# stop-prompting

> Markdown-based micro-agent operating system for ChatGPT-style runtimes.  
> Created by Tahsin Mert Mutlu.

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![Repository Type](https://img.shields.io/badge/repository-documentation--native-black.svg)](#what-this-repository-is)
[![Edition](https://img.shields.io/badge/flagship-black_edition-critical.svg)](packaged-editions/black_edition.md)

`stop-prompting` is a documentation-first AI systems repository. It is designed to feel less like "a folder of prompts" and more like a modular operating system for agentic work inside ChatGPT-style environments.

This repository contains:

- a control plane
- a memory system
- deterministic agent contracts
- domain specialization layers
- credit-budget governance
- shard-based memory
- install profiles
- starter bundles
- packaged product editions

If you want a prompt pack, this repository is the wrong thing.  
If you want a portable, modular, documentation-native agent runtime, this repository is built for that.

## Table of Contents

- [What This Repository Is](#what-this-repository-is)
- [Design Thesis](#design-thesis)
- [System Layers](#system-layers)
- [Architecture](#architecture)
- [Boot Model](#boot-model)
- [Repository Topology](#repository-topology)
- [Getting Started](#getting-started)
- [Technical Inventory](#technical-inventory)
- [Packaging Model](#packaging-model)
- [Repository Operations](#repository-operations)
- [Authorship and Governance](#authorship-and-governance)
- [License](#license)

## What This Repository Is

This repository is a Markdown-based micro-agent operating system that uses structured documents as executable control surfaces.

Its core assumption is simple:

- most AI workflows fail because they are under-specified
- most prompt libraries fail because they are non-modular
- most agent systems fail because they cannot control routing, memory, cost, or release quality

This repository addresses those failures by separating the system into explicit layers:

- control
- state
- production
- critique
- truth control
- safety review
- recovery
- specialization
- packaging

## Design Thesis

The repository is built on these non-negotiable principles:

1. Prompts are not enough. Systems need contracts, routing, and memory.
2. Fluency is not quality. Outputs must pass structured gates.
3. Reuse requires packaging. A serious agent system must boot through editions, profiles, and bundles.
4. Safety is structural. Truth control, adversarial review, and failure handling must exist as first-class layers.
5. Cost matters. Premium routing should be justified through explicit credit economics.

## System Layers

| Layer | Responsibility | Primary Files |
| --- | --- | --- |
| Control plane | Routing, loop control, release gating | [`system/orchestrator.md`](system/orchestrator.md), [`system/workflow_state_machine.md`](system/workflow_state_machine.md), [`system/agent_registry.md`](system/agent_registry.md) |
| Protocol and state | Agent envelopes, memory, shard logic | [`system/agent_protocol.md`](system/agent_protocol.md), [`system/memory.md`](system/memory.md), [`system/memory_shards.md`](system/memory_shards.md) |
| Production agents | Planning and artifact creation | [`agents/core/`](agents/core), [`agents/growth/viral_content_agent.md`](agents/growth/viral_content_agent.md) |
| Premium review | Reflection, truth audit, red-team, simulation, recovery | [`agents/safety/`](agents/safety), [`agents/meta/`](agents/meta) |
| Specialization | Domain-native rules and routing bias | [`domain-packs/`](domain-packs) |
| Economics | Credit budgets and route approval | [`system/agent_economics.md`](system/agent_economics.md), [`agents/meta/budget_governor.md`](agents/meta/budget_governor.md) |
| Packaging | Install profiles, starter bundles, editions | [`install-profiles/`](install-profiles), [`starter-bundles/`](starter-bundles), [`packaged-editions/`](packaged-editions) |
| Repository health | License, governance, CI, support, issue templates | [`LICENSE`](LICENSE), [`SECURITY.md`](SECURITY.md), [`.github/`](.github) |

## Architecture

```mermaid
flowchart TD
    A["Operator Objective"] --> B["Prompt Compiler"]
    B --> C["Domain Router"]
    C --> D["Budget Governor"]
    D --> E["Shard Curator"]
    E --> F["Context Manager"]
    F --> G["Decision Engine"]
    G --> H["Task Decomposer"]
    H --> I["Execution Agent / Viral Content Agent"]
    I --> J["Reflection Agent"]
    J --> K["Epistemic Auditor"]
    K --> L["Adversarial Red Team"]
    L --> M["Anti Bullshit Filter"]
    M --> N["Scenario Simulator"]
    N --> O{"Release Gate"}
    O -- pass --> P["Shard Commit + Final Output"]
    O -- fail --> Q["Recovery Manager"]
    Q --> G
```

High-level runtime reference:

- architecture: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)
- packaging and activation order: [`docs/INSTALLATION_AND_PACKAGING.md`](docs/INSTALLATION_AND_PACKAGING.md)
- repository operations: [`docs/REPOSITORY_OPERATIONS.md`](docs/REPOSITORY_OPERATIONS.md)

## Boot Model

This repository is designed to boot from productized primitives rather than ad hoc file selection.

### Packaging Hierarchy

1. **Edition**
   Product tier and release rigor boundary.

2. **Install profile**
   Operator-centric default assembly preset.

3. **Starter bundle**
   Workflow-shaped module loadout.

4. **Domain pack**
   Specialist rule layer mounted when required.

5. **Mode**
   Runtime strictness and review depth.

### Why This Matters

This hierarchy prevents the most common failure mode in advanced prompt repositories: large capability counts with no deterministic activation path.

## Repository Topology

```text
.
├── agents/
│   ├── core/
│   ├── growth/
│   ├── meta/
│   └── safety/
├── system/
├── domain-packs/
├── install-profiles/
├── starter-bundles/
├── packaged-editions/
├── memory-shards/
├── examples/
├── docs/
├── runbook/
└── .github/
```

For the exact repository tree, inspect the repository root after clone.

## Getting Started

### Option 1: Read the Core Runtime

Start with:

1. [`system/agent_protocol.md`](system/agent_protocol.md)
2. [`system/memory.md`](system/memory.md)
3. [`system/tool_simulation.md`](system/tool_simulation.md)
4. [`system/quality_gates.md`](system/quality_gates.md)
5. [`system/orchestrator.md`](system/orchestrator.md)

### Option 2: Boot the Productized Runtime

Use this sequence:

1. Choose an edition from [`packaged-editions/`](packaged-editions)
2. Choose a matching profile from [`install-profiles/`](install-profiles)
3. Choose a starter bundle from [`starter-bundles/`](starter-bundles)
4. Mount any needed domain packs from [`domain-packs/`](domain-packs)
5. Run the boot flow in [`runbook/manual_run_in_chatgpt.md`](runbook/manual_run_in_chatgpt.md)

### Option 3: Use the Fast Selection Matrix

Use [`runbook/installation_matrix.md`](runbook/installation_matrix.md) if you want the shortest path from use case to working configuration.

## Technical Inventory

### Core Runtime

- [`system/orchestrator.md`](system/orchestrator.md)
- [`system/agent_protocol.md`](system/agent_protocol.md)
- [`system/memory.md`](system/memory.md)
- [`system/tool_simulation.md`](system/tool_simulation.md)
- [`system/quality_gates.md`](system/quality_gates.md)

### Control and Routing

- [`system/agent_registry.md`](system/agent_registry.md)
- [`system/workflow_state_machine.md`](system/workflow_state_machine.md)
- [`system/handoff_patterns.md`](system/handoff_patterns.md)
- [`system/operator_modes.md`](system/operator_modes.md)

### Premium and Elite Runtime Layers

- [`system/domain_pack_protocol.md`](system/domain_pack_protocol.md)
- [`system/agent_economics.md`](system/agent_economics.md)
- [`system/memory_shards.md`](system/memory_shards.md)
- [`system/domain_budget_shards_integration.md`](system/domain_budget_shards_integration.md)

### Product Layer

- [`system/install_profiles.md`](system/install_profiles.md)
- [`system/starter_bundles.md`](system/starter_bundles.md)
- [`system/packaged_editions.md`](system/packaged_editions.md)

### Core Agents

- [`agents/core/context_manager.md`](agents/core/context_manager.md)
- [`agents/core/decision_engine.md`](agents/core/decision_engine.md)
- [`agents/core/task_decomposer.md`](agents/core/task_decomposer.md)
- [`agents/core/execution_agent.md`](agents/core/execution_agent.md)
- [`agents/core/reflection_agent.md`](agents/core/reflection_agent.md)
- [`agents/core/anti_bullshit_filter.md`](agents/core/anti_bullshit_filter.md)

### Specialist, Meta, and Safety Agents

- [`agents/growth/viral_content_agent.md`](agents/growth/viral_content_agent.md)
- [`agents/meta/prompt_compiler.md`](agents/meta/prompt_compiler.md)
- [`agents/meta/domain_router.md`](agents/meta/domain_router.md)
- [`agents/meta/budget_governor.md`](agents/meta/budget_governor.md)
- [`agents/meta/shard_curator.md`](agents/meta/shard_curator.md)
- [`agents/meta/scenario_simulator.md`](agents/meta/scenario_simulator.md)
- [`agents/meta/recovery_manager.md`](agents/meta/recovery_manager.md)
- [`agents/safety/epistemic_auditor.md`](agents/safety/epistemic_auditor.md)
- [`agents/safety/adversarial_red_team.md`](agents/safety/adversarial_red_team.md)

### Examples

- [`examples/product_launch_workflow.md`](examples/product_launch_workflow.md)
- [`examples/adversarial_refinement_workflow.md`](examples/adversarial_refinement_workflow.md)
- [`examples/domain_budget_shards_workflow.md`](examples/domain_budget_shards_workflow.md)
- [`examples/installation_profiles_workflow.md`](examples/installation_profiles_workflow.md)

## Packaging Model

### Editions

- [`packaged-editions/core_edition.md`](packaged-editions/core_edition.md)
- [`packaged-editions/professional_edition.md`](packaged-editions/professional_edition.md)
- [`packaged-editions/black_edition.md`](packaged-editions/black_edition.md)

### Profiles

- [`install-profiles/solo_creator_profile.md`](install-profiles/solo_creator_profile.md)
- [`install-profiles/research_lab_profile.md`](install-profiles/research_lab_profile.md)
- [`install-profiles/prompt_ops_profile.md`](install-profiles/prompt_ops_profile.md)
- [`install-profiles/black_ops_profile.md`](install-profiles/black_ops_profile.md)

### Bundles

- [`starter-bundles/rapid_content_bundle.md`](starter-bundles/rapid_content_bundle.md)
- [`starter-bundles/research_synthesis_bundle.md`](starter-bundles/research_synthesis_bundle.md)
- [`starter-bundles/prompt_system_bundle.md`](starter-bundles/prompt_system_bundle.md)
- [`starter-bundles/launch_war_room_bundle.md`](starter-bundles/launch_war_room_bundle.md)
- [`starter-bundles/offer_design_bundle.md`](starter-bundles/offer_design_bundle.md)

### Domain Packs

- [`domain-packs/saas_gtm_pack.md`](domain-packs/saas_gtm_pack.md)
- [`domain-packs/prompt_architecture_pack.md`](domain-packs/prompt_architecture_pack.md)
- [`domain-packs/research_synthesis_pack.md`](domain-packs/research_synthesis_pack.md)
- [`domain-packs/offer_design_pack.md`](domain-packs/offer_design_pack.md)

## Repository Operations

This repository ships with community-health and repository-hygiene files so it can be operated as a serious GitHub project, not just uploaded as raw docs.

Included repository controls:

- [Apache-2.0 license](LICENSE)
- [notice file](NOTICE)
- [authors and authorship policy](AUTHORS.md)
- [contribution policy](CONTRIBUTING.md)
- [code of conduct](CODE_OF_CONDUCT.md)
- [security policy](SECURITY.md)
- [support policy](SUPPORT.md)
- [governance model](GOVERNANCE.md)
- [changelog](CHANGELOG.md)
- [roadmap](ROADMAP.md)
- [citation metadata](CITATION.cff)
- [issue templates and PR template](.github)
- [repo hygiene workflow](.github/workflows/repo-hygiene.yml)

## Authorship and Governance

This repository was created by Tahsin Mert Mutlu.

Project creator and primary maintainer:

- Tahsin Mert Mutlu

Repository governance details:

- [`GOVERNANCE.md`](GOVERNANCE.md)
- [`AUTHORS.md`](AUTHORS.md)

## License

This repository is licensed under the Apache License, Version 2.0.

See:

- [`LICENSE`](LICENSE)
- [`NOTICE`](NOTICE)
