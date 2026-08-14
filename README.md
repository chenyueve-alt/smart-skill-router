# Smart Skill Router

**中文名称：已安装 Skill 智能调用原则**

Smart Skill Router is a universal skill-routing principle for Codex and AI coding agents. It helps an agent automatically use suitable installed skills without making users memorize skill names.

> 中文简介：
>
> 如果你已经安装了很多 Codex Skill，但记不住每个 Skill 的名字，这个 Skill 可以指导 Codex 在接到任务时，优先自动判断并调用当前已安装的合适 Skill，而不是要求你每次手动 @Skill。

## The problem

As a skill library grows, users must otherwise remember names, know which capability fits, and manually compose multi-skill workflows. This project moves that routing decision to the agent.

It is a **skill-routing strategy**, not a concrete tool. It does not create capabilities or invent skills that are not installed. It depends on the skills already available to the agent. If none fits, the agent should use its general capability and continue.

## Who it is for

- People with several installed AI-agent skills.
- Teams that want a consistent default skill-selection policy.
- Users who prefer to state outcomes instead of tool or skill names.
- Maintainers supporting Codex or another agent that reads `SKILL.md`.

It is not intended to replace domain skills, grant permissions, bypass approval policies, or guarantee that every agent runtime implements skill discovery in the same way.

## Installation

After this repository is published, clone it into the skill directory used by your agent:

```bash
git clone <repository-url> ~/.codex/skills/smart-skill-router
```

For an existing checkout, you can instead copy the entire `smart-skill-router` folder into your agent's skill directory. Keep `SKILL.md` at the folder root. Restart or reload the agent if its runtime only discovers skills at startup.

Use the equivalent skill or instruction directory for other agents. Consult the host agent's current documentation because discovery paths differ by product and version.

## Usage

Simply describe the outcome:

> Turn this research CSV into a clean chart and a short findings report.

The agent should inspect installed skills, select the smallest useful skill set, and execute. You may still explicitly invoke `$smart-skill-router`, but manual invocation should not be necessary when the host supports implicit skill selection.

### Codex

Install the folder in the Codex skill directory. To reinforce the same behavior at project scope, copy the `Skill 调用默认原则` section from this repository's `AGENTS.md` into your project `AGENTS.md`.

Example:

> Review this pull request, fix the actionable issues, and verify the result.

Codex can route review, editing, and verification to matching installed skills, while requesting confirmation before any push or pull-request update.

### Claude Code, Cursor, and OpenClaw

Place or reference `SKILL.md` where the host agent reads reusable skills or project instructions. If the host does not support automatic `SKILL.md` discovery, include its routing rules in the agent's project-instruction file. The policy is portable; installation details are host-specific.

## Safety boundaries

Normal read-only work, analysis, drafting, and scoped local-file processing can proceed when the host allows it. The agent must ask for confirmation before external writes, publishing, upload, deployment, destructive changes, permission or authentication changes, sensitive-data access outside the stated scope, or installation of a new Skill or Plugin.

This project never overrides the host agent's security model, sandbox, or higher-priority instructions.

## FAQ

### Does it install other skills?

No. It only routes tasks among skills already installed. Installing a new Skill or Plugin requires user confirmation.

### What happens when no skill matches?

The agent proceeds with general capability. It should not force an unrelated skill into the workflow.

### Must I mention `$smart-skill-router`?

Not when the host supports implicit discovery and project instructions enable it. Explicit invocation remains useful for testing or hosts with different routing behavior.

### Can it use multiple skills?

Yes, when the task naturally needs a workflow and every selected skill contributes a clear capability.

### Does it work identically in every agent?

No. The principles are portable, but discovery, installation, and approval mechanisms vary across Codex, Claude Code, Cursor, OpenClaw, and other agents.

## Contributing

Issues and pull requests are welcome. Keep changes general, concise, safe, and independent of private organizations or workflows. Preserve the project as a routing policy rather than turning it into a domain tool.

## License

Licensed under the [MIT License](LICENSE).
