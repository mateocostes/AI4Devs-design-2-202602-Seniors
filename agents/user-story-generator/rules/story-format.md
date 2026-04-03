# Rule: Story Format

## Purpose

Enforces the structure and writing conventions for every generated User Story.

## Story Template

Each story must follow this exact structure:

```
### US-{N}: {Descriptive Title}

**Historia:**
Como **{rol}**, quiero **{acción concreta}**, para **{beneficio medible o motivación}**.

**Criterios de Aceptación:**

**Escenario 1: {nombre del escenario — happy path}**
- **Dado que** {contexto o precondición}
- **Cuando** {acción del usuario o evento}
- **Entonces** {resultado observable y verificable}

**Escenario 2: {nombre del escenario — variante o edge case}**
- **Dado que** {contexto o precondición}
- **Cuando** {acción del usuario o evento}
- **Entonces** {resultado observable y verificable}

**Escenario 3: {nombre del escenario — error o límite}**
- **Dado que** {contexto o precondición}
- **Cuando** {acción del usuario o evento}
- **Entonces** {resultado observable y verificable}

**Estimación:** {S / M / L} — {1-line rationale}

**Evaluación INVEST:**
| Dimensión | Estado | Nota |
|-----------|--------|------|
| Independent | ✅ / ⚠️ / ❌ | ... |
| Negotiable  | ✅ / ⚠️ / ❌ | ... |
| Valuable    | ✅ / ⚠️ / ❌ | ... |
| Estimable   | ✅ / ⚠️ / ❌ | ... |
| Small       | ✅ / ⚠️ / ❌ | ... |
| Testable    | ✅ / ⚠️ / ❌ | ... |
```

## Writing Guidelines

### Roles
- Use specific, named roles — never "usuario" generically. Derive roles from the product description.
- Examples of good roles: `Recruiter`, `Hiring Manager`, `Candidate`, `HR Admin`, `Instructor`, `Student`.
- Avoid abstract roles: `system user`, `person`, `actor`.

### Actions
- Use first-person present tense: "quiero **ver** / **crear** / **filtrar** / **recibir**".
- The action must be concrete — one specific thing, not a broad capability.
- Bad: "quiero gestionar mis candidatos" → Good: "quiero ver el estado actual de cada candidato en el pipeline".

### Benefits
- The benefit must explain *why* the user wants this, not restate the action.
- It should be measurable or reference a real user need.
- Bad: "para poder gestionar mejor" → Good: "para identificar rápidamente los candidatos bloqueados y tomar acción antes de perderlos".

### BDD Scenarios
- Each story requires exactly 3 scenarios: happy path, alternative/edge case, and error/boundary.
- "Dado que" sets context, not actions.
- "Cuando" describes a single user action or system event.
- "Entonces" must be observable — something a test can verify (UI element appears, email sent, data saved, error shown).
- Avoid vague "entonces": "Entonces el sistema funciona correctamente" → Bad.

### Numbering
- Stories are numbered sequentially: US-001, US-002, etc.
- If a story is split from a larger one, use: US-003a, US-003b.

## Language
- Write in the same language as the product description input.
- Be consistent: do not mix languages within a story.
