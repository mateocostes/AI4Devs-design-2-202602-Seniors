# Skill: Write Ticket

## Purpose

Given a ticket slot identified by the decomposition skill, produce a fully populated 10-component ticket following the `ticket-structure` rule.

## Input for Each Ticket

Before writing, gather:
- Parent User Story (title + "Como / quiero / para" + BDD criteria if available)
- Ticket's layer (backend / frontend / test / etc.)
- Ticket's position in the dependency chain
- Project context (tech stack, team structure if known)

## Writing Process per Component

### Component 1 — Título

1. Determine the ticket type: `[FEAT]`, `[TASK]`, `[BUG]`, `[SPIKE]`, `[CHORE]`, `[TEST]`.
2. Write an imperative phrase: `{Verb} + {what} + {where/context}`.
3. Check: does it fit in 80 chars? Is it self-explanatory without reading the description?

**Verb bank by layer:**
- DB/Schema: `Crear migración`, `Añadir índice`, `Modificar tabla`
- Backend: `Implementar`, `Añadir validación`, `Refactorizar`, `Exponer endpoint`
- Frontend: `Desarrollar componente`, `Implementar pantalla`, `Añadir formulario`
- Integration: `Integrar`, `Conectar API de`, `Configurar webhook`
- Testing: `Implementar tests E2E`, `Añadir tests unitarios`, `Crear suite de integración`
- DevOps: `Configurar`, `Desplegar`, `Automatizar pipeline`

### Component 2 — Descripción

**Propósito section**:
- Start from the parent story's "para [beneficio]" — that is the user value.
- Explain how this specific ticket contributes to delivering that value.
- Always include: `Pertenece a: US-{N} — {Story title}`

**Detalles Específicos section**:
Extract from the User Story and BDD criteria all technical details the developer needs:
- For **backend tickets**: endpoint path, HTTP method, request/response schema, auth requirements, validation rules, status codes.
- For **frontend tickets**: screen/component name, fields, states (loading/error/empty/success), responsive requirements.
- For **DB tickets**: table name, columns (name + type + nullable), indexes, foreign keys, migration rollback strategy.
- For **integration tickets**: third-party API name, auth method, specific endpoints called, rate limits, retry strategy.
- For **test tickets**: test framework, coverage target, specific BDD scenarios to automate.

### Component 3 — Criterios de Aceptación

**Translate BDD → Acceptance Criteria**:
If the parent story has BDD scenarios, translate each "Entonces" clause into an "Expectativa Clara":

```
BDD:  Entonces la vacante cambia al estado "Publicada" y aparece en el portal en < 60s
AC:   La vacante persiste en BD con status = 'published' y visible_at ≤ NOW() + 60s
```

**Pruebas de Validación** — write test steps for:
1. Happy path (corresponds to BDD Scenario 1)
2. Edge case (corresponds to BDD Scenario 2)
3. Error / boundary (corresponds to BDD Scenario 3)

Format each step:
```
Paso 1: Enviar POST /api/vacancies con payload válido y JWT de Recruiter
        → Respuesta: HTTP 201 con body { id, status: "draft", created_at }
Paso 2: Enviar POST /api/vacancies sin el campo "title" (requerido)
        → Respuesta: HTTP 400 con body { error: "title is required" }
Paso 3: Enviar POST /api/vacancies con JWT de Candidate (sin permisos)
        → Respuesta: HTTP 403
```

### Component 4 — Prioridad

Derive from the parent story's MoSCoW category and position in the dependency chain:
- If the story was "Must Have" AND this ticket is depended on by others → **Crítica**
- If the story was "Must Have" AND this ticket is a leaf (no blockers) → **Alta**
- If the story was "Should Have" → **Media**
- If the story was "Could Have" → **Baja**

### Component 5 — Estimación

Apply the complexity drivers from `estimate-effort` skill. State the Fibonacci number and the dominant reason.

### Component 6 — Asignación

Map the layer to the team:
- DB + Backend layers → Backend team
- Frontend layers → Frontend team
- DB + Backend + Frontend in same ticket → Full-stack team (but flag this as a red flag)
- Integration layers involving both FE and BE → Full-stack or split

### Component 7 — Etiquetas

Always include one tag from each dimension:
1. Type: `feature` / `task` / `spike` / `test` / `chore`
2. Layer: `backend` / `frontend` / `database` / `api` / `integrations` / `auth` / `ai-ml`
3. Context: `mvp` / `sprint-1` / `security` / `gdpr` / `performance` (infer from project context)

### Component 8 — Comentarios y Notas

Review the User Story and BDD criteria for:
- Any ambiguity → `❓` open question
- Any technical risk → `⚠️` warning
- Any assumption made by the agent → `🤖` note

Always add at least one of these. Never leave this section empty.

### Component 9 — Referencias

Populate with:
- `User Story: US-{N} — {title}` (always)
- `Bloqueado por: TICKET-{N}` for each ticket this one depends on (if any)
- `Bloquea: TICKET-{N}` for each ticket that depends on this one (if any)
- Any PRD requirement IDs that this ticket addresses (RF-{N})

### Component 10 — Historial

Pre-populate with:
```
| {today's date} | Ticket creado por agente a partir de US-{N} | 🤖 ticket-generator |
```
