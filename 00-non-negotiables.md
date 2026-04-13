# 00 — Non-Negotiables

> These are **always in scope**. No project ships without them. No exceptions.

---

## 1. Version Control

- **Git is mandatory.** Every project lives in a repository from day one — before any code is written.
- A `.gitignore` is configured before the first commit.
- No secrets, credentials, or environment-specific values are ever committed.
- Commit messages follow a consistent convention (see `03-development-workflow.md`).

---

## 2. Environment Management

- A `.env.example` file exists in every project and is kept up-to-date.
- Actual `.env` files are **never committed**.
- Environments are explicitly named: `local`, `staging`, `production`.
- Environment-specific config (API URLs, feature flags, log levels) is always injected at runtime — never hardcoded.

---

## 3. Defined Architecture

- An architecture decision is made **before writing production code** — not after.
- The chosen pattern (MVC, layered, feature-sliced, etc.) is documented in `02-architecture.md`.
- Folder structure is defined upfront and enforced via linting or convention.
- Separation of concerns is enforced: business logic does not live in UI components or route handlers.

---

## 4. Error Handling

- **All async operations are wrapped** in error handling — no silent failures.
- Errors are categorized: operational (expected) vs. programmer (bugs).
- User-facing errors return safe, non-technical messages.
- Internal errors are **logged with full context** (timestamp, trace ID, input shape, stack).
- An unhandled error at the top level must not crash the entire app silently — it must surface somewhere.

---

## 5. Logging

- A structured logging strategy exists from day one (JSON-structured preferred for production).
- Log levels are enforced: `DEBUG`, `INFO`, `WARN`, `ERROR`.
- Production logs never contain PII, passwords, tokens, or raw user input.
- Logs are queryable — not just written to stdout with no sink.

---

## 6. Testing — Minimum Viable Coverage

- **Unit tests are non-negotiable** for all business logic, utility functions, and data transformations.
- Every bug fix ships with a test that would have caught it.
- Tests run locally before any push (enforced via pre-commit hooks or CI gate).
- Full testing strategy lives in `04-testing-strategy.md`.

---

## 7. Security Baseline

- Dependencies are scanned for known vulnerabilities before first deploy.
- Authentication is not hand-rolled — a proven library or service is used.
- All user inputs are validated and sanitized on the server side, always.
- HTTPS is enforced in all non-local environments.
- Full security strategy lives in `05-security.md`.

---

## 8. CI/CD Pipeline

- No code is deployed manually to staging or production.
- Every push to a protected branch triggers an automated pipeline.
- The pipeline must pass before a merge is allowed.
- Full pipeline definition lives in `06-deployment.md`.

---

## 9. README at Root Level

- Every project has a root-level `README.md` that is accurate and current.
- It must contain at minimum: what the app does, how to run it locally, how to run tests, and how to deploy.
- An outdated README is treated as a bug.

---

## 10. Dependency Hygiene

- A lockfile (`package-lock.json`, `yarn.lock`, `Pipfile.lock`, etc.) is committed and kept in sync.
- No dependency is added without a clear justification.
- Dependencies are reviewed for: license compatibility, maintenance activity, and bundle impact.
- Unused dependencies are removed before any release.

---

## 11. Code Review

- No code is merged to a protected branch without at least one review.
- Review is for correctness, security, and architecture — not just style (linters handle style).
- The author is responsible for resolving all comments before merge.

---

## 12. Secrets Management

- Secrets are never stored in code, comments, or commit history.
- A secrets management solution is chosen before the first deploy (env vars via platform, Vault, AWS Secrets Manager, etc.).
- Rotate credentials on any suspected exposure — immediately.

---

## 13. AI-Assisted Development Standards

AI coding agents (Claude Code, Cursor, GitHub Copilot, etc.) are permitted and encouraged — but the standards they produce code to are identical to code written by a human. There are no exceptions for AI-generated output.

**Ownership:**
- Every line of AI-generated code is owned and reviewed by a human before merge.
- "The AI wrote it" is not an acceptable explanation for a bug, a security flaw, or a failing test.
- The developer who commits AI-generated code is the author of record and is accountable for its correctness.

**Agent Configuration File (`AGENTS.md` or `CLAUDE.md`):**
- Every project must have an agent instructions file at the repository root before any AI-assisted coding begins.
- This file is the source of truth for what the AI agent knows about the project — its architecture, conventions, constraints, and non-negotiables.
- It must be kept accurate. An outdated agent config produces confidently wrong code.
- Full specification for this file lives in `07-documentation.md`.

**Spec-Before-Code:**
- For any non-trivial feature, a spec file is written before the agent generates code.
- The spec defines: what the feature does, its inputs/outputs, edge cases, and acceptance criteria.
- This is not extra process — it is the same thinking you'd do before writing code manually, made explicit.

**Review Standard for AI-Generated Code:**
- AI-generated code receives the same review as human-written code — and, in practice, extra attention for: hallucinated APIs, plausible-but-insecure patterns, over-engineered solutions, and missing error handling.
- Reviewers must run and verify any AI-generated tests, not just trust that they pass. AI frequently writes tests that confirm rather than challenge the implementation.

**Dependency Vigilance:**
- AI agents sometimes suggest outdated, deprecated, or vulnerable packages. Every dependency suggested by an agent must be verified against the current registry and `npm audit` / `pip-audit` before committing.

---

## Changelog

| Date | Change |
|------|--------|
| 2026-04-13 | Initial version created |
| 2026-04-14 | Added #13: AI-Assisted Development Standards |

| Date | Change |
|------|--------|
| 2026-04-13 | Initial version created |
