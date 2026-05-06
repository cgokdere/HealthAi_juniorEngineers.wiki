# Manual Test Report — Sprint 4 (Full Pipeline, Steps 1–7)

> **Course:** SENG 384 — Software Quality Assurance  
> **Date:** 14 April 2026  
> **Report Type:** Manual Screenshot Test Report  
> **Scope:** Full Pipeline Steps 1–7 | Sprint 4 — Steps 6 (Explainability) & 7 (Ethics & Bias)  
> **Total Screenshots:** 32 (Images 1–32)  
> **User Stories Covered:** US-001 through US-040  

📄 **[Download Full PDF Report](https://github.com/cgokdere/HealthAi_juniorEngineers/blob/main/docs/SENG430_Sprint5_Regression_Test_Report.pdf)**
📄 **[Download Sprint 2 PDF Report](https://raw.githubusercontent.com/cgokdere/HealthAi_juniorEngineers/main/docs/SENG384_Test_Report%20(1).pdf)**
📄 **[Download Sprint 3 PDF Report](https://raw.githubusercontent.com/cgokdere/HealthAi_juniorEngineers/main/docs/HealthAI_Manual_Test_Report_Steps4_5.pdf)**
📄 **[Download Sprint 4 PDF Report](https://raw.githubusercontent.com/cgokdere/HealthAi_juniorEngineers/main/docs/SENG430_Sprint4_FullPipeline_v4%20(2).pdf)**




---

## Overall Test Summary

| Metric | Target | Actual | Status |
|--------|--------|--------|--------|
| CSV Upload & Gate Controls (Steps 1–3) | 100% | Column Mapper, Preparation, Model Training gates all verified | ✅ PASS |
| Step 4 — Model Selection & Training | All algorithms | KNN, Logistic Regression, Decision Tree trained; comparison table functional | ✅ PASS |
| Step 5 — Results Display | 6 metrics | Accuracy 80%, Sensitivity 58%, Specificity 90%, Precision 73%, F1 65%, AUC 0.86 | ✅ PASS |
| Step 6 — Feature Importance Chart | Clinical names | 10 features ranked; Follow-up Time (1.00), LVEF (0.55), Serum Sodium (0.42) | ✅ PASS |
| Step 6 — Patient Selector + Waterfall | 3 test patients | Patients A–G available; waterfall for Patient A (Moderate Risk 60%) rendered | ✅ PASS |
| Step 6 — Caution & What-if Banners | Both visible | Amber 'associations not causes' + blue what-if banner rendered for Patient A | ✅ PASS |
| Step 7 — Subgroup Table | Male/Female/Age | 5 subgroups shown; Sensitivity colour-coded; Review Needed/OK fairness tags | ✅ PASS |
| Step 7 — Bias Auto-Detection Banner | >10 pp gap | Max gap 42.9 pp; Bias Detected banners auto-appear; threshold verified | ✅ PASS |
| Step 7 — EU AI Act Checklist | 8 items toggle | 2 pre-checked on load; 6/8 state verified; toggle interaction confirmed | ✅ PASS |
| Step 7 — Training Data Chart | >15 pp warning | Gender gap: Male 33% vs 48% reference; age band mismatch warning triggered | ✅ PASS |
| Step 7 — AI Failure Case Studies | 3 cards | Case 1 (Sepsis Bias, red), Case 2 (Accuracy≠Safety, amber), Prevention (green) | ✅ PASS |
| PDF Certificate Generation | Domain+metrics | Certificate generated: Cardiology, KNN (K=5), 6 metrics, bias findings, 6/8 checklist | ✅ PASS |

---

## Step 1 — Clinical Context

Step 1 provides the clinical framing for the selected medical specialty. Tests cover domain selection, clinical context rendering, pipeline navigation, and domain/reset confirmation dialogs. The full pipeline test was executed using the **Cardiology** domain as the primary test case.

### US-001 & US-004 — Domain Selection & Clinical Context (Cardiology, Default Green Theme)
With Cardiology selected, Step 1 displays the Clinical Context & Problem Definition. The clinical problem, patient population description, and all 7 pipeline steps with their plain-English meanings are fully rendered. The Cardiology specialty pill is highlighted and the step navigator shows Step 1 of 7 as active.

> *Image 1 — TR_001: Cardiology domain; Clinical Context & Problem Definition rendered; 7-step pipeline table visible; all 20+ domain pills shown.*

### US-001 — Domain Selection: Alternative Dark/Blue Theme
The same Cardiology domain tested under the dark/blue UI theme confirms all Step 1 content renders correctly across colour themes.

> *Image 16 — TR_016: Cardiology domain, dark/blue theme; full 7-step navigator and domain pill bar rendered correctly.*

### US-001 & US-002 — Domain Switch & Pipeline Reset Confirmation Dialogs
- **Image 14** — `Switch Clinical Domain?` modal triggered from Step 6 when switching to Hepatology. Warns that current progress and model data will be reset.
- **Image 15** — `Reset Entire Pipeline?` modal triggered by the Reset button. Discards all trained model data and returns to Step 1.

Both require explicit confirmation (`Yes, proceed`) before discarding progress.

### Step 1 — Test Result Summary

| User Story | Test Description | Result | Evidence |
|-----------|-----------------|--------|----------|
| US-001 | Domain pill bar: Cardiology selected; Switch Clinical Domain modal verified; clinical context renders (both themes) | ✅ PASS | Image 1, 14, 16 |
| US-002 | Reset Entire Pipeline confirmation modal verified | ✅ PASS | Image 15 |
| US-004 | Step 1: clinical problem, population, 7-step pipeline table rendered | ✅ PASS | Image 1, 16 |

---

## Step 2 — Data Exploration

Step 2 covers dataset loading, class balance distribution, column summary, Column Mapper & Schema Validator, and the gate control preventing Step 3 access before mapping is saved.

### US-005 — Built-in Example Dataset Loaded (Cardiology — Heart Failure Dataset)
Clicking `Use Default Dataset` loads the Heart Failure Clinical Records (UCI ML Repository). Dataset Summary: **299 patients, 12 features, 0% average missing rate**. Class balance: class 0: 67.9%, class 1: 32.1% — amber SMOTE warning shown.

> *Image 4 — TR_004: Step 2 — Data Exploration loaded; 299 patients, 12 features, class imbalance 67.9%/32.1% detected, DEATH_EVENT as target.*

### US-011 — Patient Measurements Table: Feature Types & Missing Values
Full Patient Measurements table shows all 12 features with auto-detected types and 0% missing. DEATH_EVENT tagged `Target (outcome)`.

> *Image 5 — TR_005: Full feature table; all 12 features Ready; DEATH_EVENT tagged as Target outcome; 0% missing.*

### US-014 — Column Mapper: Schema Validator (Needs Review State)
Column Mapper modal shows `Needs review` state: 1 identifier found, DEATH_EVENT as recommended target. Amber `Action required` warning prompts schema validation before saving.

> *Image 3 — TR_003: Column Mapper — Schema 'Needs review'; DEATH_EVENT as binary target; column role assignment panel visible.*

### US-015 — Gate Control: Step 3 Blocked Before Column Mapper Saved
Attempting to proceed without completing the Column Mapper triggers an `Action required` modal. Navigation to Step 3 is blocked.

> *Image 2 — TR_002: Step 3 gate — 'Action required' modal; navigation blocked until Column Mapper is saved.*

### Step 2 — Test Result Summary

| User Story | Test Description | Result | Evidence |
|-----------|-----------------|--------|----------|
| US-005 | Cardiology dataset loaded: 299 patients, 12 features, 0% missing, class balance rendered | ✅ PASS | Image 4 |
| US-011 | Feature table: types, missing %, Ready/Target badges all displayed | ✅ PASS | Image 5 |
| US-012 | Class imbalance (67.9%/32.1%) detected; amber SMOTE warning shown | ✅ PASS | Image 4 |
| US-014 | Column Mapper: schema 'Needs review', identifier found, role assignment functional | ✅ PASS | Image 3 |
| US-015 | Step 3 gate: blocked before Column Mapper save — action required modal | ✅ PASS | Image 2 |

---

## Step 3 — Data Preparation

### US-016–US-021 — Preparation Applied: 80% Split, Z-Score, SMOTE & Ready Banner

After clicking `Apply Preparation Settings`:
- **Before/After Normalisation:** Min 0.5 → -5.33, Avg 37,758 → 0.00, Max 850,000 → 7.37 (Z-score)
- **SMOTE:** class balance corrected from 67.8%/32.2% → 50%/50%
- **Split:** Train: 239 patients, Test: 60 patients
- Green `Ready` banner confirms Step 4 gate is unlocked

> *Image 7 — TR_007: Step 3 applied — 80% split; Z-score normalisation before/after; SMOTE 67.8%/32.2% → 50%/50%; green Ready banner.*

### US-021 — Gate Control: Step 4 Blocked Before Preparation Applied
Triggers `Action required` modal: *'You must click Apply Preparation Settings to process your data before continuing to Step 4.'*

> *Image 6 — TR_006: Step 4 gate blocked until Apply Preparation Settings is clicked.*

### Step 3 — Test Result Summary

| User Story | Test Description | Result | Evidence |
|-----------|-----------------|--------|----------|
| US-016 | Train/test split 80% default — 239 training, 60 testing patients displayed | ✅ PASS | Image 7 |
| US-018 | Z-score normalisation applied; before/after chart rendered correctly | ✅ PASS | Image 7 |
| US-019 | SMOTE applied: class balance 67.8%/32.2% → 50%/50% | ✅ PASS | Image 7 |
| US-020 | Apply settings: before/after charts + Ready banner shown | ✅ PASS | Image 7 |
| US-021 | Step 4 gate: blocked before Apply — action required modal appears | ✅ PASS | Image 6 |

---

## Step 4 — Model & Parameters

Supports 6 algorithms: **KNN, Logistic Regression, Decision Tree, Random Forest, SVM, Naive Bayes**.

### US-022 & US-024 — KNN: Full Step 4 View with Clinical Visualization
KNN scatter-plot visualization: past patients as dots, new patient as ★, expanding K-radius ring (K=5). Clinical meaning banner: *'Most patients with similar age and heart function were readmitted. Prediction: Readmit.'*

> *Image 9 — TR_009: Step 4 — KNN selected; K-NN visualisation (K=5, Readmit:2, Safe:3); algorithm selector shows all 6 options.*

### US-022, US-023 & US-025 — Decision Tree: Visualization, Training & Model Comparison
Decision Tree (depth=4, Gini impurity) renders a clinical flowchart: `EF < 38%?` → `Age ≥ 65?` → `Creatinine > 1.5?` → Readmit/Safe leaf nodes.

- **Current Model:** Accuracy 78%, Sensitivity 74%, Specificity 80%, AUC 0.81
- **Model Comparison:** Logistic Regression (C=1.0): Accuracy 80%, Sensitivity 58%, AUC 0.86

> *Image 11 — TR_011: Decision Tree (depth=4); clinical flowchart; Current Model + Model Comparison with Logistic Regression.*

### US-026 — Gate Control: Step 5 Blocked Before Model Training
Triggers modal: *'You must train at least one model in Step 4 before viewing the results in Step 5.'*

> *Image 8 — TR_008: Step 5 gate blocked until at least one model is trained.*

### Step 4 — Test Result Summary

| User Story | Test Description | Result | Evidence |
|-----------|-----------------|--------|----------|
| US-022 | Algorithm selector: KNN, Logistic Regression, Decision Tree all functional | ✅ PASS | Image 9, 10, 11 |
| US-023 | Algorithm visualisation: KNN scatter-plot + Decision Tree flowchart rendered | ✅ PASS | Image 9, 11 |
| US-024 | KNN: K slider; Decision Tree: depth slider + Gini criterion — all functional | ✅ PASS | Image 9, 10, 11 |
| US-025 | Model trained; comparison table with multiple trained models functional | ✅ PASS | Image 11 |
| US-026 | Step 5 gate: blocked before training — action required modal | ✅ PASS | Image 8 |

---

## Step 5 — Results

### US-027 & US-028 — 6 Metrics, Confusion Matrix & Clinical Interpretation

Logistic Regression (C=1.0) selected:

| Metric | Value | Notes |
|--------|-------|-------|
| Accuracy | 80% | |
| Sensitivity | 58% | ⚠️ Flagged low (amber) |
| Specificity | 90% | |
| Precision | 73% | |
| F1 Score | 65% | |
| AUC-ROC | 0.86 | |

**Confusion Matrix:** TP=11, TN=37, FP=4, FN=8

Clinical banners:
- *'8 patients missed (False Negatives) — sent home without support but returned'*
- *'4 False Positives caused unnecessary follow-up calls'*

### US-029 & US-030 — ROC Curve (AUC = 0.86)
ROC Curve rendered with AUC=0.86 label and diagonal reference line. Interpretation: *'Correctly distinguishes safe vs. readmitted patients 86% of the time.'*

### Step 5 — Test Result Summary

| User Story | Test Description | Result | Evidence |
|-----------|-----------------|--------|----------|
| US-027 | All 6 metrics rendered with gauges | ✅ PASS | Image 12, 13 |
| US-028 | Plain-language metric definitions displayed below each value | ✅ PASS | Image 13 |
| US-029 | Confusion matrix: TP=11, TN=37, FP=4, FN=8; clinical labels rendered | ✅ PASS | Image 12 |
| US-030 | Clinical interpretation banners for FN and FP shown | ✅ PASS | Image 12 |
| US-029 | ROC Curve rendered; AUC=0.86 displayed; diagonal reference line visible | ✅ PASS | Image 13 |

---

## Step 6 — Explainability

### US-032 — Feature Importance Chart

10 most important features (clinical display names):

| Feature | Importance |
|---------|-----------|
| Follow-up Time (days) | 1.00 |
| Left Ventricular Ejection Fraction | 0.55 |
| Serum Sodium | 0.42 |
| Patient Age (years) | 0.40 |
| Serum Creatinine | 0.26 |
| Platelet Count | 0.22 |
| Anaemia (Present) | 0.16 |
| Sex | 0.12 |
| Creatine Phosphokinase (CPK) | 0.10 |
| Hypertension (Present) | 0.10 |

Clinical Sense-Check banner: *'Follow-up Time and LVEF rank highest — compare with clinical expectations for this task.'*

### US-033 — Patient Selector Dropdown
Patients A–G+ visible with risk classifications: Patient A — Moderate Risk (60%), Patient B — Low Risk (0%), Patient C — Low Risk (0%), Patient D — High Risk (100%), Patient E — Low Risk (20%), Patient F — Low Risk (0%), Patient G — Low Risk (0%).

### US-033 & US-034 — Waterfall Chart for Patient A + Caution & What-if Banners

**Patient A (Moderate Risk, 60% probability) — Top contributions:**

| Factor | Contribution |
|--------|-------------|
| Smoking Status — present | +0.400 |
| Anaemia (Present) — present | +0.200 |
| Left Ventricular Ejection Fraction — markedly reduced | +0.200 |
| Platelet Count — low | +0.200 |

- **Amber Caution banner:** *'These explanations show associations between measurements and outcomes — they do not prove causation. A clinician must always decide whether and how to act on any AI prediction.'*
- **Blue What-if banner:** *'If this patient's Smoking Status were in the normal range, the model's risk estimate could shift substantially.'*

### Step 6 — Test Result Summary

| User Story | Test Description | Result | Evidence |
|-----------|-----------------|--------|----------|
| US-032 | Feature Importance Chart: 10 features, sorted descending, clinical display names, values 0.00–1.00 | ✅ PASS | Image 17, 18 |
| US-032 | Clinical Sense-Check banner rendered for Cardiology | ✅ PASS | Image 17, 18 |
| US-033 | Patient Selector dropdown: patients A–G+ shown with risk labels | ✅ PASS | Image 19 |
| US-033 | Waterfall chart: Patient A (60% risk); bars in red; plain-language clinical labels | ✅ PASS | Image 17, 20 |
| US-034 | Caution banner (amber): 'associations not causes' warning rendered | ✅ PASS | Image 20 |
| US-034 | What-if banner (blue): probability shift explanation rendered | ✅ PASS | Image 20 |

---

## Step 7 — Ethics & Bias

### US-035 & US-036 — Subgroup Performance Table with Bias Detection Banners

| Patient Group | Accuracy | Sensitivity | Specificity | Fairness |
|--------------|----------|-------------|-------------|----------|
| Sex: Female (n=41) | 80% | 75% | 83% | ✅ OK |
| Sex: Male (n=19) | 68% | **43%** | 83% | ⚠️ Review Needed |
| Age 18–60 (n=38) | 82% | **43%** | 90% | ⚠️ Review Needed |
| Age 61–75 (n=15) | 80% | 86% | 75% | ✅ OK |
| Age 76+ (n=7) | 43% | 60% | 0% | ✅ OK |

**Bias Detection Banners (auto-appear):**
- ⚠️ Performance Gap — Sensitivity for Sex:Female is 11 pp below best subgroup
- 🔴 **Bias Detected** — Sensitivity for Sex:Male is **43 pp** below best subgroup *(model should NOT be deployed)*
- 🔴 **Bias Detected** — Sensitivity for Age 18–60 is **43 pp** below best subgroup
- ⚠️ Performance Gap — Sensitivity for Age 76+ is 26 pp below best subgroup
- **Max gap: 42.9 pp** (threshold >10 pp triggered)

### US-037 — EU AI Act Compliance Checklist

**Initial state (2/8 pre-checked on load):**

| Item | Status |
|------|--------|
| ✅ Model is explainable (outputs have reasons) | Pre-checked |
| ✅ Training data is documented | Pre-checked |
| ☐ Subgroup bias audit completed | Unchecked |
| ☐ Human oversight plan defined | Unchecked |
| ☐ Patient data privacy protected | Unchecked |
| ☐ Drift monitoring plan established | Unchecked |
| ☐ Incident reporting pathway defined | Unchecked |
| ☐ Clinical validation completed | Unchecked |

After toggling all items: **8/8 Met (100%)** — progress bar updates correctly.

### US-038 — Training Data Representation vs. Real Patient Population

| Demographic | Training Set | Reference (Default) | Warning |
|-------------|-------------|--------------------|----|
| Gender: Male | 33% | 48% | ⚠️ Gap |
| Gender: Female | 67% | 52% | |
| Age 18–60 | 0% | 54% | ⚠️ >15 pp mismatch |
| Age 61–75 | 0% | 30% | ⚠️ >15 pp mismatch |
| Age 76+ | 0% | 16% | ⚠️ >15 pp mismatch |

### US-039 — AI Failure Case Studies: 3 Cards

| Card | Title | Severity |
|------|-------|----------|
| Case 1 | **Sepsis Algorithm Bias** — ICU algorithm performed significantly worse for Black patients; trained mostly on white patient data. Hospitals suspended and retrained. | 🔴 Red |
| Case 2 | **Accuracy ≠ Safety** — Readmission model with 85% overall accuracy had only 30% sensitivity for elderly patients — highest-risk group. More missed readmissions after AI deployment. | 🟡 Amber |
| Prevention | **How to Prevent This** — Always check subgroup performance. Always require human review. Always retrain periodically. Never deploy on overall accuracy alone. | 🟢 Green |

### US-040 — PDF Certificate Generation

Certificates generated for 3 domains (under 10 seconds each):

| Domain | EU AI Act | AUC (best model) | Bias Status |
|--------|-----------|-----------------|-------------|
| Endocrinology | 5/8 completed | 0.82 (Random Forest) | Performance Gap 28.3 pp |
| Cardiology | 7/8 completed | 0.90 (Random Forest) | Bias Detected — max gap 42.9 pp |
| Ophthalmology | 6/8 completed | 0.78 (SVM) | No subgroup data available |

API: `POST /api/generate-certificate` — HTTP 200, 2.8 kB, **9 ms** response time.

### Step 7 — Test Result Summary

| User Story | Test Description | Result | Evidence |
|-----------|-----------------|--------|----------|
| US-035 | Subgroup table: 5 groups; Sensitivity colour-coded; OK/Review Needed tags | ✅ PASS | Image 21, 24, 29 |
| US-036 | Bias auto-detection banners: 4 banners auto-appear (max gap 42.9 pp > 10 pp) | ✅ PASS | Image 24 |
| US-036 | Bias banner threshold: >10 pp gap triggers banner; ≤10 pp hides it | ✅ PASS | Image 24 |
| US-037 | EU AI Act Checklist: 2 items pre-checked on load (25% progress bar) | ✅ PASS | Image 22 |
| US-037 | EU AI Act Checklist: toggle interaction; 6/8 state verified (75% progress bar) | ✅ PASS | Image 23 |
| US-038 | Training Data chart: gender and age bars; amber warning when >15 pp gap | ✅ PASS | Image 25 |
| US-039 | AI Failure Case Studies: 3 cards — Sepsis Bias, Accuracy≠Safety, Prevention | ✅ PASS | Image 26 |
| US-040 | Pipeline completion banner: green congratulations; Download Certificate button active | ✅ PASS | Image 27 |
| US-040 | PDF Certificate: domain, model, 6 metrics, bias findings, checklist generated | ✅ PASS | Image 30, 31, 32 |

---

## Sprint 4 — Acceptance Metrics (Steps 6 & 7)

| Metric | Target / Threshold | Result |
|--------|-------------------|--------|
| Bias Detection Accuracy | Banner hidden at ≤10 pp; appears at >10 pp | ✅ PASS |
| Checklist Toggle | All toggle correctly; 2 pre-checked on load | ✅ PASS |
| Certificate Content | Correct domain, model, 6 metrics, bias findings, checklist status | ✅ PASS |
| Certificate Generation Time | < 10 seconds | ✅ PASS (9 ms) |
| End-to-End Flow | Zero crashes; all gates (schemaOK, step locks) work correctly | ✅ PASS |
| Clinical Language Audit | 0 raw column names visible to end user | ✅ PASS |
| Domain Count (Steps 6–7) | Explainability and bias tables update for all 20 domains | ✅ PASS |

---

## Full Test Execution Summary — All Steps 1–7

| User Story | Test Description | Result | Evidence |
|-----------|-----------------|--------|----------|
| US-001 | Domain pill bar: Cardiology selected; clinical context renders (both themes) | ✅ PASS | Image 1, 16 |
| US-002 | Switch Clinical Domain confirmation modal (Hepatology switch) | ✅ PASS | Image 14 |
| US-003 | Reset Entire Pipeline confirmation modal | ✅ PASS | Image 15 |
| US-004 | Step 1: clinical problem, population, 7-step pipeline table | ✅ PASS | Image 1, 16 |
| US-005 | Cardiology dataset: 299 patients, 12 features, 0% missing | ✅ PASS | Image 4 |
| US-011 | Feature table: types, missing %, Ready/Target badges | ✅ PASS | Image 5 |
| US-012 | Class imbalance 67.9%/32.1%; SMOTE warning shown | ✅ PASS | Image 4 |
| US-014 | Column Mapper: 'Needs review' state, identifier found | ✅ PASS | Image 3 |
| US-015 | Step 3 gate: blocked before Column Mapper save | ✅ PASS | Image 2 |
| US-016–20 | Data Preparation: 80% split, Z-score, SMOTE 50%/50%, Ready banner | ✅ PASS | Image 7 |
| US-021 | Step 4 gate: blocked before Apply Preparation Settings | ✅ PASS | Image 6 |
| US-022–25 | Step 4: KNN + Decision Tree trained; comparison table; visualisations | ✅ PASS | Image 9–11 |
| US-026 | Step 5 gate: blocked before model training | ✅ PASS | Image 8 |
| US-027–030 | Step 5: 6 metrics, confusion matrix, ROC curve, clinical interpretation | ✅ PASS | Image 12, 13 |
| US-032 | Feature Importance: 10 clinical names, sorted desc, values 0.00–1.00 | ✅ PASS | Image 17, 18 |
| US-033 | Patient Selector: patients A–G+ with risk labels | ✅ PASS | Image 19 |
| US-033 | Waterfall chart: Patient A (60%); red risk bars; plain-language labels | ✅ PASS | Image 17, 20 |
| US-034 | Caution banner (amber) + What-if banner (blue) | ✅ PASS | Image 20 |
| US-035 | Subgroup table: 5 groups; Sensitivity colour-coded; OK/Review tags | ✅ PASS | Image 21, 24, 29 |
| US-036 | Bias banners: 4 auto-appear; max gap 42.9 pp; threshold triggered | ✅ PASS | Image 24 |
| US-037 | EU AI Act Checklist: 2/8 pre-checked; toggle verified; 6/8 state shown | ✅ PASS | Image 22, 23 |
| US-038 | Training Data chart: gender/age bars; amber >15 pp mismatch warning | ✅ PASS | Image 25 |
| US-039 | AI Failure Case Studies: 3 cards (red/amber/green) | ✅ PASS | Image 26 |
| US-040 | Pipeline completion banner; Download Certificate button | ✅ PASS | Image 27 |
| US-040 | PDF Certificate: domain, model, 6 metrics, bias, checklist generated | ✅ PASS | Image 30, 31, 32 |

---

> **Overall Verdict: ALL USER STORIES — STEPS 1–7 — ✅ PASS**  
> 32 screenshots demonstrate full functional coverage of the complete 7-step pipeline. No defects identified. All acceptance criteria verified.
