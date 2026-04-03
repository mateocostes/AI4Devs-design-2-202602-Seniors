# Rule: Documentation Structure

## Purpose

Defines the mandatory sections and their order in every generated PRD. The document is organized in three parts:
- **Part 1 — Product Definition**: quién, qué, por qué y para quién.
- **Part 2 — Architecture**: cómo se construye el sistema.
- **Part 3 — Implementation Plan**: cómo se entrega en fases verificables por un agente.

---

## PART 1 — Product Definition

### 1. Product Overview
- One-paragraph description of the software (what it does, for whom, in what context).
- Value proposition: the core benefit delivered to the user.
- Competitive advantages: 3–5 bullet points explaining what differentiates this product.

### 2. Objectives & Success Metrics
- **Product objectives**: 3–5 specific, measurable goals the product must achieve (not features — outcomes).
- **Success metrics**: For each objective, define 1–2 KPIs with target values and measurement method.
- Format: table with columns `Objetivo | Métrica | Valor objetivo | Cómo se mide`.

### 3. Stakeholders
- List all roles that have a stake in the product (internal and external).
- For each stakeholder: name/role, interest in the product, and level of influence (High / Medium / Low).
- Format: table with columns `Stakeholder | Interés | Influencia`.

### 4. Core Features
- List of primary features (minimum 4, maximum 10).
- For each feature: a short title, a one-sentence description, and the user benefit.

### 5. User Stories (Overview)
- 3–5 representative user stories in the format: "Como **[rol]**, quiero **[acción]**, para **[beneficio]**."
- These are illustrative; full story generation is handled by the `user-story-generator` agent.
- Each story includes a one-line acceptance criterion (not full BDD — that is out of scope for this document).

### 6. Technical Requirements
- **Functional requirements**: numbered list of what the system must do (RF-001, RF-002…).
- **Non-functional requirements**: performance, security, scalability, compliance, accessibility (RNF-001, RNF-002…).
- Each requirement: ID, description, priority (Must / Should / Could), and source (which feature it supports).

### 7. Risks & Mitigations
- List of 4–6 potential risks (technical, business, organizational, regulatory).
- For each risk: description, probability (High/Medium/Low), impact (High/Medium/Low), and mitigation strategy.
- Format: table with columns `Riesgo | Probabilidad | Impacto | Mitigación`.

---

## PART 2 — Architecture

### 8. Business Model — Lean Canvas
- A completed Lean Canvas with all 9 blocks.
- Rendered as a Mermaid `block-beta` diagram followed by a description table.

### 9. Use Cases
- Exactly 3 primary use cases.
- For each: title, goal, primary actor, preconditions, postconditions, main flow, and UML diagram (Mermaid).

### 10. Data Model
- All main entities with attributes (name and type) and relationships.
- Rendered as a Mermaid `erDiagram`.

### 11. High-Level System Design
- Narrative (3–5 paragraphs): components, responsibilities, interactions.
- Mermaid `flowchart TD` diagram showing components and data flows.

### 12. C4 Diagram — Component Detail
- C4 model applied to the most architecturally interesting component.
- Level 1 (System Context), Level 2 (Container), Level 3 (Component).
- Each level as a separate Mermaid C4 diagram.

---

## PART 3 — Implementation Plan

### 13. Implementation Phases
- The product roadmap divided into sequential phases (minimum 3, maximum 6).
- Each phase MUST include all of the following fields:

```
#### Fase N: {Name}

**Duración estimada:** {X weeks}
**Dependencias:** {Fase anterior requerida / None}

**Objetivo de la fase:**
{One paragraph: what is built and why it matters at this point.}

**Entregables:**
- List of concrete deliverables (features shipped, APIs available, etc.)

**Criterios de aceptación verificables:**
- [ ] Criterion 1 — specific, binary (done / not done), testable by an agent in < 15 min.
- [ ] Criterion 2
- [ ] Criterion 3

**Qué NO debe cambiar en esta fase:**
- Constraint 1: what must remain stable (APIs, data schemas, contracts, etc.)
- Constraint 2

**Tiempo estimado por agente:** {5–15 min}
```

- The phases must form a logical dependency chain: Fase N cannot start until Fase N-1 criteria are met.
- Phase 1 must always be the technical foundation (infra, auth, core data model).
- The last phase must include production readiness (monitoring, security hardening, documentation).

### 14. Non-Goals
- Explicit list of what is OUT OF SCOPE for this version of the product.
- Format: bullet list, each item phrased as "Este PRD NO cubre: {description}."
- Minimum 4 items. This section prevents scope creep.

### 15. Global Acceptance Criteria
- The conditions that must be true for the entire product to be considered "done" for this release.
- Numbered list. Each criterion must be verifiable (binary: met / not met).
- Examples: "Todos los endpoints responden en < 300ms en el percentil 95", "El sistema pasa auditoría GDPR", "El tasa de errores en producción es < 0.1%".

---

## Constraints

- Do NOT omit any section.
- Do NOT add sections not listed here unless explicitly requested.
- All diagrams must be valid Mermaid syntax in fenced ` ```mermaid ` blocks.
- Part 3 phases must be completable in 5–15 minutes by an AI agent working autonomously (scope each phase accordingly).
