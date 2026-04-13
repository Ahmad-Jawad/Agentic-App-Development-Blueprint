# Blueprint Comparison Report
## Our Plan vs. 5 Industry Frameworks

> Methodology: Each blueprint is scored across 10 dimensions on a 1–10 scale.
> Scores are subjective and made from the perspective of a **small-to-medium product team** evaluating frameworks for use as a complete, actionable production plan.
> Weighted total out of 10.

---

## The Six Blueprints

| # | Blueprint | Origin | Year | Type |
|---|-----------|--------|------|------|
| **A** | **This Blueprint** | Custom (this project) | 2026 | Low-level production plan |
| **B** | The Twelve-Factor App | Heroku / Adam Wiggins | 2011 | SaaS architecture principles |
| **C** | Shape Up | Basecamp / Ryan Singer | 2018 | Product development methodology |
| **D** | Google SRE | Google | 2016 | Site reliability engineering |
| **E** | Microsoft SDL | Microsoft | 2004 | Security development lifecycle |
| **F** | DORA / Accelerate | Google Cloud / Forsgren, Humble, Kim | 2018 | DevOps performance metrics |

---

## Scoring Dimensions

Each dimension is scored 1–10 and carries a weight reflecting its importance to a practical, end-to-end production blueprint.

| # | Dimension | Weight | What it measures |
|---|-----------|--------|-----------------|
| 1 | **Scope & Completeness** | 15% | Does it cover the full dev lifecycle — setup, code, test, security, deploy, docs? |
| 2 | **Actionability** | 15% | Can you pick it up right now and execute it? Are there concrete steps, not just principles? |
| 3 | **Security Depth** | 10% | How seriously does it address security across layers? |
| 4 | **Testing Guidance** | 10% | Does it define a testing strategy with layers, coverage expectations, and tooling? |
| 5 | **Developer Workflow** | 10% | Does it define how code is written, committed, reviewed, and merged? |
| 6 | **Deployment & Operations** | 10% | How thorough is CI/CD, environment management, and rollback guidance? |
| 7 | **Solo / Small Team Fit** | 10% | Is it realistic to adopt without an enterprise team or dedicated SRE? |
| 8 | **Measurability** | 5% | Does it give you a way to know if you're succeeding? Metrics, SLOs, coverage gates? |
| 9 | **Adaptability** | 10% | Can it evolve with the project? Is it built to be a living document? |
| 10 | **Documentation Standards** | 5% | Does it define how docs are created, maintained, and reviewed? |

---

## Scores

### A — This Blueprint
*A low-level, opinionated, file-based production plan built as a living system of documents.*

| Dimension | Score | Notes |
|-----------|-------|-------|
| Scope & Completeness | **9** | Covers all phases: setup, architecture, workflow, testing, security, CI/CD, docs. Gaps: no SLO/error budget framework, no formal incident management playbook yet. |
| Actionability | **10** | Step-by-step checklists, concrete commands, file-per-concern structure. You can start using it today without interpretation. |
| Security Depth | **8** | Strong baseline: auth, input validation, HTTP headers, dependency scanning, secrets. Missing: formal threat modeling, fuzzing, penetration test process. |
| Testing Guidance | **9** | Three-tier pyramid, coverage floors by layer, regression rule, tooling reference table, integration test env rules. |
| Developer Workflow | **9** | Branching strategy, Conventional Commits, PR size limits, review standards, release and hotfix process. |
| Deployment & Operations | **8** | Environments, pipeline stages, deploy strategies, rollback procedure, smoke tests, IaC requirement. Missing: SLOs, error budgets, on-call rotation depth. |
| Solo / Small Team Fit | **10** | Explicitly designed for small teams and solo devs. All 12 non-negotiables are achievable without a dedicated team. |
| Measurability | **5** | Checklists and coverage floors exist but no formal delivery metrics (no DORA integration, no SLI/SLO framework). |
| Adaptability | **10** | Multi-file structure, per-file changelogs, ADR format, good-to-haves as opt-in. Built to evolve. |
| Documentation Standards | **10** | Full file dedicated to docs: README contract, CHANGELOG format, API doc standards, runbook, review process. |
| **Weighted Total** | **9.0 / 10** | |

---

### B — The Twelve-Factor App
*12 principles for building portable, scalable SaaS apps. Originally authored by Heroku founder Adam Wiggins in 2011. Now open-source.*

| Dimension | Score | Notes |
|-----------|-------|-------|
| Scope & Completeness | **5** | Covers config, dependencies, environments, processes, logs, and backing services well. Does not address testing, security, PR workflow, documentation, or architecture decisions. |
| Actionability | **7** | Each factor is concrete and testable. But it's a checklist of principles, not a step-by-step guide. You'd need to fill in a lot of execution detail yourself. |
| Security Depth | **3** | Config-in-env covers secrets exposure. No auth guidance, no injection prevention, no header policy, no dependency scanning. Security is treated as a side effect of good config, not as its own concern. |
| Testing Guidance | **2** | Testing is essentially absent. Factor XI (logs) and IV (backing services) have minor implications for testability but the framework doesn't prescribe testing at all. |
| Developer Workflow | **4** | Factor I (codebase) mandates one repo per app and version control. Build/release/run separation implies some workflow discipline. No commit conventions, no review process, no branching strategy. |
| Deployment & Operations | **8** | Strong on environment parity, disposability, statelessness, port binding, and log streams. These factors directly enable good CI/CD without defining a pipeline explicitly. |
| Solo / Small Team Fit | **9** | Very lightweight — 12 checklist items with no overhead. Easy to adopt incrementally. Zero process change required beyond technical compliance. |
| Measurability | **5** | Compliance with each factor is binary and checkable. No performance or delivery metrics. No definition of "done." |
| Adaptability | **7** | Recently open-sourced for community modernization. Historically static, but the new governance model should change that. |
| Documentation Standards | **1** | Not addressed at all. |
| **Weighted Total** | **5.4 / 10** | |

**Honest Assessment:** 12-Factor is a brilliant foundation for cloud-native architecture and holds up remarkably well 14 years later. But it's a compliance checklist for SaaS portability — not a production plan. It tells you *what your app must be*, not *how to build and ship it*. Treat it as a supplement to a full plan, not a replacement.

---

### C — Shape Up
*Product development methodology from Basecamp. Replaces sprints with 6-week cycles of Shaping, Betting, and Building. Free online book by Ryan Singer.*

| Dimension | Score | Notes |
|-----------|-------|-------|
| Scope & Completeness | **3** | Almost entirely focused on the product discovery and cycle management layer. Technical execution — how to set up a project, write and test code, deploy it — is left entirely to the team. |
| Actionability | **8** | Highly prescriptive at the planning/delivery layer. Pitch templates, betting tables, hill charts, six-week cycles — these are concrete and adoptable immediately. |
| Security Depth | **1** | Not mentioned. Security is assumed to be the team's responsibility and is outside the methodology's scope. |
| Testing Guidance | **3** | QA is mentioned as integrated throughout the build phase (TDD, automated testing, CI referenced), but the methodology provides zero guidance on how or what to test. |
| Developer Workflow | **5** | Grants full autonomy to the building team on technical implementation. No commit conventions, no review process defined. Strong on *scope management* but silent on *code management*. |
| Deployment & Operations | **2** | Work is expected to ship at the end of the six-week cycle. How it ships — pipeline, environments, rollback — is not Shape Up's concern. |
| Solo / Small Team Fit | **6** | Designed for teams of 1 designer + 1-2 developers. The Shaping + Betting phases are intended for senior product leaders, which creates overhead for solo developers who must fill both roles. |
| Measurability | **4** | Hill charts provide a visual sense of progress. No quantitative metrics for delivery performance or code quality. |
| Adaptability | **5** | Published as a book in 2019, incrementally updated on basecamp.com/shapeup. Strong philosophy, but the format is not designed to be a living system inside your own project. |
| Documentation Standards | **2** | Not addressed technically. Pitches and cycle writeups are the main artifacts, not code documentation. |
| **Weighted Total** | **4.25 / 10** | |

**Honest Assessment:** Shape Up is genuinely excellent at what it does — it solves the "we're always behind and never ship anything meaningful" problem at the product/planning layer. It's complementary to a technical blueprint, not competitive. If you adopt Shape Up, you still need something like this blueprint to govern the technical side of your cycles.

---

### D — Google SRE
*Site Reliability Engineering: How Google Runs Production Systems. A collection of essays and practices from Google's SRE teams. Free online at sre.google.*

| Dimension | Score | Notes |
|-----------|-------|-------|
| Scope & Completeness | **7** | Deeply covers the post-deployment operations layer: SLOs, error budgets, on-call, incident management, postmortems, monitoring, capacity planning. Almost nothing on pre-deployment: how to write, review, or test code. |
| Actionability | **6** | Rich in principles and case studies. The companion "SRE Workbook" adds more actionable guidance. But the gap between Google's scale and a typical team's reality is significant — heavy adaptation required. |
| Security Depth | **7** | The companion "Building Secure & Reliable Systems" addresses security deeply. The original SRE book covers it less thoroughly. Input sanitization, configuration validation, and launch checklists are addressed. |
| Testing Guidance | **6** | "Testing for Reliability" is a full chapter. Covers unit, integration, system, and chaos testing with good depth. Framed through the lens of reliability rather than development quality. |
| Developer Workflow | **3** | Not SRE's domain. The pre-production engineering workflow — branching, code review, commit standards — is out of scope. |
| Deployment & Operations | **10** | World-class. Error budgets, SLOs, rollout supervision, load testing at the deploy stage, monitoring, on-call design, incident management, postmortem culture. Nothing else comes close for ops depth. |
| Solo / Small Team Fit | **2** | Designed for Google-scale. The full SRE model requires dedicated SRE teams, complex monitoring infrastructure, and organizational buy-in. A small team can borrow individual practices but cannot "adopt SRE" wholesale. |
| Measurability | **10** | Measurement is the entire foundation. SLIs (what you measure), SLOs (your target), SLAs (your commitments), error budgets (acceptable failure), MTTR — the framework is built on quantified reliability. |
| Adaptability | **8** | Three published books, an online workbook, annual CRE content. The framework is actively maintained and updated. |
| Documentation Standards | **4** | Runbooks and postmortems are deeply addressed. Day-to-day code documentation and README standards are not. |
| **Weighted Total** | **6.25 / 10** | |

**Honest Assessment:** Google SRE is the gold standard for how to *run* a system — incidents, alerting, reliability engineering, capacity planning. It's the framework this blueprint most needs to *borrow from* to fill its measurability gap (SLOs, error budgets). For a small team, the practical first step is: define a health check endpoint, pick two SLOs (uptime + latency), and set an error budget. That's 5% of SRE but covers 80% of the value.

---

### E — Microsoft Security Development Lifecycle (SDL)
*A security assurance framework integrated into the development process. First formalized by Microsoft in 2004, now on its 10th iteration with 10 core security practices.*

| Dimension | Score | Notes |
|-----------|-------|-------|
| Scope & Completeness | **6** | Covers the full development lifecycle — but entirely through the security lens. Architecture, coding, testing, deployment, and operations are all addressed, but only as far as they touch security and privacy. |
| Actionability | **7** | 10 concrete practices, role-specific training requirements, specific tooling (SAST, fuzzers, credential scanners) named. Security gates per phase are defined. Not a step-by-step guide but a clear framework. |
| Security Depth | **10** | This is the gold standard. Threat modeling, secure design reviews, approved tool lists, language-specific secure coding standards, SAST/DAST/fuzzing, penetration testing, dependency governance, incident response — all mandatory. |
| Testing Guidance | **7** | Security testing is extensively covered: fuzzing, SAST, code review by a separate engineer, penetration testing before release. General software testing methodology (unit/integration pyramid) is not addressed. |
| Developer Workflow | **6** | Secure coding standards, mandatory non-author code review, automated pipeline security checks, and separation of duties are defined. No branching strategy or commit conventions. |
| Deployment & Operations | **5** | Release phase has defined security sign-off gates. Operational monitoring for security events is addressed. Full CI/CD pipeline design is not in scope. |
| Solo / Small Team Fit | **5** | Heavy — designed for Microsoft-scale enterprise software development. Threat modeling, dedicated security reviewers, formal training programs, and mandatory tool integration are challenging without organizational scale. The SDL explicitly supports gradual adoption, which improves this score. |
| Measurability | **7** | Vulnerability counts per phase, time-to-remediate, security gate pass/fail, and penetration test findings are measurable outcomes. No delivery performance metrics. |
| Adaptability | **8** | 20+ years of continuous updates. Actively maintained in response to new threats and platforms. The SDL is now integrated into DevSecOps and applies across cloud, IoT, AI, and firmware. |
| Documentation Standards | **3** | Security requirements documentation is addressed. General technical documentation (README, CHANGELOG, API docs) is not. |
| **Weighted Total** | **6.55 / 10** | |

**Honest Assessment:** The SDL is the single best source for deep security practice. Our blueprint's security file (`05-security.md`) borrows from SDL's philosophy but doesn't reach its depth — particularly on threat modeling (SDL mandates formal DFDs and threat categorization) and fuzzing. Any team shipping software that handles sensitive user data should read the SDL's threat modeling guidance and incorporate it. It's a direct upgrade candidate for this blueprint's security section.

---

### F — DORA / Accelerate
*The State of DevOps research program from Google Cloud. Identifies five key metrics and 24+ capabilities that predict high-performing software delivery. Based on surveys of 39,000+ engineers across 6+ years.*

| Dimension | Score | Notes |
|-----------|-------|-------|
| Scope & Completeness | **4** | Narrowly focused on measuring and improving delivery performance. Prescribes capabilities (trunk-based dev, CI/CD, continuous testing, loose coupling) but not how to implement them technically. |
| Actionability | **6** | The metrics are clear and immediately measurable. Improving them, however, requires significant interpretation — DORA tells you *what* to measure and *what good looks like*, not *how* to achieve it. |
| Security Depth | **3** | Supply chain security and "shift left" security practices are mentioned as capabilities in recent reports. Not deeply addressed as an execution framework. |
| Testing Guidance | **6** | Continuous testing is identified as a high-correlation capability. The research shows its impact but doesn't define a testing strategy. |
| Developer Workflow | **5** | Trunk-based development is consistently recommended over long-lived feature branches. Small batch sizes are emphasized. No commit conventions, review standards, or merge process defined. |
| Deployment & Operations | **9** | CI/CD automation, deployment frequency, recovery time, and change failure rate are the core of DORA. These map directly to deployment pipeline excellence. |
| Solo / Small Team Fit | **7** | The five metrics are measurable at any team size. The research findings about what makes teams high-performing are broadly applicable. The framework doesn't impose operational overhead. |
| Measurability | **10** | Measurement is DORA's entire contribution. Five validated, research-backed metrics that correlate with business outcomes. Elite benchmarks are published annually. |
| Adaptability | **9** | Annual State of DevOps reports. The framework has evolved from 4 to 5 metrics and actively incorporates new findings (AI impact, supply chain security, documentation quality). |
| Documentation Standards | **1** | Not addressed — with one notable exception: the 2024 State of DevOps Report found that teams with high-quality documentation were more than twice as likely to meet reliability targets. It doesn't define *how* to document. |
| **Weighted Total** | **6.05 / 10** | |

**Honest Assessment:** DORA is the scientific backbone of modern DevOps — the most credible, evidence-based framework in this comparison. Its contribution to this blueprint isn't as a blueprint to adopt wholesale but as a **measurement layer to add**. Specifically: track deployment frequency, lead time for changes, change failure rate, and MTTR from day one. These four numbers will tell you whether everything else in your plan is working.

---

## Comparative Scores

| Dimension | Weight | **This Blueprint** | 12-Factor | Shape Up | Google SRE | MS SDL | DORA |
|-----------|--------|-------------------|-----------|----------|------------|--------|------|
| Scope & Completeness | 15% | **9** | 5 | 3 | 7 | 6 | 4 |
| Actionability | 15% | **10** | 7 | 8 | 6 | 7 | 6 |
| Security Depth | 10% | 8 | 3 | 1 | 7 | **10** | 3 |
| Testing Guidance | 10% | **9** | 2 | 3 | 6 | 7 | 6 |
| Developer Workflow | 10% | **9** | 4 | 5 | 3 | 6 | 5 |
| Deployment & Operations | 10% | 8 | 8 | 2 | **10** | 5 | 9 |
| Solo / Small Team Fit | 10% | **10** | 9 | 6 | 2 | 5 | 7 |
| Measurability | 5% | 5 | 5 | 4 | **10** | 7 | **10** |
| Adaptability | 10% | **10** | 7 | 5 | 8 | 8 | 9 |
| Documentation Standards | 5% | **10** | 1 | 2 | 4 | 3 | 1 |
| **Weighted Total** | | **9.00** | 5.40 | 4.25 | 6.25 | 6.55 | 6.05 |
| **Rank** | | **#1** | #5 | #6 | #3 | #2 | #4 |

---

## Where Each Beats Everything Else

| Blueprint | Best-in-Class For |
|-----------|------------------|
| **This Blueprint** | Actionability, Solo/Small Team Fit, Developer Workflow, Adaptability, Documentation Standards |
| 12-Factor App | Stack agnosticism — truly applies to any language, any platform, any cloud |
| Shape Up | Product cycle discipline — defining and scoping work before building it |
| Google SRE | Production operations — monitoring, on-call, SLOs, incident management, error budgets |
| Microsoft SDL | Security depth — threat modeling, secure coding, SAST/DAST, fuzzing, pen testing |
| DORA / Accelerate | Measurability — the only framework with research-validated delivery performance metrics |

---

## Gaps in This Blueprint — What to Borrow

Based on this comparison, these are the highest-value additions from competing frameworks:

### Priority 1: DORA Metrics Integration
**From:** DORA / Accelerate
**Gap score:** 5/10 in Measurability
**Action:** Add a `09-metrics.md` file defining the 4 DORA metrics as a baseline measurement system. Track: Deployment Frequency, Lead Time for Changes, Change Failure Rate, and MTTR from the first deploy.

### Priority 2: Threat Modeling
**From:** Microsoft SDL
**Gap score:** 8/10 in Security — strong but missing formal threat modeling
**Action:** Add a Threat Modeling section to `05-security.md`: define Data Flow Diagrams (DFDs) as a design-phase requirement, categorize threats using STRIDE, and require threat model review before any feature that touches auth, payments, or PII.

### Priority 3: SLO / Error Budget Framework
**From:** Google SRE
**Gap score:** 8/10 in Deployment — strong but no reliability targets
**Action:** Add a lightweight SLO definition to `06-deployment.md`. Minimum: define one availability SLO (e.g., "99.5% of requests return a non-5xx response") and one latency SLO (e.g., "p95 response time < 500ms") before launch.

### Priority 4: Appetite-Based Scoping
**From:** Shape Up
**Gap score:** Not a scored gap, but a missing concept
**Action:** Borrow the "appetite" concept for `03-development-workflow.md`: before starting a feature, define how much time it's worth. This prevents scope creep without adding full Shape Up overhead.

### Priority 5: 12-Factor Technical Compliance Checklist
**From:** The Twelve-Factor App
**Gap:** Not a scored gap — these principles are implicit in our plan but not explicit
**Action:** Add a 12-Factor compliance checklist to `01-project-setup.md` or create `09-twelve-factor-checklist.md` so teams can explicitly verify cloud-portability posture.

---

## Overall Verdict

This blueprint scores highest in the overall comparison because it was **designed specifically to be a complete, actionable production plan** — which is exactly the evaluation criteria. The competing frameworks are either specialized (SDL for security, SRE for operations, DORA for measurement) or methodological (Shape Up for cycles) rather than comprehensive.

The honest acknowledgment is this: **this blueprint would be significantly stronger by borrowing the #1 strength from each competing framework.** A plan that integrates DORA metrics, SDL-style threat modeling, and a lightweight SRE reliability layer would be genuinely world-class — combining the practical completeness of this blueprint with the depth of the most specialized frameworks in each domain.

Those improvements are tracked above as Priority 1–5 and should be considered the next evolution of this plan.

---

## Changelog

| Date | Change |
|------|--------|
| 2026-04-14 | Initial comparison created. 5 frameworks researched and scored. |
