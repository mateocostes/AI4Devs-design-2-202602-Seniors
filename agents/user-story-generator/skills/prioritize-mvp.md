# Skill: Prioritize MVP

## Purpose

Given a set of User Stories, produce a prioritized MVP backlog using a 7-criteria scoring model, with a final priority table and explicit written justification.

## Prioritization Framework

### The 7 Criteria

Score each story on every criterion using a **1–3 scale** (1 = Low, 2 = Medium, 3 = High).

---

#### 1. Valor del Negocio (Business Value)
Mide el impacto directo de la historia en el negocio o en los usuarios finales.

| Score | Criterio |
|-------|---------|
| 3 — Alto | Habilita el flujo principal del producto, impulsa retención de usuarios, atrae nuevos segmentos o genera ingresos directamente. |
| 2 — Medio | Mejora una funcionalidad existente, reduce fricción en el uso o tiene impacto moderado en la satisfacción del usuario. |
| 1 — Bajo | Funcionalidad periférica; afecta a menos del 10% de los usuarios o tiene impacto indirecto en el negocio. |

---

#### 2. Urgencia (Urgency)
Mide la presión temporal derivada de necesidades del mercado o compromisos con stakeholders.

| Score | Criterio |
|-------|---------|
| 3 — Alta | Existe un compromiso contractual, fecha de lanzamiento fija, o la ventana competitiva se cierra si no se entrega pronto. |
| 2 — Media | El mercado lo espera pronto, pero no hay una fecha crítica. La demora genera insatisfacción pero no pérdida inmediata. |
| 1 — Baja | No hay presión externa. Puede entregarse en cualquier momento sin consecuencias inmediatas. |

---

#### 3. Dependencias (Dependencies)
Mide si otras historias del backlog dependen de esta para poder implementarse.

| Score | Criterio |
|-------|---------|
| 3 — Bloqueante | 2 o más historias no pueden iniciarse sin que esta esté completada. Es un prerequisito técnico o funcional. |
| 2 — Parcial | Al menos una historia se beneficia de esta, pero puede avanzar en paralelo con limitaciones. |
| 1 — Independiente | Ninguna otra historia en el conjunto depende de esta. Puede entregarse en cualquier orden. |

> **Nota**: Una historia con score 3 en Dependencias sube en la ordenación final aunque su score total sea menor. Se documenta como "bloqueante" en la tabla.

---

#### 4. Coste de Implementación (Implementation Cost)
Evalúa la relación coste-beneficio considerando esfuerzo, recursos y tiempo requeridos.

| Score | Criterio |
|-------|---------|
| 3 — Bajo coste | Historia S o M sin integraciones externas. Alta relación beneficio/esfuerzo. |
| 2 — Coste medio | Historia M o L con algo de complejidad o una integración. Coste justificado. |
| 1 — Alto coste | Historia L o XL, múltiples integraciones, lógica compleja o requiere infraestructura nueva. Baja relación beneficio/esfuerzo. |

> **Atención**: Este criterio es inverso — mayor coste = menor score. Una historia cara puntúa 1, una barata puntúa 3.

---

#### 5. Riesgos y Obstáculos (Risks & Blockers)
Evalúa el riesgo técnico, de negocio u organizacional asociado a la historia.

| Score | Criterio |
|-------|---------|
| 3 — Bajo riesgo | Tecnología conocida, dominio bien definido, sin dependencias externas inciertas. |
| 2 — Riesgo medio | Alguna incertidumbre técnica o de negocio. Se puede mitigar con un spike o una PoC acotada. |
| 1 — Alto riesgo | Tecnología no probada, requisitos ambiguos, dependencia de terceros incierta o impacto alto si falla. |

> **Regla**: Si una historia puntúa 1 en Riesgos, añadir una recomendación de spike en el rationale antes de incluirla en un sprint.

---

#### 6. Feedback del Usuario (User Feedback)
Mide cuánto respaldan los usuarios (actuales o potenciales) esta funcionalidad.

| Score | Criterio |
|-------|---------|
| 3 — Demanda clara | La funcionalidad ha sido solicitada explícitamente por usuarios, validada en entrevistas o identificada como pain point crítico. |
| 2 — Demanda inferida | La funcionalidad responde a un problema conocido del dominio aunque no haya sido explícitamente pedida por usuarios. |
| 1 — Sin evidencia | No hay datos de usuarios que respalden esta historia. Se basa en suposiciones del equipo. |

---

#### 7. Madurez Tecnológica (Technology Maturity)
Evalúa la viabilidad y madurez de la solución tecnológica propuesta.

| Score | Criterio |
|-------|---------|
| 3 — Madura | Tecnología consolidada, ya usada en el stack del proyecto, con patrones establecidos en el equipo. |
| 2 — Aceptable | Tecnología estable pero nueva para el equipo, o que requiere una integración no probada aún en este proyecto. |
| 1 — Experimental | Tecnología emergente, en beta, o cuya viabilidad no ha sido validada. Requiere investigación previa. |

---

### Step 1 — Score Each Story

For each story, assign a score 1–3 on every criterion and calculate the **Total Score** (sum of all 7):

| Criterio | Peso | Min | Max |
|----------|------|-----|-----|
| Valor del Negocio | ×1 | 1 | 3 |
| Urgencia | ×1 | 1 | 3 |
| Dependencias | ×1 | 1 | 3 |
| Coste de Implementación | ×1 | 1 | 3 |
| Riesgos y Obstáculos | ×1 | 1 | 3 |
| Feedback del Usuario | ×1 | 1 | 3 |
| Madurez Tecnológica | ×1 | 1 | 3 |
| **TOTAL** | | **7** | **21** |

**Score thresholds:**
- 17–21 → Must Have
- 12–16 → Should Have
- 8–11 → Could Have
- 7 → Won't Have (this sprint)

**Rule**: No more than 60% of stories can be "Must Have". If all stories score 17+, re-evaluate — the scoring is likely inflated.

---

### Step 2 — Apply Dependency Override

After scoring, check for bloqueante dependencies (score 3 in Dependencias):
- A story that is bloqueante for another must appear **before** it in the final order, even if its total score is lower.
- Document this override explicitly in the table with the label `↑ Bloqueante`.

---

### Step 3 — Final Priority Table

```markdown
| Prioridad | Historia | Negocio | Urgencia | Depend. | Coste | Riesgo | Feedback | Madurez | Total | Categoría |
|-----------|----------|---------|----------|---------|-------|--------|----------|---------|-------|-----------|
| 1 | US-001: Publicar vacante | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 21 | Must Have ↑ Bloqueante |
| 2 | US-002: Aplicar a vacante | 3 | 3 | 2 | 2 | 3 | 3 | 3 | 19 | Must Have |
| 3 | US-003: Mover candidato en pipeline | 3 | 2 | 2 | 3 | 3 | 2 | 3 | 18 | Must Have |
| 4 | US-004: Programar entrevista | 2 | 2 | 1 | 2 | 2 | 2 | 2 | 13 | Should Have |
| 5 | US-005: Dashboard de métricas | 1 | 1 | 1 | 2 | 3 | 1 | 3 | 12 | Should Have |
```

---

### Step 4 — Written Rationale

Write 3 paragraphs addressing:

1. **Justificación del núcleo del MVP**: ¿Qué historias forman el flujo mínimo viable y por qué? Referencia su score en Valor del Negocio y Urgencia.
2. **Historias diferidas**: ¿Qué se ha dejado fuera del Must Have y cuál es el coste de esa decisión? Referencia Feedback del Usuario y Urgencia.
3. **Notas de riesgo**: Para cualquier historia con Riesgo ≤ 2 o Madurez ≤ 2, recomendar un spike o una validación técnica previa antes de iniciar el sprint.

---

## MVP Heuristic

A healthy MVP backlog answers YES to all of these:
- [ ] ¿Puede un usuario completar el job-to-be-done principal solo con las historias "Must Have"?
- [ ] ¿Hay al menos una historia "Must Have" por cada actor principal del producto?
- [ ] ¿Las historias "Must Have" representan ≤ 60% del total?
- [ ] ¿El esfuerzo acumulado de las "Must Have" cabe en el runway definido en el input?
- [ ] ¿Todas las dependencias bloqueantes están ordenadas antes de las historias que las necesitan?
- [ ] ¿Las historias con Riesgo = 1 o Madurez = 1 tienen un spike recomendado?
