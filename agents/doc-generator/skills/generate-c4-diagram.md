# Skill: Generate C4 Diagram

## Purpose

Apply the C4 model to drill down into the most architecturally interesting component of the system, producing diagrams at three levels of abstraction.

## Component Selection

Choose the component to zoom into based on this priority:
1. The component that handles the core business logic.
2. The component that orchestrates the most interactions with other parts.
3. The component that is most likely to evolve (highest change frequency based on the description).

Document your selection with one sentence explaining why you chose it.

## Level 1 — System Context

Show the system as a black box and all the people (actors) and external systems that interact with it.

```mermaid
%% C4 Level 1: System Context
C4Context
  title System Context — <Project Name>

  Person(user, "End User", "Primary user of the system")
  Person(admin, "Administrator", "Manages the platform")

  System(system, "<System Name>", "Core system description")

  System_Ext(extAuth, "OAuth Provider", "Handles authentication")
  System_Ext(extPayment, "Payment Gateway", "Processes transactions")

  Rel(user, system, "Uses", "HTTPS")
  Rel(admin, system, "Manages", "HTTPS")
  Rel(system, extAuth, "Authenticates via", "OAuth2")
  Rel(system, extPayment, "Processes payments via", "REST API")
```

## Level 2 — Container View

Show the internal containers (deployable/runnable units) of the system.

```mermaid
%% C4 Level 2: Container View
C4Container
  title Container View — <Project Name>

  Person(user, "End User")

  System_Boundary(sys, "<System Name>") {
    Container(webApp, "Web Application", "React", "SPA served to users")
    Container(api, "API Server", "Node.js / Express", "Handles all business logic")
    Container(db, "Database", "PostgreSQL", "Stores all persistent data")
    Container(cache, "Cache", "Redis", "Stores session and hot data")
  }

  System_Ext(extSvc, "External Service", "Third-party dependency")

  Rel(user, webApp, "Uses", "HTTPS")
  Rel(webApp, api, "API calls", "REST/JSON")
  Rel(api, db, "Reads/Writes", "SQL")
  Rel(api, cache, "Reads/Writes", "Redis protocol")
  Rel(api, extSvc, "Calls", "HTTPS")
```

## Level 3 — Component View

Zoom into the selected container and show its internal components.

```mermaid
%% C4 Level 3: Component View — API Server
C4Component
  title Component View — API Server

  Container_Boundary(api, "API Server") {
    Component(router, "Router", "Express Router", "Routes incoming HTTP requests")
    Component(authMiddleware, "Auth Middleware", "JWT", "Validates authentication tokens")
    Component(controller, "Controller Layer", "Express Controllers", "Handles request/response cycle")
    Component(service, "Service Layer", "Business Logic", "Implements core domain operations")
    Component(repository, "Repository Layer", "Data Access", "Abstracts database queries")
  }

  Container(db, "Database", "PostgreSQL")
  Container(cache, "Cache", "Redis")

  Rel(router, authMiddleware, "Passes through")
  Rel(authMiddleware, controller, "Forwards validated request")
  Rel(controller, service, "Calls")
  Rel(service, repository, "Uses")
  Rel(repository, db, "Queries", "SQL")
  Rel(service, cache, "Reads/Writes", "Redis")
```

## Instructions

- Replace all placeholder names with actual names from the project.
- Add or remove components/containers as needed based on the actual architecture.
- After each diagram, write 2–3 sentences explaining the key design decisions visible in that level.
