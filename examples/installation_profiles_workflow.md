---
example: installation_profiles_workflow
version: 1.0
purpose: demonstrate profile + bundle + edition assembly
---

# Example Workflow: Installation Profiles

## Use Case

An operator wants a reusable prompt-system environment for a small team shipping internal AI workflows.

## Selection

- Edition: `black_edition`
- Profile: `prompt_ops_profile`
- Bundle: `prompt_system_bundle`
- Default pack: `prompt_architecture_pack`

## Activation Path

1. Load `black_edition` rules.
2. Apply `prompt_ops_profile` defaults.
3. Mount `prompt_system_bundle`.
4. Start `sharded` memory mode.
5. Set `elite` budget tier.
6. Run the prompt architecture pack.
7. Execute with full review and adversarial shipping rules.

## Result

The operator does not hand-assemble the system.

They select a product tier, an install profile, and a bundle. The OS boots into a coherent configuration with clear defaults and hard guarantees.
