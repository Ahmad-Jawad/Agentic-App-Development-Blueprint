# 01 — Project Setup

> Executed once per project. Every step is sequential. Do not skip steps.

---

## Phase 1: Repository Initialization

**Step 1.1 — Create the repository**
- Create on the chosen platform (GitHub, GitLab, Bitbucket)
- Visibility: default to private; make public only if explicitly intended
- Add a license file if open-source

**Step 1.2 — Initialize locally**
```bash
git init
git remote add origin <repo-url>
```

**Step 1.3 — Configure `.gitignore` before first commit**
- Use the language/framework-specific template (gitignore.io is a reliable source)
- Add custom entries: `.env`, `*.local`, build artifacts, IDE files

**Step 1.4 — Initial commit**
```
Initial commit: repo scaffold

- .gitignore
- README.md (stub)
- .env.example (stub)
```

---

## Phase 1.5: AI Agent Configuration

> Complete this phase before any AI-assisted coding begins. It takes 15 minutes and prevents hours of the agent producing confidently wrong output.

**Step 1.5.1 — Create the agent instructions file**

Create `AGENTS.md` (works with Claude Code, GitHub Copilot, Cursor, and most agents) or `CLAUDE.md` (Claude Code specifically) at the repository root.

Minimum contents at project start:
```markdown
# Agent Instructions

## Project Overview
[One paragraph: what this app does, who it's for, the core problem it solves]

## Technology Stack
- Runtime: [e.g., Node.js 22, Python 3.12]
- Framework: [e.g., Next.js 15, FastAPI]
- Database: [e.g., PostgreSQL 16 via Prisma]
- Auth: [e.g., Clerk]
- Testing: [e.g., Vitest + Playwright]
- Deployment: [e.g., Railway, Vercel, AWS]

## Architecture
- Pattern: [e.g., Feature-sliced, MVC, Layered]
- Folder structure: [describe or link to 02-architecture.md]
- Key conventions: [e.g., "Services are injected, never instantiated inside business logic"]

## Non-Negotiables
- All async operations must have error handling
- No raw SQL string concatenation — use parameterized queries or ORM
- No secrets hardcoded — use process.env validated at startup
- All new modules need a corresponding test file
- Run `npm run lint && npm test` before declaring any task complete

## Code Style
- [Link to .eslintrc / ruff.toml / equivalent]
- Prefer explicit over clever
- Function names are verbs: `createUser`, `validateEmail`, `sendWelcomeEmail`

## What NOT to Do
- Do not install new dependencies without asking first
- Do not modify migration files that have already run
- Do not touch CI config or environment files without explicit instruction
- Do not add TODO comments — either implement it or create a tracked issue
```

**Step 1.5.2 — Commit the agent config**
```
chore: add AGENTS.md with project context for AI coding agents
```

**Step 1.5.3 — Keep it current**
- Update `AGENTS.md` whenever: the stack changes, a major architectural decision is made, a new non-negotiable is added, or a recurring agent mistake reveals a missing instruction.
- An outdated `AGENTS.md` is treated as a documentation bug.

---

## Phase 2: Project Scaffold

**Step 2.1 — Choose and apply the project structure**
- Reference `02-architecture.md` for the chosen pattern
- Create the folder structure before writing any application code
- Name folders by responsibility, not by file type

**Step 2.2 — Install the base runtime / framework**
- Pin a specific version — never use `latest` in a lockfile
- Document why this version was chosen if it is not the latest stable

**Step 2.3 — Set up package management**
- Initialize lockfile immediately
- Commit lockfile alongside `package.json` / `requirements.txt` / equivalent

**Step 2.4 — Configure path aliases** *(if applicable)*
- Avoid deep relative imports (`../../../utils`) from day one
- Configure aliases in both the runtime config and TypeScript/build tool config

---

## Phase 3: Toolchain Configuration

**Step 3.1 — Linter**
- Install and configure a linter appropriate to the language (ESLint, Ruff, RuboCop, etc.)
- Linting rules are committed to the repository — not left as personal IDE settings
- Linting must be runnable with a single command: `npm run lint`, `make lint`, etc.

**Step 3.2 — Formatter**
- Install and configure a code formatter (Prettier, Black, gofmt, etc.)
- Formatter config is committed to the repository
- Auto-format on save is encouraged but not enforced — CI enforces it

**Step 3.3 — Pre-commit hooks**
- Install a hook runner (Husky, pre-commit, lefthook)
- Minimum hooks: run linter, run formatter check, block `.env` commits
- Hooks must not take longer than 30 seconds — keep them fast

**Step 3.4 — Editor config**
- Add a `.editorconfig` file for cross-editor consistency (indent style, line endings, charset)

---

## Phase 4: Environment Configuration

**Step 4.1 — Define environment variables**
- List every variable the app needs in `.env.example`
- Format: `VARIABLE_NAME=description_or_example_value`
- Group variables by domain (database, auth, external services, app config)

**Step 4.2 — Create local `.env`**
- Copy `.env.example` → `.env`
- Fill in local development values
- Never commit `.env`

**Step 4.3 — Validate environment variables at startup**
- The app must fail loudly at startup if a required env var is missing
- Use a validation library (Zod, Joi, Pydantic, etc.) or write a simple validator
- Error message must name exactly which variable is missing

---

## Phase 5: Testing Infrastructure

**Step 5.1 — Install the test framework**
- Choose the framework appropriate to the stack
- Configure the test runner: coverage thresholds, test file patterns, reporters

**Step 5.2 — Write a smoke test**
- Write one trivial test that asserts `true === true`
- Purpose: confirm the test runner works end-to-end before writing real tests

**Step 5.3 — Add test scripts to package manifest**
- `test` — run all tests once
- `test:watch` — run in watch mode
- `test:coverage` — run with coverage report

---

## Phase 6: CI Pipeline Bootstrap

**Step 6.1 — Create the CI config file**
- GitHub Actions: `.github/workflows/ci.yml`
- GitLab CI: `.gitlab-ci.yml`
- Reference `06-deployment.md` for full pipeline definition

**Step 6.2 — Minimum CI job at project start**
```
on: push
jobs:
  - Install dependencies
  - Run linter
  - Run formatter check
  - Run tests
```

**Step 6.3 — Protect the main branch**
- Require CI to pass before merge
- Require at least one review before merge
- Disallow force pushes to `main`/`master`

---

## Phase 7: Documentation Stub

**Step 7.1 — Fill in `README.md`**
Minimum sections at project start:
- Project name and one-line description
- Prerequisites
- Local setup instructions
- How to run tests
- Environment variable reference (link to `.env.example`)
- *(Deployment section can be a stub — fill in later)*

---

## Setup Checklist

```
[ ] Repository created and pushed
[ ] .gitignore in place
[ ] .env.example committed
[ ] AGENTS.md / CLAUDE.md created and committed
[ ] Project structure scaffolded
[ ] Linter installed and configured
[ ] Formatter installed and configured
[ ] Pre-commit hooks installed
[ ] .editorconfig added
[ ] Environment validation at startup
[ ] Test framework installed
[ ] Smoke test passes
[ ] CI config committed and pipeline passes
[ ] Main branch protected
[ ] README.md has minimum viable content
```

---

## Changelog

| Date | Change |
|------|--------|
| 2026-04-13 | Initial version created |
| 2026-04-14 | Added Phase 1.5: AI Agent Configuration (AGENTS.md); updated checklist |
