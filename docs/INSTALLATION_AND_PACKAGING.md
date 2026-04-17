# Installation and Packaging

## Purpose

This document explains how the repository assembles into runnable configurations.

## Assembly Model

The repository uses five compositional units:

1. edition
2. install profile
3. starter bundle
4. domain pack
5. runtime mode

## Resolution Order

The activation order is intentional.

1. Edition
   Establishes maximum rigor and mandatory control boundaries.

2. Install profile
   Establishes operator-oriented defaults such as memory mode and budget tier.

3. Starter bundle
   Establishes workflow-shaped module loadout.

4. Domain pack
   Establishes specialist constraints and scoring overrides.

5. Runtime mode
   Establishes how strict the active run should be in practice.

## Override Model

Highest-priority policy wins:

1. hard edition policy
2. mounted domain pack constraints
3. install profile defaults
4. starter bundle defaults
5. operator soft preference

## Example Assembly

For a reusable prompt-system project:

- edition: `black_edition`
- profile: `prompt_ops_profile`
- bundle: `prompt_system_bundle`
- domain pack: `prompt_architecture_pack`
- mode: `ship`

Expected result:

- elite budget tier
- shard memory active
- adversarial review mandatory
- truth control mandatory where factual claims exist
- release only after exploit resistance passes

## Why Packaging Exists

Without packaging, advanced repositories are difficult to boot correctly.

Packaging exists to:

- reduce setup ambiguity
- encode sane defaults
- preserve rigor across use cases
- make the same architecture operable by different operator types

## Anti-Sprawl Rule

New profiles, bundles, or editions should be added only when they create real operational separation.

Differences must be substantive in at least one of these:

- target operator
- memory strategy
- budget posture
- review rigor
- workflow shape
