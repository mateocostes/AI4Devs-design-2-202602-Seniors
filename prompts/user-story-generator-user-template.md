# User Prompt Template: User Story Generator

Use this template to generate enriched User Stories for any product.

---

## Template

```
Actúa como un Product Owner senior con experiencia en metodologías ágiles.

A partir de la siguiente descripción de producto, genera {N} User Stories
que cumplan los criterios INVEST. Para cada una incluye:
- Título descriptivo
- Historia en formato "Como [rol], quiero [acción], para [beneficio]"
- 3 criterios de aceptación en formato BDD (Dado que / Cuando / Entonces)
- Estimación de complejidad (S / M / L) con justificación
- Evaluación completa contra INVEST

Después de generar las historias, propón un orden de priorización
para el MVP y justifica tu decisión.

---
DESCRIPCIÓN DEL PRODUCTO:
<Pega aquí la descripción del producto>
---

Número de historias: {N} (por defecto: 5)
Épicas a priorizar: {opcional — ej. "Pipeline de candidatos y Publicación de vacantes"}
Restricciones de MVP: {opcional — ej. "equipo de 3 devs, sprint de 2 semanas"}
Output language: {Spanish / English}
Output file: output/{project-slug}/USER-STORIES.md
```

---

## Ejemplo — LTI ATS

```
Actúa como un Product Owner senior con experiencia en metodologías ágiles.

A partir de la siguiente descripción de producto, genera 5 User Stories
que cumplan los criterios INVEST. Para cada una incluye:
- Título descriptivo
- Historia en formato "Como [rol], quiero [acción], para [beneficio]"
- 3 criterios de aceptación en formato BDD (Dado que / Cuando / Entonces)
- Estimación de complejidad (S / M / L) con justificación
- Evaluación completa contra INVEST

Después de generar las historias, propón un orden de priorización
para el MVP y justifica tu decisión.

---
DESCRIPCIÓN DEL PRODUCTO:
LTI es una startup que está desarrollando el ATS (Applicant Tracking System) del futuro.
Su propuesta de valor se basa en tres pilares diferenciadores:

1. IA generativa integrada: cribado automático de CVs con scoring auditables, generación
   de descripciones de empleo optimizadas, y asistente conversacional para candidatos 24/7.

2. Colaboración en tiempo real: espacio compartido donde reclutadores, hiring managers
   y entrevistadores ven y comentan perfiles simultáneamente, con resolución de conflictos
   de agenda asistida por IA.

3. Analytics predictivo: modelos de scoring que predicen la probabilidad de aceptación
   de oferta y la retención del candidato, basados en datos históricos y benchmarks del sector.

Usuarios del sistema:
- Recruiter: gestiona vacantes, pipeline de candidatos y comunicaciones.
- Hiring Manager: revisa candidatos preseleccionados y da feedback estructurado.
- Candidate: aplica a vacantes, sigue el estado de su proceso y recibe comunicaciones.
- HR Admin: configura flujos, permisos, integraciones y genera reportes.

Funcionalidades clave de la plataforma:
- Publicación multicanal de vacantes (LinkedIn, Indeed, portal propio).
- Pipeline de selección configurable con fases: Screening → Entrevista técnica →
  Entrevista cultural → Oferta → Contratado.
- Cribado automático de CVs mediante IA: scoring, resumen ejecutivo y señales de alerta.
- Programación de entrevistas integrada con Google Calendar y Outlook.
- Portal del candidato: estado del proceso en tiempo real y feedback tras rechazo.
- Scorecard estructurado para evaluación por competencias en entrevistas.
- Reportes de diversidad e inclusión sobre el funnel de selección.
- Onboarding handoff automático al HRIS al marcar un candidato como contratado.

Modelo de negocio: SaaS B2B con pricing por número de empleados.
Stack: React + TypeScript, NestJS, PostgreSQL, Redis, OpenAI GPT-4o, AWS.
---

Número de historias: 5
Épicas a priorizar: Pipeline de candidatos, Publicación de vacantes, Evaluación colaborativa
Restricciones de MVP: equipo de 4 devs (2 fullstack, 1 backend, 1 frontend), sprints de 2 semanas, 6 meses de runway hasta beta privada
Output language: Spanish
Output file: output/lti-ats/USER-STORIES.md
```
