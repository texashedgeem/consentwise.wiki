# ConsentWise Platform Wiki

Welcome to the ConsentWise Platform developer wiki. This is the single source of truth for our engineering practices, release history, compliance posture, and tooling.

---

## Contents

1. [SDLC Overview](#sdlc-overview)
2. [Release History](#release-history)
3. [Compliance](#compliance)
4. [Using Claude](#using-claude)

---

## SDLC Overview

ConsentWise follows a lightweight, audit-ready Software Development Lifecycle designed to meet the evidence requirements of ISO 27001, SOC 1, and DORA. Every change from idea to production passes through the same controlled pipeline.

| Step | Description | Wiki Page |
|---|---|---|
| 1. Ticket | All work begins with a Jira ticket in the CWPD project (Story under an Epic under an Initiative) | [[Jira-Workflow]] |
| 2. Branch | Feature branches follow the naming convention `type/CWPD-NNN-short-description` | [[Branching-Strategy]] |
| 3. Commit | All commits must conform to Conventional Commits format — enforced by the `.githooks/commit-msg` pre-commit hook | [[Commit-Standards]] |
| 4. Pull Request | PRs require 1 approving review and a passing CI run before merge. `enforce_admins: true` — no bypasses | [[Pull-Request-Process]] |
| 5. CI | Every push triggers the Playwright functional test suite. Results are posted as a step summary and archived as a JUnit artefact | [[CI-Pipeline]] |
| 6. Release | Merge to `main` auto-triggers a GitHub Release. Version is derived from conventional commit types (`feat!` → major, `feat` → minor, else patch) | [[Release-Process]] |
| 7. Traceability | Each release includes a Jira + Git reconciliation report and an ISO 27001 audit log attached as a release asset | [[Traceability]] |
| 8. Wiki | Release notes are published automatically to this wiki after every production deployment | [[Release-Notes]] |

All procedures are documented in [`CONTRIBUTING.md`](https://github.com/texashedgeem/consentwise/blob/main/CONTRIBUTING.md) and [`SDLC.md`](https://github.com/texashedgeem/consentwise/blob/main/SDLC.md) in the main repository.

This codebase is open for inspection. If you are contributing, read `CONTRIBUTING.md` first — it covers branching, commit format, the Definition of Done, and how to run the test suite locally.

---

## Release History

Full release notes for every version are available in the [[Release-Notes]] index. The ten most recent releases are summarised below.

| Version | Date | Summary | Release Owner |
|---|---|---|---|
| [v1.3.1](https://github.com/texashedgeem/consentwise/releases/tag/v1.3.1) | 2026-03-12 | Node.js 24 Actions upgrade; GitHub Wiki publishing in release pipeline; stale branch audit and deletion; open branches reporting in release notes | Simon Hewins |
| [v1.3.0](https://github.com/texashedgeem/consentwise/releases/tag/v1.3.0) | 2026-03-12 | Hero banner height reduced to 300px on Services, About Us and Learn; video tile h4 font size reduced 50%; individual video hero height and nav offset fix | Simon Hewins |
| [v1.2.0](https://github.com/texashedgeem/consentwise/releases/tag/v1.2.0) | 2026-03-12 | Orphan ticket detection added to release notes generator; Jira parent links set via API for all Stories; section banner CSS standardised | Simon Hewins |
| [v1.1.0](https://github.com/texashedgeem/consentwise/releases/tag/v1.1.0) | 2026-03-12 | Learn nav item linking to Promo Videos page; Playwright JUnit audit trail on every commit; navigation tests added | Simon Hewins |
| [v1.0.0](https://github.com/texashedgeem/consentwise/releases/tag/v1.0.0) | 2026-03-11 | First production release; automated GitHub Release pipeline; Jira traceability report; ISO 27001 audit log artefact; SDLC and Contributing documentation | Simon Hewins |
| [v0.7.2](https://github.com/texashedgeem/consentwise/releases/tag/v0.7.2) | 2026-03-11 | Responsive video tile grid — breakpoints for mobile, tablet, and desktop (CWPD-27) | Simon Hewins |
| [v0.7.1](https://github.com/texashedgeem/consentwise/releases/tag/v0.7.1) | 2026-03-11 | Video tile styles — hover effects, placeholder cards for TBD videos, tag badges (CWPD-11) | Simon Hewins |
| [v0.7.0](https://github.com/texashedgeem/consentwise/releases/tag/v0.7.0) | 2026-03-11 | Video tile grid layout on Learn and Promo Videos pages with YouTube thumbnail integration (CWPD-10) | Simon Hewins |
| [v0.6.0](https://github.com/texashedgeem/consentwise/releases/tag/v0.6.0) | 2026-03-11 | Populated Open Banking video library — 10 videos with YouTube IDs, summaries, and tags (CWPD-9) | Simon Hewins |
| [v0.5.0](https://github.com/texashedgeem/consentwise/releases/tag/v0.5.0) | 2026-03-11 | Video page layout with Jekyll collection, YouTube embed (rel=0), hero banner, description, and CTA (CWPD-8) | Simon Hewins |

---

## Compliance

This section summarises our current compliance posture across ISO 27001, SOC 1, and DORA. Status is self-assessed by the engineering team and reviewed on each major release.

**RAG key:** 🟢 Green — control fully implemented · 🟡 Amber — partially implemented or evidence gaps · 🔴 Red — not yet implemented

---

### ISO 27001

#### A.8.32 — Change Management

> All changes to information processing facilities and systems shall be subject to change management procedures.

| Control | Status | Evidence |
|---|---|---|
| Changes require a Jira ticket before work begins | 🟢 | Pre-commit hook enforces `TYPE(CWPD-NNN):` — commits without a ticket reference are rejected |
| Changes require peer review before merge | 🟢 | Branch protection: 1 approving review required; `enforce_admins: true` |
| Automated regression tests must pass before merge | 🟢 | Required status check: `Run Playwright functional tests` |
| Release notes document every change to production | 🟢 | Auto-generated on merge to `main`; attached to GitHub Release as audit artefact |
| Emergency change bypass procedure documented | 🟡 | `enforce_admins: true` prevents bypass even for admins — no emergency procedure yet documented in SDLC.md |

---

#### A.8.29 — Security Testing in Development

> Security requirements shall be addressed during development and testing.

| Control | Status | Evidence |
|---|---|---|
| Functional regression tests run on every commit | 🟢 | CI pipeline: `npm test` (Playwright, 14 tests) |
| Dependency vulnerability scanning | 🟡 | No automated `npm audit` or Dependabot configured yet |
| OWASP / DAST scanning | 🟡 | Not yet implemented — planned for a future CWPD initiative |
| Security review on PRs with external-facing changes | 🟡 | No formal security checklist on PRs; relies on reviewer judgement |

---

#### A.5.37 — Documented Operating Procedures

> Operating procedures for information processing shall be documented and made available to personnel who need them.

| Control | Status | Evidence |
|---|---|---|
| SDLC procedures documented | 🟢 | [`SDLC.md`](https://github.com/texashedgeem/consentwise/blob/main/SDLC.md) — ISO 27001 / SOC 1 / DORA mapped |
| Contribution guide documented | 🟢 | [`CONTRIBUTING.md`](https://github.com/texashedgeem/consentwise/blob/main/CONTRIBUTING.md) — commit format, branching, test instructions |
| Definition of Done documented | 🟡 | Tracked in CWPD-25 — not yet added to CONTRIBUTING.md |
| Onboarding guide for new contributors | 🟡 | Covered partially in CONTRIBUTING.md; dedicated onboarding page not yet created |

---

### SOC 1

#### CC8.1 — Change Management

> The entity authorises, designs, develops or acquires, configures, documents, tests, approves, and implements changes to infrastructure, data, software, and procedures to meet its change management commitments and system requirements.

| Control | Status | Evidence |
|---|---|---|
| All changes initiated via authorised ticket | 🟢 | Enforced by commit-msg hook |
| Changes tested before promotion to production | 🟢 | CI required status check on every PR |
| Changes reviewed and approved by a second party | 🟢 | 1 approving review required; self-approval blocked (`simonhewinszodia` as approver) |
| Change record retained for audit | 🟢 | GitHub Release audit JSON artefact; 400-day Actions artefact retention |

---

#### CC2.2 — Internal Communication of Objectives and Responsibilities

> The entity internally communicates information, including objectives and responsibilities for internal control, necessary to support the functioning of internal controls.

| Control | Status | Evidence |
|---|---|---|
| SDLC controls documented and accessible | 🟢 | SDLC.md and CONTRIBUTING.md committed to main branch |
| Release outcomes communicated to stakeholders | 🟡 | GitHub Releases and this wiki are available; no automated email notification yet (CWPD-39 planned) |
| CI failures surfaced to the team | 🟡 | GitHub Actions step summary and PR status checks; no external alerting configured |

---

#### CC4.2 — Evaluation and Communication of Deficiencies

> The entity evaluates and communicates internal control deficiencies in a timely manner to parties responsible for taking corrective action.

| Control | Status | Evidence |
|---|---|---|
| Automated test failures block merge | 🟢 | Required CI status check |
| Traceability score reported on every release | 🟢 | Audit JSON + GitHub Actions annotations (warnings for score < 70%) |
| Orphan ticket detection in release pipeline | 🟢 | Release notes generator reports Stories without Epic parent and Epics without Initiative parent |
| Open branches reported in release notes | 🟢 | `generate_release_notes.py` includes unmerged branches section |

---

### DORA

#### Article 11 — ICT Systems, Protocols and Tools

> Financial entities shall use and maintain updated ICT systems, protocols and tools that are appropriate, reliable and sufficient to support the performance, continuity and security of their digital operational resilience.

| Control | Status | Evidence |
|---|---|---|
| Dependency versions tracked and pinned | 🟡 | `package-lock.json` committed; GitHub Actions versions pinned (upgraded to Node.js 24 compatible) |
| Infrastructure-as-code for deployment pipeline | 🟢 | All CI/CD defined in `.github/workflows/` YAML files committed to repo |
| Automated tests validate operational continuity | 🟢 | Playwright functional tests on every PR |
| ICT risk register maintained | 🟡 | No formal ICT risk register yet — to be addressed in a future initiative |

---

#### Article 25 — Testing of ICT Tools and Systems

> Financial entities shall establish and implement a sound and comprehensive digital operational resilience testing programme as an integral part of the ICT risk management framework.

| Control | Status | Evidence |
|---|---|---|
| Functional test suite with documented coverage | 🟢 | 14 Playwright tests across navigation, video, and services — run on every commit |
| Test results retained as audit artefacts | 🟢 | JUnit XML + HTML report uploaded to GitHub Actions artefacts (30-day retention) |
| Testing scope reviewed against new features | 🟡 | Tests added per feature (CWPD-26 tracks Phase 2 expansion); no formal coverage gap analysis yet |
| Penetration / resilience testing | 🔴 | Not yet performed — required for DORA full compliance at scale |

---

## Using Claude

_Content coming soon._

This section will document how we use [Claude Code](https://claude.ai/claude-code) as part of our engineering workflow — including prompt patterns, guardrails, and guidance for contributors using AI assistance on this codebase.
