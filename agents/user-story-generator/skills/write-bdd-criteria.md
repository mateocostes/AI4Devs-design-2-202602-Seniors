# Skill: Write BDD Acceptance Criteria

## Purpose

Generate 3 BDD scenarios per User Story that are specific, testable, and cover the happy path, an edge case, and an error/boundary condition.

## The 3 Required Scenarios

Every story requires exactly these three scenario types:

### Scenario 1 — Happy Path
The standard flow where everything works as expected. The user achieves their goal without interruption.
- "Dado que" sets the baseline context (user is logged in, data exists, permissions are correct).
- "Cuando" describes the primary action.
- "Entonces" confirms the successful outcome.

### Scenario 2 — Alternative / Edge Case
A valid but non-standard path. The system handles a variation correctly.
Examples: empty state, maximum limit reached, optional fields left blank, different user permission level, concurrent action.

### Scenario 3 — Error / Boundary Condition
An invalid input or failed operation. The system responds with appropriate feedback.
Examples: required field missing, invalid format, unauthorized action, network timeout, duplicate entry, file too large.

## Writing Rules

### "Dado que" (Given)
- Describes the system state, not a user action.
- Include relevant preconditions: user role, data state, system state.
- Use the past perfect or present state: "el usuario **está** autenticado como Recruiter", "**existe** una vacante en estado Borrador".
- Do NOT use "Dado que el usuario hace clic en...". That is a "Cuando".

### "Cuando" (When)
- Describes exactly ONE user action or system event.
- Use present tense, active voice: "el usuario **envía** el formulario", "el sistema **recibe** la notificación".
- Be specific about the action: "hace clic en 'Publicar vacante'" is acceptable in AC (unlike in the story itself).

### "Entonces" (Then)
- Describes the observable result that a tester or automated test can verify.
- Must reference something visible or measurable: UI element, email sent, database state, HTTP response.
- Use specific values where relevant: "muestra el mensaje '**Vacante publicada correctamente**'", "envía un email a la dirección registrada".
- Avoid vague outcomes: "funciona correctamente", "se actualiza", "el sistema responde".

### Multiple "Entonces" (And)
- If the outcome has 2–3 verifiable results, use "**Y**" to chain them.
- Max 3 assertions per scenario to keep them focused.

## Examples

**Good BDD scenario:**
```
Escenario 1: Publicación exitosa de vacante
- Dado que el Recruiter está autenticado y tiene una vacante en estado "Borrador" con todos los campos requeridos completos
- Cuando hace clic en el botón "Publicar"
- Entonces la vacante cambia al estado "Publicada"
- Y aparece en el portal de empleo público en menos de 60 segundos
- Y el Recruiter recibe una notificación en pantalla: "Vacante publicada correctamente"
```

**Bad BDD scenario (do not write like this):**
```
Escenario: El usuario publica
- Dado que el usuario quiere publicar
- Cuando hace cosas en la pantalla
- Entonces la vacante se publica y todo funciona bien
```

## Domain-Specific Patterns

For each common domain, use these naming conventions in the "Dado que":

| Domain context | Suggested "Dado que" setup |
|---|---|
| ATS / Recruiting | "el Recruiter está autenticado y existe una vacante con N candidatos en fase X" |
| E-commerce | "el Cliente tiene X artículos en el carrito y está en la página de checkout" |
| E-learning | "el Estudiante está inscrito en el curso Y y ha completado el módulo N" |
| SaaS Admin | "el Admin tiene rol de superadmin y accede a la sección de configuración" |
