# 09 — Delivery Metrics (DORA)

> You cannot improve what you do not measure. These five metrics are the minimum measurement layer for any production application. They tell you whether your process is working — regardless of how it feels.

---

## Why These Metrics

DORA (DevOps Research and Assessment) research, based on surveys of 39,000+ engineering professionals across 6+ years, identified five metrics that consistently predict both software delivery performance and overall organizational outcomes. Teams that score well across these metrics are twice as likely to meet or exceed business goals.

Critically: speed and stability are not a tradeoff. Elite teams deploy more frequently *and* recover faster *and* have lower failure rates. If your team is choosing between speed and quality, the process needs fixing — not the goal.

---

## The Five Metrics

### 1. Deployment Frequency
**What it measures:** How often code is successfully deployed to production.

**Why it matters:** High deployment frequency is a leading indicator of small batch sizes, low risk per deploy, and fast user feedback loops.

| Level | Frequency |
|-------|-----------|
| Elite | Multiple times per day |
| High | Daily to weekly |
| Medium | Weekly to monthly |
| Low | Less than once per month |

**How to measure:** Count the number of successful production deployments per day/week. Your CI/CD platform tracks this automatically (GitHub Actions, Railway, Vercel, etc. all have deploy logs).

**How to improve:** Reduce batch size (smaller PRs, more frequent merges), invest in CI pipeline speed, automate more of the deploy process.

---

### 2. Lead Time for Changes
**What it measures:** The time from a code commit to that code running in production.

**Why it matters:** Short lead times mean fast feedback, rapid iteration, and low risk of long-lived divergence between what's deployed and what's being built.

| Level | Lead Time |
|-------|-----------|
| Elite | < 1 hour |
| High | 1 day to 1 week |
| Medium | 1 week to 1 month |
| Low | > 6 months |

**How to measure:** Time from `git commit` timestamp to deployment completion timestamp for the same commit SHA. Most CI/CD platforms report this per deployment.

**How to improve:** Keep PRs small, streamline review cycles, reduce manual pipeline steps, parallelize CI jobs, eliminate approval queues for low-risk changes.

---

### 3. Change Failure Rate
**What it measures:** The percentage of deployments that result in a degraded service or require a rollback, hotfix, or patch within a defined window (typically 1 hour post-deploy).

**Why it matters:** A low change failure rate means your testing and review process is catching problems before they reach users. A high rate means code is reaching production without adequate validation.

| Level | Failure Rate |
|-------|-------------|
| Elite | 0–5% |
| High | 5–10% |
| Medium | 10–15% |
| Low | 15–60%+ |

**How to measure:** Count deployments that triggered a rollback, hotfix, or incident within 1 hour. Divide by total deployments.

**How to improve:** Strengthen test coverage (especially integration tests), enforce the PR review checklist, use staging smoke tests, implement feature flags for risky changes, enforce the "break the test first" regression rule.

---

### 4. Failed Deployment Recovery Time (formerly MTTR)
**What it measures:** How long it takes to restore service after a production incident or failed deployment.

**Why it matters:** Incidents are inevitable. The measure of a mature system is not whether incidents happen — it's how quickly and predictably you recover.

| Level | Recovery Time |
|-------|--------------|
| Elite | < 1 hour |
| High | < 1 day |
| Medium | 1 day to 1 week |
| Low | > 1 week |

**How to measure:** Time from when a production incident is detected (alert fires or incident opened) to when service is fully restored. Tracked via your incident management system or deployment log.

**How to improve:** Define and practice the rollback procedure (see `06-deployment.md`), improve monitoring so incidents are detected faster, document common recovery steps in the runbook (see `07-documentation.md`), conduct postmortems that produce actionable improvements.

---

### 5. Reliability
**What it measures:** Whether the team is meeting the reliability targets they've defined (SLOs — see `06-deployment.md`).

**Why it matters:** The other four metrics measure delivery process performance. This metric measures whether the resulting system actually works for users. The 2024 DORA report found that teams with high-quality documentation were more than twice as likely to meet reliability targets — a direct link between `07-documentation.md` and this metric.

**How to measure:** Track your defined SLOs (availability, latency p95) over a rolling window. Are you within your error budget?

**How to improve:** Define clear SLOs, set up alerting before the error budget is exhausted, run postmortems when reliability degrades, address root causes rather than symptoms.

---

## Baseline Measurement Setup

### Step 1 — Define your baseline (Week 1)

Before you optimize, measure where you are. For each metric:

```
[ ] Record current deployment frequency (look at last 30 days of deploy logs)
[ ] Calculate average lead time for last 10 merged PRs
[ ] Review last 20 deployments: how many required a rollback or hotfix?
[ ] Check last 5 incidents: how long did each take to resolve?
[ ] Document current SLO compliance rate (if SLOs are defined)
```

### Step 2 — Set 90-day targets

| Metric | Current | 90-Day Target |
|--------|---------|--------------|
| Deployment Frequency | *(fill in)* | *(fill in)* |
| Lead Time | *(fill in)* | *(fill in)* |
| Change Failure Rate | *(fill in)* | *(fill in)* |
| Recovery Time | *(fill in)* | *(fill in)* |
| SLO Compliance | *(fill in)* | *(fill in)* |

### Step 3 — Review monthly

Once a month, calculate each metric for the prior 30 days. Note trends, not just snapshots. A metric improving by 10% each month is more valuable than hitting an elite number once.

---

## Interpreting the Metrics Together

The metrics are designed to be read as a system, not individually.

| Pattern | What it suggests |
|---------|-----------------|
| High deploy freq + high failure rate | Shipping fast but skipping validation. Invest in testing. |
| Low deploy freq + low failure rate | Being too cautious. Smaller batches would reduce risk while increasing speed. |
| Fast lead time + slow recovery | Code moves fast but incidents are hard to resolve. Invest in monitoring and runbooks. |
| High failure rate + slow recovery | Process is not catching problems, and response is slow. P1: improve test coverage and rollback automation. |
| Elite on all metrics | ✓ |

---

## Tracking Tools

| Tool | Notes |
|------|-------|
| **LinearB** | Engineering metrics dashboard purpose-built for DORA |
| **Sleuth** | DORA-specific deployment tracking, integrates with GitHub/GitLab |
| **Datadog DORA** | Integrated with Datadog pipelines and incident management |
| **GitHub Insights** | Basic deployment frequency and lead time visible in built-in analytics |
| **Manual tracking** | A simple spreadsheet with deploy timestamp, lead time, pass/fail, and incident duration is sufficient for small teams. Don't let tooling choice block you from measuring. |

---

## App-Specific Metrics Log

*(Fill in and update monthly)*

| Month | Deploy Freq | Avg Lead Time | Change Failure Rate | Avg Recovery Time | SLO Compliance |
|-------|------------|--------------|--------------------|--------------------|----------------|
| *(month)* | | | | | |

---

## Changelog

| Date | Change |
|------|--------|
| 2026-04-14 | Initial version created (gap fill from 09-blueprint-comparison.md Priority 1) |
