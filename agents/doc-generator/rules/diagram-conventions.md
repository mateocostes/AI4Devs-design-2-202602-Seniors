# Rule: Diagram Conventions

## Purpose

Enforces consistent, valid, and readable Mermaid diagrams across all documentation artifacts.

## General Rules

- Every diagram must be wrapped in a fenced code block with the `mermaid` language tag.
- Every diagram must have a descriptive comment on the first line: `%% <diagram purpose>`.
- Node/entity names must use PascalCase. Relationship labels must use snake_case.
- Avoid excessively long labels — max 40 characters per label.
- Do not nest more than 3 subgraph levels in flowcharts.

## Use Case Diagrams (Mermaid `flowchart`)

- Actors are represented as rectangles with a role label.
- Use cases are represented as ellipses (use `(( ))` syntax or rounded rectangles `([ ])`).
- Draw arrows from actor to use case with `-->`.
- Group related use cases in subgraphs labeled with the system boundary.

Example:
```mermaid
%% Use case: User authentication
flowchart LR
  Actor_User([User])
  subgraph System["Auth System"]
    UC1(Login)
    UC2(Register)
    UC3(Reset Password)
  end
  Actor_User --> UC1
  Actor_User --> UC2
  Actor_User --> UC3
```

## ER Diagrams (`erDiagram`)

- Use standard Mermaid `erDiagram` syntax.
- Relationship cardinalities: `||--||`, `||--o{`, `}o--o{`, etc.
- Include only attributes that are relevant to understanding the model — avoid trivial fields.
- Mark primary keys with `PK` comment and foreign keys with `FK`.

Example:
```mermaid
%% Data model: core entities
erDiagram
  USER {
    uuid id PK
    string email
    string name
    datetime created_at
  }
  ORDER {
    uuid id PK
    uuid user_id FK
    decimal total
    string status
  }
  USER ||--o{ ORDER : places
```

## Lean Canvas (`block-beta`)

- Use a `block-beta` diagram divided in a 3-column layout representing the 9 canvas blocks.
- Label each block with its canonical name.

## C4 Diagrams

- Use the `C4Context`, `C4Container`, and `C4Component` diagram types.
- Follow the official C4-PlantUML / Mermaid C4 naming conventions.
- Always add a `title` directive to each C4 diagram.
- Distinguish external systems with `System_Ext`.

## Flowcharts (System Design)

- Use `flowchart TD` for vertical layouts (preferred for system overviews).
- Use `flowchart LR` for horizontal flows (preferred for pipelines/data flows).
- Group components by layer using `subgraph`.
- Annotate edges with a short label describing the interaction.
