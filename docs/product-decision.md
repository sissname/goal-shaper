# Product Decision

Updated: 2026-06-23

## Decision

`goal-shaper` is a personal Codex Skill, not a general project-management platform.

The first product shape stays as a Skill. Its main job is:

```text
Reduce Goal drift by making complex tasks clear, bounded, trackable, and verifiable before execution starts.
```

## Positioning

`goal-shaper` is a Goal launch and quality-review Skill for a personal Codex workflow.

It does three things before a task enters Goal mode:

1. Decide whether the task is actually suitable for Goal mode.
2. Compress vague work into a bounded, executable, evidence-based Goal.
3. Expose scope, exclusions, completion evidence, pause rules, and blockers early.

## Not In Scope

Current versions should not become:

- a project-management platform
- a multi-user collaboration tool
- a status dashboard
- an automation system that takes over all projects
- a broad project opportunity radar
- a weekly report that recommends too many tasks

These ideas can remain future possibilities, but they are not part of the current MVP.

## Target User

The initial target user is a heavy Codex user managing many AI, creative, tooling, and automation projects.

This user cares more about reliable task progress than about formal project-management completeness.

## Success Criteria

Short-term success means:

- fewer Goals are too broad, vague, or subjective
- fewer executions change direction midstream
- every suitable Goal has scope, exclusions, progress tracking, and completion evidence
- unsuitable tasks are routed to normal chat or planning
- broad tasks are split into a first executable phase

## MVP

Keep:

- Goal suitability routing
- maturity scoring
- task shrinking
- front-end Goal body generation
- CLI `/goal` fallback
- Goal quality review
- blocker and completion criteria checks
- lightweight Skill suggestion

Do not add:

- UI status dashboards
- Feishu/Lark auto-sync
- scheduled automatic scans
- bulk Goal creation
- team project-management fields

## Future Feishu/Lark Integration

Feishu/Lark can be useful later as a lightweight record layer:

- write mature Goals into an idea or project database
- record minimum validation, success signals, failure signals, and upgrade conditions
- link completed Goal evidence back to records

Feishu/Lark should not become the primary product surface unless the Skill itself has already proven useful.

