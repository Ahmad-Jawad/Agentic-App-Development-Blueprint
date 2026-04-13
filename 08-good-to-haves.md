# 08 — Good to Haves

> Pick what fits your project. None of these are mandatory — but each has a clear payoff.
> Mark items as `[ ]` pending, `[x]` included, or `[-]` excluded with a reason.

---

## Observability & Monitoring

### Error Tracking
**What it is:** Automatic capture, grouping, and alerting on runtime errors.
**Tools:** Sentry, Rollbar, Bugsnag
**Payoff:** You know about errors before your users report them.
**Add when:** Any app going to production with real users.
- [ ] Error tracking configured

### Uptime Monitoring
**What it is:** External pings that alert when your app goes down.
**Tools:** Better Uptime, Cronitor, UptimeRobot, Checkly
**Payoff:** You know your app is down within minutes, not hours.
**Add when:** Always for production apps.
- [ ] Uptime monitoring configured

### Application Performance Monitoring (APM)
**What it is:** Distributed tracing, slow query detection, performance baselines.
**Tools:** Datadog, New Relic, Honeycomb, OpenTelemetry + Grafana Tempo
**Payoff:** You can find exactly where slowness lives — DB query, external API, or your code.
**Add when:** Apps with non-trivial traffic or performance SLAs.
- [ ] APM configured

### Structured Log Aggregation
**What it is:** A centralized place to search, filter, and alert on logs.
**Tools:** Datadog Logs, Grafana Loki, AWS CloudWatch, Papertrail
**Payoff:** Debugging production issues without SSHing into servers.
**Add when:** Any multi-instance or containerized deployment.
- [ ] Log aggregation configured

---

## Developer Experience

### Feature Flags
**What it is:** Toggle features on/off at runtime without a deployment.
**Tools:** LaunchDarkly, Unleash, Flagsmith, GrowthBook, environment-variable-based homebrew
**Payoff:** Ship incomplete features safely behind a flag; instant rollback of a feature without a deploy.
**Add when:** Teams shipping frequently, or any feature with risk.
- [ ] Feature flag system in place

### Local Development with Docker Compose
**What it is:** One command stands up all services (DB, cache, queues) locally.
**Payoff:** Eliminates "it works on my machine" and onboards new developers in minutes.
**Add when:** Any app with more than one backing service.
- [ ] `docker-compose.yml` for local dev

### Seed Data Scripts
**What it is:** Reproducible scripts that populate the DB with realistic test data.
**Payoff:** Every developer can work against consistent, realistic data. No more "can you send me a DB dump?"
**Add when:** Any app with a database.
- [ ] Seed scripts exist and are documented

### Database GUI Config (`.devcontainer` or shared config)
**What it is:** Shared config for a DB GUI tool (TablePlus, DBeaver, pgAdmin) so anyone can connect in one click.
**Add when:** Teams with multiple developers.
- [ ] Shared DB connection config committed

---

## Testing Enhancements

### Visual Regression Testing
**What it is:** Automated screenshot comparison to catch unintended UI changes.
**Tools:** Percy, Chromatic, Playwright screenshots
**Add when:** Design-heavy apps where visual consistency matters.
- [ ] Visual regression tests configured

### Load / Performance Testing
**What it is:** Simulate high-traffic conditions to find breaking points before they find you.
**Tools:** k6, Locust, Artillery, JMeter
**Add when:** Before any anticipated traffic spike; before launch for any public app.
- [ ] Load tests defined and baselined

### Contract Testing
**What it is:** Verify that API consumers and providers agree on the contract — independently.
**Tools:** Pact
**Add when:** Microservices or separate frontend/backend teams.
- [ ] Contract tests in place

### Mutation Testing
**What it is:** Deliberately introduces small bugs to verify your tests would catch them.
**Tools:** Stryker (JS/TS), mutmut (Python), PITest (Java)
**Add when:** High-stakes logic where test quality matters more than coverage numbers.
- [ ] Mutation testing configured

---

## Performance

### CDN for Static Assets
**What it is:** Serve images, JS, CSS from an edge network close to the user.
**Tools:** Cloudflare, CloudFront, Fastly, Vercel Edge
**Payoff:** Dramatically faster load times globally.
**Add when:** Any public-facing web app.
- [ ] CDN configured

### Image Optimization Pipeline
**What it is:** Automatic compression, format conversion (WebP/AVIF), and responsive sizing.
**Tools:** Cloudinary, Imgix, sharp, Next.js Image, Bunny.net
**Add when:** Any app with user-uploaded images or image-heavy content.
- [ ] Image optimization in place

### Caching Strategy
**What it is:** Cache expensive DB queries or API calls in memory or a dedicated cache layer.
**Tools:** Redis, Memcached, in-memory LRU cache
**Add when:** Any endpoint with repeated expensive operations or high traffic.
- [ ] Caching strategy documented and implemented

### Database Query Analysis
**What it is:** Regular review of slow queries; ensure indexes exist where needed.
**Tools:** `EXPLAIN ANALYZE` (Postgres), slow query log, pg_stat_statements
**Add when:** Before launch; revisit when traffic grows.
- [ ] Slow query audit completed pre-launch

---

## Accessibility

### Automated Accessibility Audits
**What it is:** Catch ~30–40% of accessibility violations automatically in CI.
**Tools:** axe-core, Playwright accessibility checks, Lighthouse CI
**Add when:** Any public-facing web app.
- [ ] Automated a11y audit in CI

### Manual Accessibility Review
**What it is:** Test with a screen reader (NVDA, VoiceOver, JAWS) and keyboard-only navigation.
**Add when:** Any app that must meet WCAG 2.1 AA or legal accessibility requirements.
- [ ] Manual a11y review completed

---

## Internationalization (i18n)

### i18n Infrastructure
**What it is:** Externalize all user-facing strings so the app can be translated.
**Tools:** i18next, react-intl, FormatJS, GNU gettext
**Payoff:** Adding a new language is a translation task, not an engineering task.
**Add when:** Any app with multi-region users or planned expansion.
- [ ] i18n infrastructure in place

### Locale-Aware Formatting
**What it is:** Dates, numbers, currencies, and units formatted per the user's locale.
**Add when:** Any app with i18n infrastructure.
- [ ] Locale-aware formatting implemented

---

## Infrastructure & Operations

### Secrets Rotation Automation
**What it is:** Automated credential rotation on a schedule.
**Add when:** Apps handling sensitive data; compliance requirements.
- [ ] Secret rotation schedule defined

### Database Backup Verification
**What it is:** Periodically restore a backup to a test environment to confirm it actually works.
**Add when:** Any production database. A backup you've never restored is a backup you've never tested.
- [ ] Backup restore drill scheduled

### Staging Data Anonymization
**What it is:** Script that copies production data to staging with PII replaced by fake data.
**Tools:** Faker, custom anonymization scripts
**Add when:** Any app handling real user data where devs need production-like data.
- [ ] Staging anonymization script exists

### On-Call Rotation
**What it is:** Formal schedule for who is responsible for production incidents.
**Tools:** PagerDuty, OpsGenie, Rootly
**Add when:** Any production system with uptime expectations.
- [ ] On-call rotation and escalation policy defined

---

## Security Enhancements

### Static Application Security Testing (SAST)
**What it is:** Automated code scanning for security vulnerabilities.
**Tools:** CodeQL (free via GitHub), Semgrep, SonarQube
**Add when:** Any app handling sensitive data; good practice for all apps.
- [ ] SAST scanning in CI

### Security Headers Validation in CI
**What it is:** Automated check that required HTTP security headers are present post-deploy.
**Tools:** `securityheaders.com` API, custom Playwright check
**Add when:** Any public-facing web app.
- [ ] Header validation in post-deploy checks

### Penetration Testing
**What it is:** Professional third-party security assessment.
**Add when:** Before launch for any app handling payments, health data, or large user bases.
- [ ] Pen test scheduled

---

## Product & Analytics

### Analytics
**What it is:** Track how users actually use the product.
**Tools:** PostHog (privacy-first), Plausible, Mixpanel, Amplitude
**Add when:** Any product where usage data informs decisions.
- [ ] Analytics configured

### A/B Testing Infrastructure
**What it is:** Serve different experiences to different user segments; measure outcomes.
**Tools:** PostHog Feature Flags, GrowthBook, LaunchDarkly Experiments
**Add when:** Teams actively optimizing conversion, retention, or UX.
- [ ] A/B testing infrastructure in place

---

## Changelog

| Date | Change | Decided by |
|------|--------|------------|
| 2026-04-13 | Initial list created | — |
