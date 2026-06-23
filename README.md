# goal-shaper

`goal-shaper` is a Codex Skill for turning rough tasks into safer, bounded Codex Goal workflows.

Its core purpose is not to add project-management surface area. It helps reduce Goal drift by choosing the right entry point, shrinking broad work into a first executable phase, and adding completion evidence, stop conditions, pause rules, and resume-safe instructions.

## What It Helps With

- Decide whether a request belongs in normal chat, planning, front-end Goal mode, CLI `/goal`, phased Goals, Goal quality review, project scan, or Skill creation.
- Rewrite vague tasks into bounded, evidence-based Goal bodies.
- Add anti-drift guardrails such as stop conditions, loop guards, completion audits, and blocker reporting.
- Keep project scans focused on the few next Goals that are most likely to produce useful evidence.

## Install

Clone this repository into your Codex skills directory:

```bash
git clone https://github.com/sissname/goal-shaper.git ~/.codex/skills/goal-shaper
```

Restart Codex or start a new session if the skill list does not refresh automatically.

## Use

Example prompts:

```text
用 $goal-shaper 判断我的想法该用普通聊天、计划模式还是追求目标，并生成带验收、停止条件和防跑偏规则的下一步，先不要直接创建。
```

```text
用 $goal-shaper 质检这个 goal：帮我持续优化这个项目直到最好。
```

```text
用 $goal-shaper 把这个想法整理成前端追求目标：验证我的项目是否值得继续做。
```

## Validate

If you have the Codex `skill-creator` validation script available, run:

```bash
python3 ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py ~/.codex/skills/goal-shaper
```

Expected result:

```text
Skill is valid!
```

## Version

Current version: v0.5 "Goal Loop 防跑偏版"

See:

- `docs/v0.5-update-summary.md`
- `docs/product-decision.md`

