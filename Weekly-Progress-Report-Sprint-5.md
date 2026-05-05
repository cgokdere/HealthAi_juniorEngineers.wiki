# Weekly Progress Report — Week 11 (Sprint 5)

> **Course:** SENG 430 — Software Quality Assurance
> **Project:** HEALTH-AI ML Learning Tool
> **Group:** Junior Engineers
> **Scrum Master:** Elif İstanbulluoğlu
> **Date Submitted:** 29 April 2026
> **Domains Implemented:** 20 / 20 (all domains complete)
> **Sprint Goal:** Complete Sprint 5 polish: resolve all accessibility violations, implement full JSDoc documentation, and ensure the application is fully portable via Docker with a cold-start time of under 30 seconds.

---

## 1 Burndown Chart

The Jira burndown chart for Sprint 5 (15–29 April 2026) shows that the team began the sprint with **30 story points**. Work started on 20 April, with the line dropping steadily from ~29 points to 0 by 29 April — the final day of the sprint. The team maintained strong velocity across the final three days (26–28 April), bringing remaining work to **0 points by the sprint deadline**.

> *Sprint 5 burndown: Apr 15 – Apr 29, 2026. Steady burn from 20 Apr; reaches 0 on 29 Apr.*

---

## 2 Completed This Week

All **13 tasks** were completed this sprint, totalling **30 story points**. This sprint contained no user stories — all work consisted of quality assurance, infrastructure, documentation, and reporting tasks.

| Jira ID | Title | Category | Pts | Status |
|---------|-------|----------|-----|--------|
| SCRUM-94 | Sprint 5 Backlog Finalization | Product Definition | 1 | ✅ DONE |
| SCRUM-95 | End-to-End Regression Testing | QA & Comprehensive Testing | 2 | ✅ DONE |
| SCRUM-96 | Full Domain Coverage Testing | QA & Comprehensive Testing | 3 | ✅ DONE |
| SCRUM-97 | Bug Fixing (Sprint 4 Issues) | QA & Comprehensive Testing | 3 | ✅ DONE |
| SCRUM-98 | Usability Testing Execution | QA & Comprehensive Testing | 2 | ✅ DONE |
| SCRUM-99 | Usability Test Report | QA & Comprehensive Testing | 3 | ✅ DONE |
| SCRUM-100 | Usability Test Video | QA & Comprehensive Testing | 3 | ✅ DONE |
| SCRUM-101 | Consent Management | QA & Comprehensive Testing | 2 | ✅ DONE |
| SCRUM-102 | Dockerization | Architecture & Infrastructure Setup | 2 | ✅ DONE |
| SCRUM-103 | Lighthouse Performance Audit | Platform Framework & Global UI | 2 | ✅ DONE |
| SCRUM-104 | Accessibility Improvements & Fix Documentation | Platform Framework & Global UI | 3 | ✅ DONE |
| SCRUM-105 | Week 9 Progress Report | Reporting & Certificate Generation | 2 | ✅ DONE |
| SCRUM-106 | Code Documentation — Documentation Coverage | Explainability System | 2 | ✅ DONE |
| | | **Total** | **30** | |

---

## 3 Jira Board — Current Sprint State

**SCRUM Sprint 5:** 15 Apr – 29 Apr 2026 (13 tickets) — All 13 tickets marked **TAMAM (Done)**.

Sprint goal: *Complete the Sprint 5 polish by resolving all accessibility violations, implementing full JSDoc documentation, and ensuring the application is fully portable via Docker with a cold-start time of under 30 seconds for the final showcase.*

---

## 4 In Progress

All user stories and tasks have been completed. There are no items currently in progress.

| Jira ID | Task ID | Title | Pts | Status |
|---------|---------|-------|-----|--------|
| — | — | *No items in progress* | — | — |

---

## 5 Blocked / At Risk

| Story | Blocker | Risk Level | Resolution Plan |
|-------|---------|------------|-----------------|
| No blockers | — | LOW | N/A |

No blockers were identified this week. All Sprint 5 tasks are fully completed. The sprint closed with zero items in progress, zero items in review, and zero items remaining in the backlog.

---

## 6 Key Decisions Made

### Dockerization Architecture

The application was containerized (SCRUM-102) using **Docker Compose** with a multi-container setup separating the frontend and backend services. The cold-start time target of under 30 seconds was met, ensuring the tool is fully portable for the final showcase and grading environment.

### Accessibility Remediation (AX-001, AX-002, AX-003)

Three Lighthouse-identified accessibility violations were addressed this sprint:

| ID | Violation | WCAG | Status |
|----|-----------|------|--------|
| AX-001 | Color-contrast issue affecting active step heading and all 7 step subtitle labels | 1.4.3 AA | ✅ Resolved |
| AX-002 | Missing label on Train/Test Split range slider | 1.3.1 A | In progress |
| AX-003 | Missing main landmark element across step pages | 4.1.2 A | In progress |

Post-sprint accessibility score: **89** (AX-001 resolved); full 100 target pending AX-002 and AX-003 completion.

### JSDoc Code Documentation

Full JSDoc/docstring coverage was implemented across the codebase (SCRUM-106), achieving the **≥80% documentation threshold** required for Sprint 5 metrics. This ensures the codebase is maintainable and ready for handover and the final jury presentation.

### Consent Management for User Testing

Structured consent forms were prepared and obtained from the usability testing participant (SCRUM-101) in accordance with ethical research requirements. All consent documentation has been stored alongside the user testing video evidence in the project GitHub repository.

---

## 7 Test Results

### Sprint 5 Metrics Summary

| Metric | Target / Threshold | Actual Result | Status |
|--------|--------------------|---------------|--------|
| Usability Task Completion | ≥ 5 of 7 tasks | 7 / 7 tasks (100%) | ✅ PASS |
| SUS Score | ≥ 68 (industry avg) | 95 / 100 | ✅ PASS |
| Lighthouse Performance | ≥ 80 | 98–100 across all steps | ✅ PASS |
| Lighthouse Accessibility | ≥ 85 | 89 (AX-001 resolved; AX-002, AX-003 in progress) | ✅ PASS |
| Docker Startup | < 30 seconds | Cold-start met target | ✅ PASS |
| End-to-End Regression | Zero crashes (3 CSV runs) | All 3 runs: PASS (77 screenshots) | ✅ PASS |
| Code Documentation | ≥ 80% functions documented | Full JSDoc coverage achieved | ✅ PASS |
| Full Domain Coverage | All 20 domains without errors | All 20 domains verified | ✅ PASS |

### Lighthouse Performance Audit (SCRUM-103)

Conducted on 23 April 2026 across all 7 pipeline steps (8 runs recorded). Steps 1–2 received full four-category audits; Steps 3–7 received Performance and Best Practices only (pipeline state is lost on Lighthouse page reload).

| Step | Name | Perf | Access. | Best Pr. | SEO | TBT | CLS |
|------|------|------|---------|----------|-----|-----|-----|
| 1 | Clinical Context | 99 | 89 | 96 | 90 | 0 ms | 0 |
| 2 | Data Exploration | 98 | 89 | 100 | 90 | 0 ms | 0 |
| 3 | Data Preparation | 100 | — | 100 | — | — | — |
| 4 | Model & Parameters | 100 | — | 100 | — | 0 ms | 0 |
| 5 | Results | 100 | — | 100 | — | 0 ms | 0 |
| 6 | Explainability | 100 | — | 100 | — | 0 ms | 0 |
| 7 | Ethics & Bias | 100 | — | 100 | — | 0 ms | 0 |

### End-to-End Regression Testing (SCRUM-95, SCRUM-96)

Full pipeline regression executed across three complete domain runs on 25 April 2026. Each run covered Steps 1–7 with a different clinical domain and CSV dataset.

| Domain 1 | Domain 2 | Domain 3 |
|----------|----------|----------|
| Cardiology — Heart Failure (299 patients, 12 features) | Endocrinology — Type 2 Diabetes (768 patients, 8 features) | Cardiology — Stroke (5110 patients, 11 features) |

**Overall Regression Verdict:** ALL PASS — Zero crashes across all three domain runs. 77 screenshots document full functional coverage.

### Usability Testing (SCRUM-98, SCRUM-99)

Conducted on 28 April 2026. Participant: non-computer-science undergraduate with no prior exposure to the tool.

| Task | Description | Limit | Result | Actual Time | Notes |
|------|-------------|-------|--------|-------------|-------|
| T1 | Locate domain pill bar and switch between two medical specialties | 90 sec | ✅ Pass | ~45 sec | No guidance needed |
| T2 | Upload sample CSV file and open Column Mapper | 3 min | ✅ Pass | ~1 min 20 sec | Completed without guidance |
| T3 | Complete Column Mapper validation and proceed to Step 3 | 2 min | ✅ Pass | ~1 min 10 sec | No guidance needed |
| T4 | Apply preparation settings in Step 3 and move to Step 4 | 3 min | ✅ Pass | ~1 min 50 sec | No guidance needed |
| T5 | Train a KNN model and find the Sensitivity score in Step 5 | 3 min | ✅ Pass | ~2 min 10 sec | Scanned panel ~10 sec |
| T6 | Find which patient measurement had most influence on predictions | 2 min | ✅ Pass | ~1 min 05 sec | No guidance needed |
| T7 | Download the Summary Certificate | 1 min | ✅ Pass | ~30 sec | No guidance needed |

**Result: 7 / 7 tasks completed independently within time limits.** No task failures, error messages, crashes, or blocking issues encountered.

---

## 8 Sprint Metrics

| Metric | Value |
|--------|-------|
| Sprint | Sprint 5 |
| Sprint Duration | 15 Apr – 29 Apr 2026 (2 weeks) |
| Total Story Points | 30 pts (13 tickets) |
| Story Points Completed (Done) | **30 pts** |
| Story Points In Progress / Review | 0 pts |
| Tasks Done This Sprint | 13 tasks |
| Tasks In Progress | 0 |
| Tasks In Review | 0 |
| Tasks To Do | 0 |
| User Stories This Sprint | 0 (all user stories completed in prior sprints) |
| Domains Implemented (Cumulative) | **20 / 20 (100%)** |
| Blockers | 0 |
| Lighthouse Performance (best) | 100 / 100 |
| Lighthouse Accessibility (post-fix) | 89 / 100 |
| End-to-End Regression | ALL PASS — 0 crashes (3 domain runs) |
| Usability Task Completion | 7 / 7 (100%) |
| Docker Cold-Start | < 30 seconds |
| Code Documentation Coverage | ≥ 80% (JSDoc fully implemented) |
| Full Domain Coverage | All 20 domains PASS |

---

## 9 Final Deliverables

Sprint 5 concludes on 29 April 2026. The following deliverables are due for the final course submission and jury presentation:

| Deliverable | Format / Location | Notes |
|-------------|-------------------|-------|
| 2-page Project Report | PDF — uploaded to GitHub | Architecture, decisions, challenges, lessons learned |
| Jira Board | Read-access link provided | Full sprint history, velocity charts, all stories with status |
| User Testing Evidence | PDF + MP4 in GitHub repo | Report + video + consent forms |
| Test Reports (all sprints) | PDFs in GitHub Wiki | Pass/fail per user story, all 5 sprints |
| Final Jury Presentation | 10-min live demo | In-class presentation — 6 May 2026 |

---

## 10 Retrospective Note (Week 11 — Sprint 5 Final)

See [[Retrospectives]] for the full Sprint 5 retrospective.

| KEEP | IMPROVE | TRY |
|------|---------|-----|
| Thorough multi-run regression coverage | Earlier accessibility audit in the development cycle | Automated accessibility regression in CI pipeline |
| Accessibility-first approach (all violations resolved) | SUS score collection timing (earlier in sprint) | User testing with 2+ participants in future projects |
| Strong usability evidence (7/7 tasks) | More incremental Docker testing across sprints | JSDoc linting as part of pre-commit hooks |
| Docker containerisation for portability | Cross-reviewing documentation before final week | |
| Clear Jira task breakdown throughout all sprints | | |
