# IA4Devs — Agent Structure

This workspace defines specialized AI agents for different stages of the software development lifecycle.

## Available Slash Commands

Invoke these directly in the Claude Code terminal:

| Command | Description |
|---------|-------------|
| `/generate-prd [context]` | Generate full PRD (15 sections, 3 parts) |
| `/generate-stories [context]` | Generate INVEST user stories with BDD and prioritization |
| `/prioritize-stories [stories]` | Prioritize backlog with 7-criteria scoring model |
| `/generate-tickets [stories]` | Decompose stories into 10-component work tickets |
| `/generate-spike [feature]` | Create a time-boxed technical investigation ticket |
| `/enrich-ticket [ticket]` | Complete and validate all 10 components of an existing ticket |

See [USAGE.md](USAGE.md) for full examples of each command.

---

## Structure

```
estructura-inicial/
├── CLAUDE.md                                        # This file
├── USAGE.md                                         # Command reference with examples
├── prompts.md                                       # History of prompts used to build this repo
├── .claude/
│   └── commands/                                    # Slash commands for Claude Code CLI
│       ├── generate-prd.md                          # /generate-prd
│       ├── generate-stories.md                      # /generate-stories
│       ├── prioritize-stories.md                    # /prioritize-stories
│       ├── generate-tickets.md                      # /generate-tickets
│       ├── generate-spike.md                        # /generate-spike
│       └── enrich-ticket.md                         # /enrich-ticket
├── agents/
│   ├── doc-generator/                               # Product Documentation Generator (PRD)
│   │   ├── agent.md                                 # Senior PM + architect persona, 15 sections, 3 parts
│   │   ├── skills/
│   │   │   ├── generate-lean-canvas.md
│   │   │   ├── generate-use-cases.md
│   │   │   ├── generate-data-model.md
│   │   │   ├── generate-system-design.md
│   │   │   ├── generate-c4-diagram.md
│   │   │   └── generate-phases.md                   # Sequential phases for AI agent execution
│   │   └── rules/
│   │       ├── documentation-structure.md           # 15 sections in 3 parts
│   │       ├── diagram-conventions.md
│   │       └── output-format.md
│   ├── user-story-generator/                        # User Story Generator & Enricher
│   │   ├── agent.md
│   │   ├── skills/
│   │   │   ├── generate-user-stories.md
│   │   │   ├── write-bdd-criteria.md
│   │   │   ├── estimate-complexity.md
│   │   │   ├── evaluate-invest.md
│   │   │   └── prioritize-mvp.md                   # 7-criteria scoring model
│   │   └── rules/
│   │       ├── invest-criteria.md
│   │       ├── story-format.md
│   │       └── output-format.md
│   └── ticket-generator/                            # Work Ticket Generator
│       ├── agent.md
│       ├── skills/
│       │   ├── decompose-story-to-tickets.md        # Layer-based decomposition + patterns
│       │   ├── write-ticket.md                      # 10-component ticket writer
│       │   ├── estimate-effort.md                   # Fibonacci + driver checklist
│       │   └── assign-tags.md                       # 3-dimension tag taxonomy
│       └── rules/
│           ├── ticket-structure.md                  # 10 mandatory components with validation
│           └── output-format.md
├── prompts/
│   ├── doc-generator-system.md
│   ├── doc-generator-user-template.md
│   ├── user-story-generator-system.md
│   ├── user-story-generator-user-template.md
│   ├── ticket-generator-system.md
│   └── ticket-generator-user-template.md
└── output/                                          # Generated artifacts
    └── <project-slug>/
        ├── PRD.md
        ├── USER-STORIES.md
        └── TICKETS.md
```

## How to Use the Documentation Generator

### Option A: Direct Claude Invocation

1. Copy the contents of `prompts/doc-generator-system.md` as the **system prompt**.
2. Fill in the user template from `prompts/doc-generator-user-template.md`.
3. Submit to Claude and receive the full PRD.

### Option B: API / SDK Integration

```python
import anthropic

client = anthropic.Anthropic()

with open("prompts/doc-generator-system.md") as f:
    system_prompt = f.read()

project_description = """
TaskFlow es una aplicación SaaS de gestión de proyectos...
"""

response = client.messages.create(
    model="claude-opus-4-6",
    max_tokens=8192,
    system=system_prompt,
    messages=[
        {
            "role": "user",
            "content": f"Generate complete product documentation for:\n\n{project_description}\n\nOutput language: Spanish"
        }
    ]
)

print(response.content[0].text)
```

### Option C: Claude Code (this CLI)

Run directly from this workspace:
```
Generate complete product documentation for the following project: [your description]
```
Claude Code will use the CLAUDE.md context and apply the agent's rules and skills automatically.

## Agents Roadmap

| Agent | Status | Description |
|-------|--------|-------------|
| `doc-generator` | ✅ Ready | Generates full PRD (15 sections, 3 parts) from a project description |
| `user-story-generator` | ✅ Ready | Generates INVEST-compliant user stories with BDD criteria and 7-criteria MVP prioritization |
| `ticket-generator` | ✅ Ready | Decomposes user stories into 10-component work tickets with dependency map |
| `architect-reviewer` | Planned | Reviews architecture decisions and suggests improvements |
| `test-planner` | Planned | Generates test plans from tickets |
| `code-reviewer` | Planned | Reviews PRs against coding standards |
