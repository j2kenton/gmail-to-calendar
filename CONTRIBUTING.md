# Contributing to Gmail to Calendar

Thanks for taking an interest. This is a personal open-source project, so small, focused changes are the easiest to review and merge.

## Getting started

```bash
npm install
```

Deployment uses Google Apps Script tooling (`npm run login`, then `npm run push`); you do not need to deploy to contribute code.

## Before opening a pull request

- There are no automated tests yet, so check your change by hand in Gmail and Calendar.

- Keep the change scoped to one thing, and explain the why in the PR description.
- Match the existing code style rather than reformatting unrelated code.
- Never commit secrets, tokens, API keys or personal data. If a change needs configuration, add a placeholder to the example config instead.
- For UI changes, check keyboard navigation and screen reader behaviour; accessibility is a first-class concern in this project.

## Reporting bugs and ideas

Use the issue templates. For security issues, please follow SECURITY.md if present, or report privately rather than opening a public issue.
