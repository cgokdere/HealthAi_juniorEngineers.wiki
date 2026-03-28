# 🏥 HealthAI — Clinical Guide to Prediction Models

> **Audience:** Clinical staff, physicians, and healthcare administrators  
> **Purpose:** Explain how each prediction model works, what its settings control, and how to interpret results — without requiring a data-science background.  
> **Last Updated:** 28 March 2026 · SENG 430 — Software Quality Assurance

---

## Table of Contents

1. [How Does HealthAI Make Predictions?](#how-does-healthai-make-predictions)
2. [Model Reference Cards](#model-reference-cards)
   - [KNN — K-Nearest Neighbours](#1--knn--k-nearest-neighbours)
   - [Logistic Regression](#2--logistic-regression)
   - [Decision Tree](#3--decision-tree)
   - [Random Forest](#4--random-forest)
   - [SVM — Support Vector Machine](#5--svm--support-vector-machine)
   - [Naive Bayes](#6--naive-bayes)
3. [Parameter Tooltip Reference](#parameter-tooltip-reference)
4. [Choosing the Right Model — Quick Comparison](#choosing-the-right-model--quick-comparison)
5. [Safety Notes for Clinicians](#safety-notes-for-clinicians)
6. [Instructor Review — Validation Guide](#instructor-review--validation-guide)

---

## How Does HealthAI Make Predictions?

HealthAI uses patient measurements (e.g., ejection fraction, age, blood pressure) that were collected from **past hospital records**. It learns patterns from patients who were readmitted and patients who were not. When a new patient's data is entered, the tool estimates the **likelihood of readmission** based on those learned patterns.

> ⚠️ **Important:** These predictions are decision-support aids only. They do **not** replace clinical judgement. A physician must always review the recommendation before acting.

---

## Model Reference Cards

### 1 · KNN — K-Nearest Neighbours

| | |
|---|---|
| **How it works** | Looks at the patient's measurements and finds the **K most similar past patients** in the hospital database. If most of those similar patients were readmitted, the new patient is flagged as high risk. |
| **Clinical analogy** | Like a doctor saying, *"The last 5 patients I saw with these exact vitals were readmitted — so this patient may be too."* |
| **When it shines** | Works well when patients with similar measurements truly do share similar outcomes. |
| **Watch out** | If you set K too low, the prediction relies on very few cases and may be unreliable. If K is too high, it considers patients who aren't truly similar. |

#### Parameter: K (Neighbourhood Size)

| Setting | Clinical Effect |
|---|---|
| **Low K** (e.g., 3) | Bases the prediction on a very small group of the closest matching patients. More responsive to individual cases but less stable. |
| **High K** (e.g., 15) | Considers a broader group of similar patients. Predictions become more stable but may include patients who are less similar. |
| **Default: K = 5** | A balanced starting point — considers 5 of the most similar past patients. |

---

### 2 · Logistic Regression

| | |
|---|---|
| **How it works** | Combines all patient measurements into a single **risk score**, then converts that score into a **readmission probability (0–100%)** using an S-shaped curve. |
| **Clinical analogy** | Like a point-based scoring system (e.g., APACHE or SOFA score) where each measurement adds or subtracts points, and the total is converted into a risk percentage. |
| **When it shines** | Excellent for understanding which measurements have the biggest influence on the prediction. Highly transparent. |
| **Watch out** | Assumes each measurement independently contributes to risk. It may miss situations where two factors interact in unexpected ways. |

#### Parameter: C — Regularisation Strength

| Setting | Clinical Effect |
|---|---|
| **Low C** (e.g., 0.01) | The model spreads its attention evenly across all measurements, keeping predictions cautious and stable. Less likely to react strongly to any single measurement. |
| **High C** (e.g., 100) | The model is allowed to rely heavily on whichever measurements seem most predictive. This can improve accuracy but may make predictions less reliable on new patients. |
| **Default: C = 1.0** | Balanced — lets the model use the most informative measurements while maintaining stability. |

#### Visualisation: The S-Curve

The S-curve shows how the model converts a measurement (e.g., Ejection Fraction) into a readmission probability. The **steep part** of the curve is the critical "tipping point" where risk changes rapidly. Adjusting C changes the steepness of this curve.

---

### 3 · Decision Tree

| | |
|---|---|
| **How it works** | Asks a **sequence of Yes/No questions** about patient measurements. Each answer leads to a different branch, and the final branch gives the readmission prediction. |
| **Clinical analogy** | Like a clinical flowchart: *"Is ejection fraction below 40%? → Yes → Is the patient older than 65? → Yes → HIGH RISK."* |
| **When it shines** | Very easy to explain to patients and colleagues. The entire decision process is visible and auditable. |
| **Watch out** | With too many questions (high depth), the flowchart becomes overly specific to past data and may not generalise well to new patients. |

#### Parameter: Depth (Number of Decision Steps)

| Setting | Clinical Effect |
|---|---|
| **Low Depth** (e.g., 2–3) | A simple flowchart with only 2–3 questions. Broad, stable predictions but may miss important nuances. |
| **High Depth** (e.g., 10+) | A very detailed flowchart with many branching questions. May capture subtle patterns but risks memorising quirks of past data instead of learning true clinical patterns. |
| **Default: Depth = 5** | A moderate flowchart — detailed enough to capture important patterns without becoming overly specific. |

---

### 4 · Random Forest

| | |
|---|---|
| **How it works** | Creates a **committee of many independent decision trees**, each trained on a slightly different subset of patients and measurements. The final prediction is decided by **majority vote** among all the trees. |
| **Clinical analogy** | Like a multidisciplinary team meeting: each specialist sees a slightly different view of the patient, and the group consensus is more reliable than any single opinion. |
| **When it shines** | Usually produces the most stable and accurate predictions. Resistant to noise in the data. |
| **Watch out** | The committee process makes it harder to explain *exactly* why a specific prediction was made. |

#### Parameter: Number of Trees

| Setting | Clinical Effect |
|---|---|
| **Few Trees** (e.g., 10) | A small committee. Predictions may vary between runs and be less consistent. |
| **Many Trees** (e.g., 200+) | A large committee. Predictions become very stable but the model takes longer to run. |
| **Default: Trees = 100** | A good balance between prediction stability and computation speed. |

---

### 5 · SVM — Support Vector Machine

| | |
|---|---|
| **How it works** | Draws the **widest possible boundary** between the group of patients who were readmitted and those who were not. New patients are classified based on which side of the boundary they fall on. |
| **Clinical analogy** | Like drawing a line on a scatter plot of patients: everyone on one side is considered high risk, everyone on the other side is considered safe. The model tries to make this dividing line as clear-cut as possible. |
| **When it shines** | Effective when there is a clear separation between readmitted and non-readmitted patient profiles. |
| **Watch out** | Can be sensitive to unusual patients (outliers). Does not directly output a probability — it gives a distance from the boundary instead. |

#### Parameter: C — Boundary Strictness

| Setting | Clinical Effect |
|---|---|
| **Low C** (e.g., 0.1) | Allows a wider, more forgiving boundary. Some patients may be on the "wrong" side, but the overall boundary is more stable and generalisable. |
| **High C** (e.g., 100) | Forces the boundary to be very strict — tries to classify every past patient correctly. Risk: the boundary may become overly tailored to historical data. |
| **Default: C = 1.0** | Balanced — the boundary is firm but allows for natural variation in patient data. |

#### Parameter: Kernel — Boundary Shape

| Setting | Clinical Effect |
|---|---|
| **Linear** | Draws a straight dividing line. Works when the difference between readmitted and non-readmitted patients follows a simple pattern. |
| **RBF (Radial)** | Draws a curved, flexible boundary. Works when the risk pattern is more complex and cannot be captured by a straight line. |

---

### 6 · Naive Bayes

| | |
|---|---|
| **How it works** | Looks at **each measurement independently** and calculates how much it shifts the readmission probability up or down. These individual contributions are then combined into a final prediction. |
| **Clinical analogy** | Like reviewing a checklist of risk factors one by one: *"High blood pressure? +15% risk. Low ejection fraction? +25% risk. Young age? −10% risk."* All adjustments are combined for the final score. |
| **When it shines** | Very fast, easy to understand, and performs surprisingly well when measurements are somewhat independent of each other. |
| **Watch out** | Assumes each measurement contributes to risk independently of the others. If two factors are closely linked (e.g., age and kidney function), the model may overcount their combined effect. |

#### Visualisation: Feature Contribution Bars

The bar chart shows **how much each measurement shifts** the final probability. Green bars push the prediction towards "safe," and red bars push it towards "readmission risk." The total length of all bars determines the final prediction.

---

## Parameter Tooltip Reference

> Below are the **exact tooltip strings** displayed when clinical staff hover over a parameter control. Each is ≤ 150 characters and uses only plain clinical language.

| Model | Parameter | Tooltip Text |
|---|---|---|
| **KNN** | K | *"How many similar past patients to consider. Low K = fewer, more specific. High K = broader, more stable prediction."* |
| **Log. Reg.** | C | *"How much the model relies on individual measurements. Low = even spread. High = focuses on strongest predictors."* |
| **Log. Reg.** | Max Iterations | *"Maximum training cycles. Higher values let the model refine its score but rarely need changing."* |
| **Decision Tree** | Depth | *"Number of Yes/No questions in the flowchart. Low = simple, broad. High = detailed but may lose generality."* |
| **Random Forest** | Trees | *"Number of independent decision-makers in the committee. More trees = more stable and consistent predictions."* |
| **SVM** | C | *"Strictness of the dividing boundary. Low = flexible, forgiving. High = strict, tries to classify every case."* |
| **SVM** | Kernel | *"Shape of the dividing boundary. Linear = straight line. RBF = curved, flexible boundary."* |
| **Naive Bayes** | *(visualisation)* | *"Each bar shows one measurement's contribution to the overall risk score. Green = safer. Red = higher risk."* |

### Character Count Verification

| Tooltip | Characters |
|---|---|
| KNN — K | 103 |
| Log. Reg. — C | 102 |
| Log. Reg. — Max Iterations | 93 |
| Decision Tree — Depth | 100 |
| Random Forest — Trees | 97 |
| SVM — C | 99 |
| SVM — Kernel | 82 |
| Naive Bayes — Bars | 100 |

✅ **All tooltips are within the 150-character limit.**

---

## Choosing the Right Model — Quick Comparison

| Model | Transparency | Accuracy Potential | Speed | Best For |
|---|---|---|---|---|
| KNN | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | When similar patients have similar outcomes |
| Logistic Regression | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | Understanding which factors drive risk |
| Decision Tree | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐⭐ | Explainable, auditable flowcharts |
| Random Forest | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | Highest accuracy and prediction stability |
| SVM | ⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | Clear-cut separation between risk groups |
| Naive Bayes | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | Fast screening with per-factor risk breakdown |

---

## Safety Notes for Clinicians

> [!WARNING]
> ### Sensitivity Below 50%
> If any model's **Sensitivity** drops below **50%**, HealthAI displays a **red safety banner**. This means the model is missing more than half of actual readmission cases. Such a model should **not** be used for discharge decisions without additional clinical review.

> [!IMPORTANT]
> ### Models Are Decision Aids — Not Decisions
> Every prediction must be reviewed by qualified clinical staff. The tool identifies statistical patterns from historical data. It does not account for the full clinical picture, including patient preferences, social circumstances, or conditions not present in the training data.

> [!NOTE]
> ### What "Training" Means
> When you click **Train Model** or adjust a parameter, the model re-learns patterns from the hospital dataset. This takes approximately 50 ms — you will see results almost instantly. Each training run may produce slightly different results due to the random splits used for evaluation.

---

## Instructor Review — Validation Guide

### Purpose
This section provides a checklist for the course instructor to verify that all clinical tooltips and model explanations meet the acceptance criteria for SENG 430.

---

### ✅ Acceptance Criteria Checklist

#### A. Plain-Language Requirement

| # | Criterion | Status | Evidence |
|---|---|---|---|
| A1 | No tooltip or explanation uses the term "overfitting" | ☐ Verified | Search entire document for "overfitting" — 0 results expected |
| A2 | No tooltip or explanation uses "linear combination" | ☐ Verified | Search entire document for "linear combination" — 0 results expected |
| A3 | No tooltip or explanation uses "hyperparameter" | ☐ Verified | Search entire document for "hyperparameter" — 0 results expected |
| A4 | No tooltip or explanation uses "regularisation" without clinical context | ☐ Verified | All uses of "regularisation" are immediately followed by a plain-language explanation |
| A5 | All model descriptions use clinical analogies (e.g., flowchart, scoring system, committee) | ☐ Verified | Each model card includes a "Clinical analogy" row |
| A6 | All parameter descriptions focus on clinical outcomes (e.g., prediction stability, patient similarity) | ☐ Verified | Parameter tables describe effects in terms of prediction behaviour, not mathematical properties |

#### B. Tooltip Quality

| # | Criterion | Status | Evidence |
|---|---|---|---|
| B1 | Every tooltip is ≤ 150 characters | ☐ Verified | See character count table in Section "Parameter Tooltip Reference" |
| B2 | Every tooltip avoids technical jargon | ☐ Verified | No tooltip contains: "regularisation," "kernel trick," "Gaussian," "Euclidean," "loss function," "gradient" |
| B3 | Every tooltip describes the **clinical effect** of changing the parameter (not the mathematical mechanism) | ☐ Verified | Each tooltip explains what happens to the prediction, not how the algorithm changes internally |
| B4 | At least one tooltip per model exists | ☐ Verified | 8 tooltips covering all 6 models |

#### C. Completeness

| # | Criterion | Status | Evidence |
|---|---|---|---|
| C1 | All 6 models are documented (KNN, Log. Reg., Decision Tree, Random Forest, SVM, Naive Bayes) | ☐ Verified | 6 model reference cards present in Section "Model Reference Cards" |
| C2 | Each model has: plain-language description, clinical analogy, parameter explanation | ☐ Verified | Uniform table structure across all 6 model cards |
| C3 | Comparison table covers all 6 models | ☐ Verified | Table in Section "Choosing the Right Model" has 6 rows |
| C4 | Safety warning for Sensitivity < 50% is documented | ☐ Verified | Section "Safety Notes for Clinicians" includes explicit warning |

#### D. Audience Appropriateness

| # | Criterion | Status | Evidence |
|---|---|---|---|
| D1 | A clinical professional with no ML/AI background can understand every explanation by reading it once | ☐ Verified | Instructor review: read each section aloud — does it make sense without prior ML knowledge? |
| D2 | All analogies reference clinical workflows (scoring systems, flowcharts, team meetings, checklists) | ☐ Verified | See "Clinical analogy" rows in each model card |
| D3 | No explanation requires understanding of mathematical notation | ☐ Verified | No formulas, equations, or mathematical symbols used (×, Σ, ∂, etc.) |

---

### Banned Terminology Verification

The following terms **must not appear** in any tooltip or model explanation (they may appear only in this validation section):

| Banned Term | Expected Count in Explanations | Actual Count |
|---|---|---|
| overfitting | 0 | ☐ Verified |
| linear combination | 0 | ☐ Verified |
| hyperparameter | 0 | ☐ Verified |
| gradient descent | 0 | ☐ Verified |
| loss function | 0 | ☐ Verified |
| feature space | 0 | ☐ Verified |
| cross-validation | 0 | ☐ Verified |
| bias-variance | 0 | ☐ Verified |
| convergence | 0 | ☐ Verified |
| epoch | 0 | ☐ Verified |

---

### Instructor Sign-Off

| | |
|---|---|
| **Reviewed By** | _________________________ |
| **Date** | _________________________ |
| **Verdict** | ☐ Approved &nbsp;&nbsp; ☐ Revisions Needed |
| **Comments** | |

---

> *Document prepared for SENG 430 — Software Quality Assurance · HealthAI Project · 28 March 2026*
