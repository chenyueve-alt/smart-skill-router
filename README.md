# Smart Skill Router

[![License: MIT](https://img.shields.io/github/license/chenyueve-alt/smart-skill-router)](LICENSE)
[![GitHub Release](https://img.shields.io/github/v/release/chenyueve-alt/smart-skill-router)](https://github.com/chenyueve-alt/smart-skill-router/releases)
[![GitHub Stars](https://img.shields.io/github/stars/chenyueve-alt/smart-skill-router)](https://github.com/chenyueve-alt/smart-skill-router/stargazers)
[![Codex Compatible](https://img.shields.io/badge/Codex-compatible-111827?logo=openai&logoColor=white)](https://github.com/chenyueve-alt/smart-skill-router)
[![Skill Type](https://img.shields.io/badge/skill%20type-routing%20principle-2563eb)](SKILL.md)

**A universal routing principle for Codex and AI coding agents: use the best installed skill automatically, without asking users to memorize skill names.**

> **中文简介**
>
> 如果你已经安装了很多 Codex Skill，但记不住每个 Skill 的名字，这个 Skill 可以指导 Codex 在接到任务时，优先自动判断并调用当前已安装的合适 Skill，而不是要求你每次手动 @Skill。

Best for people who use multiple agent skills and want to describe the outcome—not the tooling.

## Why this exists

Users install many skills, but they should not have to remember every skill name. Smart Skill Router helps the agent decide when to use installed skills, when to combine them, and when to fall back to general capability.

## Core idea

Tell the agent your goal.<br>
The agent chooses the right installed skill when useful.<br>
No memorization. No forced skill usage. No risky external actions without confirmation.

## Quick install

For Codex, clone this repository into the standard user skill directory:

```bash
git clone https://github.com/chenyueve-alt/smart-skill-router.git ~/.codex/skills/smart-skill-router
```

Restart or reload Codex if your current session does not discover the new skill automatically.

## Verifying your installation

1. Restart Codex and confirm the skill appears in the available skills list.
2. Send a task that should trigger routing and confirm the matching skill is selected automatically.
3. If it does not trigger, check the skill directory path and name against the installation steps above.

   ## Quick usage

Just describe the result you want—no skill name required:

- “Analyze this Excel and create a summary.”
- “Turn this document into a polished report.”
- “Fix this GitHub issue and open a PR, but ask before pushing.”

Smart Skill Router checks the skills available in the current environment, selects the smallest useful skill set, and continues with general capability when none fits.

## Safety

- It does **not** create or install missing skills automatically.
- It depends on the skills the user already has installed.
- It does **not** force skill usage when a general approach is simpler.
- It asks before external writes, publishing, deployment, destructive changes, permission changes, sensitive-data access, or installing a new Skill or Plugin.
- It never overrides the host agent's security model, sandbox, or higher-priority instructions.

## How it works

For each task, the agent should:

1. Understand the user's real goal and relevant context.
2. Inspect the skills available in the current environment.
3. Choose the best match by task fit, reliability, simplicity, and permissions.
4. Combine skills only when the task naturally requires a workflow.
5. Use general capability when no installed skill adds value.
6. Pause for confirmation before risky actions.

This is a **skill-routing strategy**, not a business-specific tool and not a replacement for domain skills.

## Codex project defaults

Installing the skill makes `SKILL.md` available to Codex. To reinforce the same routing behavior for every task in one project, copy the `Skill 调用默认原则` section from [AGENTS.md](AGENTS.md) into that project's `AGENTS.md`.

You may explicitly invoke `$smart-skill-router` for testing, but users should not need to do so when the host supports implicit skill discovery.

## Other AI coding agents

The routing policy can also be used with Claude Code, Cursor, OpenClaw, or another agent that can read `SKILL.md` or project-level instructions. Place or reference `SKILL.md` in the location supported by that agent.

Discovery paths and approval mechanics differ between products. This repository provides the portable routing policy; it does not claim identical installation behavior across every agent.

## What's included

- [`SKILL.md`](SKILL.md) — the routing policy used by AI agents.
- [`AGENTS.md`](AGENTS.md) — project defaults and maintenance guidance.
- [`examples/basic-usage.md`](examples/basic-usage.md) — single-skill, multi-skill, and fallback examples.
- [`examples/codex-usage.md`](examples/codex-usage.md) — Codex installation and project usage.
- [`examples/risk-boundaries.md`](examples/risk-boundaries.md) — safe and confirmation-required actions.
- [`examples/before-after.md`](examples/before-after.md) — the user experience before and after routing.
- [`CHANGELOG.md`](CHANGELOG.md) — release history.

## FAQ

### Does it install other skills?

No. It only routes tasks among skills already installed. Installing a new Skill or Plugin requires user confirmation.

### What happens when no skill matches?

The agent proceeds with general capability. It should not force an unrelated skill into the workflow.

### Must I mention `$smart-skill-router`?

Not when the host supports implicit discovery and project instructions enable it. Explicit invocation remains useful for testing.

### Can it use multiple skills?

Yes, when the task naturally needs a workflow and every selected skill has a clear role.

## Contributing

Issues and pull requests are welcome. Keep changes general, concise, safe, and independent of private organizations or workflows. Preserve this project as a routing policy rather than turning it into a domain tool.

## License

Licensed under the [MIT License](LICENSE).
