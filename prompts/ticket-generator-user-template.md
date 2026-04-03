# User Prompt Template: Ticket Generator

Use this template to generate work tickets from one or more User Stories.

---

## Template

```
A partir de las siguientes User Stories, genera todos los tickets de trabajo necesarios
para su implementación. Cada ticket debe incluir los 10 componentes definidos:
título, descripción (propósito + detalles), criterios de aceptación (expectativas +
pruebas de validación), prioridad, estimación en puntos de historia (Fibonacci),
asignación de equipo, etiquetas, comentarios/notas, referencias y historial de cambios.

Descompón cada historia por capas técnicas (BD, backend, frontend, integraciones, tests)
y genera un mapa de dependencias entre tickets.

---
USER STORIES:
[Pega aquí las User Stories con sus criterios de aceptación BDD]
---

Contexto del proyecto: [nombre, stack tecnológico, sprint actual]
Output language: [Spanish / English]
Output file: output/[project-slug]/TICKETS.md
```

---

## Ejemplo — LTI ATS: US-001

```
A partir de las siguientes User Stories, genera todos los tickets de trabajo necesarios
para su implementación. Cada ticket debe incluir los 10 componentes definidos:
título, descripción (propósito + detalles), criterios de aceptación (expectativas +
pruebas de validación), prioridad, estimación en puntos de historia (Fibonacci),
asignación de equipo, etiquetas, comentarios/notas, referencias y historial de cambios.

Descompón cada historia por capas técnicas (BD, backend, frontend, integraciones, tests)
y genera un mapa de dependencias entre tickets.

---
USER STORIES:

### US-001: Publicar vacante en portal propio y LinkedIn

**Historia:**
Como **Recruiter**, quiero **publicar una vacante en el portal de empleo de LTI y en LinkedIn
con un solo clic**, para **reducir el tiempo de publicación multicanal de 30 minutos a menos
de 2 minutos y llegar a más candidatos desde el primer día**.

**Criterios de Aceptación:**

**Escenario 1: Publicación exitosa en ambos canales**
- **Dado que** el Recruiter está autenticado y tiene una vacante en estado "Borrador" con
  todos los campos obligatorios completados (título, descripción, ubicación, tipo de contrato)
- **Cuando** hace clic en "Publicar" y selecciona los canales "Portal LTI" y "LinkedIn"
- **Entonces** la vacante cambia al estado "Publicada", aparece en el portal público en menos
  de 60 segundos, y se crea un Job Posting en LinkedIn con el ID de referencia externo guardado

**Escenario 2: Publicación solo en portal (sin LinkedIn conectado)**
- **Dado que** el Recruiter no ha conectado su cuenta de LinkedIn a LTI
- **Cuando** hace clic en "Publicar" sin seleccionar el canal LinkedIn
- **Entonces** la vacante se publica solo en el portal de LTI y se muestra un banner:
  "Conecta LinkedIn para publicar en más canales"

**Escenario 3: Error por campo obligatorio faltante**
- **Dado que** el Recruiter tiene una vacante en "Borrador" sin descripción completada
- **Cuando** intenta hacer clic en "Publicar"
- **Entonces** el botón "Publicar" está deshabilitado y se muestra el mensaje de validación:
  "Completa todos los campos obligatorios antes de publicar"

**Estimación:** M — Requiere endpoint de publicación, integración LinkedIn Jobs API y
actualización de estado en tiempo real.

**Evaluación INVEST:**
| Dimensión | Estado | Nota |
|-----------|--------|------|
| Independent | ✅ | No depende de otras historias del conjunto |
| Negotiable | ✅ | Describe el objetivo, no la UI específica |
| Valuable | ✅ | Directo al core del producto: atraer candidatos |
| Estimable | ✅ | Alcance claro con stack conocido |
| Small | ⚠️ | M en el límite — la integración LinkedIn puede requerir spike |
| Testable | ✅ | 3 escenarios BDD con outcomes verificables |

---

Contexto del proyecto:
- Proyecto: LTI ATS
- Stack: NestJS (backend), React + TypeScript (frontend), PostgreSQL, Redis, AWS
- Integración LinkedIn: LinkedIn Jobs API v2 con OAuth 2.0 (ya investigada, acceso aprobado)
- Sprint actual: Sprint 1 (primeras 2 semanas del MVP)
- Equipo: 2 devs fullstack, 1 backend senior, 1 frontend

Output language: Spanish
Output file: output/lti-ats/TICKETS.md
```
