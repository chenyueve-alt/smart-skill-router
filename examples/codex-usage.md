# Codex usage

Install the repository folder in the Codex skills location so `SKILL.md` is discoverable. For project-wide defaults, also place the routing principles in the project's `AGENTS.md`.

Codex should then:

1. Read the user's goal and project context.
2. Inspect the skills installed in the current environment.
3. Select the best matching skill or a small, natural combination.
4. Use general capability when no skill improves the approach.
5. Pause for confirmation at the risk boundaries.

## Example tasks

- “Create a polished slide deck from these notes.”
- “Diagnose why this GitHub Actions check fails and prepare a local fix.”
- “Summarize this document and extract its action items.”

The user does not need to mention a skill. Codex should announce a selected skill when that context helps, follow the skill instructions, and report the completed result.

Project instructions do not install missing skills and do not override Codex permissions or sandbox rules.
