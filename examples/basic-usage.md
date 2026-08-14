# Basic usage

Users state the goal without naming a skill. The agent checks installed skills, selects only useful matches, and falls back to general capability when none fits.

## Example 1: matching one skill

**User:** Convert this report to PDF and verify the layout.

**Agent behavior:** Use an installed PDF skill if available, then render and inspect the result. The user does not need to know the skill name.

## Example 2: matching a workflow

**User:** Analyze this spreadsheet and turn the findings into a presentation.

**Agent behavior:** Combine installed spreadsheet and presentation skills when both are available. Each skill has a distinct role.

## Example 3: no matching skill

**User:** Rename these three local variables for clarity.

**Agent behavior:** If no specialized installed skill adds value, edit and verify the code with general capability. Do not force a skill.
