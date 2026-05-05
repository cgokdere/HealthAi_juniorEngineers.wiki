# Weekly Progress Report — Week 9 (Sprint 4)

> **Course:** SENG 430 — Software Quality Assurance
> **Project:** HEALTH-AI ML Visualisation Tool
> **Group:** Junior Engineers
> **Scrum Master:** Elif Istanbulluoğlu
> **Date Submitted:** 14 April 2026
> **Domains Implemented:** 20 / 20 (all domains complete)
> **Sprint Goal:** Transform the model into a fully explainable, clinically interpretable, and bias-aware end-to-end AI system.

📄 **[Download Full PDF Report](https://github.com/user-attachments/files/26726623/WeeklyProgressReport_Week9_Sprint4.pdf)**

---

## 1 Burndown Chart

The Jira burndown chart for Sprint 4 shows the red line (remaining work) remained flat at **37 story points** from 3 April through 12 April as the team worked through the Explainability and Ethics/Bias tickets. A step-down pattern is visible beginning on **12 April**, reflecting the rapid completion of SCRUM-56 through SCRUM-64 in the final days.

As of 14 April, **remaining work is 0 story points** — sprint is on track by the 15 April deadline.

> *Note: The absence of the ideal guideline (grey dashed) line reflects that story points were not staged linearly across the sprint — a process improvement noted in this sprint's retrospective.*

---

## 2 Completed This Week

9 user stories moved to Done this week, totalling **37 story points**.

| Jira ID | US ID | Title | Pts | Status |
|---------|-------|-------|-----|--------|
| SCRUM-56 | US-032 | Display global feature importance using clinical terminology | 5 | ✅ DONE |
| SCRUM-57 | US-033 | Display single-patient explanation (waterfall visualization) | 5 | ✅ DONE |
| SCRUM-58 | US-034 | Display association-not-causation reminder | 1 | ✅ DONE |
| SCRUM-59 | US-035 | Display subgroup performance table by gender and age | 5 | ✅ DONE |
| SCRUM-60 | US-036 | Display bias warning when sensitivity gap exceeds 10 percentage points | 3 | ✅ DONE |
| SCRUM-61 | US-037 | Display EU AI Act compliance checklist with conditional pre-checks | 5 | ✅ DONE |
| SCRUM-62 | US-038 | Display training data representation comparison | 5 | ✅ DONE |
| SCRUM-63 | US-039 | Display real-world AI failure case studies | 3 | ✅ DONE |
| SCRUM-64 | US-040 | Download summary certificate after completing all steps | 5 | ✅ DONE |
| | | **Total** | **37** | |

---

## 3 Jira Board — Current Sprint State

**SCRUM Sprint 4:** 1 Apr – 15 Apr (9 tickets) — All 9 tickets marked **TAMAM (Done)**.

Sprint goal: *To transform the model into a fully explainable, clinically interpretable, and bias-aware end-to-end AI system.*

---

## 4 In Progress

All user stories and sub-tasks have been completed. There are currently **no user stories in progress**.

| Jira ID | US ID | Title | Pts | Status |
|---------|-------|-------|-----|--------|
| — | — | *No stories currently in progress* | — | — |

---

## 5 Blocked / At Risk

| Story | Blocker | Risk Level / Resolution Plan |
|-------|---------|------------------------------|
| — | No blockers | LOW — N/A |

No blockers identified this week. All team members are able to continue their assigned tasks.

---

## 6 Key Decisions Made

### Feature Importance Chart with Clinical Terminology
The feature importance chart (SCRUM-56 / US-032) displays horizontal bars sorted in descending order using **clinical display names** — not raw database column names. Values are shown in the 0.00–1.00 normalised range.

> This ensures healthcare professionals immediately understand which factors drive predictions without needing to interpret technical variable names.

### Patient Selector and Waterfall Visualisation
A scalable patient selection mechanism (SCRUM-57 / US-033) was implemented to allow analysis across multiple patient profiles, combined with a colour-coded waterfall visualization.

- **Rationale:** Limiting analysis to a small number of cases restricts understanding of model behaviour; broader patient coverage enables more robust exploration without overwhelming the user when properly structured.
- **Impact:** Improves transparency and supports deeper validation of model predictions across diverse patient scenarios.

### Error Handling Interaction Design
Error messages were redesigned from inline banners to **pop-up notifications**.

- **Rationale:** Persistent banners were occupying valuable screen space and reducing visibility of core clinical content.
- **Impact:** Improves user focus and interface clarity while still ensuring critical issues are communicated effectively.

### Warning Communication Strategy
Non-critical banner warnings were converted into **hover-based tooltips**.

- **Rationale:** Always-visible warnings created visual clutter and cognitive overload, especially for experienced users.
- **Impact:** Reduces interface noise while maintaining access to important explanatory details — resulting in a cleaner and more efficient user experience.

---

## 7 Test Results

All completed stories have been tested against their acceptance criteria. End-to-end pipeline testing was conducted using a fresh CSV across Steps 1–7 with no page reload.

| US ID | Title | AC Status | Evidence |
|-------|-------|-----------|----------|
| US-032 | Display global feature importance using clinical terminology | ✅ PASS | Test Report, Page 18 |
| US-033 | Display single-patient explanation (waterfall visualization) | ✅ PASS | Test Report, Page 19 |
| US-034 | Display association-not-causation reminder | ✅ PASS | Test Report, Page 20 |
| US-035 | Display subgroup performance table by gender and age | ✅ PASS | Test Report, Page 22 |
| US-036 | Display bias warning when sensitivity gap exceeds 10 pp | ✅ PASS | Test Report, Page 23 |
| US-037 | Display EU AI Act compliance checklist with conditional pre-checks | ✅ PASS | Test Report, Page 24 |
| US-038 | Display training data representation comparison | ✅ PASS | Test Report, Page 26 |
| US-039 | Display real-world AI failure case studies | ✅ PASS | Test Report, Page 27 |
| US-040 | Download summary certificate after completing all steps | ✅ PASS | Test Report, Page 28 |

---

## 8 Sprint Metrics

| Metric | Value |
|--------|-------|
| Sprint | Sprint 4 |
| Sprint Duration | 1 Apr – 15 Apr 2026 (2 weeks) |
| Total Story Points Planned | 37 pts (9 tickets) |
| Story Points Completed (Done) | **37 pts** |
| Story Points In Progress / Review | 0 pts |
| User Stories Done This Week | 9 stories |
| User Stories In Progress | 0 stories |
| User Stories In Review | 0 stories |
| User Stories To Do | 0 stories |
| Domains Implemented (Cumulative) | **20 / 20 (100%)** |
| Blockers | 0 |

### Acceptance Metrics

| Metric | Result |
|--------|--------|
| Bias Detection Accuracy | Banner hidden ≤ 10 pp; appears > 10 pp — ✅ PASS |
| Checklist Toggle | All 8 items toggle correctly; 2 pre-checked on load — ✅ PASS |
| Certificate Content | Verified for 3 domains — correct domain, model, metrics, bias, checklist — ✅ PASS |
| Certificate Generation Time | < 10 seconds — ✅ PASS |
| End-to-End Flow (Steps 1–7) | Zero crashes; all gates work correctly — ✅ PASS |
| Clinical Language Audit | 0 raw column names visible to end user — ✅ PASS |
| Domain Count (Steps 6–7) | All 20 domains update explainability and bias tables correctly — ✅ PASS |

---

## 9 Next Week Plan (Sprint 5)

Sprint 5 focus: user usability testing with a non-CS participant (Tasks T1–T7), Lighthouse performance and accessibility audit, accessibility fix implementation, bug fixes from Sprint 4 retrospective, and Docker containerisation.

| Task | Title | Pts | Assignee |
|------|-------|-----|----------|
| T1 | Open tool, locate domain pill bar, switch between two medical specialties | 3 | TBA |
| T2 | Upload sample CSV file and open Column Mapper | 5 | TBA |
| T3 | Complete Column Mapper validation and proceed to Step 3 | 3 | TBA |
| T4 | Apply preparation settings in Step 3 and move to Step 4 | 3 | TBA |
| T5 | Train a KNN model and find the Sensitivity score in Step 5 | 3 | TBA |
| T6 | Find which patient measurement had most influence on predictions (Step 6) | 3 | TBA |
| T7 | Download the Summary Certificate | 2 | TBA |
| — | Lighthouse Report — Performance, Accessibility, Best Practices, SEO scores | 3 | TBA |
| — | Accessibility Fix Log — violations found and resolutions (GitHub Wiki) | 2 | TBA |
| — | Bug Fix Log — all Sprint 4 retrospective bugs closed or documented | 3 | TBA |
| — | Docker — docker-compose up working and app loading | 5 | TBA |

---

## 10 Retrospective Note (Week 9 — Sprint 4)

See [[Retrospectives]] for the full Sprint 4 retrospective.

| KEEP | IMPROVE | TRY |
|------|---------|-----|
| Clinical-label approach across all features | Earlier story point logging at sprint start | Pair programming on complex UI (waterfall chart) |
| Strong GitHub workflow and PR discipline | Certificate PDF generation edge cases | Daily stand-up summaries in Slack |
| End-to-end pipeline integrity | Documentation parity with implementation | Pre-sprint acceptance criteria review |
| | Load time for Explainability step | Automated screenshot regression tests |
| | | Usability testing with non-CS participants |
