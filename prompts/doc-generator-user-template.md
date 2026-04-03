# User Prompt Template: Product Documentation Generator

Use this template to generate a complete PRD. It combines the two core prompts:
- **Prompt 1**: senior PM perspective — objectives, stakeholders, user stories, requirements, metrics, risks.
- **Prompt 2**: phased implementation plan optimized for AI agent execution.

---

## Template

```
Actúa como un senior product manager con experiencia en productos SaaS B2B.

Basándote en el siguiente contexto, genera un PRD completo que incluya:
- Objetivos y métricas de éxito
- Stakeholders
- User stories representativas (formato "Como [usuario], quiero [acción] para [beneficio]")
- Requisitos técnicos (funcionales y no funcionales)
- Riesgos potenciales y mitigaciones
- Lean Canvas, casos de uso, modelo de datos, diseño de sistema y diagrama C4
- Criterios de aceptación globales

Además, estructura el plan de implementación en fases secuenciales donde cada fase:
- Tenga dependencias explícitas de fases anteriores
- Incluya criterios de aceptación verificables (ejecutables por un agente en 5–15 min)
- Defina explícitamente qué NO debe cambiar en esa fase
- Sea completable en 5–15 minutos de validación por un agente

Incluye también una sección "Non-Goals" con lo que está fuera del alcance de esta versión.

---
CONTEXTO DEL PRODUCTO:

Producto: [nombre del producto]
Usuarios objetivo: [describe tu audiencia principal]
Problema principal: [describe el problema que resuelves]
Restricciones conocidas: [tecnología existente, presupuesto, timeline, equipo]
Stack tecnológico: [preferencias o restricciones técnicas]
Integraciones externas: [servicios de terceros requeridos]
Modelo de negocio: [cómo genera ingresos el producto]
---

Output language: [Spanish / English]
Output file: output/[project-slug]/PRD.md
```

---

## Ejemplo — LTI ATS

```
Actúa como un senior product manager con experiencia en productos SaaS B2B.

Basándote en el siguiente contexto, genera un PRD completo que incluya:
- Objetivos y métricas de éxito
- Stakeholders
- User stories representativas (formato "Como [usuario], quiero [acción] para [beneficio]")
- Requisitos técnicos (funcionales y no funcionales)
- Riesgos potenciales y mitigaciones
- Lean Canvas, casos de uso, modelo de datos, diseño de sistema y diagrama C4
- Criterios de aceptación globales

Además, estructura el plan de implementación en fases secuenciales donde cada fase:
- Tenga dependencias explícitas de fases anteriores
- Incluya criterios de aceptación verificables (ejecutables por un agente en 5–15 min)
- Defina explícitamente qué NO debe cambiar en esa fase
- Sea completable en 5–15 minutos de validación por un agente

Incluye también una sección "Non-Goals" con lo que está fuera del alcance de esta versión.

---
CONTEXTO DEL PRODUCTO:

Producto: LTI — ATS (Applicant Tracking System) de nueva generación
Usuarios objetivo:
  - Recruiter: gestiona vacantes, pipeline de candidatos y comunicaciones con hiring managers
  - Hiring Manager: revisa candidatos preseleccionados, completa scorecards de entrevistas
  - Candidate: aplica a vacantes, consulta el estado de su proceso y recibe feedback
  - HR Admin: configura flujos de selección, permisos, integraciones y genera reportes

Problema principal:
  Los ATS actuales (Workday, Taleo, Greenhouse) digitalizan el proceso de selección pero no
  lo transforman. Son lentos, no colaborativos, tienen poca IA y ofrecen una experiencia
  frustrante tanto para reclutadores como para candidatos. LTI quiere ser el primer ATS
  que automatiza lo repetitivo, potencia la colaboración en tiempo real y predice el éxito
  del candidato antes de hacer una oferta.

Restricciones conocidas:
  - Equipo de 4 desarrolladores (2 fullstack, 1 backend senior, 1 frontend)
  - 18 meses de runway total; beta privada en 6 meses
  - Cumplimiento GDPR obligatorio desde el primer día
  - Soporte multiidioma: ES, EN, PT, FR en el lanzamiento

Stack tecnológico:
  - Frontend: React + TypeScript, Tailwind CSS, Radix UI
  - Backend: Node.js (NestJS), arquitectura hexagonal
  - Base de datos: PostgreSQL (Aurora en AWS), Redis para caché y colas (Bull)
  - IA/ML: OpenAI GPT-4o para tareas generativas; microservicio Python/FastAPI para scoring
  - Infraestructura: AWS (ECS Fargate, RDS Aurora, S3, CloudFront), Terraform
  - Auth: OAuth 2.0 + SAML 2.0 para SSO empresarial
  - Observabilidad: Datadog + PagerDuty

Integraciones externas:
  - LinkedIn Jobs API (publicación de vacantes)
  - Google Calendar API + Microsoft Graph API (scheduling de entrevistas)
  - Zoom API + Microsoft Teams (links de videollamada automáticos)
  - BambooHR API (onboarding handoff al contratar)
  - Stripe (pagos y gestión de suscripciones)
  - SendGrid (emails transaccionales)
  - Glassdoor / LinkedIn Salary API (comparador de mercado en ofertas)

Modelo de negocio:
  SaaS B2B con pricing por número de empleados:
  - Starter (≤100 empleados): 199€/mes
  - Growth (101–1.000 empleados): 599€/mes
  - Enterprise (1.000+ empleados): precio negociado + SLA
  Prueba gratuita 14 días. Fee de implementación único para Enterprise (5k–20k€).
---

Output language: Spanish
Output file: output/lti-ats/PRD.md
```
