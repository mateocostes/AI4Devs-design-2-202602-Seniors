# Rule: INVEST Criteria

## Purpose

Every generated User Story MUST be evaluated against all 6 INVEST dimensions. A story that fails any dimension must be rewritten before being included in the output.

## The 6 Dimensions

### I — Independent
The story should be deliverable without depending on another story being completed first. Avoid stories that are only meaningful together.

**How to check**: Can this story be developed, tested, and deployed in isolation? If not, split or reframe it.

**Common failure**: "As a user, I want to see my order history" — fails if it requires a previous story to create orders first. Fix: assume the system already has order data, or rephrase to make the assumption explicit.

### N — Negotiable
The story is NOT a contract. It captures the intent and value, not the implementation. Details are negotiated during refinement.

**How to check**: Does the story describe a user need, or a specific UI/technical implementation? If the latter, rewrite to focus on the goal.

**Common failure**: "As a user, I want a dropdown with a search field that filters by category". Fix: "As a user, I want to filter products by category so that I can find what I'm looking for faster."

### V — Valuable
The story delivers value to an identified user or the business. Stories that are purely technical have no place in a product backlog.

**How to check**: Can you answer "why does this matter to the user or the business"? If not, it is not a user story — it is a task or a spike.

**Common failure**: "Implement Redis caching layer." Fix: "As a user, I want search results to load in under 2 seconds so that I don't abandon the page."

### E — Estimable
The team must be able to estimate the effort required. Stories that are too vague or too large cannot be estimated reliably.

**How to check**: Would a developer, after reading this story, be able to give a rough T-shirt size? If not, add more context or split the story.

**Common failure**: "As an admin, I want to manage users." — too broad. Fix: split into "view user list", "deactivate user", "change user role", etc.

### S — Small
A story should fit within a single sprint (typically 1–5 days of work for one developer). Large stories must be split.

**Size thresholds**:
- **S (Small)**: < 1 day of work. Trivial UI change, simple CRUD endpoint.
- **M (Medium)**: 1–3 days. A full feature with backend + frontend + tests.
- **L (Large)**: 3–5 days. Complex feature with multiple integrations or edge cases.
- **XL (Too large)**: Must be split before entering a sprint.

**How to check**: If the story is XL, decompose it into 2–4 smaller stories and generate those instead.

### T — Testable
The story must have clear, unambiguous acceptance criteria that define when it is "done". If you cannot write a test for it, it is not ready.

**How to check**: Can a QA engineer write an automated or manual test without asking the PO for clarification? If not, the acceptance criteria are incomplete.

**Common failure**: "As a user, I want a good user experience." — untestable. Fix: define specific measurable outcomes.

## INVEST Evaluation Format

For each story, include a brief INVEST table:

| Dimension | Pass/Fail | Note |
|-----------|-----------|------|
| Independent | ✅ Pass | No dependency on other stories in this set |
| Negotiable | ✅ Pass | Describes the goal, not the implementation |
| Valuable | ✅ Pass | Direct value to the Recruiter role |
| Estimable | ✅ Pass | Scope is clear enough to size |
| Small | ✅ Pass | Fits within a single sprint |
| Testable | ✅ Pass | BDD criteria are specific and verifiable |

If any dimension is ⚠️ Partial or ❌ Fail, include a mitigation note explaining what was adjusted.
