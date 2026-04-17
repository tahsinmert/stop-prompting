# Contributing

## Scope

This repository is documentation-first. Contributions are expected to improve system quality, operational clarity, or packaging discipline.

Good contributions usually affect one or more of these:

- orchestration logic
- agent contracts
- runtime safety
- documentation precision
- product packaging
- repository operations

## Before You Contribute

1. Read [README.md](README.md).
2. Read [GOVERNANCE.md](GOVERNANCE.md).
3. Read [SECURITY.md](SECURITY.md) if your change touches safety, prompt hardening, or misuse resistance.
4. Check [CHANGELOG.md](CHANGELOG.md) and open issues to avoid duplicated work.

## Contribution Standards

- Keep additions modular.
- Preserve deterministic routing semantics.
- Do not weaken truth, safety, or release gates for convenience.
- Do not introduce vague language where a rule, schema, or threshold is possible.
- Prefer small, coherent pull requests over large mixed-scope bundles.

## Repository Conventions

### Markdown Quality

- Use ASCII unless the file already requires another character set.
- Prefer short, explicit section titles.
- Use tables only when comparison is clearer than prose.
- Keep schemas machine-readable and stable across revisions.

### Structural Rules

- New system capabilities belong under `system/`, `agents/`, `domain-packs/`, `install-profiles/`, `starter-bundles/`, or `packaged-editions/` as appropriate.
- Community-health and repository policy files stay at the repository root or in `.github/`.
- Runtime-generated state should not be committed under `memory-shards/sessions/`.

## Pull Request Checklist

- The change has one dominant purpose.
- Any new routing rule is reflected in the orchestrator and supporting documentation.
- Any new pack, bundle, or profile has a clear reason to exist.
- Any new policy file is consistent with existing governance and release language.
- The README and any directly impacted docs are updated.

## Licensing

By submitting a contribution, you agree that your contribution will be licensed under the Apache License, Version 2.0, unless explicitly agreed otherwise in writing by the maintainer.

## Maintainer Review

The final merge decision belongs to the project creator and primary maintainer, Tahsin Mert Mutlu.
