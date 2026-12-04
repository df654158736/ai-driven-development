# Project operating rules

For multi-stage development, major changes, or ongoing optimization, read [goal-driven-development](.agents/skills/goal-driven-development/SKILL.md) at kickoff and stage review. Ordinary small fixes and read-only consultation use only proportionate checks.

- Current authority: [Spec](docs/spec.md); current work and acceptance: [Checklist](docs/checklist.md); historical evidence: [archive index](docs/archive/README.md). Read only relevant sections. Existing project rules and user decisions retain precedence.
- Choose work by user value and actual baseline; preserve scope, permissions, and acceptance criteria. No unauthorized commits, pushes, deployments, data access or deletion.
- At meaningful stage closure, update actual checklist state and affected rechecks, keep historical evidence, consolidate tasks without removing acceptance IDs, archive redundant details only if recoverable, and verify unresolved obligations and links. Do not generate empty records.
- For consequential changes request independent review of design and actual delivery evidence, including net user benefit and regressions. Review or a hook receipt is not a business acceptance result.
- If the optional project hook is installed and trusted, register an independently meaningful stage with `python3 .codex/hooks/stage.py begin`; after performing closure run `python3 .codex/hooks/stage.py seal`. Otherwise do closure manually. Never block routine questions or interrupt unrelated work.
