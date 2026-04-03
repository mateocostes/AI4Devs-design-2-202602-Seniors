# Rule: Ticket Structure

## Purpose

Every generated ticket MUST include all 10 components listed below, in this order. A ticket missing any component is considered incomplete and must be regenerated.

---

## Component 1 — Título

**Format**: `[TIPO] Acción + Contexto + Resultado esperado`

- Must be self-explanatory to any team member without reading the description.
- Max 80 characters.
- Prefix with ticket type in brackets: `[FEAT]`, `[BUG]`, `[TASK]`, `[SPIKE]`, `[CHORE]`.
- Use imperative verb: "Implementar", "Añadir", "Corregir", "Configurar", "Migrar".

**Good**: `[FEAT] Implementar endpoint POST /vacancies con validación de campos obligatorios`
**Bad**: `[FEAT] Vacantes`

---

## Component 2 — Descripción

Two mandatory sub-sections:

### Propósito
- Why this ticket exists. What user need or business goal it serves.
- Link back to the parent User Story: `Pertenece a: US-{N}: {Title}`.
- 2–4 sentences maximum.

### Detalles Específicos
- Technical context, constraints, and implementation notes the developer needs.
- Include: API contracts, data schema changes, UI specs, edge cases to handle, performance targets.
- Use numbered or bulleted lists for clarity.
- If this ticket depends on another being merged first, state it explicitly here.

---

## Component 3 — Criterios de Aceptación

Two mandatory sub-sections:

### Expectativas Claras
- Numbered list of conditions that must be true when the ticket is done.
- Each criterion is binary: done or not done.
- Written from the perspective of the reviewer/tester, not the developer.

### Pruebas de Validación
- Specific steps or test cases to verify completion.
- Format: `Paso N: {action} → {expected result}`.
- Include at minimum: one happy path test, one edge case test, one error/negative test.

---

## Component 4 — Prioridad

Assign one of four levels with a one-line justification:

| Nivel | Criterio |
|-------|---------|
| **Crítica** | Bloquea a otros tickets o al sprint actual. Sin esto, el equipo no puede avanzar. |
| **Alta** | Parte del flujo principal del MVP. Debe entregarse en el sprint actual. |
| **Media** | Mejora importante pero el sistema funciona sin ella. Puede pasar al siguiente sprint. |
| **Baja** | Pulido, optimización menor o funcionalidad secundaria. Backlog de refinement. |

Format: `Prioridad: {Nivel} — {one-line justification}`

---

## Component 5 — Estimación de Esfuerzo

Use Fibonacci story points: **1, 2, 3, 5, 8, 13**

| Puntos | Descripción |
|--------|-------------|
| 1 | Cambio trivial. < 1 hora. Config, texto, estilo menor. |
| 2 | Tarea simple. 1–3 horas. CRUD básico, ajuste de lógica existente. |
| 3 | Tarea estándar. Medio día. Feature slice completo sin integraciones. |
| 5 | Tarea compleja. 1–2 días. Lógica de negocio moderada o integración simple. |
| 8 | Tarea grande. 2–3 días. Múltiples capas, integración externa o estado complejo. |
| 13 | Demasiado grande. Debe dividirse antes de entrar en sprint. |

Format: `Estimación: {N} puntos de historia — {one-line rationale}`

**Rule**: If the estimate is 13 points, the ticket MUST be split. Document the split in the output.

---

## Component 6 — Asignación

Specify the responsible team or role (not an individual name, since team composition is unknown):

| Equipo | Trabajo típico |
|--------|---------------|
| **Frontend** | UI components, state management, routing, forms |
| **Backend** | API endpoints, business logic, database queries |
| **Full-stack** | Features that require coordinated FE + BE work |
| **DevOps / Infra** | CI/CD, infrastructure, deployment, monitoring |
| **QA** | Test automation, exploratory testing, regression |
| **Data / ML** | AI model integration, data pipelines, analytics |

Format: `Asignado a: {Team} — {brief reason why this team owns it}`

---

## Component 7 — Etiquetas (Tags)

Include tags from each of these three dimensions:

### Tipo
`feature` | `bug` | `task` | `spike` | `chore` | `refactor` | `test`

### Capa técnica
`frontend` | `backend` | `api` | `database` | `infra` | `auth` | `ai-ml` | `integrations` | `ui-ux`

### Contexto de sprint/producto
`sprint-{N}` | `mvp` | `v1.0` | `v1.1` | `tech-debt` | `security` | `gdpr` | `performance`

Format: `` `tag1` `tag2` `tag3` `` (inline code blocks)

---

## Component 8 — Comentarios y Notas

- Open space for implementation notes, open questions, and team discussions.
- Pre-populate with any relevant notes derived from the User Story or BDD criteria.
- Flag open questions with `❓` prefix.
- Flag implementation risks with `⚠️` prefix.
- Flag decisions made by the agent with `🤖` prefix (so the team knows to validate).

Format:
```
**Notas:**
- 🤖 Se asume que el endpoint usará JWT Bearer token para autenticación.
- ❓ ¿Se requiere paginación en la respuesta o se devuelve la lista completa?
- ⚠️ El envío de SMS puede fallar en números internacionales — considerar fallback a email.
```

---

## Component 9 — Enlaces y Referencias

- Link to the parent User Story: `US-{N}`
- Link to related tickets (blocking or blocked by): `TICKET-{N}`
- Link to relevant external docs (API docs, design specs, architecture diagrams)
- If the ticket implements a requirement from the PRD, reference it: `RF-{N}`

Format:
```
**Referencias:**
- User Story: US-001 — {Title}
- Bloquea: TICKET-{N} — {Title}
- Bloqueado por: TICKET-{N} — {Title}
- Requisito: RF-005 — {Description}
- Documentación: {name} — {URL or file path}
```

---

## Component 10 — Historial de Cambios

Pre-populate with the creation entry. Leave placeholders for future entries.

Format:
```
**Historial:**
| Fecha | Cambio | Autor |
|-------|--------|-------|
| {ISO date} | Ticket creado por agente a partir de US-{N} | 🤖 ticket-generator |
| — | — | — |
```

---

## Mandatory Completeness Check

Before finalizing each ticket, verify:
- [ ] Título ≤ 80 chars, has type prefix, uses imperative verb
- [ ] Descripción has both Propósito and Detalles Específicos
- [ ] Criterios de Aceptación has both Expectativas and Pruebas de Validación (min 3 steps each)
- [ ] Prioridad has level + justification
- [ ] Estimación uses Fibonacci, has rationale, is not 13 (if 13 → split)
- [ ] Asignación names a team with reason
- [ ] Etiquetas cover all 3 dimensions
- [ ] Comentarios has at least one note (🤖, ❓, or ⚠️)
- [ ] Referencias links to parent US and any blocking/blocked tickets
- [ ] Historial has creation entry
