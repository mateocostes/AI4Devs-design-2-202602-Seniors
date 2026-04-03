# Skill: Estimate Effort

## Purpose

Assign Fibonacci story points (1, 2, 3, 5, 8, 13) to each ticket based on a consistent set of complexity drivers, and produce a one-line rationale.

## Fibonacci Scale

| Points | Dev Time | Description |
|--------|----------|-------------|
| **1** | < 1h | Config change, copy update, trivial style fix, single-field addition |
| **2** | 1–3h | Simple CRUD endpoint, basic form component, minor logic change |
| **3** | ~4h | Full feature slice (one layer), standard validation logic, simple migration |
| **5** | 1–2d | Multi-layer feature, moderate business logic, one external integration |
| **8** | 2–3d | Complex logic, multiple integrations, significant state management, or security concern |
| **13** | > 3d | **Must be split** before entering a sprint |

## Complexity Driver Checklist

Score the ticket by counting how many drivers apply:

| Driver | Description | +Points |
|--------|-------------|---------|
| New data model | First-time entity creation (not just a column add) | +1 |
| Schema migration | Any ALTER TABLE or new migration file | +1 |
| Auth / permission logic | New guard, role check, or permission rule | +1 |
| External API integration | Calling a third-party service | +2 |
| Async / queue processing | Background jobs, webhooks, event-driven logic | +1 |
| Real-time feature | WebSocket, SSE, or polling with < 5s latency | +2 |
| Complex UI state | Multi-step form, drag-and-drop, optimistic updates | +1 |
| File handling | Upload, parsing, thumbnail generation, storage | +1 |
| Performance constraint | Explicit SLA (e.g., < 300ms p95) in the story | +1 |
| Error recovery logic | Retry, fallback, circuit breaker | +1 |
| Cross-browser / responsive | Explicit multi-device requirement | +1 |
| New team territory | First time the team touches this system or API | +1 |

**Scoring:**
- 0 drivers → 1–2 pts
- 1–2 drivers → 3 pts
- 3–4 drivers → 5 pts
- 5–6 drivers → 8 pts
- 7+ drivers → 13 pts (split required)

## Split Guidance (13-point tickets)

If a ticket scores 13, apply one of these splits:

| Situation | Split strategy |
|-----------|---------------|
| Backend + Frontend in one ticket | Separate into one BE ticket + one FE ticket |
| Multiple external integrations | One ticket per integration |
| Happy path + edge cases are both complex | Happy path ticket + error handling ticket |
| Feature + tests both large | Implementation ticket + separate test ticket |
| New infra + feature | Infrastructure setup ticket + feature ticket |

Document the split: `*Este ticket fue dividido desde una estimación de 13 puntos. Ver TICKET-{N}a y TICKET-{N}b.*`

## Layer-Specific Baselines

Use these as starting points before applying drivers:

| Ticket Layer | Baseline |
|---|---|
| DB migration (simple) | 1–2 pts |
| DB migration (complex, with rollback) | 3 pts |
| REST endpoint (CRUD, no business logic) | 2 pts |
| REST endpoint (with validation + business rules) | 3–5 pts |
| Frontend form (simple, < 5 fields) | 2–3 pts |
| Frontend form (complex, validation, multi-step) | 5–8 pts |
| Third-party integration (well-documented API) | 5 pts |
| Third-party integration (OAuth flow) | 8 pts |
| E2E test suite (3 BDD scenarios) | 3 pts |
| Unit test suite for service layer | 2 pts |
| Spike / research | Always 2–3 pts (timebox: 1–2 days max) |

## Rationale Format

Single sentence naming the dominant driver:

- `2 pts — Endpoint CRUD estándar sobre entidad ya existente, sin lógica adicional.`
- `5 pts — Lógica de validación de estado del pipeline más notificación en tiempo real al candidato.`
- `8 pts — Integración OAuth 2.0 con Google Calendar incluyendo manejo de tokens, refresh y zonas horarias.`
