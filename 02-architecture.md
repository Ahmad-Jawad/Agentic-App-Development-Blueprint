# 02 — Architecture

> Architectural decisions are made before writing production code. Document them here as the project evolves.

---

## Principles

1. **Decide before you build.** Architecture chosen under deadline pressure becomes technical debt.
2. **Explicit over implicit.** Every major structural choice is written down with a reason.
3. **Change is expected.** Use ADRs (Architecture Decision Records) to track when and why things changed.

---

## Structural Layers

Every app — regardless of stack — is composed of these layers. The implementation differs; the boundaries do not.

```
┌─────────────────────────────────────┐
│            Presentation             │  UI, API surface, CLI
├─────────────────────────────────────┤
│           Application               │  Use cases, orchestration, workflows
├─────────────────────────────────────┤
│              Domain                 │  Business rules, entities, core logic
├─────────────────────────────────────┤
│         Infrastructure              │  DB, external APIs, file system, queues
└─────────────────────────────────────┘
```

**Rules:**
- Outer layers depend on inner layers — never the reverse
- Domain layer has zero framework dependencies
- Infrastructure details (DB schema, API contracts) are not leaked into the domain

---

## Folder Structure Convention

A feature-based structure is preferred over type-based for anything beyond small apps.

**Type-based (acceptable for small/simple apps):**
```
src/
  controllers/
  models/
  services/
  utils/
```

**Feature-based (preferred for medium/large apps):**
```
src/
  features/
    auth/
      auth.controller.ts
      auth.service.ts
      auth.schema.ts
      auth.test.ts
    users/
      ...
  shared/
    utils/
    types/
    config/
  infrastructure/
    db/
    cache/
    email/
```

**Decision:** Record which structure is used and why in the ADR section below.

---

## Data Flow Rules

- Data flows in one direction: Input → Validation → Business Logic → Persistence → Response
- No raw database models are returned from API endpoints — always transform to a DTO/schema
- Side effects (emails, webhooks, queue messages) are triggered at the application layer, not inside domain logic

---

## Dependency Injection

- Business logic does not instantiate its own dependencies
- Services receive their dependencies via constructor or function parameters
- This enables testing without mocking the entire world

---

## State Management (Frontend)

- Local component state handles ephemeral UI state (open/closed, loading spinners)
- Server state (fetched data) is managed by a dedicated library — not global client state
- Global client state is used sparingly and only for truly cross-cutting concerns (auth session, theme, locale)
- Avoid putting server data into global state — it creates a sync problem

---

## API Design Rules

**REST:**
- Resources are nouns, not verbs (`/users`, not `/getUsers`)
- HTTP methods map to operations: GET (read), POST (create), PUT/PATCH (update), DELETE (remove)
- Status codes are used semantically (200, 201, 400, 401, 403, 404, 422, 500)
- Pagination is cursor-based for large datasets; offset-based is acceptable for small datasets

**Response envelope:**
```json
{
  "data": { ... },
  "meta": { "page": 1, "total": 100 },
  "error": null
}
```

**Error response:**
```json
{
  "data": null,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Email is required",
    "field": "email"
  }
}
```

---

## Database Conventions

- All tables/collections have: `id`, `created_at`, `updated_at`
- Soft deletes use `deleted_at` (nullable timestamp) — not a boolean `is_deleted`
- Foreign keys are always indexed
- Migrations are versioned, sequential, and never edited after they have run in production
- No raw SQL in application code — use a query builder or ORM with parameterized queries

---

## Architecture Decision Records (ADR)

Use this section to document major decisions as they are made. Each ADR is a numbered, permanent record.

### ADR Template

```
### ADR-XXX — [Decision Title]
**Date:** YYYY-MM-DD
**Status:** Proposed | Accepted | Deprecated | Superseded by ADR-YYY
**Context:** Why was this decision needed?
**Decision:** What was decided?
**Consequences:** What becomes easier or harder as a result?
```

---

### ADR-001 — [Fill in your first decision]
**Date:** *(fill in)*
**Status:** Proposed
**Context:** *(e.g., Choosing between REST and GraphQL for the API layer)*
**Decision:** *(fill in)*
**Consequences:** *(fill in)*

---

## Spec-Driven Development

When using AI coding agents, architectural thinking must happen *before* the agent writes code. Specs are the mechanism.

### What a Spec Is

A spec is a Markdown file that defines the external behavior of a feature — not its implementation. It describes:
- What the feature does (from the user/caller's perspective)
- Inputs, outputs, and their types
- Preconditions and postconditions
- Edge cases and failure modes
- Acceptance criteria (how you'll know it's done)
- Constraints (performance, security, architectural rules that apply)

A spec is **not** a PRD, a design doc, or a wireframe. It's a behavioral contract.

### When to Write a Spec

| Change Type | Spec Required? |
|-------------|---------------|
| Trivial bug fix (< 20 lines, single file) | No |
| New utility function | Brief spec comments in the task |
| New API endpoint | Yes |
| New feature with UI | Yes |
| Any change touching auth, payments, or PII | Yes — required |
| Refactor across multiple files | Yes |

### Spec File Convention

```
specs/
  auth/
    refresh-token-rotation.md
  users/
    profile-image-upload.md
  payments/
    subscription-upgrade.md
```

### Spec File Template

```markdown
# Spec: [Feature Name]
**Date:** YYYY-MM-DD
**Status:** Draft | Ready | Implemented
**Appetite:** [Small: <1 day | Medium: 1-3 days | Large: 1 week]

## Problem
What user or system problem does this solve?

## Behavior
### Happy Path
Step-by-step: what happens when everything goes right.

### Edge Cases
- What happens when [condition]?
- What happens if [dependency] is unavailable?

## Inputs / Outputs
| Name | Type | Required | Notes |
|------|------|----------|-------|
| ...  | ...  | ...      | ...   |

## Acceptance Criteria
- [ ] Given [context], when [action], then [outcome]
- [ ] ...

## Constraints
- Must not exceed Xms p95 latency
- Must be idempotent
- Must not introduce new dependencies without approval

## Out of Scope
Explicitly list what this spec does NOT cover.
```

### Spec → Agent Workflow

```
1. Write spec (human)
2. Review spec with team or self — is this actually right? (human)
3. Hand spec to agent with a clear task: "Implement this spec"
4. Agent generates implementation + tests
5. Human reviews all generated code against the spec
6. Human runs tests — verify they cover the spec's acceptance criteria
7. PR opened with spec linked in description
```

---

## Changelog

| Date | Change |
|------|--------|
| 2026-04-13 | Initial version created |
| 2026-04-14 | Added Spec-Driven Development section for AI-assisted coding |
