# Risk boundaries

Routing a task to a skill does not grant permission. The host agent's security model and the user's scope remain authoritative.

## Usually safe to execute directly

- Read files explicitly placed in scope.
- Analyze, organize, summarize, or review supplied content.
- Draft text without publishing or sending it.
- Create or edit scoped local project files when requested.
- Run non-destructive local validation.

## Confirm before execution

- Send a message, email, notification, or form submission.
- Publish content, push code, open or merge a pull request, or deploy a service.
- Upload files or data to a cloud service or public endpoint.
- Delete, overwrite, or move important files or records.
- Change permissions, environment configuration, authentication, or application access.
- Install a new Skill, Plugin, dependency, or integration.
- Read or export sensitive data outside the scope explicitly named by the user.

Sensitive data may include credentials, private keys, financial or health records, private communications, personal contacts, calendars, employee data, customer records, and proprietary source or documents.

Before a risky action, show the target, expected effect, relevant data scope, and proposed command or operation. Wait for clear confirmation. Never treat confirmation as permission to bypass higher-priority safety controls.
