# 03 — Development Workflow

> How code is written, reviewed, and merged. Applies to every contributor on every project.

---

## Branching Strategy

### Model: GitHub Flow (default)
Simple, effective for most teams. Use Gitflow only if you have scheduled release cycles.

```
main          ← always deployable; protected
  └── feature/short-description
  └── fix/short-description
  └── chore/short-description
  └── hotfix/short-description
```

### Branch Rules

| Prefix | Use for |
|--------|---------|
| `feature/` | New functionality |
| `fix/` | Bug fixes (non-urgent) |
| `hotfix/` | Urgent production fixes |
| `chore/` | Config, deps, tooling, no logic changes |
| `docs/` | Documentation only |
| `refactor/` | Code changes with no behavior change |

**Rules:**
- Branch from `main`, target `main`
- Branch names are lowercase, hyphen-separated
- Delete branches after merge
- `main` is never committed to directly

---

## Commit Convention

Format: **Conventional Commits** (`https://www.conventionalcommits.org`)

```
<type>(<scope>): <short description>

[optional body]

[optional footer: BREAKING CHANGE, closes #issue]
```

**Types:**

| Type | When to use |
|------|------------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation change |
| `style` | Formatting, no logic change |
| `refactor` | Code restructure, no behavior change |
| `test` | Adding or fixing tests |
| `chore` | Build process, dependency updates |
| `perf` | Performance improvement |
| `ci` | CI/CD configuration changes |

**Examples:**
```
feat(auth): add refresh token rotation
fix(users): handle null email on profile update
chore(deps): upgrade axios to 1.7.0
```

**Rules:**
- Subject line: max 72 characters, imperative mood, no period at end
- One logical change per commit — do not bundle unrelated changes
- Reference issue numbers in the footer: `closes #42`

---

## Pull Request Process

### Opening a PR

1. Self-review your diff before requesting a review — read every line
2. PR title follows the same Conventional Commits format as commit messages
3. PR description must include:
   - **What:** What does this change do?
   - **Why:** Why is this change needed?
   - **How to test:** What should the reviewer verify?
   - **Screenshots / logs:** If UI or output changed, show it
4. Link the related issue
5. Mark as Draft if not ready for review

### PR Size Rule

- **Aim for under 400 lines changed** per PR (excluding generated files/lockfiles)
- Large PRs are harder to review and more likely to introduce bugs
- If a feature is large, break it into stacked PRs

### Review Standards

**Reviewer responsibilities:**
- Review within 1 business day of being assigned
- Check for: correctness, security implications, architectural fit, edge cases
- Approve only when genuinely satisfied — not to be polite
- Leave actionable comments, not vague ones

**Comment labels (optional but useful):**
- `nit:` Minor style preference — author can ignore
- `question:` Asking for understanding — not blocking
- `blocker:` Must be addressed before merge
- `suggestion:` Optional improvement

**Author responsibilities:**
- Respond to every comment
- Do not dismiss comments without explanation
- Re-request review after addressing blockers

### Merge Rules

- **Squash merge** is the default — keeps `main` history clean
- The final squash commit message must be clean and descriptive
- Do not merge your own PRs (exception: solo projects or hotfixes with no available reviewer)
- Delete the branch after merge

---

## Release Process

### Versioning: Semantic Versioning (SemVer)

```
MAJOR.MINOR.PATCH
  │      │     └── Bug fixes, no API change
  │      └──────── New features, backward-compatible
  └─────────────── Breaking changes
```

**Rules:**
- Version lives in one place (`package.json`, `pyproject.toml`, or a `VERSION` file)
- Every release is tagged in Git: `git tag v1.2.3`
- Tags are pushed explicitly: `git push origin v1.2.3`
- A `CHANGELOG.md` is updated for every release (see `07-documentation.md`)

### Release Checklist

```
[ ] All tests pass in CI
[ ] No known critical/high security vulnerabilities in dependencies
[ ] CHANGELOG.md updated
[ ] Version number bumped
[ ] Staging has been validated
[ ] Release notes written (for user-facing releases)
[ ] Git tag created and pushed
[ ] Deployment pipeline triggered (see 06-deployment.md)
[ ] Post-deploy smoke test passed
```

---

## Hotfix Process

1. Branch from `main`: `git checkout -b hotfix/description`
2. Fix the issue with the minimum necessary change
3. Write a regression test
4. Open a PR — expedited review (aim for < 2 hours)
5. Merge and deploy via the standard pipeline
6. Do not bypass CI, even for hotfixes

---

## Appetite-Based Scoping

Before any feature is started — whether written by a human or an AI agent — define its **appetite**: how much time and complexity this feature is worth, given current priorities.

This is distinct from an estimate. An estimate asks "how long will this take?" An appetite asks "how much are we willing to spend on this?"

| Appetite | Time Budget | Guidance |
|----------|-------------|---------|
| Small | < 1 day | Solve the core problem only. One file, one concern. If it grows, cut scope. |
| Medium | 1–3 days | One well-defined feature. If it requires new infra or schema changes, reconsider. |
| Large | Up to 1 week | Reserved for features with significant complexity. Must have a spec before starting. |
| Spike | 2–4 hours | Pure exploration/research — produces a writeup or ADR, not shippable code. |

**Rules:**
- Appetite is set by the person initiating the work, before the branch is created.
- If the work is hitting its time budget and isn't done: **cut scope, do not extend the budget.** Ship the reduced version; open a new issue for the remainder.
- Work that cannot be scoped to an appetite is too large. Break it down first.
- Document the chosen appetite in the PR description.

---

## AI-Assisted Coding Workflow

AI coding agents (Claude Code, Cursor, Copilot, etc.) are part of the standard workflow. The following process governs how they're used to maintain code quality and human ownership.

### The Core Rule: Spec First, Agent Second

The agent's job is to implement a well-defined spec — not to define what gets built. Direction flows from human to agent, not the reverse.

```
Human: writes or approves the spec
  ↓
Human: sets the appetite
  ↓
Agent: implements the spec within the appetite
  ↓
Human: reviews, tests, and owns the output
```

### Agent Session Discipline

**Starting a session:**
- Give the agent the relevant spec file and the sections of `AGENTS.md` that apply
- State the task precisely: "Implement the refresh token rotation spec. Do not modify the existing auth middleware unless necessary."
- Set explicit boundaries: "Do not touch the database migration files. Do not add dependencies."

**During a session:**
- Review generated code in chunks — do not let the agent write 500 lines before you read any of it
- If the agent deviates from the spec, correct it immediately — drift compounds
- If the agent gets stuck or starts hallucinating (e.g., calling APIs that don't exist), stop, reset context, and re-state the goal with a smaller scope

**Ending a session:**
- Run the full test suite before committing anything
- Review the diff — every changed and added line
- Check for: missing error handling, hardcoded values, removed validations, new unlisted dependencies
- Do not commit "in progress" agent output — commits reflect complete, reviewed work

### Commit Attribution

When AI tools generate substantial portions of a commit, note it in the commit message body:
```
feat(auth): implement refresh token rotation

Implemented per specs/auth/refresh-token-rotation.md.
Core implementation assisted by Claude Code; reviewed and tested manually.
```

This is for team awareness and future debugging context — not for liability.

### Branch Naming for AI-Assisted Work

No special convention needed. The agent works inside the same branch model. However, keep agent-assisted branches short-lived — the longer they run, the more context drift occurs.

### When NOT to Use an Agent

| Scenario | Reason |
|----------|--------|
| Security-critical code (auth flows, payment logic, crypto) | Agents produce plausible-but-wrong security code frequently. Human-first here. |
| Database migration files | The risk of a wrong migration is too high. Write these by hand. |
| CI/CD pipeline changes | Agents don't have context on your infra. Changes here need human thought. |
| Debugging a subtle production issue | Agents can anchor on the wrong hypothesis. Think first, then use the agent to implement a fix you've reasoned through. |
| Dependency version decisions | Always verify agent-suggested versions manually. |

---

## Changelog

| Date | Change |
|------|--------|
| 2026-04-13 | Initial version created |
| 2026-04-14 | Added Appetite-Based Scoping section; Added AI-Assisted Coding Workflow section |
