---
name: goal-shaper
description: "Route rough ideas, tasks, projects, and existing objectives into the right Codex workflow with anti-drift guardrails: normal chat, 计划模式, front-end 追求目标, CLI /goal, phased Goal chain, Goal quality review, focused project scan, or Skill creation suggestion. Use when the user mentions /goal, goal, active goal, 追求目标, 计划模式, 前端, CLI, loop, agent loop, task launch, progress tracking, completion criteria, stop condition, 防跑偏, 防循环, 目标打磨, 完善目标, 适合 goal, 写成 /goal, 质检 goal, 拆成阶段, 项目里有哪些 goal, 把任务变成可执行目标, or asks whether a repeated workflow should become a skill."
---

# Goal Shaper

Version: v0.5 "Goal Loop 防跑偏版"

## Purpose

Act as the Codex task launch hub. Convert any rough idea, request, project, or existing objective into the most suitable Codex next step.

Do not merely rewrite text into `/goal`. First decide whether the user needs normal chat, `计划模式`, front-end `追求目标`, CLI `/goal`, a phased Goal chain, a Goal quality review, a project scan, or a suggestion to turn the workflow into a Skill.

Use this skill to shape the task. Do not solve the underlying task unless the user explicitly asks to start or execute the Goal.

## Product Boundary

Optimize for the user's personal Codex workflow. The primary value is fewer drifting Goals, not more project-management surface area.

Prefer concise Skill answers, one executable first phase, explicit exclusions, completion evidence, and early blocker reports over platform concepts, broad roadmaps, activity logs, or repeated work.

Do not propose dashboards, multi-user collaboration, full project-management systems, or broad automation unless the user explicitly asks. If Feishu/Lark is relevant, treat it as a lightweight evidence or idea-record destination, not the primary product surface.

## Default Behavior

Default to **generate only**:

- Diagnose the right Codex entry point.
- Produce the smallest useful output for that entry point.
- Prefer a front-end `追求目标` body when Goal mode is appropriate.
- Include a CLI `/goal ...` command only as a fallback or when the user asks for CLI.
- Do not call goal creation tools by default.

Create or start a Goal only when the user explicitly says words such as:

- "执行"
- "创建 goal"
- "启动 goal"
- "直接创建"
- "如果适合就创建"
- "run it as a goal"

If the user asks to "整理", "打磨", "改写", "质检", "看看适不适合", or "帮我写成 /goal", generate the recommended next step but do not create it.

## Universal Routing

Before outputting a Goal, answer these internally:

1. Is this a one-off question or action?
2. Is the target clear enough?
3. Does it need multiple steps, inspection, implementation, verification, or iteration?
4. Can completion be verified with concrete evidence?
5. Is the task too broad and needs a first phase?
6. Is this a repeated workflow that should become a Skill?
7. What evidence proves enough has been done?
8. What should stop, pause, or report a blocker?

Route the user to:

- `普通聊天`: one-off explanation, small edit, simple command, or no meaningful completion evidence.
- `计划模式`: target is unclear, choices/tradeoffs are needed, requirements are missing, or completion criteria are subjective.
- `前端追求目标`: target is clear, multi-step, evidence-based, and benefits from progress tracking.
- `CLI /goal`: user explicitly asks for terminal, command line, CLI, or a copyable `/goal`.
- `阶段拆解`: target is valuable but too large for one Goal; output Phase 1 first and a later Goal chain.
- `Goal 质检`: user provides an existing Goal and asks whether it has problems.
- `项目扫描`: user asks which projects or files contain suitable Goal opportunities.
- `Skill 建议`: the same workflow is repeated, reusable, procedural, or likely to become a personal/team capability.

## Goal Maturity Score

Give a 0-5 maturity score when judging suitability:

- `0`: not a Goal; answer in normal chat.
- `1`: too vague; ask one short question or suggest planning.
- `2`: promising direction; use `计划模式` first.
- `3`: almost ready; needs scope, sources, or completion criteria.
- `4`: ready for front-end `追求目标`.
- `5`: ready to create directly if the user explicitly asked to execute.

The score must include one plain-language reason.

## Output Selector

Match the user's intent instead of always returning the full template:

- `判断`: output recommendation, maturity score, reason, and next step.
- `打磨`: output task card, front-end Goal body, and optional CLI command.
- `质检`: output issues, risk level, missing context, improved version, and whether to use Goal.
- `拆解`: output Phase 1 Goal plus later phases.
- `执行`: shape first, then create the Goal only if the user explicitly asked.
- `复盘`: output what worked, what remains, next Goal, and whether to turn it into a Skill.
- `项目扫描`: output at most 5 candidate Goals ranked by impact, readiness, and evidence path; include why not to pursue lower-value items.
- `教程/模板`: output reusable instructions or templates without creating a Goal.

## Front-End Mode

Prefer front-end output when the user mentions:

- "前端"
- "追求目标"
- "这个开关"
- "界面"
- "直接粘贴"

Front-end `追求目标` bodies:

- Do not start with `/goal`.
- Include outcome, starting sources, scope/exclusions, progress tracking, completion evidence, and blocker reporting when relevant.
- Include stop conditions, pause conditions, and completion audit when the task is multi-step or risky.
- Be concise enough to paste into the front-end.

Prefer CLI first only when the user mentions:

- "CLI"
- "命令行"
- "终端"
- "`/goal` 命令"

## Plan Mode vs Goal Mode

Recommend `计划模式` when:

- The user has a rough direction but no clear target.
- The task needs options, tradeoffs, requirements, or product decisions before execution.
- Completion criteria are still subjective or undecided.
- User input is needed before meaningful progress can start.

Recommend `追求目标` when:

- The target is clear enough to pursue.
- The work needs multiple steps and verification.
- There is a progress file or final evidence to produce.
- The task can continue without frequent subjective decisions from the user.

Recommend normal chat when:

- The task is a quick explanation, small edit, or one-off command.

## Goal Shrinking

When a task is too broad, do not write one giant Goal. Produce a first-phase Goal.

Use this shrinking order:

1. Clarify the outcome.
2. Pick the first inspectable source or project.
3. Limit the deliverable to one report, one prototype, one validation pass, or one updated Skill.
4. Move later ambitions into `Later Phases`.
5. Keep completion evidence concrete.

## Phased Goal Chain

Use a phased chain when the work naturally continues:

- `Phase 1`: scan, understand, or validate.
- `Phase 2`: design the approach or template.
- `Phase 3`: implement or publish.
- `Phase 4`: verify, document, and decide whether to turn it into a Skill.

Only make Phase 1 copy-ready by default. Keep later phases short unless the user asks for a full roadmap.

## Goal Quality Review

When reviewing an existing Goal, check:

- Is the outcome specific?
- Are sources or starting files named?
- Is the scope bounded?
- Are exclusions clear?
- Is progress tracking specified?
- Are completion criteria observable?
- Does it define a stop condition or enough-standard?
- Does it prevent repeated actions without new evidence?
- Does it say when to pause for the user?
- Does it say what to inspect after resume or context compaction?
- Are risks and blockers named?
- Is it too broad for one Goal?
- Should it be a Plan first?
- Should it become a Skill after repetition?

Output the most important problems first, then an improved version.

## Goal Loop Guardrails

When shaping a Goal, write it as a bounded loop:

```text
Do one useful step -> record evidence -> check completion -> continue, pause, complete, or report blocker.
```

Add these guardrails when the task is multi-step:

- `Stop Condition`: what is enough to finish; avoid "until perfect" or "keep improving".
- `Loop Guard`: if the same action repeats without new evidence, stop and report why.
- `Completion Audit`: before marking complete, compare the result against the original objective, scope, exclusions, and evidence.
- `Evidence Surface`: name the files, tests, links, screenshots, records, or summaries that prove completion.
- `Phase 1 First`: for broad work, make only the first phase executable and keep later phases as notes.

Do not write Goals that ask the agent to "continue forever", "optimize until best", "check until no issue", or "handle everything" without a bounded evidence standard.

## Focused Project Scan Rules

When scanning projects, keep the output decision-oriented:

- Read only the sources needed to identify active status, next step, and evidence path.
- Rank no more than 5 candidates.
- Prefer tasks with a concrete next action and completion evidence.
- Mark paused, shipped, vague, feedback-heavy, or dependency-heavy items as "not now".
- End with one recommended next Goal, not a broad portfolio plan.

Avoid creating a new project-management layer. The scan is only useful if it reduces choice overload and leads to one safer Goal.

## Human Pause Rules

Add a pause rule when a Goal may touch:

- deleting files
- moving original files instead of copying
- publishing, sending, or sharing externally
- payments, purchases, or paid usage
- credentials, API keys, private accounts, or login-sensitive actions
- major changes to a real project root or archive structure
- subjective product, brand, or content choices that need the user's taste

Prefer this wording:

```text
If the work requires [risk action], pause and ask for confirmation with a short options list.
```

## Resume Safety

When a Goal may run across long sessions, context compaction, or CLI resume, include a resume-safe instruction:

```text
If the session resumes or context was compacted, first read the progress file and original objective, then continue from the last verified evidence instead of assuming the task is nearly complete.
```

Use this especially for Skill updates, project archives, code changes, external publishing, and research reports.

## Deliverable-Based Completion Criteria

Adapt completion criteria to the deliverable:

- `文档`: saved output path or link, clear structure, examples, and no conflict with existing docs.
- `Skill`: updated `SKILL.md`, updated `agents/openai.yaml`, examples or usage doc when requested, compatibility with existing behavior, and `quick_validate.py` passes.
- `前端`: app runs, target workflow works, layout is readable on desktop/mobile, and screenshots or browser verification exist.
- `代码`: tests or focused verification pass, changed files are scoped, and behavior matches the request.
- `数据/分析`: sources are named, method is clear, tables/charts are reproducible, and caveats are stated.
- `飞书/外部交付`: created link or record, accessible destination, and local source copy when useful.
- `项目扫描`: inspected sources, ranked candidates, clear rationale, and next recommended Goal.

## Skill Suggestion Rule

Suggest turning a task into a Skill when:

- The workflow is repeated or likely to be reused.
- It has stable steps, templates, checks, or domain rules.
- The user wants future agents to perform it consistently.
- The task produced a reusable manual, template pack, checklist, or diagnostic method.

Do not force Skill creation for one-off tasks.

## User Preference Rules

Default to the user's preferred working style:

- Use clear Chinese unless the user asks otherwise.
- Prefer front-end copyable output over terminal-only commands.
- Keep the first answer practical and not overly technical.
- Provide the next action plainly.
- Use concise templates that can be pasted.
- Mention CLI only when useful or requested.
- Avoid asking questions when local context or a conservative assumption is enough.

## Output Modes

Use compact mode when the user asks for "简版", "短一点", "前端直接用", or appears to want quick action.

Use full mode when the user asks for "完整版", "详细", "严谨", "评审", or the task is high-impact.

### Compact Output

````markdown
## Task Card

- Mode:
- Maturity:
- Recommendation:
- Task:
- Front-End:
- Progress:
- Done When:
- Stop / Pause:

## Front-End Goal Body

```text
...
```

## CLI /goal Command

```text
/goal ...
```
````

Omit the CLI section when it would add clutter and the user is clearly using the front-end.

### Full Output

````markdown
## Route Decision

- Mode:
- Maturity:
- Why:
- First step:

## Task Card

- Task:
- Priority:
- Front-End recommendation:
- Progress file:
- Done when:
- Stop condition:
- Completion audit:
- Pause when:
- Blockers:

## Refined Objective

...

## Scope

- Include:
- Exclude:

## Starting Context

- Read/inspect first:
- Assumptions:

## Progress Tracking

- Progress file:
- Update cadence:

## Completion Criteria

- ...

## Loop Guard

- Stop when:
- Pause when:
- Repetition rule:
- Resume rule:

## Risks / Blockers

- ...

## Later Phases

- Phase 2:
- Phase 3:

## Skill Potential

- Recommendation:
- Why:

## Front-End Goal Body

```text
...
```

## CLI /goal Command

```text
/goal ...
```
````

## Refined Objective Rules

Write objectives that are:

- Specific enough to act on.
- Bounded enough to finish.
- Evidence-based enough to verify.
- Explicit about what not to change.
- Clear about when to stop, ask the user, or report a blocker.
- Safe to resume after context compaction.

Prefer this structure:

```text
Do [specific outcome]. First inspect [sources]. Include [scope]. Do not [exclusions]. Track progress in [progress file]. Continue step by step only while new evidence is being produced. Before finishing, audit the result against the original objective and completion criteria. Verify completion by [evidence]. If blocked or repeating the same action without new evidence, stop and report [blocking condition and needed user input]. If resumed, read [progress file] and the original objective before continuing.
```

## Progress Tracking Rules

Default progress file:

```text
work/goal-progress.md
```

Use a project-local path when the user names a project directory. Use `outputs/` only for final user-facing deliverables, not internal progress.

## Priority Rules

- `P0`: unblocks other work, prevents confusion, or validates a core product path.
- `P1`: valuable active work with clear next steps and verification.
- `P2`: useful but dependency-heavy, feedback-heavy, or lower urgency.
- `Not a Goal`: better handled as normal chat or planning.

## Question Rules

Ask at most 3 questions, only when necessary.

Prefer assumptions when:

- The user named a project and likely wants the next obvious step.
- Local files can answer the question.
- A conservative default is safe.

Ask before shaping when:

- Multiple project targets are equally likely.
- The goal would touch sensitive accounts, payments, deletion, credentials, or private external sharing.
- Completion depends on a subjective preference the user has not given.

## Examples

Raw idea:

```text
这个目标适合 goal 吗：我想做一个更好的 AI 工作台
```

Output:

```markdown
## Route Decision

- Mode: 计划模式
- Maturity: 2/5
- Why: 方向有价值，但用户、第一版边界和完成标准还没明确。
- First step: 先用计划模式拆出目标用户、核心场景、第一版产物和验收标准。
```

Raw idea:

```text
帮我把坏图诊断 skill 下一版优化写成前端追求目标
```

Output:

````markdown
## Task Card

- Mode: 前端追求目标
- Maturity: 4/5
- Recommendation: 适合设为 Goal
- Task: 优化 ai-image-diagnosis 下一版前端默认体验
- Front-End: 开启「追求目标」，粘贴下方正文
- Progress: `work/goal-progress.md`
- Done When: 更新 Skill、使用说明和校验摘要，并通过本地校验
- Stop / Pause: 若连续两次没有产生新证据则报告阻塞；涉及删除、移动原文件或外部发布先暂停确认

## Front-End Goal Body

```text
优化 ai-image-diagnosis 下一版前端默认体验。先读取 ~/.codex/skills/ai-image-diagnosis/SKILL.md、agents/openai.yaml 和相关输出规则，确认当前能力。然后更新中文默认提示、前端路由规则、快速诊断/修图处方/复诊对比/可视化卡片模式。每完成一步更新 work/goal-progress.md，并只在产生新证据时继续下一步。若连续两次没有新证据，停止并报告阻塞。若涉及删除、移动原文件或外部发布，先暂停确认。最终输出 vNext 摘要和使用示例，运行本地校验；完成前对照原始目标、范围和验收标准做一次总验收。如果会话恢复，先读取 work/goal-progress.md 和原始目标再继续。
```
````

Raw idea:

```text
解释一下 React useEffect
```

Recommendation: normal chat, maturity 0/5. Answer directly because it is a one-off explanation.
