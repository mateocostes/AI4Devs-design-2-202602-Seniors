# Historial de Prompts — IA4Devs

Registro cronológico de las consultas realizadas para construir la estructura de agentes.

---

## Consulta 1 — Generación de la estructura base y agente de documentación

**Fecha:** 2026-04-03

**Prompt:**
> Necesito generar una estructura para darle contexto a un modelo de IA definiendo agentes especializados para distintas tareas del ciclo de vida de un proyecto.
>
> Primero necesito un agente que me genere documentacion del producto a partir de una descripcion de un proyecto especifico, basandose en los siguientes puntos:
> - Descripción breve del software, valor añadido y ventajas competitivas.
> - Explicación de las funciones principales.
> - Un diagrama Lean Canvas para entender el modelo de negocio.
> - Descripción de los 3 casos de uso principales, con el diagrama asociado a cada uno.
> - Modelo de datos que cubra entidades, atributos (nombre y tipo) y relaciones.
> - Diseño del sistema a alto nivel, tanto explicado como diagrama adjunto.
> - Diagrama C4 que llegue en profundidad a uno de los componentes del sistema, el que prefieras.
>
> Necesito que me generes la estructura para utilizar el modelo de claude y me definas los archivos de skills, rules y todo lo necesario para comenzar a definir el agente

**Archivos generados:**
- `agents/doc-generator/agent.md`
- `agents/doc-generator/skills/generate-lean-canvas.md`
- `agents/doc-generator/skills/generate-use-cases.md`
- `agents/doc-generator/skills/generate-data-model.md`
- `agents/doc-generator/skills/generate-system-design.md`
- `agents/doc-generator/skills/generate-c4-diagram.md`
- `agents/doc-generator/rules/documentation-structure.md`
- `agents/doc-generator/rules/diagram-conventions.md`
- `agents/doc-generator/rules/output-format.md`
- `prompts/doc-generator-system.md`
- `prompts/doc-generator-user-template.md`
- `CLAUDE.md`

---

## Consulta 2 — Template de usuario para el proyecto LTI ATS

**Fecha:** 2026-04-03

**Prompt:**
> generame un prompt doc-generator-user-template para la creacion de un sistema LTI es una startup que quiere desarrollar el ATS (Applicant-Tracking System) del futuro

**Archivos modificados:**
- `prompts/doc-generator-user-template.md` — añadido ejemplo completo de LTI ATS con descripción detallada del producto, stack tecnológico, integraciones y modelo de negocio.

---

## Consulta 3 — Agente generador de User Stories

**Fecha:** 2026-04-03

**Prompt:**
> Ahora necesito que generes un agente que genere y enriquezca las user stories, siguiendo los siguientes criterios:
>
> Actúa como un Product Owner senior con experiencia en metodologías ágiles.
>
> A partir de la siguiente descripción de producto, genera 5 User Stories que cumplan los criterios INVEST. Para cada una incluye:
> - Título descriptivo
> - Historia en formato "Como [rol], quiero [acción], para [beneficio]"
> - 3 criterios de aceptación en formato BDD (Dado que/Cuando/Entonces)
> - Estimación de complejidad (S/M/L)
> - Evaluación breve contra INVEST
>
> Después de generar las historias, sugiere un orden de priorización para el MVP y justifica tu decisión.

**Archivos generados:**
- `agents/user-story-generator/agent.md`
- `agents/user-story-generator/skills/generate-user-stories.md`
- `agents/user-story-generator/skills/write-bdd-criteria.md`
- `agents/user-story-generator/skills/estimate-complexity.md`
- `agents/user-story-generator/skills/evaluate-invest.md`
- `agents/user-story-generator/skills/prioritize-mvp.md`
- `agents/user-story-generator/rules/invest-criteria.md`
- `agents/user-story-generator/rules/story-format.md`
- `agents/user-story-generator/rules/output-format.md`
- `prompts/user-story-generator-system.md`
- `prompts/user-story-generator-user-template.md`

---

## Consulta 4 — Criterios de priorización de User Stories (7 criterios)

**Fecha:** 2026-04-03

**Prompt:**
> Ademas, necesito que los criterios de priorizacion de user stories se basen en los siguientes criterios:
> - Valor del Negocio: Identificar las user stories y mejoras que aportan el mayor valor al negocio o a los usuarios finales. Esto incluye impacto en la retención de usuarios, atractivo para nuevos usuarios y potencial de ingresos.
> - Urgencia: Determinar qué características son más urgentes en términos de necesidades del mercado o compromisos con los stakeholders.
> - Dependencias: Reconocer y priorizar tareas que otras tareas dependen para su implementación. Esto asegura un flujo de trabajo lógico y eficiente.
> - Coste de implementación: Considerar el esfuerzo, los recursos y el tiempo necesarios para cada tarea. Priorizar aquellas con la mejor relación costo-beneficio.
> - Riesgos y obstáculos potenciales: Evaluar los riesgos asociados con cada user story o mejora y su impacto potencial en el proyecto.
> - Feedback del usuario: Integrar las opiniones y preferencias de los usuarios, especialmente en áreas críticas de la interfaz de usuario y la experiencia del usuario.
> - Madurez tecnológica: Considerar la madurez y la viabilidad de las soluciones tecnológicas propuestas para cada tarea.

**Archivos modificados:**
- `agents/user-story-generator/skills/prioritize-mvp.md` — reescrito con modelo de scoring 1–3 por cada uno de los 7 criterios, suma total (7–21), umbrales de categoría y override de dependencias bloqueantes.
- `agents/user-story-generator/rules/output-format.md` — tabla de priorización actualizada con las 7 columnas de criterios.

---

## Consulta 5 — Actualización del agente de documentación con dos prompts específicos

**Fecha:** 2026-04-03

**Prompt:**
> Para la seccion de documentacion, necesito que los agentes encargados de la generacion del PRD se basen en los siguientes prompts:
>
> Prompt 1:
> Actúa como un senior product manager con experiencia en productos SaaS B2B. Basándote en el siguiente contexto de alto nivel, genera un PRD que incluya: objetivos, stakeholders, user stories (formato "Como [usuario], quiero [acción] para [beneficio]"), requisitos técnicos, métricas de éxito, riesgos potenciales y criterios de aceptación.
>
> Prompt 2:
> Estructura el PRD en fases secuenciales donde cada fase:
> - Tenga dependencias explícitas de fases anteriores
> - Incluya criterios de aceptación verificables
> - Defina explícitamente qué NO debe cambiar
> - Sea completable en 5-15 minutos por un agente
> - Incluye también una sección "Non-goals" con lo que está fuera de alcance.

**Archivos modificados/generados:**
- `agents/doc-generator/rules/documentation-structure.md` — ampliado de 7 a 15 secciones en 3 partes (Definición del producto, Arquitectura, Plan de implementación).
- `agents/doc-generator/rules/output-format.md` — estructura del documento actualizada con las 3 partes y tablas específicas por sección.
- `agents/doc-generator/skills/generate-phases.md` — nueva skill para fases secuenciales verificables por agente.
- `agents/doc-generator/agent.md` — identidad actualizada a Senior PM + nueva skill registrada.
- `prompts/doc-generator-system.md` — persona actualizada, orden de ejecución de skills revisado.
- `prompts/doc-generator-user-template.md` — template actualizado con los dos prompts integrados y ejemplo LTI ATS enriquecido.

---

## Consulta 6 — Agente generador de Tickets de trabajo

**Fecha:** 2026-04-03

**Prompt:**
> Necesito modificar o generar un nuevo agente que a partir de una user story, genere uno o varios tickets de trabajo asociados a la misma. Cada ticket tiene que tener en cuenta los siguiente componentes:
> 1. Título Claro y Conciso
> 2. Descripción Detallada (Propósito + Detalles Específicos)
> 3. Criterios de Aceptación (Expectativas Claras + Pruebas de Validación)
> 4. Prioridad
> 5. Estimación de Esfuerzo
> 6. Asignación
> 7. Etiquetas o Tags
> 8. Comentarios y Notas
> 9. Enlaces o Referencias
> 10. Historial de Cambios

**Archivos generados:**
- `agents/ticket-generator/agent.md`
- `agents/ticket-generator/skills/decompose-story-to-tickets.md`
- `agents/ticket-generator/skills/write-ticket.md`
- `agents/ticket-generator/skills/estimate-effort.md`
- `agents/ticket-generator/skills/assign-tags.md`
- `agents/ticket-generator/rules/ticket-structure.md`
- `agents/ticket-generator/rules/output-format.md`
- `prompts/ticket-generator-system.md`
- `prompts/ticket-generator-user-template.md`

---

## Consulta 7 — Archivo de historial de prompts y guía de uso

**Fecha:** 2026-04-03

**Prompt:**
> Generame un archivo prompts.md donde guarde las consultas que te realice. Ademas, generame un archivo de explicacion de uso de cada agente, agregando los comandos para llevar a cabo cada funcionalidad.

**Archivos generados:**
- `prompts.md` — este archivo
- `USAGE.md` — guía completa de uso con comandos por agente y pipeline end-to-end

---

## Consulta 8 — Slash commands para la terminal y ejemplos en USAGE.md

**Fecha:** 2026-04-03

**Prompt:**
> generame comandos para poder utilizarlos desde la terminar con "/nombre-comando" y agrega a usage.md ejemplos de su utilizacion

**Archivos generados:**
- `.claude/commands/generate-prd.md` → `/generate-prd`
- `.claude/commands/generate-stories.md` → `/generate-stories`
- `.claude/commands/prioritize-stories.md` → `/prioritize-stories`
- `.claude/commands/generate-tickets.md` → `/generate-tickets`
- `.claude/commands/generate-spike.md` → `/generate-spike`
- `.claude/commands/enrich-ticket.md` → `/enrich-ticket`

**Archivos modificados:**
- `USAGE.md` — añadida sección "Slash Commands" al inicio con tabla de referencia rápida y 6 ejemplos completos con datos reales del LTI ATS
- `CLAUDE.md` — añadida tabla de comandos disponibles y estructura de `.claude/commands/`

---

## Consulta 9 — Instrucción permanente: actualizar prompts.md siempre

**Fecha:** 2026-04-03

**Prompt:**
> siempre actualiza el archivo de prompts

**Archivos generados/modificados:**
- `prompts.md` — añadidas consultas 8 y 9
- Memoria guardada en `~/.claude/projects/.../memory/feedback_update_prompts.md` para recordar esta instrucción en futuras sesiones



## Consulta 10 — Generación de User Stories para el proyecto LTI ATS

**Fecha:** 2026-04-03

**Prompt:**
> /generate-stories @LTI-MC/LTI-MC-PRD.md

**Contexto:**
Se ejecutó el slash command `/generate-stories` sobre el PRD del proyecto LTI Leading Talent Intelligence. Se generaron 5 User Stories INVEST-compliant con criterios BDD (3 escenarios por historia) y estimación de complejidad, seguidas de una priorización MVP con modelo de scoring de 7 criterios.

**Historias generadas:**
- **US-001:** Publicar oferta de empleo con asistencia de IA en múltiples portales (L)
- **US-002:** Gestionar el avance de candidatos en el pipeline Kanban (M)
- **US-003:** Recoger feedback estructurado del Hiring Manager mediante scorecard (M)
- **US-004:** Aplicar a una vacante sin crear cuenta (M)
- **US-005:** Ver el AI score y el resumen ejecutivo de un candidato (S)

**Priorización MVP:** US-004 → US-001 → US-002 → US-005 → US-003  
(US-004 y US-001 son prerrequisitos funcionales bloqueantes para el resto del pipeline)

**Archivos generados:**
- `LTI-MC/USER-STORIES-MC.md` — 5 historias con criterios BDD, evaluación INVEST y tabla de priorización con scoring de 7 criterios

---

## Consulta 11 — Generación de tickets de trabajo para US-004 (LTI-MC)

**Fecha:** 2026-04-03

**Prompt:**
> /generate-tickets US-004

**Contexto:**
Se ejecutó el slash command `/generate-tickets` sobre la historia US-004 ("Aplicar a una vacante sin crear cuenta") del proyecto LTI Leading Talent Intelligence. La historia tenía 3 escenarios BDD definidos: happy path (candidatura exitosa), edge case (CV duplicado en 30 días) y error (formato de archivo no válido).

**Descomposición aplicada:** Pattern A (Layer Split) — 5 tickets por capas técnicas:
- TICKET-001: [TASK] BD — Migración tabla `applications` + índices UNIQUE de deduplicación (2 pts, Backend)
- TICKET-002: [FEAT] Backend — POST /applications con validación multipart, upload CV a storage y deduplicación (5 pts, Backend)
- TICKET-003: [FEAT] Backend — Email de confirmación con JWT + trigger asíncrono de scoring IA (3 pts, Backend)
- TICKET-004: [FEAT] Frontend — Formulario público mobile-first sin autenticación (5 pts, Frontend)
- TICKET-005: [TEST] Tests E2E — 5 test cases mapeo BDD + cobertura axe-core (3 pts, QA)

**Total:** 18 puntos de historia · 10 pts Backend · 5 pts Frontend · 3 pts QA

**Archivos generados:**
- `output/lti-mc/TICKETS.md` — 5 tickets con los 10 componentes obligatorios, mapa de dependencias Mermaid y tabla resumen

---
