# Skill: Estimate Complexity

## Purpose

Assign a T-shirt size (S / M / L / XL) to each User Story based on a consistent set of complexity drivers, and provide a one-line rationale for the estimate.

## Size Definitions

| Size | Dev Days (approx.) | Description |
|------|--------------------|-------------|
| **S** | < 1 day | Simple UI change, single CRUD endpoint, config toggle, read-only display |
| **M** | 1–3 days | Full feature slice: frontend + backend + unit tests. Some business logic. |
| **L** | 3–5 days | Complex logic, multiple integrations, significant state management, or performance constraints |
| **XL** | > 5 days | Must be split. Too large for a single sprint item. |

## Complexity Drivers

Evaluate each driver and add weight to the estimate:

| Driver | +Weight | Examples |
|--------|---------|---------|
| New data model or schema migration | +1 | First time storing a new entity |
| Third-party API integration | +1 per integration | OAuth flow, external webhook |
| Real-time / async behavior | +1 | WebSocket, queue processing, polling |
| Complex business rules / conditionals | +1 | Permission matrix, dynamic pricing, scoring |
| File upload / processing | +1 | CV parsing, image resize, bulk import |
| Cross-cutting concern | +1 | Audit log, multi-language, accessibility |
| Significant UI complexity | +1 | Drag-and-drop, rich text editor, calendar |
| Performance constraint defined | +1 | "< 300ms p95", pagination on large datasets |
| New team territory (unfamiliar domain) | +1 | First SAML integration, first ML model call |

**Scoring:**
- 0 drivers → S
- 1 driver → S–M border, lean M if any doubt
- 2 drivers → M
- 3 drivers → M–L border, lean L
- 4+ drivers → L or XL

## Rationale Format

The rationale is a single sentence that names the dominant complexity driver:

- `S — Consulta de solo lectura sobre datos ya existentes, sin lógica adicional.`
- `M — Requiere nuevo endpoint, lógica de validación de estado y actualización en tiempo real del pipeline.`
- `L — Integración con Google Calendar API + Microsoft Graph para disponibilidad cruzada, manejo de zonas horarias y conflictos de agenda.`
- `XL — Cubre todo el ciclo de evaluación; debe descomponerse en: crear scorecard, completar evaluación, consolidar resultados.`

## XL Handling

If a story estimates XL:
1. Do NOT include it as-is.
2. Split it into 2–4 M/L stories using the splitting patterns from the `generate-user-stories` skill.
3. Number the sub-stories as US-003a, US-003b, etc.
4. Add a note: `*Esta historia fue dividida desde el épico "{Epic name}" por superar el umbral de tamaño.*`

## Team Context Adjustment

If the input specifies team size or sprint duration, adjust estimates accordingly:
- Small team (1–2 devs) or 1-week sprints: be more conservative — stories that are M in a normal team become L.
- Experienced full-stack team with established patterns: S stories may be even faster; don't underestimate M due to test coverage requirements.
