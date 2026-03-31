# 🏥 HealthAI — Clinical Tooltip Review

> **Audience:** Clinical staff, physicians, healthcare administrators, and course reviewers  
> **Purpose:** Document the plain-language model explanations and parameter tooltips implemented in the HealthAI model training interface, together with screenshot evidence for each algorithm.  
> **Course Context:** SENG 430 — Software Quality Assurance  
> **Document Type:** Wiki Review & Evidence Report

---

## Purpose of This Page

This page documents the clinical tooltip system prepared for the HealthAI model training interface.  
Its purpose is to show that each visible algorithm parameter has been accompanied by a plain-language explanation suitable for non-technical clinical users.

This report also records the screenshot evidence used to verify the implementation across all currently available models in the interface.

---

## Scope of Review

The review covers the following prediction models available in the HealthAI training page:

- K-Nearest Neighbors (KNN)
- Logistic Regression
- Decision Tree
- Random Forest
- Support Vector Machine (SVM)
- Naïve Bayes

For each model, this page documents:

1. The plain-language model explanation shown in the UI  
2. The visible parameter controls  
3. The tooltip/helper-text content shown below those controls  
4. Screenshot evidence demonstrating the implementation

---

## Screenshot Evidence Map

| Model | Screenshot File | Evidence Covered |
|---|---|---|
| KNN | `docs/Step4_algorithms_tooltips/Knn.jpeg` | Model summary, K parameter, distance measure |
| Logistic Regression | `docs/Step4_algorithms_tooltips/Logistic_Regression.jpeg` | Model summary, C parameter, maximum iterations |
| Decision Tree | `docs/Step4_algorithms_tooltips/Decision_tree.jpeg` | Model summary, maximum depth, split criterion |
| Random Forest | `docs/Step4_algorithms_tooltips/Random_forest.jpeg` | Model summary, number of trees, maximum depth per tree |
| SVM | `docs/Step4_algorithms_tooltips/SVM.jpeg` | Model summary, kernel, C parameter |
| Naïve Bayes | `docs/Step4_algorithms_tooltips/Naive_Bayes.jpeg` | Model summary, general explanation block, variance smoothing |

---

## How HealthAI Explains Models to Clinical Users

HealthAI is designed as a decision-support tool.  
Instead of presenting machine-learning settings in purely technical terms, the interface explains each model and parameter using plain clinical language.

The goal is not to teach algorithm theory in depth, but to help a clinician understand:

- what the model is doing,
- what each setting changes,
- and how that setting may affect the behavior of predictions.

> **Important:** The model outputs are intended to support clinical judgement, not replace it.

---

## Model Review

### K-Nearest Neighbors (KNN)

#### Clinical Summary

KNN is explained as a model that finds the most similar past patients and predicts based on their outcomes.  
The interface frames similarity in a clinically understandable way by focusing on comparable patient cases rather than mathematical distance alone.

#### Parameters Reviewed

##### K — Number of Similar Patients to Compare
This parameter is presented as the number of similar patients used for prediction.

The explanation shown in the UI communicates that:

- lower K focuses on very similar patients,
- higher K includes more patients,
- and values around 5–7 provide a reasonable starting point.

##### Distance Measure (How “Similarity” Is Calculated)
The interface also includes a distance-measure selector.  
In the reviewed screenshot, the selected option is:

- **Euclidean (straight-line distance) — recommended**

This allows the user to understand that the model has a rule for determining which patients count as similar.

#### Screenshot Evidence

![KNN](https://raw.githubusercontent.com/cgokdere/HealthAi_juniorEngineers/main/docs/Step4_algorithms_tooltips/Knn.png)

**Evidence shown in screenshot:**
- model explanation visible,
- K parameter visible,
- K helper text visible,
- distance-measure selector visible.

---

### Logistic Regression

#### Clinical Summary

Logistic Regression is presented as a model that converts measurements into a readmission probability through an S-curve.  
The explanation is structured to help the user see the model as a risk-scoring mechanism rather than as an abstract equation.

#### Parameters Reviewed

##### C — Regularisation Strength
The UI explains that:

- low C makes the model consider symptoms more evenly,
- high C allows the model to rely more strongly on a single symptom if it appears predictive.

This explanation helps frame the setting in terms of prediction behavior rather than implementation detail.

##### Maximum Iterations (How Long to Train)
The interface also includes a **Maximum Iterations** setting.  
This parameter indicates how long the model is allowed to continue refining itself during training.

Even when users do not understand the underlying optimization process, the label makes its purpose understandable in operational terms.

#### Screenshot Evidence

![Logistic Regression](https://raw.githubusercontent.com/cgokdere/HealthAi_juniorEngineers/main/docs/Step4_algorithms_tooltips/Logistic_Regression.png)

**Evidence shown in screenshot:**
- model explanation visible,
- C parameter visible,
- C helper text visible,
- Maximum Iterations parameter visible.

---

### Decision Tree

#### Clinical Summary

Decision Tree is explained as a sequence of Yes/No questions about patient measurements.  
This is one of the most clinically accessible explanations in the interface because it matches the logic of flowcharts and rule-based triage.

#### Parameters Reviewed

##### Maximum Depth — How Many Questions the Model Can Ask
The tooltip text explains that a deeper tree asks more questions, while an overly deep tree may start memorizing training patients and fail on new ones.

This makes the trade-off understandable in plain language:
- deeper tree = more detail,
- too deep = worse generalization.

##### Split Criterion (How to Choose the Best Question)
The interface also includes a split-criterion selector.  
In the reviewed screenshot, the selected option is:

- **Gini impurity — most common choice**

This setting is shown as the method used to decide which question the tree should ask next.

#### Screenshot Evidence

![Decision Tree](https://raw.githubusercontent.com/cgokdere/HealthAi_juniorEngineers/main/docs/Step4_algorithms_tooltips/Decision_tree.png)

**Evidence shown in screenshot:**
- model explanation visible,
- maximum depth parameter visible,
- maximum depth helper text visible,
- split-criterion selector visible.

---

### Random Forest

#### Clinical Summary

Random Forest is explained as a committee of many independent decision trees where the majority vote wins.  
This description is clinically effective because it communicates stability and consensus without requiring technical background.

#### Parameters Reviewed

##### Number of Trees
The tooltip explanation tells the user that:

- more trees lead to more stable predictions,
- but training becomes slower,
- and the final result is based on majority voting.

##### Maximum Depth Per Tree
The interface also includes **Maximum Depth Per Tree**.  
Its helper text explains that this is similar to a single Decision Tree and controls how complex each voting “doctor” is allowed to become.

This analogy is effective because it translates ensemble behavior into a familiar team-decision concept.

#### Screenshot Evidence

![Random Forest](https://raw.githubusercontent.com/cgokdere/HealthAi_juniorEngineers/main/docs/Step4_algorithms_tooltips/Random_forest.png)

**Evidence shown in screenshot:**
- model explanation visible,
- number-of-trees parameter visible,
- number-of-trees helper text visible,
- maximum-depth-per-tree parameter visible,
- maximum-depth-per-tree helper text visible.

---

### Support Vector Machine (SVM)

#### Clinical Summary

SVM is presented as a model that draws the widest margin boundary between readmitted and non-readmitted patients.  
The explanation links the boundary concept to a visible separation between patient groups, which supports clinical interpretability.

#### Parameters Reviewed

##### Kernel (Shape of the Decision Boundary)
The interface includes a kernel selector.  
In the reviewed screenshot, the selected option is:

- **RBF — Radial (best for most clinical data)**

This allows the user to understand that the model can change the shape of the boundary used to separate groups.

##### C — How Strictly to Fit Training Patients
The helper text explains that:

- low C allows a wider and looser boundary,
- high C forces the model to fit training patients more strictly,
- and very strict fitting may risk memorization.

This makes the setting understandable as a trade-off between flexibility and strictness.

#### Screenshot Evidence

![SVM](https://raw.githubusercontent.com/cgokdere/HealthAi_juniorEngineers/main/docs/Step4_algorithms_tooltips/SVM.png)

**Evidence shown in screenshot:**
- model explanation visible,
- kernel selector visible,
- C parameter visible,
- C helper text visible.

---

### Naïve Bayes

#### Clinical Summary

Naïve Bayes is described as a model that combines each measurement’s independent contribution to the final probability.  
The interface also emphasizes that it is fast, works well even with small datasets, and is useful as a baseline comparison.

#### Parameters Reviewed

##### General Plain-Language Guidance
Unlike the other models, Naïve Bayes presents a broad explanatory helper block rather than multiple interactive parameter sections.

The explanation communicates that:
- the model evaluates measurements independently,
- it is computationally lightweight,
- and it is appropriate as a comparison baseline.

##### Variance Smoothing
The interface shows:

- **Variance smoothing: 1e-9**

This value is visible directly in the reviewed screenshot and serves as the model’s visible parameter-related configuration item.

#### Screenshot Evidence

![Naive Bayes](https://raw.githubusercontent.com/cgokdere/HealthAi_juniorEngineers/main/docs/Step4_algorithms_tooltips/Naive_Bayes.png)

**Evidence shown in screenshot:**
- model explanation visible,
- plain-language helper block visible,
- variance smoothing value visible.

---

## Parameter Coverage Summary

| Model | Visible Parameters / Controls |
|---|---|
| KNN | K, Distance Measure |
| Logistic Regression | C, Maximum Iterations |
| Decision Tree | Maximum Depth, Split Criterion |
| Random Forest | Number of Trees, Maximum Depth Per Tree |
| SVM | Kernel, C |
| Naïve Bayes | General helper block, Variance Smoothing |

---

## Acceptance Criteria Mapping

### Plain-Language Explanations
The reviewed interface provides plain-language descriptions for all six models.  
Each explanation is written to help clinical users understand the role of the model without needing a machine-learning background.

### Parameter-Level Guidance
Each reviewed model screen includes either:

- a direct helper/tooltip block under the parameter, or
- a visible plain-language explanation covering the relevant model setting.

### Screenshot Evidence
A screenshot has been captured for each model and linked in this page as implementation evidence.

### Documentation Added
This wiki page serves as the formal documentation record for the implemented tooltip system.

---

## Review Notes

### Strengths
- All six models are documented.
- Each screen includes a visible explanation block.
- Most configurable models include parameter-specific helper text directly below the controls.
- Screenshot evidence clearly supports the implementation.

### Observations
- Some models expose more parameter-level guidance than others.
- Naïve Bayes is intentionally simpler and therefore has less parameter detail than the other models.
- The interface is strongest when it uses clinical analogies such as “similar patients,” “committee,” or “questions.”

### Recommended Follow-Up
- Keep terminology as consistent as possible across models.
- If future parameters are added, each should include a matching plain-language helper text block.
- Instructor sign-off can be added below after final review.

---

## Instructor Validation Section

### Reviewer Checklist

| Item | Status |
|---|---|
| All six models include a plain-language explanation | ☐ |
| All visible parameter areas include user guidance | ☐ |
| Screenshot evidence exists for each model | ☐ |
| Wiki documentation has been completed | ☐ |
| Tooltip language is understandable for clinical users | ☐ |

### Reviewer Comments

> _Add instructor or reviewer comments here._

### Sign-Off

| Field | Entry |
|---|---|
| Reviewed By | __________________ |
| Date | __________________ |
| Verdict | ☐ Approved / ☐ Revisions Needed |

---

## Final Conclusion

The HealthAI model training interface now includes documented clinical tooltip guidance for all currently visible model sections.  
Based on the reviewed screenshots, the implementation covers the main explanatory block for each model and the visible parameter guidance associated with it.

This page provides the formal wiki record of that implementation and can be used both as project documentation and as review evidence for SENG 430.