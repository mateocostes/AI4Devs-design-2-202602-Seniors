# Skill: Evaluate INVEST

## Purpose

Audit each drafted User Story against the 6 INVEST dimensions and produce a structured evaluation table. Rewrite the story if it fails any dimension.

## Evaluation Process

### Phase 1 — Initial Audit

For each story, answer these 6 questions:

1. **Independent**: If this story were the only item in a sprint, could the team deliver and demo it? (Yes = Pass)
2. **Negotiable**: Does the story describe a user need without prescribing the UI or implementation? (Yes = Pass)
3. **Valuable**: Can you state in one sentence who benefits and how? (Yes = Pass)
4. **Estimable**: Could a mid-level developer give a rough T-shirt size after reading this? (Yes = Pass)
5. **Small**: Can a single developer complete this within the sprint duration? (Yes = Pass, unless size is explicitly XL → split it)
6. **Testable**: Do the BDD scenarios cover success, edge case, and failure unambiguously? (Yes = Pass)

### Phase 2 — Issue Resolution

For each dimension that fails or is partial:

| Failure Type | Resolution |
|---|---|
| **Not Independent** | Identify the dependency. Either restructure the story to remove it, or document the dependency explicitly and mark it as a blocker relationship. |
| **Not Negotiable** | Remove implementation details. Rewrite the action to focus on the goal, not the how. |
| **Not Valuable** | Find the real user motivation. Ask "why does the user want this?" until you reach a genuine need. |
| **Not Estimable** | The story is either too vague (add scope constraints) or too large (split it). |
| **Not Small** | Apply a splitting pattern from the `generate-user-stories` skill. |
| **Not Testable** | Rewrite the BDD "Entonces" clauses to reference specific, observable outcomes. |

### Phase 3 — Produce the Table

After resolution, produce the final INVEST table for each story:

```markdown
| Dimensión    | Estado | Nota                                                        |
|--------------|--------|-------------------------------------------------------------|
| Independent  | ✅     | No depende de otras historias en este conjunto              |
| Negotiable   | ✅     | Describe el objetivo del usuario, no la implementación      |
| Valuable     | ✅     | Beneficio directo para el Recruiter: reduce tiempo de criba |
| Estimable    | ✅     | Alcance claro, comparable con historias previas del equipo  |
| Small        | ⚠️     | Estimada M, en el límite superior — monitorizar en sprint   |
| Testable     | ✅     | 3 escenarios BDD con outcomes verificables                  |
```

## Status Codes

| Icon | Meaning |
|------|---------|
| ✅ | Passes the dimension without caveats |
| ⚠️ | Partial pass — issue noted and mitigated, but worth monitoring |
| ❌ | Fails — story was rewritten to address this (note the change made) |

## Common INVEST Traps by Domain

### SaaS / B2B Tools
- **Independent trap**: Admin configuration stories often block user-facing stories. Resolve by assuming configuration exists, or by generating the config story first.
- **Valuable trap**: "As an admin, I want to see audit logs" — valuable to the business/compliance, not to the admin personally. Reframe: "so that we can identify unauthorized access and meet compliance requirements."

### ATS / HR Tools
- **Negotiable trap**: Recruiters often request specific UI ("a Kanban board with drag-and-drop"). Separate the UI request into a sub-note (could be part of definition of done) and keep the story goal-focused.
- **Testable trap**: Matching/scoring features are hard to test deterministically. Define thresholds: "Entonces el candidato aparece en la lista de recomendados **con un score superior a 70**."

### E-learning
- **Small trap**: "As a student, I want to complete a course" covers enrollment, video playback, quizzes, and certification — clearly an epic. Split ruthlessly.
