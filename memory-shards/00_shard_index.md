# Shard Index

This directory is the Markdown-native memory substrate for the Micro-Agent OS.

Recommended live structure:

```text
memory-shards/
├── 00_shard_index.md
├── templates
│   ├── artifact_shard.md
│   ├── budget_shard.md
│   ├── constraint_shard.md
│   ├── decision_shard.md
│   ├── domain_shard.md
│   ├── failure_shard.md
│   └── goal_shard.md
└── sessions
    └── <session_id>/
        ├── goal/
        ├── constraint/
        ├── decision/
        ├── artifact/
        ├── failure/
        ├── domain/
        └── budget/
```

## Active Principles

- small shards
- explicit owners
- append or archive over silent overwrite
- minimal shard loading per step
