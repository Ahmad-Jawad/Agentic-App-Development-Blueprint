# 05 — Security

> Security is built in, not bolted on. Every item here is mandatory before any public-facing deploy.

---

## Principles

1. **Defense in depth.** No single control is relied upon — multiple layers are always in place.
2. **Least privilege.** Every service, role, and user account has only the permissions it needs and nothing more.
3. **Assume breach.** Design systems so that a compromised component cannot compromise everything else.
4. **Shift left.** Security is caught in development and code review — not discovered after launch.

---

## Authentication

- Authentication is never hand-rolled from scratch
- Use a proven solution: Auth0, Clerk, Supabase Auth, NextAuth, Passport.js, or equivalent
- Sessions are server-side or use short-lived, signed JWTs
- JWT secrets are at least 256 bits of entropy — generated, not typed
- Refresh tokens are rotated on use
- Implement rate limiting on all login/signup endpoints
- Account lockout or exponential backoff after failed attempts
- Password storage: bcrypt, argon2, or scrypt — never MD5, SHA1, or unsalted SHA256

---

## Authorization

- Authentication (who are you?) and authorization (what can you do?) are separate concerns
- Every API route is explicitly authorized — no "default allow"
- Role and permission checks happen on the server, always — never trust the client
- Resource ownership is always verified: a user cannot access or modify another user's resources by guessing an ID
- Privilege escalation paths are explicitly tested

---

## Input Validation & Sanitization

- All input is validated on the server, regardless of client-side validation
- Validation uses a schema library (Zod, Joi, Pydantic, Yup, class-validator)
- Reject early — invalid input returns 400/422 before reaching business logic
- Never pass raw user input into: SQL queries, shell commands, file paths, HTML templates
- File uploads: validate type by content (magic bytes), not file extension; enforce size limits

---

## Injection Prevention

- SQL: Use parameterized queries or an ORM — no string concatenation into queries
- NoSQL: Validate and sanitize filter objects before they reach the database
- HTML/XSS: Escape all output; use framework-provided templating that auto-escapes
- Command injection: Never construct shell commands from user input
- Path traversal: Validate and sanitize all file paths; resolve and check against allowed base directories

---

## HTTP Security Headers

These headers must be set on all HTTP responses in non-local environments:

| Header | Purpose |
|--------|---------|
| `Content-Security-Policy` | Restricts sources of scripts, styles, images |
| `X-Content-Type-Options: nosniff` | Prevents MIME sniffing |
| `X-Frame-Options: DENY` | Prevents clickjacking |
| `Referrer-Policy: strict-origin-when-cross-origin` | Controls referrer leakage |
| `Strict-Transport-Security` | Enforces HTTPS |
| `Permissions-Policy` | Restricts browser API access |

Use [securityheaders.com](https://securityheaders.com) to validate after deploy.

---

## CORS

- CORS is explicitly configured — never set `Access-Control-Allow-Origin: *` on authenticated endpoints
- Allowed origins are an explicit allowlist, not a wildcard
- Allowed methods and headers are the minimum required

---

## Secrets Management

- No secrets in code, comments, environment files committed to version control
- Secrets are stored in: platform env vars, AWS Secrets Manager, HashiCorp Vault, Doppler, or equivalent
- Separate secrets per environment — staging does not share secrets with production
- Rotate all secrets on any suspected exposure
- Audit who has access to production secrets — access follows least privilege

---

## Dependency Security

- Run a dependency vulnerability scan before first deploy: `npm audit`, `pip-audit`, `trivy`, Snyk, or equivalent
- Vulnerability scanning runs in CI on every push
- **Critical/High vulnerabilities block deployment** — no exceptions
- Medium vulnerabilities are tracked and have a resolution SLA
- Dependabot or Renovate is configured to surface outdated/vulnerable dependencies automatically

---

## Transport Security

- HTTPS is enforced in all non-local environments
- HTTP → HTTPS redirect is in place
- TLS 1.2 minimum; TLS 1.3 preferred
- Certificates auto-renew (Let's Encrypt, managed certificate services)

---

## Data Protection

- PII (names, emails, phone numbers, addresses) is identified and treated with care
- Sensitive data is encrypted at rest in the database
- Sensitive fields (SSN, card numbers, health data) are encrypted at the field level, not just the disk
- Data retention policies are defined — expired data is deleted, not just hidden
- Backups are encrypted

---

## API Security

- All endpoints require authentication unless explicitly public
- Rate limiting is applied to all public and authenticated endpoints
- API keys/tokens are never logged
- Pagination limits prevent mass data extraction (enforce a max page size)
- Error responses do not leak stack traces, internal paths, or schema details

---

## Logging & Monitoring for Security

- All authentication events are logged: login, logout, failed attempts, password reset
- Privilege escalation events are logged
- Logs do not contain passwords, tokens, or raw PII
- Anomalous patterns (mass login failures, unusual data access) trigger alerts

---

## Pre-Launch Security Checklist

```
[ ] Dependency vulnerability scan: 0 Critical, 0 High
[ ] All HTTP security headers configured
[ ] CORS allowlist configured
[ ] Rate limiting on auth endpoints
[ ] Input validation on all endpoints
[ ] No raw SQL string concatenation
[ ] No secrets in codebase or git history
[ ] HTTPS enforced
[ ] Error responses do not leak internals
[ ] Authorization tested: user cannot access other users' data
[ ] Auth tokens/JWTs expire and rotate correctly
[ ] Threat model completed for all sensitive data flows
[ ] AI-generated security-relevant code reviewed by human (not approved by another agent)
```

---

## Threat Modeling

Threat modeling is a structured analysis of what can go wrong — done at design time, before code is written, for any feature that touches sensitive data, auth, payments, or external integrations.

### When to Threat Model

| Trigger | Required? |
|---------|-----------|
| New auth or authorization flow | Yes |
| Any feature handling PII, payments, or health data | Yes |
| New external API integration | Yes |
| New file upload or user-supplied input path | Yes |
| Significant architectural change | Yes |
| Standard CRUD feature with no external surface | No (but review data access patterns) |

### STRIDE Framework

For each sensitive data flow, evaluate threats across six categories:

| Letter | Threat | Question to ask |
|--------|--------|----------------|
| **S** | Spoofing | Can an attacker impersonate a legitimate user or service? |
| **T** | Tampering | Can data be modified in transit or at rest without detection? |
| **R** | Repudiation | Can a user deny having performed an action we need to prove? |
| **I** | Information Disclosure | Can an attacker read data they shouldn't have access to? |
| **D** | Denial of Service | Can an attacker prevent legitimate users from using the system? |
| **E** | Elevation of Privilege | Can a low-privilege user gain higher privileges? |

### Process (Lightweight Version for Small Teams)

**Step 1: Draw the data flow**
Create a simple diagram showing:
- Entry points (browser, API, webhooks, jobs)
- Data stores (databases, caches, file storage)
- External services
- Trust boundaries (where data crosses from untrusted to trusted context)

Can be done in plain text or ASCII — doesn't need to be a formal DFD.

**Step 2: Enumerate threats using STRIDE**
For each trust boundary crossing and each data store, ask all six STRIDE questions. Write down the threats you find — even ones you think are unlikely.

**Step 3: Rate and prioritize**
For each threat: Is a mitigation already in place? If not, how likely and how severe is it? Prioritize the ones with no mitigation and high impact.

**Step 4: Define mitigations**
For every unmitigated threat in the "build" list: what specifically will you do to address it? Add to the spec or create a tracked issue.

**Step 5: Review and record**
The threat model is a living document stored in `specs/security/threat-model-[feature].md`. It is updated when the design changes. It is linked in the PR for the feature.

### Threat Model File Template

```markdown
# Threat Model: [Feature Name]
**Date:** YYYY-MM-DD
**Reviewer:** [name]
**Status:** Draft | Reviewed | Mitigated

## Data Flow Summary
[Simple description or ASCII diagram of the data flow]

## Trust Boundaries
- [e.g., "User browser → API: unauthenticated entry point"]
- [e.g., "API → Database: internal, but SQL injection risk"]

## Threats Found

| ID | STRIDE | Threat Description | Likelihood | Impact | Mitigation |
|----|--------|-------------------|------------|--------|------------|
| T1 | S | User can forge session token by guessing weak secret | Low | Critical | JWT secret is 256-bit random; rotated on suspected exposure |
| T2 | E | Authenticated user can access other users' records via IDOR | Medium | High | Resource ownership check on every query; tested in integration tests |

## Out of Scope
[What was explicitly not modeled and why]
```

---

## AI-Generated Code: Security Risks

AI coding agents introduce specific security failure modes that do not appear in hand-written code. Reviewers must actively look for these.

### Known Patterns to Watch For

**1. Plausible-but-insecure implementations**
An agent may implement JWT validation, password hashing, or CSRF protection in a way that looks correct on first read but contains a subtle flaw (e.g., not verifying the `alg` header, using a weak bcrypt work factor, or checking the wrong property). Security-relevant code must be reviewed against a trusted reference, not just read for clarity.

**2. Missing authorization checks**
Agents generate routes and controllers that work correctly for the happy path but often omit the authorization check that confirms the requesting user is allowed to access the requested resource. Check every data-access point in agent-generated handlers.

**3. Over-permissive CORS / headers**
Agents default to permissive configurations that "make the tests pass." Check that CORS, CSP, and cookie flags are not left at development defaults.

**4. Dependency hallucination**
Agents sometimes suggest packages that don't exist or confuse a package name with a different (potentially malicious) one. Verify every suggested package name exactly before installing.

**5. Secrets in generated examples**
Agents may include example API keys, passwords, or tokens in generated code, comments, or test fixtures. Run a credential scanner (`truffleHog`, `gitleaks`) before committing any agent-generated output.

**6. Verbose error responses**
Agent-generated error handlers often return stack traces, internal paths, or query details in API responses. Verify that all error responses return only safe, user-facing messages in production.

### Rule

Any agent-generated code that touches the following areas must be reviewed by a human with security context — not approved via another AI review:
- Authentication and session management
- Authorization and access control
- Cryptography and token handling
- SQL queries and ORM calls with user-supplied parameters
- File upload and path handling
- External API integrations that handle credentials

---

## Changelog

| Date | Change |
|------|--------|
| 2026-04-13 | Initial version created |
| 2026-04-14 | Added Threat Modeling section (STRIDE, lightweight process, template); Added AI-Generated Code Security Risks section; Updated pre-launch checklist |
