# Skill: Generate Use Cases

## Purpose

Identify the 3 most important use cases from the project description and generate structured documentation with UML diagrams for each.

## Steps

1. **Identify candidates**: List all actor-goal pairs implied by the description.
2. **Rank by importance**: Select the 3 use cases that best represent the core value of the system. Prefer use cases that:
   - Involve the primary actor directly.
   - Represent the happy path of the most-used features.
   - Cover distinct parts of the system.
3. **Document each use case** with the template below.
4. **Generate a UML diagram** for each use case using Mermaid.

## Use Case Template

```
### Use Case N: <Title>

| Field            | Description                                      |
|------------------|--------------------------------------------------|
| **Goal**         | What the actor wants to achieve.                 |
| **Primary Actor**| The main role interacting with the system.       |
| **Preconditions**| State of the system before the use case starts.  |
| **Postconditions**| State of the system after successful completion. |

**Main Flow:**
1. Step one.
2. Step two.
3. ...

**Alternative Flows:**
- *Alt 1*: If X happens at step N, then...

**Exceptions:**
- *Exc 1*: If error Y occurs, the system shows...
```

## Diagram Instructions

- Each use case gets its own Mermaid flowchart diagram.
- Show the actor, the system boundary, and the use case inside.
- Include any included (`<<include>>`) or extended (`<<extend>>`) relationships if applicable.
- Use `flowchart LR` layout.

Example:
```mermaid
%% Use Case 1: Place Order
flowchart LR
  Customer([Customer])
  subgraph OrderSystem["Order System"]
    UC1(Place Order)
    UC2(Select Products)
    UC3(Process Payment)
    UC1 -->|includes| UC2
    UC1 -->|includes| UC3
  end
  Customer --> UC1
```
