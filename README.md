# App Development Production Plan
> A living blueprint for building any application — low-level, structural, and procedural.

---

## Purpose

This plan serves as the **canonical reference** for every app project. It defines what is non-negotiable, what is optional, and how each phase of development is executed. It is designed to grow over time — files are edited individually so no section pollutes another.

---

## File Index

| File | Purpose | Status |
|------|---------|--------|
| `00-non-negotiables.md` | Core requirements always in scope — now includes AI dev standards (#13) | ✅ Active |
| `01-project-setup.md` | Initializing a project from zero — now includes Phase 1.5: AI Agent Config | ✅ Active |
| `02-architecture.md` | Structural decisions, ADRs, Spec-Driven Development workflow | ✅ Active |
| `03-development-workflow.md` | Branching, commits, PR process, Appetite Scoping, AI Coding Workflow | ✅ Active |
| `04-testing-strategy.md` | Testing layers, coverage rules, AI-generated code testing | ✅ Active |
| `05-security.md` | Security at every layer — now includes Threat Modeling (STRIDE) + AI risks | ✅ Active |
| `06-deployment.md` | CI/CD pipeline, environments, rollback — now includes SLOs + Error Budgets | ✅ Active |
| `07-documentation.md` | Documentation standards — now includes AGENTS.md and Spec Files | ✅ Active |
| `08-good-to-haves.md` | Optional enhancements — pick and choose | ✅ Active |
| `09-blueprint-comparison.md` | Scored comparison vs. 5 industry frameworks + identified gaps | ✅ Active |
| `10-metrics.md` | DORA delivery metrics — 5 measurements, baselines, and monthly tracking | ✅ Active |
| `11-twelve-factor-checklist.md` | Twelve-Factor App compliance checklist — cloud portability posture | ✅ Active |

---

## How to Use This Blueprint

1. **Start a new project** → Follow `01-project-setup.md` step-by-step (includes AI agent config)
2. **Make architectural decisions** → Reference `02-architecture.md`; write specs before coding
3. **Daily development** → `03-development-workflow.md` governs all work — human and AI-assisted
4. **Before any release** → Run `04-testing-strategy.md`, `05-security.md`, and `11-twelve-factor-checklist.md`
5. **Shipping** → Follow `06-deployment.md` pipeline; confirm SLOs are defined
6. **Measuring performance** → Track the 5 DORA metrics in `10-metrics.md` monthly
7. **Enhancements** → Pull from `08-good-to-haves.md` as the project matures

---

## Agentic Coding — Where It Touches This Plan

AI coding agents are a first-class part of this blueprint, not an afterthought. Key touchpoints:

| File | What changed for agentic coding |
|------|--------------------------------|
| `00-non-negotiables.md` | Rule #13: AI code ownership, AGENTS.md requirement, review standards |
| `01-project-setup.md` | Phase 1.5: Creating and committing AGENTS.md before any AI coding |
| `02-architecture.md` | Spec-Driven Development: spec files required before agent generates code |
| `03-development-workflow.md` | AI Coding Workflow: session discipline, commit attribution, when NOT to use agents |
| `04-testing-strategy.md` | Confirmation test problem, mandatory manual test additions for AI output |
| `05-security.md` | AI-specific security failure modes; security-critical code is human-first |
| `07-documentation.md` | AGENTS.md as a required, maintained document alongside README and CHANGELOG |

---

## Gap Fills Applied (from `09-blueprint-comparison.md`)

| Priority | Gap | Resolution |
|----------|-----|-----------|
| P1 | Measurability (DORA metrics) | `10-metrics.md` — full DORA framework with tracking |
| P2 | Threat Modeling (SDL) | `05-security.md` — STRIDE process + lightweight template |
| P3 | SLO / Error Budget (SRE) | `06-deployment.md` — SLO definitions + error budget policy |
| P4 | Appetite Scoping (Shape Up) | `03-development-workflow.md` — appetite table + rules |
| P5 | 12-Factor Compliance (12factor.net) | `11-twelve-factor-checklist.md` — factor-by-factor checklist |

---

## Versioning This Plan

- Every significant change to any file is noted in the file's own `## Changelog` section
- Do not delete old decisions — mark them as `[DEPRECATED]` with a reason
- Files are owned individually — edit only what you need

---

*Last updated: 2026-04-14*
