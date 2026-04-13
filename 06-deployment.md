# 06 — Deployment

> No manual deploys to staging or production. Every release runs through the pipeline.

---

## Environments

| Environment | Purpose | Who deploys | How |
|-------------|---------|-------------|-----|
| `local` | Development and testing | Developer | Manual |
| `staging` | Pre-release validation | CI/CD (on merge to `main`) | Automated |
| `production` | Live app | CI/CD (on tagged release) | Automated |

**Rules:**
- Staging mirrors production as closely as possible (same infra, same config shape, realistic data)
- Production deploys require a passing staging validation
- No direct SSH or console access is used to make changes to production servers
- Infrastructure changes follow the same review process as code changes

---

## CI/CD Pipeline Definition

### Trigger Rules

| Trigger | Pipeline Stage |
|---------|---------------|
| Any push / PR opened | `validate` |
| Merge to `main` | `validate` → `deploy:staging` |
| Git tag `v*.*.*` | `validate` → `deploy:staging` → `deploy:production` |

---

### Stage: `validate`

Runs on every push and every PR. **Must pass before merge is allowed.**

```
Steps:
1. Install dependencies (restore cache if available)
2. Run linter
3. Run formatter check
4. Run type checks (if typed language)
5. Run unit tests + coverage
6. Run integration tests
7. Run dependency vulnerability scan
8. Build the application (confirms no build errors)
```

**Gate:** Any failure blocks the merge.

---

### Stage: `deploy:staging`

Runs automatically on merge to `main`.

```
Steps:
1. Build production artifact / Docker image
2. Tag artifact with git SHA
3. Push to artifact registry
4. Deploy to staging environment
5. Run database migrations (staging)
6. Run smoke tests against staging
7. Notify team of staging deployment (Slack, email, or equivalent)
```

**Gate:** Smoke test failure triggers a rollback.

---

### Stage: `deploy:production`

Runs on Git tag `v*.*.*`. Requires staging deploy to have completed successfully.

```
Steps:
1. Pull the exact same artifact deployed to staging (same SHA)
2. Deploy to production environment
3. Run database migrations (production) — with a backup taken first
4. Run smoke tests against production
5. Update deployment log / release notes
6. Notify team of production deployment
```

**Gate:** Smoke test failure triggers immediate rollback.

---

## Deployment Strategy

Choose one. Document the decision in `02-architecture.md` ADR.

### Option A: Rolling Deploy *(default for most apps)*
- New instances come up before old ones come down
- Zero downtime; slightly more complex for DB migrations
- Migrations must be backward-compatible with the previous version of the app

### Option B: Blue/Green Deploy
- Two identical production environments; traffic switches atomically
- Zero downtime; requires double the infrastructure during the switch
- Easy to roll back: flip traffic back to the previous environment

### Option C: Canary Deploy
- New version gets a small percentage of traffic initially
- Metrics are monitored; traffic shifts gradually
- Best for high-risk changes on high-traffic systems

---

## Database Migrations

- Migrations are versioned, sequential files — never edited after they run
- Migrations run as part of the deployment pipeline — not manually
- Before any migration runs in production: a database backup is taken
- Migrations must be backward-compatible when using rolling deploys:
  - Deploy code that handles both old and new schema
  - Run migration
  - Remove old code in a subsequent deploy
- Rollback migrations exist for every schema change

---

## Rollback Procedure

**Triggered by:** Failed smoke test, post-deploy error spike, on-call alert

```
1. Identify the last known good deployment (by artifact tag / git SHA)
2. Re-deploy the last good artifact — do not redeploy from source
3. If a migration ran: assess whether a data rollback is safe
   - If safe: run the rollback migration
   - If not safe: address at application layer, do not roll back data
4. Post an incident summary (see Incident section below)
5. Fix forward — do not merge a broken state to main
```

**Target rollback time:** < 10 minutes from decision to traffic restored.

---

## Smoke Tests

Smoke tests run automatically post-deploy against the live environment.

**Minimum smoke test coverage:**
- App responds to health check endpoint (`/health` or `/api/health`)
- Main application page loads (HTTP 200)
- Authentication endpoint responds
- At least one critical API endpoint responds correctly
- Database connectivity is confirmed via health check

**Health check endpoint contract:**
```json
GET /health
200 OK
{
  "status": "ok",
  "version": "1.2.3",
  "timestamp": "2026-04-13T10:00:00Z"
}
```

---

## Infrastructure as Code

- All infrastructure is defined in code (Terraform, Pulumi, CDK, CloudFormation, or equivalent)
- Infrastructure code is version-controlled in the same or a linked repository
- No infrastructure is created or modified manually through cloud consoles
- Infrastructure changes go through the same PR + review process as application code

---

## Service Level Objectives (SLOs) and Error Budgets

Define reliability targets before launch. Without them, "the app is slow" and "the app is down" have no shared meaning and no basis for prioritization.

### Definitions

| Term | Definition |
|------|-----------|
| **SLI** (Service Level Indicator) | A metric you measure: e.g., the ratio of successful requests to total requests |
| **SLO** (Service Level Objective) | Your internal reliability target: e.g., "99.5% of requests succeed over a 30-day window" |
| **Error Budget** | The amount of unreliability you can "spend" before you breach the SLO: e.g., 0.5% of requests = ~216 minutes of total downtime per month |
| **SLA** | A contractual commitment to users or customers — only relevant once you've defined and tracked SLOs |

### Minimum SLOs — Define Before First Production Deploy

Every app must define at minimum two SLOs before going live. Add these to `06-deployment.md` under an "App-Specific SLOs" section when they are set.

**Availability SLO (required):**
```
99.X% of requests to [critical endpoints] return a non-5xx HTTP status
measured over a rolling 30-day window
```

Starting point for most apps:
- 99.5% = ~3.6 hours/month acceptable downtime
- 99.9% = ~43 minutes/month acceptable downtime
- 99.99% = ~4 minutes/month — only appropriate with significant reliability investment

**Latency SLO (required):**
```
p95 response time for [critical endpoints] is under Xms
measured over a rolling 7-day window
```

Starting point: 500ms p95 for API endpoints. Tighten as you learn from real traffic.

### Error Budget Policy

The error budget is what makes SLOs useful. Without a policy, an SLO is just a number.

**When the error budget is healthy (> 50% remaining):**
- Normal release cadence
- New features and experiments are allowed

**When the error budget is low (< 25% remaining):**
- Releases are slowed — only critical fixes ship
- The team actively works on reliability improvements

**When the error budget is exhausted (0% remaining):**
- Feature releases stop until the budget resets or reliability work recovers the deficit
- A postmortem is conducted on what consumed the budget

This policy transforms "we should improve reliability" from a vague aspiration into a concrete trigger.

### Tracking SLOs

At minimum: set up an alert that fires when the error rate for a rolling 1-hour window exceeds 10× the monthly SLO budget rate. This gives early warning before the budget is exhausted.

Tools: Datadog SLOs, Grafana SLO panels, Google Cloud Monitoring SLOs, or a simple Prometheus query + alert.

### App-Specific SLOs

*(Fill in before launch)*

| SLO | Target | Window | Measurement Method |
|-----|--------|--------|--------------------|
| Availability | *(e.g., 99.5%)* | 30-day rolling | *(e.g., Datadog synthetic monitor)* |
| Latency p95 | *(e.g., < 500ms)* | 7-day rolling | *(e.g., p95 of /api/* response times)* |

---

## Deployment Checklist

```
[ ] CI pipeline passes (all stages green)
[ ] Staging deployment completed and smoke tests pass
[ ] Database backup taken before production migration
[ ] Migrations tested on staging with production-like data
[ ] SLOs defined and monitoring configured
[ ] Release notes / CHANGELOG prepared
[ ] On-call person aware of deploy window
[ ] Rollback procedure reviewed
[ ] Post-deploy smoke tests pass
[ ] Deployment logged
```

---

## Changelog

| Date | Change |
|------|--------|
| 2026-04-13 | Initial version created |
| 2026-04-14 | Added SLOs and Error Budgets section; updated deployment checklist |
