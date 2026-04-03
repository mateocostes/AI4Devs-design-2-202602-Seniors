# Skill: Generate System Design

## Purpose

Produce a high-level system design that explains the main architectural components, their responsibilities, and how data flows between them — both as prose and as a Mermaid diagram.

## Steps

1. **Identify the architectural style**: Based on the description, determine the most appropriate pattern (monolith, microservices, event-driven, layered, etc.).
2. **Identify main components**: Extract at minimum:
   - Client/Frontend layer
   - API / Backend layer
   - Domain/Business logic layer
   - Data persistence layer
   - Any external integrations or third-party services
3. **Describe each component** (1–2 sentences): what it does and its technology if mentioned.
4. **Describe the main data flows**: how requests travel through the system from user action to response.
5. **Render the diagram** using Mermaid `flowchart TD`.

## Narrative Format

Write 3–5 paragraphs covering:
- **Architectural overview**: chosen style and rationale.
- **Component breakdown**: each major component and its role.
- **Data flow**: how a typical user request is processed end-to-end.
- **Scalability and reliability considerations** (brief, only if inferable from the description).
- **External dependencies**: third-party APIs, services, or infrastructure.

## Diagram Instructions

- Use `flowchart TD` (top-down) to show layers.
- Use `subgraph` to group components by architectural layer.
- Annotate arrows with short labels (e.g., `REST`, `SQL`, `events`, `HTTPS`).
- Use distinct shapes:
  - Rectangles `[]` for services/components.
  - Cylinders `[( )]` for databases.
  - Rounded rectangles `()` for external systems.
  - Parallelograms `[/ /]` for queues/streams.

## Example

```mermaid
%% High-level system design
flowchart TD
  subgraph Client["Client Layer"]
    WebApp[Web Application]
    MobileApp[Mobile App]
  end

  subgraph Backend["Backend Layer"]
    API[REST API Gateway]
    AuthService[Auth Service]
    CoreService[Core Business Service]
  end

  subgraph Data["Data Layer"]
    DB[(PostgreSQL)]
    Cache[(Redis Cache)]
  end

  subgraph External["External Services"]
    EmailSvc(Email Provider)
    PaymentSvc(Payment Gateway)
  end

  WebApp -->|HTTPS| API
  MobileApp -->|HTTPS| API
  API -->|JWT validation| AuthService
  API -->|business logic| CoreService
  CoreService -->|SQL| DB
  CoreService -->|cache| Cache
  CoreService -->|send email| EmailSvc
  CoreService -->|process payment| PaymentSvc
```
