# Skill: Generate Implementation Phases

## Purpose

Decompose the product into sequential implementation phases that are verifiable by an AI agent, each with explicit dependencies, acceptance criteria, stability constraints, and a time estimate.

## Design Principles (from Prompt 2)

Every phase must satisfy these four properties:
1. **Dependencias explícitas**: Cannot start until the previous phase's acceptance criteria are fully met.
2. **Criterios de aceptación verificables**: Binary, testable by an agent in 5–15 minutes without human judgment.
3. **Qué NO debe cambiar**: Explicitly states which APIs, schemas, or contracts must remain stable so downstream phases are not broken.
4. **Completable en 5–15 min por un agente**: Each phase's scope is bounded enough that an autonomous agent can validate it in a single session.

## Phase Design Process

### Step 1 — Identify Phase Boundaries

Group work into phases based on these natural seams:

| Phase Type | Content | Typical Duration |
|---|---|---|
| **Foundation** | Infra setup, CI/CD, auth, core DB schema, base API skeleton | 1–2 weeks |
| **Core Loop** | The minimum features that allow a user to complete the primary job-to-be-done | 2–3 weeks |
| **Extended Features** | Secondary features that enrich the core loop | 2–3 weeks |
| **Integrations** | External system connections (OAuth, payment, calendar, HRIS…) | 1–2 weeks |
| **Analytics & Reporting** | Dashboards, exports, metrics | 1 week |
| **Production Readiness** | Security hardening, performance tuning, monitoring, docs, GDPR | 1 week |

Adapt the number of phases to the product complexity. Minimum 3 phases, maximum 6.

### Step 2 — Define Dependency Chain

Draw the dependency chain before writing phase content:

```
Fase 1 (Foundation)
  └─► Fase 2 (Core Loop)
        └─► Fase 3 (Extended Features)
        └─► Fase 4 (Integrations)  [can run parallel to Fase 3]
              └─► Fase 5 (Production Readiness)
```

Document any phases that can run in parallel and flag those as optional parallel tracks.

### Step 3 — Write Acceptance Criteria

Acceptance criteria must be:
- **Binary**: pass/fail, no partial states.
- **Observable**: something an agent can check via API call, UI test, query, or file diff.
- **Specific**: no vague outcomes ("the feature works", "it looks good").
- **Agent-executable in < 15 min**: if checking a criterion requires more than 15 minutes of agent time, split the phase.

**Good criteria examples:**
```
- [ ] GET /api/health devuelve HTTP 200 con payload { status: "ok", version: "x.y.z" }
- [ ] Un usuario puede registrarse con email/password y recibir un JWT válido en < 2s
- [ ] La tabla `vacancies` existe en la base de datos con los campos definidos en el ERD
- [ ] El pipeline de CI pasa en < 5 minutos sin errores en la rama main
```

**Bad criteria examples (do not write like this):**
```
- [ ] La autenticación está implementada       ← vague
- [ ] El sistema funciona correctamente        ← untestable
- [ ] El equipo está satisfecho con la fase    ← requires human judgment
```

### Step 4 — Define Stability Constraints ("Qué NO debe cambiar")

For each phase, identify what must remain frozen for subsequent phases to build safely:

- **Schema contracts**: tables, columns, and types that downstream phases rely on.
- **API contracts**: endpoints, request/response shapes, auth mechanisms that will be consumed.
- **Environment variables**: names and formats expected by future services.
- **Domain model**: entity names and relationships that are referenced in business logic.

Write these as declarative statements:
```
- El esquema de la tabla `users` no debe modificarse (se añadirán columnas en Fase 3, no se eliminarán ni renombrarán).
- El endpoint POST /auth/login no debe cambiar su request/response shape.
- La variable de entorno DATABASE_URL debe mantener su nombre y formato.
```

### Step 5 — Estimate Agent Time

Estimate how long an autonomous AI agent (e.g., Claude Code) would take to validate the entire phase:
- Count the number of acceptance criteria.
- Assume 1–3 minutes per criterion (simple API check = 1 min; full flow test = 3 min).
- If total > 15 min, split the phase.

## Phase Template

```markdown
### Fase N: {Name}

**Duración estimada:** {X–Y semanas}
**Dependencias:** {Fase N-1 completada / Ninguna}
**Track paralelo:** {Puede ejecutarse en paralelo con Fase X / No aplica}

**Objetivo de la fase:**
{One paragraph explaining what is built and why it is the right next step at this moment in the delivery sequence.}

**Entregables:**
- {Deliverable 1: concrete artifact or working feature}
- {Deliverable 2}
- {Deliverable N}

**Criterios de aceptación verificables:**
- [ ] {Binary, agent-checkable criterion 1}
- [ ] {Binary, agent-checkable criterion 2}
- [ ] {Binary, agent-checkable criterion 3}

**Qué NO debe cambiar en esta fase:**
- {Stability constraint 1}
- {Stability constraint 2}

**Tiempo estimado de validación por agente:** {5–15 min}
```

## Non-Goals Section

After all phases, generate a **Non-Goals** section listing what is explicitly out of scope for this version. Format:

```markdown
## 14. Non-Goals

Este PRD NO cubre:
- {Out-of-scope item 1 — be specific about what version or context it might be addressed in}
- {Out-of-scope item 2}
- {Out-of-scope item 3}
- {Out-of-scope item 4}
```

Minimum 4 non-goals. These must be genuine scope boundaries, not obvious exclusions ("Este PRD no cubre flying cars" is not a useful non-goal).
