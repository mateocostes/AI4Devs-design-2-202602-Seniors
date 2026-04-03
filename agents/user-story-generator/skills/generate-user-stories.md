# Skill: Generate User Stories

## Purpose

Decompose a product description into well-formed User Stories by identifying actors, functional areas, and user goals.

## Steps

### Step 1 — Actor Extraction
Read the product description and list every distinct role that interacts with the system. For each actor, note:
- Their primary goal in the system.
- The frequency of their interactions (daily, occasional, admin).
- Their technical literacy level (shapes how stories are phrased).

### Step 2 — Epic Identification
Group the product features into 3–7 epics (functional areas). Each epic will contribute at least one story. Epics ensure coverage across the product, not just its most obvious feature.

Example epic decomposition for an ATS:
- Epic A: Job Posting Management
- Epic B: Candidate Application & Pipeline
- Epic C: Interview Scheduling
- Epic D: Collaboration & Evaluation
- Epic E: Reporting & Analytics
- Epic F: Integrations & Notifications
- Epic G: Administration & Permissions

### Step 3 — Story Selection
From the epics, select the N most impactful stories (N specified in the input, default 5). Selection criteria:
1. Prefer stories from different epics to ensure breadth of coverage.
2. Prioritize stories that represent the core user loop (the minimum set of interactions that delivers the product's primary value).
3. Avoid overlapping stories that cover the same functional area.

### Step 4 — Story Drafting
For each selected story:
1. Draft the "Como / quiero / para" sentence.
2. Check the action is specific (not "manage", "handle", "deal with").
3. Check the benefit is a real user motivation (not a restatement of the action).
4. If the story is XL in scope, split it immediately into 2–3 M-sized stories and document the split.

### Step 5 — Quality Check
Before finalizing, verify each story:
- [ ] Role is specific and named.
- [ ] Action is a single, concrete goal.
- [ ] Benefit answers "so what?" from the user's perspective.
- [ ] The story does not contain implementation details (no "clicking a button", "via a REST API", etc.).
- [ ] The story is independent of others in the same set (or dependency is documented).

## Story Splitting Patterns

Use these patterns when a story is too large:

| Pattern | When to use | Example |
|---------|-------------|---------|
| **By workflow step** | Story covers a multi-step process | "Create job post" → "Draft job post" + "Publish job post" |
| **By user role** | Multiple actors share a feature | "Manage interviews" → "Schedule interview (Recruiter)" + "Accept interview (Candidate)" |
| **By data variation** | Feature behaves differently per data type | "Upload file" → "Upload CV (PDF)" + "Upload CV (LinkedIn import)" |
| **By business rule** | Story contains multiple conditional paths | "Apply to job" → "Apply (logged in)" + "Apply (guest, email-only)" |
| **By CRUD operation** | Story covers full CRUD | "Manage vacancies" → "Create vacancy" + "Edit vacancy" + "Archive vacancy" |
