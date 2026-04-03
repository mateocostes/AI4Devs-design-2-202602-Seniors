# Skill: Decompose Story to Tickets

## Purpose

Analyze a User Story and determine how many tickets are needed to implement it, what each ticket covers, and the correct dependency order between them.

## Core Principle

A User Story describes a user goal. A ticket describes a unit of work for a specific team. A single story almost always requires multiple tickets across different technical layers.

## Decomposition Process

### Step 1 — Identify Implementation Layers

For each User Story, identify which of these layers are involved:

| Layer | When it applies | Typical ticket type |
|---|---|---|
| **Database / Schema** | New tables, columns, indexes, migrations | `[TASK]` |
| **Backend / API** | New endpoints, business logic, validations | `[FEAT]` |
| **Frontend / UI** | New screens, components, forms, routing | `[FEAT]` |
| **Integration** | Third-party API calls, webhooks, adapters | `[FEAT]` or `[TASK]` |
| **Auth / Permissions** | New roles, guards, permission checks | `[TASK]` |
| **Notifications** | Emails, push, in-app alerts | `[FEAT]` |
| **Testing** | Unit tests, integration tests, E2E | `[TEST]` |
| **Documentation** | API docs, ADRs, user-facing docs | `[CHORE]` |

### Step 2 — Apply Decomposition Patterns

Choose the pattern that best fits the story:

#### Pattern A — Layer Split (most common)
Split by technical layer. Produces 2–4 tickets.
```
US-001: Publicar vacante
  → TICKET-001: [TASK] Migración BD: tabla vacancies + índices
  → TICKET-002: [FEAT] Backend: POST /vacancies + validaciones
  → TICKET-003: [FEAT] Frontend: Formulario de publicación de vacante
  → TICKET-004: [TEST] Tests E2E: flujo completo de publicación
```

#### Pattern B — Happy Path + Edge Cases
Split the happy path from complex error handling when error logic is significantly different.
```
US-002: Aplicar a vacante (candidato)
  → TICKET-005: [FEAT] Backend: POST /applications (happy path + validaciones básicas)
  → TICKET-006: [FEAT] Backend: Gestión de duplicados y límite de aplicaciones
  → TICKET-007: [FEAT] Frontend: Formulario de aplicación con upload de CV
```

#### Pattern C — Integration Isolation
Isolate third-party integrations into their own ticket so they can be paralleled or deferred.
```
US-003: Programar entrevista con integración de calendario
  → TICKET-008: [FEAT] Backend: modelo de datos y lógica de scheduling
  → TICKET-009: [FEAT] Frontend: selector de fecha/hora
  → TICKET-010: [TASK] Integración Google Calendar API
  → TICKET-011: [TASK] Integración Microsoft Graph (Outlook) API
```

#### Pattern D — Spike First
When significant technical uncertainty exists, add a spike ticket before implementation tickets.
```
US-004: Cribado automático de CVs con IA
  → TICKET-012: [SPIKE] Evaluar GPT-4o vs modelo propio para scoring de CVs (timebox: 2 días)
  → TICKET-013: [FEAT] Microservicio de scoring (post-spike)
  → TICKET-014: [FEAT] Integración scoring en pipeline de candidatos
```

### Step 3 — Establish Dependencies

Draw the dependency chain before writing any ticket:
1. Schema/migration tickets have no dependencies (they go first).
2. Backend tickets depend on schema tickets.
3. Frontend tickets depend on backend tickets (or can be parallelized with a mocked API).
4. Integration tickets depend on backend tickets.
5. Test tickets depend on all implementation tickets they cover.

Document parallelizable tickets explicitly: "TICKET-003 puede iniciarse en paralelo con TICKET-002 usando una API mock."

### Step 4 — Size Check

After decomposing, review each ticket's size:
- If any ticket would be 13 story points → split it further.
- If a ticket is 1 point and isolated → consider merging it with a related 2-point ticket to reduce overhead.
- Target: 80% of tickets in the 3–8 point range.

## Decomposition Rules

- **Minimum 2 tickets per story** (at least backend + frontend, or backend + test).
- **Maximum 6 tickets per story** — if more are needed, the story itself should be split first.
- **Never mix layers in one ticket**: a ticket that touches both database schema AND frontend components is a red flag.
- **Each ticket must be independently reviewable**: a PR for each ticket should make sense on its own.
- **Test tickets are mandatory** for any story with BDD criteria — the BDD scenarios become the test cases.
