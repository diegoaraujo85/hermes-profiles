# Hermes Agent Profiles

Hermes Agent profiles for Kanban-orchestrated software development.

## Included profiles

| Profile | Role |
|---------|------|
| `orchestrator` | Kanban orchestrator — decomposes goals into tasks, routes to specialists, does not write code |
| `backend-dev` | Backend engineer — APIs, databases, integrations |
| `frontend-dev` | Frontend engineer — interfaces, API consumption, components |
| `qa-engineer` | QA engineer — testing, behavior validation, quality |
| `devops-engineer` | DevOps — Docker, PostgreSQL, CI/CD, environment variables, deploy |
| `ui-ux-designer` | UI/UX designer — wireframes, design system, prototyping, accessibility |
| `stakeholder` | Product stakeholder — vision, prioritization, acceptance criteria, delivery validation |
| `dev-fullstack-senior` | Senior fullstack — architecture analysis, refactoring, technical review |
| `pentester` | Pentester — intrusion testing, attack surface, vulnerability reports |

## How to use

Each profile has its own `SOUL.md` (identity, principles, handoff rules) and `config.yaml` (enabled toolsets).

Example CLI usage:

```powershell
hermes kanban create "Create login screen" --tenant my-project --assignee frontend-dev
hermes -p backend-dev chat -q "Implement POST /auth/login endpoint"
```

## Parent-gating rule

All task decompositions must use `--parent` / `kanban_link` to chain dependencies. A child card only leaves `todo` when the parent reaches `done`, guaranteeing sequential execution (one card at a time).

## Hermes profiles location

`C:\Users\Diego\AppData\Local\hermes\profiles\<name>\`

This repository is a backup/versioning copy of those profiles.
