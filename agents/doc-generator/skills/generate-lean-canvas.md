# Skill: Generate Lean Canvas

## Purpose

Analyze the project description and produce a complete Lean Canvas covering all 9 blocks, rendered as a Mermaid diagram and a descriptive table.

## Steps

1. **Identify the Problem**: Extract the top 3 problems the product solves from the description.
2. **Define Customer Segments**: Identify the primary and secondary user groups.
3. **Craft the Unique Value Proposition**: One sentence that explains the product's core promise.
4. **Define the Solution**: Map each problem to a concrete solution feature.
5. **Identify Channels**: How does the product reach its customers? (direct, marketplace, API, etc.)
6. **Revenue Streams**: How does the product generate income? (subscription, freemium, per-use, etc.)
7. **Cost Structure**: Key costs to build and run the product.
8. **Key Metrics**: The 3–5 metrics that measure success.
9. **Unfair Advantage**: What cannot easily be copied or bought by competitors.

## Output Format

Render the Lean Canvas as a Mermaid `quadrantChart` or `block-beta` diagram, then follow with a Markdown table with one row per block containing its full description.

```mermaid
%% Lean Canvas: <Project Name>
block-beta
  columns 5
  P["Problem"]:1
  S["Solution"]:1
  UVP["Unique Value\nProposition"]:1
  CA["Unfair\nAdvantage"]:1
  CS["Customer\nSegments"]:1
  KM["Key Metrics"]:1
  space:1
  CH["Channels"]:1
  space:1
  space:1
  COST["Cost Structure"]:2
  space:1
  REV["Revenue Streams"]:2
```

Follow the diagram with a table:

| Block | Description |
|-------|-------------|
| Problem | ... |
| Solution | ... |
| Unique Value Proposition | ... |
| Unfair Advantage | ... |
| Customer Segments | ... |
| Key Metrics | ... |
| Channels | ... |
| Cost Structure | ... |
| Revenue Streams | ... |

## Inference Guidelines

- If the project description does not explicitly mention revenue or costs, make reasonable inferences based on the domain and mark them with `*(inferred)*`.
- Prioritize information explicitly stated in the description before inferring.
