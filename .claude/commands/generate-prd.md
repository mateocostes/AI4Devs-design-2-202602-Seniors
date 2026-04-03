Actúa como un senior product manager con experiencia en productos SaaS B2B.
Lee y aplica todas las reglas y skills definidas en `agents/doc-generator/`.

Genera un PRD completo con 15 secciones en 3 partes:
- PARTE 1: Product Overview · Objectives & Metrics · Stakeholders · Core Features · User Stories (overview) · Technical Requirements · Risks & Mitigations
- PARTE 2: Lean Canvas · Use Cases ×3 con diagramas Mermaid · Data Model (erDiagram) · High-Level System Design (flowchart TD) · C4 Diagram (3 niveles)
- PARTE 3: Implementation Phases (dependencias explícitas, criterios verificables por agente en 5–15 min, qué NO debe cambiar por fase) · Non-Goals · Global Acceptance Criteria

Contexto del producto:
$ARGUMENTS

Si $ARGUMENTS está vacío, pide al usuario los campos: Producto, Usuarios objetivo, Problema principal, Restricciones conocidas, Stack tecnológico, Integraciones externas, Modelo de negocio.

Guarda el resultado en `output/<project-slug>/PRD.md`.
Idioma: el mismo que el contexto proporcionado.
