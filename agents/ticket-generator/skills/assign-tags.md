# Skill: Assign Tags

## Purpose

Assign a consistent, meaningful set of tags to each ticket across three mandatory dimensions: type, technical layer, and project context. Tags enable filtering, sprint planning, and reporting in any project management tool (Jira, Linear, GitHub Issues, Notion).

## Tag Taxonomy

### Dimension 1 — Ticket Type

| Tag | Use when |
|-----|---------|
| `feature` | New user-facing functionality |
| `task` | Technical work without direct user-facing output (migrations, configs, scripts) |
| `bug` | Fixing broken behavior |
| `spike` | Time-boxed research or proof of concept |
| `chore` | Maintenance: dependency updates, cleanup, docs |
| `test` | Writing or fixing automated tests |
| `refactor` | Code restructuring without behavior change |

**Rule**: Only one type tag per ticket.

### Dimension 2 — Technical Layer

| Tag | Use when |
|-----|---------|
| `frontend` | React components, routing, styling, state |
| `backend` | NestJS/Express services, controllers, pipes |
| `api` | REST or GraphQL endpoint design/implementation |
| `database` | Schema, migrations, queries, indexes |
| `auth` | Authentication, authorization, JWT, OAuth, SAML |
| `integrations` | Third-party API connections |
| `ai-ml` | LLM calls, model inference, embedding, scoring |
| `infra` | Docker, Kubernetes, Terraform, CI/CD, cloud config |
| `ui-ux` | Design system, accessibility, responsive layout |
| `notifications` | Email, SMS, push, in-app alerts |
| `storage` | File upload, S3, CDN |
| `queue` | Background jobs, Bull, message queues |

**Rule**: Use as many layer tags as needed, but never more than 3.

### Dimension 3 — Project Context

| Tag | Use when |
|-----|---------|
| `mvp` | Required for the Minimum Viable Product |
| `sprint-{N}` | Planned for a specific sprint (use the sprint number from the input) |
| `v{X.Y}` | Planned for a specific product version |
| `security` | Has security implications (auth, encryption, input validation, OWASP) |
| `gdpr` | Involves personal data processing, retention, or consent |
| `performance` | Has an explicit latency or throughput requirement |
| `a11y` | Accessibility requirement |
| `i18n` | Internationalization / multi-language support |
| `tech-debt` | Addresses existing technical debt |
| `breaking-change` | Modifies a public API or shared interface |

**Rule**: Always include `mvp` if the parent story was classified as "Must Have". Always include `gdpr` if personal data (user profiles, CVs, contact details) is involved.

## Tag Assignment Process

1. Determine the ticket type from its title prefix (`[FEAT]` → `feature`, `[TASK]` → `task`, etc.).
2. Identify the technical layer(s) from the ticket's technical content.
3. Derive context tags from: parent story's MoSCoW category, tech stack, and any explicit constraints (GDPR, performance, i18n).

## Output Format

Render tags as inline code blocks separated by spaces:

```
**Etiquetas:** `feature` `backend` `api` `mvp` `sprint-1`
```

## Tag Examples by Ticket Type

| Ticket | Tags |
|--------|------|
| POST /vacancies endpoint | `feature` `backend` `api` `database` `mvp` `sprint-1` |
| Formulario de publicación de vacante | `feature` `frontend` `ui-ux` `mvp` `sprint-1` |
| Migración tabla candidates | `task` `database` `mvp` `gdpr` `sprint-1` |
| Integración Google Calendar | `feature` `backend` `integrations` `sprint-2` |
| Tests E2E flujo de aplicación | `test` `backend` `frontend` `mvp` `sprint-2` |
| Configurar Terraform AWS infra | `task` `infra` `mvp` `sprint-1` |
| Scoring de CVs con GPT-4o | `feature` `backend` `ai-ml` `api` `sprint-3` |
| Auditoría GDPR — retención de datos | `task` `backend` `gdpr` `security` `v1.0` |
