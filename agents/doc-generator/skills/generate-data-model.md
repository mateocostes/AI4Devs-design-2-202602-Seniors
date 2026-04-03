# Skill: Generate Data Model

## Purpose

Design a data model that captures the main entities, their attributes (name and type), and the relationships between them, rendered as a Mermaid ER diagram.

## Steps

1. **Extract entities**: Identify all nouns in the project description that represent persistent data (users, orders, products, sessions, etc.).
2. **Define attributes**: For each entity, define the minimum set of attributes needed to support the described features. Include:
   - Primary key (`id`, type `uuid` or `int`)
   - Core business attributes with appropriate types
   - Timestamps (`created_at`, `updated_at`) where relevant
3. **Define relationships**: Identify how entities relate (one-to-one, one-to-many, many-to-many). Name each relationship with a verb phrase.
4. **Render the ER diagram** using Mermaid `erDiagram`.

## Attribute Type Reference

Use these standard types in the diagram:

| Category   | Types                                      |
|------------|--------------------------------------------|
| Identifiers| `uuid`, `int`                              |
| Text       | `string`, `text`                           |
| Numbers    | `int`, `decimal`, `float`                  |
| Dates      | `date`, `datetime`, `timestamp`            |
| Boolean    | `boolean`                                  |
| Enums      | `enum` (document allowed values in a note) |

## Diagram Instructions

- Use standard Mermaid `erDiagram` syntax.
- Mark primary keys with the comment `PK` and foreign keys with `FK`.
- Include only meaningful attributes (3–8 per entity).
- After the diagram, add a brief paragraph explaining the most important relationships.

## Example

```mermaid
%% Data model for e-commerce system
erDiagram
  USER {
    uuid id PK
    string email
    string full_name
    string password_hash
    datetime created_at
  }
  PRODUCT {
    uuid id PK
    string name
    text description
    decimal price
    int stock
  }
  ORDER {
    uuid id PK
    uuid user_id FK
    decimal total_amount
    enum status
    datetime placed_at
  }
  ORDER_ITEM {
    uuid id PK
    uuid order_id FK
    uuid product_id FK
    int quantity
    decimal unit_price
  }

  USER ||--o{ ORDER : places
  ORDER ||--|{ ORDER_ITEM : contains
  PRODUCT ||--o{ ORDER_ITEM : "included in"
```
