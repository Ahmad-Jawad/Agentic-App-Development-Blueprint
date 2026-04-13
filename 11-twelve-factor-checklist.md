# 11 — Twelve-Factor App Compliance

> A compliance checklist for cloud-portability posture. Run this before any public deployment. Based on the Twelve-Factor App methodology (12factor.net), originally authored by Heroku and now maintained as an open-source standard.

---

## Purpose

The Twelve-Factor App is not a development process — it's a technical compliance benchmark. An app that satisfies these factors can be deployed to any cloud platform, scaled horizontally without architectural changes, and onboarded by a new developer without a tribal knowledge transfer.

Treat this as a pre-deploy checklist: work through it once at project setup and re-run it before any major release.

---

## The Twelve Factors

### Factor I — Codebase
*One codebase tracked in revision control, many deploys.*

```
[ ] All application code lives in a single Git repository
[ ] Multiple environments (local, staging, production) are all deployed from the same codebase
[ ] Environment-specific differences are handled via config — not by separate codebases or branches
[ ] Shared logic between apps is extracted into libraries (packages), not copy-pasted codebases
```

**Common violation:** Maintaining a `staging` branch with different code than `main`. Fix: all environment differences live in config, not code.

---

### Factor II — Dependencies
*Explicitly declare and isolate all dependencies.*

```
[ ] All dependencies are declared in a manifest (package.json, requirements.txt, Gemfile, go.mod)
[ ] No dependency is assumed to exist system-wide — all are declared and installed per project
[ ] A lockfile is committed alongside the manifest (package-lock.json, Pipfile.lock, yarn.lock)
[ ] The app can be set up on a clean machine using only the repo and declared dependencies
[ ] No implicit system tools are called without fallback (e.g., curl, ImageMagick)
```

---

### Factor III — Config
*Store config in the environment.*

```
[ ] All config that varies between deploys is stored in environment variables (not in code or config files committed to the repo)
[ ] No credentials, API keys, or environment-specific URLs are hardcoded
[ ] .env files are gitignored; .env.example exists and is current
[ ] Config is validated at startup — missing vars cause a clear, loud failure
[ ] Config can be changed between deploys without changing any code
```

**Test:** Could this codebase be open-sourced right now without exposing any credentials or secrets? If not, Factor III is violated.

---

### Factor IV — Backing Services
*Treat backing services as attached resources.*

```
[ ] Databases, caches, queues, email services, and external APIs are accessed via URL/credentials stored in config
[ ] The app treats local and third-party backing services identically (a local Postgres and a managed RDS are interchangeable via config alone)
[ ] Swapping one backing service for another requires only a config change — no code change
[ ] No backing service URL is hardcoded
```

---

### Factor V — Build, Release, Run
*Strictly separate build and run stages.*

```
[ ] Build stage: source code is compiled/bundled into an artifact (Docker image, compiled binary, etc.)
[ ] Release stage: build artifact is combined with deployment config to produce a specific, immutable release
[ ] Run stage: the release is executed in the target environment
[ ] No code changes are made at runtime — all code is fixed at build time
[ ] Every release is identifiable (tagged with git SHA, version number, or timestamp)
[ ] Old releases can be deployed without rebuilding (rollback uses a previous release artifact)
```

---

### Factor VI — Processes
*Execute the app as one or more stateless processes.*

```
[ ] No in-memory session state that must persist between requests (sessions stored in Redis, DB, or JWT)
[ ] No local filesystem state that must persist between requests (files stored in object storage: S3, GCS, etc.)
[ ] The app can be restarted at any time without data loss
[ ] Multiple instances of the app can run simultaneously without conflict ("sticky sessions" are not required)
```

**Common violation:** Storing uploaded files on the local filesystem of the server. Fix: write to S3 or equivalent on every upload.

---

### Factor VII — Port Binding
*Export services via port binding.*

```
[ ] The app is self-contained and exposes its HTTP service by binding to a port
[ ] No dependency on a runtime-injected web server (no Tomcat container, no Apache module)
[ ] The app can be started with a single command that binds to a port: `node server.js`, `uvicorn main:app`, etc.
[ ] The port is configurable via environment variable (typically PORT)
```

---

### Factor VIII — Concurrency
*Scale out via the process model.*

```
[ ] Work can be divided across multiple processes of the same type (web, worker, scheduler)
[ ] Scaling is achieved by running more processes — not by making a single process larger
[ ] Long-running tasks (email, image processing, data exports) are handled by background workers, not web request handlers
[ ] The app does not assume it is the only instance running
```

---

### Factor IX — Disposability
*Maximize robustness with fast startup and graceful shutdown.*

```
[ ] App starts up in under 10 seconds (under 3 seconds is elite)
[ ] App handles SIGTERM gracefully: finishes in-flight requests, then shuts down cleanly
[ ] No work is lost when a process is killed unexpectedly (idempotent jobs, transactional operations)
[ ] Crash-only design: the app can be restarted safely at any time
```

---

### Factor X — Dev/Prod Parity
*Keep development, staging, and production as similar as possible.*

```
[ ] The same backing services (Postgres, Redis, etc.) are used locally as in production — not SQLite in dev and Postgres in prod
[ ] Docker Compose (or equivalent) is used locally to run the full service stack
[ ] The gap between a code change and its production deploy is hours, not weeks
[ ] The same engineers who write code are involved in deploying and operating it
```

**Common violation:** Using SQLite locally because it's easier to set up, then hitting Postgres-specific bugs in staging. Fix: use Docker Compose to run the same DB locally.

---

### Factor XI — Logs
*Treat logs as event streams.*

```
[ ] The app writes logs to stdout — it does not manage log files itself
[ ] Log routing (to files, log aggregators, monitoring systems) is handled by the execution environment, not the app
[ ] Logs are structured (JSON preferred) for machine parseability
[ ] Logs use consistent severity levels (DEBUG, INFO, WARN, ERROR)
[ ] No PII, tokens, or secrets appear in logs
```

---

### Factor XII — Admin Processes
*Run admin/management tasks as one-off processes.*

```
[ ] Database migrations are run as one-off commands, not embedded in app startup
[ ] Data fix scripts, backfills, and one-off tasks are run as commands from the same codebase
[ ] Admin commands use the same config/environment as the running app
[ ] Admin scripts are committed to the repository — not stored in Slack or someone's local machine
```

---

## Compliance Summary

Run this after completing the factor-by-factor checklist:

```
[ ] Factor I   — Codebase: Single repo, config-based env differences
[ ] Factor II  — Dependencies: Fully declared, lockfile committed
[ ] Factor III — Config: All config in env vars, validated at startup
[ ] Factor IV  — Backing Services: Accessed via config, swappable
[ ] Factor V   — Build/Release/Run: Strict stage separation, immutable releases
[ ] Factor VI  — Processes: Stateless, no local filesystem persistence
[ ] Factor VII — Port Binding: Self-contained HTTP service
[ ] Factor VIII— Concurrency: Horizontally scalable process model
[ ] Factor IX  — Disposability: Fast startup, graceful shutdown
[ ] Factor X   — Dev/Prod Parity: Same services, short deploy gap
[ ] Factor XI  — Logs: Stdout, structured, no secrets
[ ] Factor XII — Admin Processes: One-off commands, in-repo
```

**Target:** All 12 checked before first production deploy. Any unchecked factor is a tracked issue.

---

## Common Violations by Stack

| Stack | Most Common Factor Violations |
|-------|-------------------------------|
| Node.js / Next.js | VI (local file uploads), X (SQLite in dev), XI (console.log in prod) |
| Python / Django | III (settings.py with hardcoded values), VI (media files on disk), XII (manage.py not wired to CI) |
| Rails | VI (ActiveStorage local disk), X (sqlite3 in development), III (credentials.yml.enc complexity) |
| Docker-based | V (code modified in running container), IX (slow startup from heavy init scripts) |

---

## Changelog

| Date | Change |
|------|--------|
| 2026-04-14 | Initial version created (gap fill from 09-blueprint-comparison.md Priority 5) |
