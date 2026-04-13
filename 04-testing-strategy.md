# 04 — Testing Strategy

> Tests are not optional. This file defines what to test, how much to test, and at what layers.

---

## Testing Philosophy

1. **Tests are first-class code.** They live alongside production code, follow the same standards, and are reviewed the same way.
2. **Test behavior, not implementation.** Tests assert what the code does, not how it does it internally.
3. **A passing test suite is the only way to ship with confidence.**
4. **Slow tests don't get run.** Keep the test suite fast — aim for unit test suite under 60 seconds.

---

## The Testing Pyramid

```
           /\
          /  \
         / E2E \          ← Few, slow, high value at critical paths
        /--------\
       /Integration\      ← Moderate number, test boundaries
      /--------------\
     /   Unit Tests   \   ← Many, fast, cover all logic
    /------------------\
```

Each layer has a different purpose. Don't substitute one for another.

---

## Layer 1: Unit Tests

**What to test:**
- All pure business logic functions
- Data transformation utilities
- Validation logic
- Edge cases and error branches
- All code paths through conditional logic

**What NOT to test:**
- Framework internals
- Third-party library behavior
- Implementation details (private methods, internal state)

**Rules:**
- One assertion per test when possible — each test has a single clear purpose
- Tests are independent — no shared state between tests
- Mocking is acceptable for I/O (DB, HTTP, filesystem) — not for business logic
- Test file lives next to the source file: `auth.service.ts` → `auth.service.test.ts`

**Naming convention:**
```
describe('functionName or ClassName', () => {
  it('should [expected behavior] when [condition]', () => { ... })
})
```

---

## Layer 2: Integration Tests

**What to test:**
- Database queries and ORM behavior against a real (test) database
- API endpoints end-to-end through the HTTP stack
- Interactions between services within the application
- External service adapters (using test doubles or sandboxes)

**Rules:**
- Integration tests run against a dedicated test environment or an in-memory/container database
- Never run integration tests against production or staging data
- Seed test data in `beforeEach`/`setup`, clean up in `afterEach`/`teardown`
- Integration tests are slower — they run in CI but not necessarily on every pre-commit hook

---

## Layer 3: End-to-End (E2E) Tests

**What to test:**
- Critical user journeys only (login, signup, checkout, core feature flow)
- Happy paths first; edge cases are unit/integration test responsibilities

**Rules:**
- E2E tests run in CI on the staging environment
- Flaky E2E tests are a P1 issue — fix or delete them, never ignore them
- Limit E2E tests to the top 5–10 most critical paths — resist the urge to cover everything at this layer
- Use stable selectors (`data-testid` attributes, not CSS classes or DOM structure)

---

## Coverage Requirements

| Layer | Minimum Coverage Target |
|-------|------------------------|
| Unit tests | 80% line coverage on business logic modules |
| Integration tests | All API endpoints have at least one happy-path test |
| E2E tests | All critical user flows covered |

**Rules:**
- Coverage is a floor, not a goal. 80% bad tests is worse than 60% good ones.
- Coverage reports are generated in CI
- Untested code paths in the domain layer are treated as tech debt and tracked

---

## Testing Environments

| Environment | Database | External Services | Purpose |
|-------------|----------|-------------------|---------|
| Local | Local DB or in-memory | Mocked | Development |
| CI | Containerized DB | Mocked or sandboxed | Automated validation |
| Staging | Staging DB (production-like) | Sandbox/test accounts | Pre-release validation |
| Production | Production DB | Live | Post-deploy smoke tests only |

---

## Regression Testing Rule

> Every bug that reaches production gets a test before the fix is merged.

- The test must fail before the fix and pass after
- This prevents the same bug from recurring undetected

---

## Performance Testing *(baseline)*

Even without a full load testing setup, define these baselines before launch:

- What is the acceptable p95 response time for critical API endpoints?
- What is the expected concurrent user load at launch?
- Is there any endpoint that could cause DB deadlocks under concurrent access?

Document the answers in this file under an "App-Specific Baselines" section when known.

---

## Test Tooling Reference

*(Fill in per project — this is a reference format)*

| Purpose | Tool |
|---------|------|
| Unit/Integration runner | *(e.g., Jest, Pytest, Go test)* |
| E2E runner | *(e.g., Playwright, Cypress)* |
| Coverage reporter | *(e.g., c8, Istanbul, coverage.py)* |
| API testing | *(e.g., Supertest, HTTPX, rest-assured)* |
| Test DB | *(e.g., Docker Postgres, SQLite, mongomemoryserver)* |

---

## Testing AI-Generated Code

AI coding agents change the testing calculus in specific, important ways. The following rules apply whenever a test was generated by an agent.

### The Core Problem: Confirmation Tests

AI agents are prone to writing tests that confirm the implementation they just wrote rather than independently verifying correct behavior. A test written by the same agent that wrote the code is not an independent check — it's a mirror.

**Signs of a confirmation test:**
- The test setup exactly mirrors the implementation's internal structure
- The test only covers the happy path the agent implemented
- Edge cases from the spec are missing
- The test would still pass if you removed the business logic and returned a hardcoded value

**How to catch them:**
- Read every agent-generated test against the spec's acceptance criteria — not against the implementation
- Ask: "If someone introduced a bug in this function, would this test catch it?"
- Consider running mutation testing on agent-generated test suites (Stryker, mutmut)

### Mandatory Manual Test Additions

For any agent-generated feature, a human must manually write or verify tests for:
- All error branches (what happens when inputs are invalid, external calls fail, etc.)
- Authorization boundary (can a user access data they shouldn't? Can an unauthenticated caller reach this?)
- The edge cases documented in the spec
- Concurrency or race conditions if the feature involves state mutations

### Running Agent-Generated Tests

Before trusting any agent-generated test:
1. Run it — confirm it passes
2. Intentionally break the implementation (e.g., comment out a key line)
3. Confirm the test now fails
4. Restore the implementation — confirm it passes again

A test that passes with a broken implementation is not a test. Delete it and write a real one.

### Coverage Caveat for AI-Generated Code

High coverage on AI-generated code is necessary but not sufficient. The agent can write 100% coverage that only tests the happy path it imagined. Coverage floors still apply (see above), but they are a floor — not proof of quality.

---

## Changelog

| Date | Change |
|------|--------|
| 2026-04-13 | Initial version created |
| 2026-04-14 | Added AI-Generated Code testing section |
