# 07 — Documentation

> Documentation is part of the product. It is written by the author of the code and reviewed alongside it.

---

## Principles

1. **The best documentation is code that doesn't need explanation** — but when explanation is needed, it must exist.
2. **Documentation lives with the code** — not in a wiki that diverges from reality.
3. **An outdated document is actively harmful** — it is worse than no documentation.
4. **Write for your future self** — six months from now, you will not remember why you made this decision.

---

## Required Documents (Every Project)

### `AGENTS.md` / `CLAUDE.md` (Root Level)

The instruction file for AI coding agents. As important as `README.md` in any project that uses agentic coding.

**Rules:**
- Created during project setup before any AI-assisted coding begins (see `01-project-setup.md`)
- Must remain accurate — outdated agent instructions produce confidently wrong code
- Updated as part of any PR that changes: architecture, conventions, stack, or non-negotiables
- Reviewed in the same PR review as any other documentation change
- An inaccurate `AGENTS.md` is a bug

**Minimum required sections:**
- Project overview (what the app does, who it's for)
- Technology stack with versions
- Architecture pattern and folder structure summary
- Non-negotiables (a summary of `00-non-negotiables.md` relevant to coding)
- What the agent must NOT do (explicit guardrails)
- Code style and naming conventions

### Spec Files (`specs/`)

Required for any non-trivial feature when using AI-assisted development. See `02-architecture.md` for the full spec process and template.

**Rules:**
- Spec is written before any agent generates code for that feature
- Spec is linked in the PR description
- After implementation, spec is updated to status `Implemented` — never deleted
- Specs for security-sensitive features are retained permanently as audit artifacts

### `README.md` (Root Level)

The entry point for anyone new to the project. Must be accurate at all times.

**Required sections:**
```
# Project Name
One-line description of what this app does.

## Prerequisites
List every tool, runtime version, and account access needed.

## Local Setup
Step-by-step instructions from clone to running locally.
These steps must be tested — not written from memory.

## Running Tests
Exact commands to run unit, integration, and E2E tests.

## Environment Variables
Reference to .env.example with explanation of required variables.

## Deployment
Link to 06-deployment.md or brief instructions.

## Architecture
Link to 02-architecture.md.

## Contributing
Link to 03-development-workflow.md.
```

### `CHANGELOG.md`

A human-readable history of notable changes per release.

**Format: Keep a Changelog (`keepachangelog.com`)**
```markdown
## [Unreleased]

## [1.2.0] - 2026-04-13
### Added
- User profile image upload

### Fixed
- Email validation failing on addresses with subdomains

### Changed
- Password reset email now expires after 1 hour (was 24 hours)

### Security
- Upgraded dependency X to address CVE-XXXX-XXXX
```

**Rules:**
- Updated for every release before the release is tagged
- Written for the reader — not for the developer (`Fixed login bug` is bad; `Fixed login failure when email contains uppercase letters` is good)
- Every security fix is called out explicitly

### `.env.example`

- Every required environment variable is listed with a description
- Optional variables include their default value
- Sensitive variables show the format, not a real value: `JWT_SECRET=<min-256-bit-random-string>`
- Kept in sync with the actual `.env` — drift is treated as a bug

---

## Code-Level Documentation

### When to write comments

**Write a comment when:**
- The code does something non-obvious for a non-obvious reason
- A business rule is encoded that would not be guessed from the code alone
- A workaround exists for a known external limitation (link to the bug/issue)
- A performance optimization is non-obvious — explain the trade-off

**Do NOT write comments that:**
- Restate what the code does: `// increment i by 1` above `i++`
- Are left as TODO forever — TODOs must have an issue number or they're deleted
- Are commented-out code — delete it, Git remembers

### Function/Method Documentation

Document any public function that is not self-explanatory from its name and signature:

```typescript
/**
 * Calculates the prorated refund amount for a subscription cancellation.
 *
 * @param billingCycleStart - Start of the current billing cycle
 * @param cancelledAt - When the cancellation was requested
 * @param totalAmountCents - Total amount paid for the billing cycle in cents
 * @returns Refund amount in cents (always >= 0)
 */
```

### Architecture Decision Records

See `02-architecture.md` — ADRs are the primary record of *why* decisions were made.

---

## API Documentation

- Every public API endpoint is documented
- Documentation includes: method, path, request body schema, response schema, authentication requirements, error codes
- API documentation is generated from code where possible (OpenAPI/Swagger annotations, TypeDoc, etc.) — not maintained separately
- Documentation is versioned alongside the API

**Minimum per endpoint:**
```
POST /api/v1/users/login

Request body:
  email: string (required)
  password: string (required)

Response 200:
  token: string
  user: { id, email, name }

Response 401:
  error: { code: "INVALID_CREDENTIALS", message: string }

Response 422:
  error: { code: "VALIDATION_ERROR", message: string, field: string }
```

---

## Runbook

For production applications, a runbook must exist before launch. It answers the question: "It's 2 AM and something is broken — what do I do?"

**Minimum runbook contents:**
- How to check application health
- Where logs are and how to search them
- How to roll back a deployment
- List of external dependencies and their status pages
- On-call escalation contacts
- Common failure scenarios and their remediation steps

---

## Documentation Review Standards

- Documentation changes are reviewed in the same PR as the code change
- Reviewer checks: is the README still accurate? Is CHANGELOG updated? Are new env vars in `.env.example`?
- Documentation PRs (docs-only changes) still require review

---

## Changelog

| Date | Change |
|------|--------|
| 2026-04-13 | Initial version created |
| 2026-04-14 | Added AGENTS.md/CLAUDE.md and Spec Files as required documents |
