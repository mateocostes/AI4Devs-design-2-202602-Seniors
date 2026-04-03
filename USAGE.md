# IA4Devs — Guía de Uso de Agentes

Guía completa para usar los agentes disponibles. Incluye slash commands para la terminal de Claude Code y comandos en formato prompt para Claude.ai o la API.

---

## Slash Commands (Claude Code CLI)

Los comandos están definidos en `.claude/commands/` y se invocan directamente desde la terminal con `/nombre-comando [argumentos]`.

### Referencia rápida

| Comando | Qué hace | Output |
|---------|----------|--------|
| `/generate-prd [contexto]` | Genera PRD completo (15 secciones, 3 partes) | `output/<slug>/PRD.md` |
| `/generate-stories [contexto o PRD]` | Genera User Stories INVEST con BDD y priorización | `output/<slug>/USER-STORIES.md` |
| `/prioritize-stories [lista de historias]` | Prioriza backlog con 7 criterios de scoring | Sección de priorización |
| `/generate-tickets [user stories]` | Descompone stories en tickets con 10 componentes | `output/<slug>/TICKETS.md` |
| `/generate-spike [funcionalidad]` | Crea ticket de investigación técnica (timebox 2 días) | Ticket `[SPIKE]` |
| `/enrich-ticket [ticket incompleto]` | Completa y valida los 10 componentes de un ticket | Ticket enriquecido |

---

### Ejemplos de uso en terminal

#### `/generate-prd` — Generar PRD del LTI ATS

```
/generate-prd Producto: LTI ATS — sistema de selección de personal de nueva generación.
Usuarios: Recruiter, Hiring Manager, Candidate, HR Admin.
Problema: los ATS actuales digitalizan sin transformar; son lentos, poco colaborativos y sin IA.
Stack: NestJS, React+TypeScript, PostgreSQL, Redis, OpenAI GPT-4o, AWS.
Integraciones: LinkedIn Jobs API, Google Calendar, Outlook, Zoom, BambooHR, Stripe, SendGrid.
Modelo de negocio: SaaS B2B por número de empleados — Starter 199€/mes, Growth 599€/mes, Enterprise negociado.
Equipo: 4 devs, sprints de 2 semanas, beta privada en 6 meses.
Output file: output/lti-ats/PRD.md
```

---

#### `/generate-stories` — Generar User Stories desde el PRD

```
/generate-stories Genera 5 User Stories para el LTI ATS priorizando las épicas
Pipeline de Candidatos, Publicación de Vacantes y Evaluación Colaborativa.
Restricciones: equipo de 4 devs (2 fullstack, 1 backend, 1 frontend), sprints de 2 semanas.

Contexto del producto: LTI es un ATS SaaS B2B con IA generativa para cribado de CVs,
colaboración en tiempo real entre reclutadores y hiring managers, y analytics predictivo.
Roles: Recruiter, Hiring Manager, Candidate, HR Admin.
Stack: NestJS, React, PostgreSQL, OpenAI GPT-4o, AWS.
Output file: output/lti-ats/USER-STORIES.md
```

---

#### `/prioritize-stories` — Priorizar un backlog existente

```
/prioritize-stories Prioriza las siguientes historias para el MVP del LTI ATS.
Equipo de 4 devs, sprints de 2 semanas, 6 meses de runway.

US-001: Como Recruiter, quiero publicar una vacante en LinkedIn y el portal propio con un clic, para reducir el tiempo de publicación multicanal a menos de 2 minutos.
US-002: Como Recruiter, quiero mover candidatos entre fases del pipeline, para tener visibilidad del estado de cada proceso en tiempo real.
US-003: Como Candidate, quiero aplicar a una vacante sin crear cuenta, para postularme en menos de 5 minutos.
US-004: Como Hiring Manager, quiero completar un scorecard estructurado por competencias, para tomar decisiones basadas en datos comparables.
US-005: Como Recruiter, quiero recibir el scoring automático del CV de cada candidato, para reducir el cribado manual de 15 minutos a 30 segundos.
```

---

#### `/generate-tickets` — Generar tickets desde una User Story

```
/generate-tickets Descompón la siguiente User Story en tickets por capas técnicas.
Proyecto: LTI ATS. Stack: NestJS, React+TypeScript, PostgreSQL, Redis, AWS. Sprint 1.
Equipo: 2 fullstack, 1 backend senior, 1 frontend.

US-001: Publicar vacante en portal propio y LinkedIn

Como Recruiter, quiero publicar una vacante simultáneamente en el portal de LTI y en LinkedIn
con un solo clic, para reducir el tiempo de publicación multicanal a menos de 2 minutos.

BDD Escenario 1 (happy path):
- Dado que el Recruiter tiene una vacante en "Borrador" con todos los campos completos y LinkedIn conectado
- Cuando selecciona ambos canales y hace clic en "Publicar"
- Entonces la vacante cambia a "Publicada", aparece en el portal en < 60s y se crea el Job Posting en LinkedIn

BDD Escenario 2 (LinkedIn no conectado):
- Dado que el Recruiter no tiene LinkedIn vinculado
- Cuando publica sin seleccionar LinkedIn
- Entonces se publica solo en el portal y aparece el banner "Conecta LinkedIn para más canales"

BDD Escenario 3 (campo obligatorio faltante):
- Dado que la vacante no tiene descripción
- Cuando intenta publicar
- Entonces el botón está deshabilitado y aparece el error de validación
```

---

#### `/generate-spike` — Crear spike técnico

```
/generate-spike Investigar la viabilidad de usar OpenAI GPT-4o para el scoring automático
de CVs en el LTI ATS. Necesitamos saber si la latencia de respuesta es < 60 segundos para
CVs de hasta 5 páginas, y si el coste por CV es asumible con el modelo de pricing actual.
Esta decisión desbloquea US-005 (Cribado automático con IA).
Proyecto: lti-ats. Sprint 1.
```

---

#### `/enrich-ticket` — Completar un ticket incompleto

```
/enrich-ticket
Título: Implementar endpoint de publicación de vacante
Descripción: Crear el endpoint para publicar vacantes.
Criterios: Que funcione correctamente.
Prioridad: Alta
Estimación: 5 puntos
Asignado a: Backend

Contexto: pertenece a US-001 del LTI ATS — publicación multicanal de vacantes.
Stack: NestJS, PostgreSQL, LinkedIn Jobs API. Sprint 1.
```

---

---

## Pipeline completo

Los agentes están diseñados para trabajar en secuencia. El output de cada uno alimenta el siguiente:

```
Descripción del proyecto
        │
        ▼
┌───────────────────┐
│  doc-generator    │  →  output/<slug>/PRD.md
│  (Senior PM)      │
└───────────────────┘
        │
        ▼
┌───────────────────┐
│ user-story-       │  →  output/<slug>/USER-STORIES.md
│ generator (PO)    │
└───────────────────┘
        │
        ▼
┌───────────────────┐
│ ticket-generator  │  →  output/<slug>/TICKETS.md
│ (Eng Lead)        │
└───────────────────┘
```

---

## Agente 1 — `doc-generator`

**Rol:** Senior Product Manager con experiencia en SaaS B2B.
**Input:** Descripción del proyecto.
**Output:** `output/<slug>/PRD.md` — documento de 15 secciones en 3 partes.

**Archivos de referencia:**
- System prompt: [`prompts/doc-generator-system.md`](prompts/doc-generator-system.md)
- Template de usuario: [`prompts/doc-generator-user-template.md`](prompts/doc-generator-user-template.md)

---

### Comando 1.1 — Generar PRD completo desde una descripción

```
Actúa como un senior product manager con experiencia en productos SaaS B2B.

Basándote en el siguiente contexto, genera un PRD completo que incluya:
- Objetivos y métricas de éxito
- Stakeholders
- User stories representativas
- Requisitos técnicos (funcionales y no funcionales)
- Riesgos potenciales y mitigaciones
- Lean Canvas, casos de uso, modelo de datos, diseño de sistema y diagrama C4
- Criterios de aceptación globales

Además, estructura el plan de implementación en fases secuenciales donde cada fase:
- Tenga dependencias explícitas de fases anteriores
- Incluya criterios de aceptación verificables (ejecutables por un agente en 5–15 min)
- Defina explícitamente qué NO debe cambiar en esa fase

Incluye también una sección "Non-Goals" con lo que está fuera del alcance de esta versión.

---
CONTEXTO DEL PRODUCTO:

Producto: [nombre del producto]
Usuarios objetivo: [roles principales]
Problema principal: [problema que resuelve]
Restricciones conocidas: [equipo, presupuesto, timeline]
Stack tecnológico: [preferencias técnicas]
Integraciones externas: [servicios de terceros]
Modelo de negocio: [cómo genera ingresos]
---

Output language: Spanish
Output file: output/[slug]/PRD.md
```

---

### Comando 1.2 — Regenerar solo la sección de arquitectura de un PRD existente

```
Tengo el siguiente PRD parcial. Necesito que regeneres únicamente las secciones
de arquitectura (secciones 8–12): Lean Canvas, Casos de Uso, Modelo de Datos,
Diseño de Sistema y Diagrama C4. El resto del documento no debe cambiar.

Contexto técnico adicional: [stack, integraciones, restricciones]

PRD existente:
[pega aquí el contenido actual del PRD]
```

---

### Comando 1.3 — Generar solo el plan de implementación por fases

```
A partir del siguiente PRD, genera únicamente la sección 13 (Fases de Implementación),
la sección 14 (Non-Goals) y la sección 15 (Criterios de Aceptación Globales).

Cada fase debe:
- Tener dependencias explícitas de fases anteriores
- Incluir criterios de aceptación verificables por un agente en 5–15 minutos
- Definir qué NO debe cambiar en esa fase

Contexto del equipo: [tamaño, sprints, runway]

PRD de referencia:
[pega aquí el PRD o sus secciones relevantes]
```

---

## Agente 2 — `user-story-generator`

**Rol:** Senior Product Owner con experiencia en metodologías ágiles.
**Input:** Descripción del producto o PRD generado.
**Output:** `output/<slug>/USER-STORIES.md` — historias INVEST con BDD y priorización.

**Archivos de referencia:**
- System prompt: [`prompts/user-story-generator-system.md`](prompts/user-story-generator-system.md)
- Template de usuario: [`prompts/user-story-generator-user-template.md`](prompts/user-story-generator-user-template.md)

---

### Comando 2.1 — Generar User Stories desde el PRD

```
Actúa como un Product Owner senior con experiencia en metodologías ágiles.

A partir de la siguiente descripción de producto, genera 5 User Stories
que cumplan los criterios INVEST. Para cada una incluye:
- Título descriptivo
- Historia en formato "Como [rol], quiero [acción], para [beneficio]"
- 3 criterios de aceptación en formato BDD (Dado que / Cuando / Entonces)
- Estimación de complejidad (S / M / L) con justificación
- Evaluación completa contra INVEST

Después de generar las historias, propón un orden de priorización para el MVP
usando los siguientes 7 criterios (escala 1–3 cada uno):
1. Valor del Negocio
2. Urgencia
3. Dependencias
4. Coste de Implementación
5. Riesgos y Obstáculos
6. Feedback del Usuario
7. Madurez Tecnológica

Justifica la priorización con 2–3 párrafos.

---
DESCRIPCIÓN DEL PRODUCTO:
[pega aquí la descripción o el PRD generado en el paso anterior]
---

Número de historias: 5
Épicas a priorizar: [opcional]
Restricciones de MVP: [equipo, sprint duration, runway]
Output language: Spanish
Output file: output/[slug]/USER-STORIES.md
```

---

### Comando 2.2 — Generar User Stories para una épica específica

```
Actúa como un Product Owner senior.

Genera 3 User Stories para la épica "[nombre de la épica]" del producto [nombre].
Enfócate exclusivamente en los flujos de [actor principal].

Para cada historia incluye:
- Historia en formato "Como / quiero / para"
- 3 escenarios BDD
- Estimación S/M/L
- Evaluación INVEST

Contexto del producto:
[descripción breve o extracto del PRD relevante para esta épica]

Output language: Spanish
```

---

### Comando 2.3 — Priorizar un backlog de User Stories existente

```
Actúa como Product Owner senior. Tienes el siguiente backlog de User Stories.
Priorizalas para el MVP usando los 7 criterios de scoring (escala 1–3):

1. Valor del Negocio (retención, nuevos usuarios, ingresos)
2. Urgencia (compromisos de mercado o stakeholders)
3. Dependencias (bloquea a otras historias)
4. Coste de Implementación (relación coste-beneficio; inverso: caro = score 1)
5. Riesgos y Obstáculos (incertidumbre técnica o de negocio; bajo riesgo = score 3)
6. Feedback del Usuario (demanda validada vs. supuesta)
7. Madurez Tecnológica (tecnología probada vs. experimental)

Genera:
- Tabla de scoring con total (7–21) por historia
- Categoría MoSCoW derivada del score (17–21: Must Have, 12–16: Should Have, 8–11: Could Have)
- 3 párrafos de justificación
- Indicación de dependencias bloqueantes (override de orden)

User Stories a priorizar:
[lista de historias]

Contexto del sprint: [equipo, duración de sprint, runway disponible]
```

---

### Comando 2.4 — Evaluar una User Story contra INVEST

```
Evalúa la siguiente User Story contra los 6 criterios INVEST
(Independent, Negotiable, Valuable, Estimable, Small, Testable).

Para cada dimensión:
- Estado: ✅ Pass / ⚠️ Partial / ❌ Fail
- Nota explicativa
- Si falla: reescribe la historia o los criterios para corregirlo

User Story a evaluar:
[pega la historia aquí]
```

---

## Agente 3 — `ticket-generator`

**Rol:** Senior Engineering Lead y Scrum Master.
**Input:** Una o varias User Stories (idealmente con BDD del agente anterior).
**Output:** `output/<slug>/TICKETS.md` — tickets con 10 componentes y mapa de dependencias.

**Archivos de referencia:**
- System prompt: [`prompts/ticket-generator-system.md`](prompts/ticket-generator-system.md)
- Template de usuario: [`prompts/ticket-generator-user-template.md`](prompts/ticket-generator-user-template.md)

---

### Comando 3.1 — Generar tickets desde User Stories

```
A partir de las siguientes User Stories, genera todos los tickets de trabajo
necesarios para su implementación.

Descompón cada historia por capas técnicas (BD, backend, frontend, integraciones, tests)
y genera un ticket por capa. Para cada ticket incluye los 10 componentes:

1. Título: [TIPO] Verbo + qué + contexto (máx. 80 chars)
2. Descripción: Propósito (por qué existe + US de referencia) + Detalles Específicos
3. Criterios de Aceptación: Expectativas Claras + Pruebas de Validación (mín. 3 pasos)
4. Prioridad: Crítica / Alta / Media / Baja + justificación
5. Estimación: Fibonacci (1,2,3,5,8,13) + rationale (nunca 13 — dividir si es necesario)
6. Asignado a: equipo responsable + razón
7. Etiquetas: tipo + capa técnica + contexto de sprint/producto
8. Comentarios: notas 🤖 (supuestos), ❓ (dudas abiertas), ⚠️ (riesgos)
9. Referencias: US padre + tickets bloqueantes/bloqueados + requisitos del PRD
10. Historial: entrada de creación con fecha y autor "🤖 ticket-generator"

Al final genera:
- Mapa de dependencias en Mermaid (flowchart TD)
- Tabla resumen con totales de puntos por equipo

---
USER STORIES:
[pega aquí las historias con sus criterios BDD]
---

Contexto: [proyecto, stack, sprint actual, composición del equipo]
Output language: Spanish
Output file: output/[slug]/TICKETS.md
```

---

### Comando 3.2 — Generar tickets para una sola User Story

```
Descompón la siguiente User Story en tickets de trabajo por capas técnicas.
Genera un ticket completo (10 componentes) por cada capa que aplique
(migración BD, endpoint backend, componente frontend, integración externa, tests E2E).

Si algún ticket supera 8 puntos de historia, divídelo y justifica la división.
Incluye el mapa de dependencias entre los tickets generados.

User Story:
[pega aquí la historia]

Stack del proyecto: [tecnologías]
Sprint objetivo: [número de sprint]
```

---

### Comando 3.3 — Generar ticket de spike técnico

```
Genera un ticket de tipo [SPIKE] para investigar la viabilidad técnica de
la siguiente funcionalidad antes de comprometerse a su implementación.

El spike debe:
- Tener un timebox definido (máximo 2 días / 3 puntos)
- Listar las preguntas concretas a responder
- Definir los entregables del spike (no código — decisión documentada)
- Incluir criterios de "spike completado" verificables

Funcionalidad a investigar: [descripción]
Incertidumbre principal: [qué no se sabe]
Decisión que desbloquea: [qué ticket o historia se puede implementar tras el spike]
```

---

### Comando 3.4 — Revisar y enriquecer un ticket existente

```
El siguiente ticket de trabajo está incompleto o tiene criterios de aceptación
poco claros. Enriquécelo añadiendo los componentes faltantes o mejorando los existentes.

Mantén el título y la asignación actuales. Solo modifica los componentes que
estén vacíos, sean vagos, o no sean verificables.

Ticket a mejorar:
[pega el ticket aquí]

Contexto adicional: [descripción de la User Story padre si está disponible]
```

---

## Pipeline end-to-end — Comandos encadenados

Para ejecutar el pipeline completo de un proyecto, usa estos comandos en secuencia:

### Paso 1 — Generar el PRD

```
[usa el Comando 1.1 con la descripción de tu proyecto]
→ Guarda el resultado en: output/<slug>/PRD.md
```

### Paso 2 — Generar User Stories desde el PRD

```
[usa el Comando 2.1 pegando el PRD generado como contexto]
→ Guarda el resultado en: output/<slug>/USER-STORIES.md
```

### Paso 3 — Priorizar el backlog (si necesitas refinar el orden)

```
[usa el Comando 2.3 pegando las historias generadas]
→ Actualiza la sección de priorización en: output/<slug>/USER-STORIES.md
```

### Paso 4 — Generar tickets desde las historias Must Have

```
[usa el Comando 3.1 pegando solo las historias Must Have del paso anterior]
→ Guarda el resultado en: output/<slug>/TICKETS.md
```

### Paso 5 — Spikes para historias con riesgo tecnológico

```
[usa el Comando 3.3 para cada historia con Madurez Tecnológica = 1 o Riesgo = 1]
→ Añade los tickets de spike al inicio del sprint correspondiente
```

---

## Uso vía API (Python)

```python
import anthropic
from pathlib import Path

client = anthropic.Anthropic()

def run_agent(system_prompt_path: str, user_prompt: str) -> str:
    system = Path(system_prompt_path).read_text(encoding="utf-8")
    response = client.messages.create(
        model="claude-opus-4-6",
        max_tokens=8192,
        system=system,
        messages=[{"role": "user", "content": user_prompt}]
    )
    return response.content[0].text

# --- Paso 1: Generar PRD ---
prd = run_agent(
    system_prompt_path="prompts/doc-generator-system.md",
    user_prompt=Path("prompts/doc-generator-user-template.md").read_text()
)
Path("output/lti-ats/PRD.md").write_text(prd)

# --- Paso 2: Generar User Stories ---
user_story_prompt = f"""
Actúa como un Product Owner senior. Genera 5 User Stories INVEST para el siguiente PRD.
Incluye BDD, estimación S/M/L, INVEST evaluation y priorización con 7 criterios.

PRD:
{prd}

Output file: output/lti-ats/USER-STORIES.md
"""
stories = run_agent("prompts/user-story-generator-system.md", user_story_prompt)
Path("output/lti-ats/USER-STORIES.md").write_text(stories)

# --- Paso 3: Generar Tickets ---
ticket_prompt = f"""
Genera tickets de trabajo para las siguientes User Stories.
Descompón por capas. 10 componentes por ticket. Mapa de dependencias.

{stories}

Stack: NestJS, React, PostgreSQL, AWS. Sprint 1.
Output file: output/lti-ats/TICKETS.md
"""
tickets = run_agent("prompts/ticket-generator-system.md", ticket_prompt)
Path("output/lti-ats/TICKETS.md").write_text(tickets)
```

---

## Referencia rápida de comandos

| Qué quieres hacer | Comando | Output |
|---|---|---|
| Generar PRD completo | Comando 1.1 | `PRD.md` |
| Regenerar solo arquitectura del PRD | Comando 1.2 | Secciones 8–12 del PRD |
| Generar fases de implementación | Comando 1.3 | Secciones 13–15 del PRD |
| Generar User Stories desde el PRD | Comando 2.1 | `USER-STORIES.md` |
| Generar stories de una épica concreta | Comando 2.2 | Sección de épica |
| Priorizar backlog existente | Comando 2.3 | Tabla de scoring + categorías |
| Evaluar una historia contra INVEST | Comando 2.4 | Tabla INVEST + historia corregida |
| Generar tickets desde stories | Comando 3.1 | `TICKETS.md` |
| Generar tickets de una sola story | Comando 3.2 | Subset de tickets |
| Crear ticket de spike técnico | Comando 3.3 | Ticket `[SPIKE]` |
| Enriquecer ticket incompleto | Comando 3.4 | Ticket mejorado |
