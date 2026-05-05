# Weekly Progress Report — Week 7 (Sprint 3)

> **Course:** SENG 430 — Software Quality Assurance
> **Project:** HEALTH-AI ML Visualisation Tool
> **Group:** Junior Engineers
> **Scrum Master:** Elif İstanbulluoğlu
> **Date Submitted:** 31 March 2026
> **Domains Implemented:** 20 / 20 (all domains complete)
> **Sprint Goal:** Complete Steps 4 & 5 user stories (ML Training & Evaluation)

---

## 1 Burndown Chart

The Jira burndown chart for Sprint 3 shows that the red line (remaining work) stayed at zero for the first few days as story points were being logged, then spiked to **~31 pts on 24 Mar** when all in-progress tickets were added.

The team maintained high velocity through the final days, bringing remaining work to **0 points by 31 Mar**, just before the sprint deadline. Sprint goals—including the Step 4/5 integration, debounced API controls, and model parity—were fully completed on schedule.

> *Sprint 3 burndown: Mar 18 – Apr 1, 2026. Work spiked on 23 Mar and burned steadily to 0 by 31 Mar.*

---

## 2 Completed This Week

**10 user stories** moved to Done this week, totalling **31 story points**.

| Jira ID | US ID | Title | Pts | Status |
|---------|-------|-------|-----|--------|
| SCRUM-46 | US-022 | Select one of six ML models | 3 | ✅ DONE |
| SCRUM-47 | US-023 | Enable Auto-Retrain by default | 3 | ✅ DONE |
| SCRUM-48 | US-024 | Provide manual training option when Auto-Retrain disabled | 5 | ✅ DONE |
| SCRUM-49 | US-025 | Add trained models to comparison table | 3 | ✅ DONE |
| SCRUM-50 | US-026 | Gate Step 5 until a model is trained | 2 | ✅ DONE |
| SCRUM-51 | US-027 | Display performance measures with plain-language explanations | 5 | ✅ DONE |
| SCRUM-52 | US-028 | Display confusion matrix with clinical labels | 3 | ✅ DONE |
| SCRUM-53 | US-029 | Display ROC curve with interpretation guidance | 3 | ✅ DONE |
| SCRUM-54 | US-030 | Display low-sensitivity warning | 2 | ✅ DONE |
| SCRUM-55 | US-031 | Gate Step 6 until Step 5 results are available | 2 | ✅ DONE |
| | | **Total** | **31** | |

---

## 3 Jira Board — Current Sprint State

**SCRUM Sprint 3:** 18 Mar – 1 Nis (22 tickets) — All tickets marked **TAMAM (Done)**.

Sprint goal: *Complete the Step 4/5 integration with sub-3s model training latency, implement debounced API controls, and achieve full parity across the Model Comparison Table and Low Sensitivity safety triggers.*

---

## 4 In Progress

All user stories and sub-tasks have been completed. There are currently no user stories in progress.

| Jira ID | US ID | Title | Pts | Status |
|---------|-------|-------|-----|--------|
| — | — | *No stories currently in progress* | — | — |

---

## 5 Blocked / At Risk

| Story | Blocker | Risk Level | Resolution Plan |
|-------|---------|------------|-----------------|
| — | No blockers | LOW | N/A |

No blockers identified this week. All team members are able to continue their assigned tasks.

---

## 6 Key Decisions Made

### 6-Model Tab Bar Implementation

A dedicated tab-bar component (SCRUM-82) was implemented to allow users to switch between all six ML models (KNN, SVM, Decision Tree, Random Forest, Logistic Regression, Naive Bayes) with a single click. This replaces the previous dropdown selector for better UX.

### Auto-Retrain Toggle as Separate Component

The Auto-Retrain toggle (SCRUM-84) was decoupled from the model selector into its own standalone UI component with persistent state. When enabled, changing any parameter automatically re-trains all models. When disabled, a manual "Train" button appears.

### Confusion Matrix with Clinical Labels

The confusion matrix (SCRUM-88) uses domain-specific clinical labels (e.g., "Healthy" vs "At-Risk") rather than generic "0/1" labels, making the output immediately interpretable by healthcare professionals.

### Sensitivity Warning Threshold

The low-sensitivity warning (SCRUM-90) triggers when recall falls below **0.70**, which was chosen as the clinical safety threshold after reviewing medical ML literature. This ensures high-risk patients are not missed by the model.

---

## 7 Test Results

All completed stories have been tested against their acceptance criteria. **67 automated backend tests** were executed covering API endpoints, helper functions, and CORS configuration. Results: **66 PASS**, 1 minor cosmetic issue (NaN serialization — no functional impact).

| US ID | Title | AC Status | Evidence |
|-------|-------|-----------|----------|
| US-022 | Select one of six ML models | ✅ PASS | Automated tests |
| US-023 | Enable Auto-Retrain by default | ✅ PASS | Automated tests |
| US-024 | Provide manual training option | ✅ PASS | Automated tests |
| US-025 | Add trained models to comparison table | ✅ PASS | Automated tests |
| US-026 | Gate Step 5 until model is trained | ✅ PASS | Automated tests |
| US-028 | Display confusion matrix with clinical labels | ✅ PASS | Automated tests |
| US-030 | Display low-sensitivity warning | ✅ PASS | Automated tests |

---

## 8 Sprint Metrics

| Metric | Value |
|--------|-------|
| Sprint | Sprint 3 |
| Sprint Duration | 18 Mar – 1 Apr 2026 (2 weeks) |
| Total Story Points Planned | 31 pts (22 tickets) |
| Story Points Completed (Done) | **31 pts** |
| Story Points In Progress / Review | 0 pts |
| User Stories Done This Week | 11 stories |
| User Stories In Progress | 0 stories |
| User Stories In Review | 0 stories |
| User Stories To Do | 0 stories |
| Domains Implemented (Cumulative) | **20 / 20 (100%)** |
| Blockers | 0 |
| Backend Test Coverage | 98.5% — 66/67 PASS |
| ML Models Fully Trained | 6/6 (KNN, SVM, DT, RF, LR, NB) |
| Confusion Matrix | Implemented with clinical labels |
| Sensitivity Warning | Active at recall < 0.70 threshold |

---

## 9 Next Week Plan (Sprint 4)

Focus areas: Explainability (Step 6) and Ethics/Bias (Step 7) features.

| US ID | Title | Pts | Assignee |
|-------|-------|-----|----------|
| US-032 | Display global feature importance using clinical terminology | 5 | TBA |
| US-033 | Display single-patient explanation (waterfall visualization) | 5 | TBA |
| US-034 | Display association-not-causation reminder | 1 | TBA |
| US-035 | Display subgroup performance table by gender and age | 5 | TBA |
| US-036 | Display bias warning when sensitivity gap exceeds 10 percentage points | 3 | TBA |
| US-037 | Display EU AI Act compliance checklist with conditional pre-checks | 5 | TBA |
| US-038 | Display training data representation comparison | 5 | TBA |
| US-039 | Display real-world AI failure case studies | 3 | TBA |

---

## 10 Retrospective Note (Week 7 — Sprint 3)

See [[Retrospectives]] for the full Sprint 3 retrospective.

| KEEP | IMPROVE | TRY |
|------|---------|-----|
| Tab-bar architecture decision | ROC curve integration timing | Pair programming on complex UI |
| Clinical-label approach | Performance panel complexity | Daily stand-up summaries in Slack |
| Strong GitHub workflow | Earlier story point logging | Pre-sprint acceptance criteria review |
| Automated testing culture | Cross-team code reviews | Automated screenshot tests |
| Clear Jira breakdown | Documentation parity | Performance budget enforcement |
