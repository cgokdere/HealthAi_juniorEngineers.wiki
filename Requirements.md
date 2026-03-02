Project Requirements & Product Backlog
This document defines the complete functional requirements for the Healthcare ML Visualization Tool. Each story includes specific Acceptance Criteria (AC) to ensure quality and clinical safety.

🚦 MoSCoW Priority Legend
Must Have (M): Critical for core functionality and Sprint 1 delivery.

Should Have (S): Important features planned for subsequent iterations.

Could Have (C): Desirable features for enhanced user experience.

🌐 Global & Step 1: Clinical Context
US-001: Select medical specialty (M)

AC: Given I am on the home screen, When I click a specialty pill, Then that specialty becomes active.

US-002: Confirm specialty switch (M)

AC: Given progress is beyond Step 1, When I click a different pill, Then a confirmation dialog warns that progress will reset.

US-003: Privacy notice visibility (M)

AC: Given any screen, Then a notice stating "uploaded data remains in browser" is visible.

US-004: Display Clinical Context (M)

AC: Given a specialty is selected, When I open Step 1, Then I see descriptions of the clinical problem, population, and predicted outcome.

US-041: Domain Reference PDF (M)

AC: Given Step 1 or Help menu, When I click download, Then a 1-page PDF with 20 domains and source URLs is generated.

📊 Step 2: Data Exploration
US-005: Use built-in example dataset (M)

AC: Given Step 2, When I select "Use example", Then the specialty-specific dataset is loaded automatically.

US-006: Upload custom CSV dataset (M)

AC: Given Step 2, When I upload a valid .csv (max 50MB, min 10 rows), Then a success message with row/column counts appears.

US-007: Validate CSV format (M)

AC: Given a non-CSV file, When I upload, Then it is rejected with an explanatory error.

US-008: Enforce 50MB size limit (M)

AC: Given a file > 50MB, When I upload, Then the file is rejected.

US-009: Enforce minimum 10 rows (M)

AC: Given a dataset < 10 rows, When uploaded, Then the dataset is rejected.

US-010: Require numeric measurement column (M)

AC: Given no numeric columns exist, When uploaded, Then the tool rejects the file.

US-011: Display missing value indicators (M)

AC: When I view the column summary, Then columns with missing values are clearly highlighted.

US-012: Display outcome distribution (M)

AC: When data is loaded, Then I see counts for each outcome category.

US-013: Display class imbalance warning (M)

AC: Given a rare outcome category, When viewing Step 2, Then a warning explains the risk of imbalance.

US-014: Map target and measurement columns (M)

AC: Given Step 2, When I open Column Mapper, Then I can assign exactly one Target and multiple Measurements.

US-015: Gate Step 3 (M)

AC: When Column Mapper is not saved, Then Step 3 remains locked.

⚙️ Step 3: Data Preparation
US-016: Adjust training/testing split (M)

AC: When I move the slider, Then the split percentages and row counts update in the UI.

US-017: Select missing value handling (M)

AC: I can select Median, Mode, or Remove Patients as a strategy.

US-018: Select normalization method (M)

AC: I can choose Z-score, Min-Max, or None to rescale clinical measurements.

US-019: Enable SMOTE (S)

AC: Given imbalance, When I enable SMOTE, Then synthetic examples are created only in the training set.

US-020: Apply preparation & show comparison (M)

AC: When I click "Apply", Then a before/after view shows the impact on data scaling and missing counts.

US-021: Gate Step 4 (M)

AC: When preparation is not applied, Then Step 4 remains locked.

🤖 Step 4: Model & Parameters
US-022: Select one of six ML models (M)

AC: I can select KNN, SVM, Decision Tree, Random Forest, Logistic Regression, or Naive Bayes.

US-023: Enable Auto-Retrain by default (M)

AC: When I open Step 4, Auto-Retrain is enabled, and results update instantly when parameters change.

US-024: Manual training option (M)

AC: When Auto-Retrain is off, I can click "Train Model" to update the logic manually.

US-025: Add models to comparison table (M)

AC: When I click "+ Compare", the model metrics (Accuracy, Sensitivity, etc.) are added to a side-by-side table.

US-026: Gate Step 5 (M)

AC: When no model is trained, Then Step 5 remains locked.

📈 Step 5: Results
US-027: Performance measures with explanations (M)

AC: I see 6 metrics (Accuracy, Sensitivity, Specificity, etc.) with clinical plain-language meanings.

US-028: Confusion matrix with clinical labels (M)

AC: A 2x2 matrix shows True/False Positives and Negatives with clinical risk descriptions.

US-029: ROC Curve visualization (S)

AC: An interactive chart shows discrimination performance with interpretation guidance.

US-030: Low-sensitivity warning (M)

AC: Given Sensitivity < 50%, Then a red warning suggests returning to parameter tuning.

💡 Step 6: Explainability
US-031: Gate Step 6 (M)

AC: Step 6 remains locked until evaluation results from Step 5 are available.

US-032: Global feature importance (M)

AC: A ranked bar chart shows which clinical features mattered most using readable names.

US-033: Single-patient waterfall explanation (M)

AC: When a patient is selected, a waterfall chart shows factors increasing or decreasing their specific risk.

US-034: Association-not-causation reminder (M)

AC: A clear notice explains that AI shows statistical patterns, not biological proof of causation.

⚖️ Step 7: Ethics & Bias
US-035: Subgroup performance table (M)

AC: Performance is broken down by Gender (Male/Female) and Age (18-60, 61-75, 76+).

US-036: Bias warning (M)

AC: Given a sensitivity gap > 10% between a subgroup and average, Then a bias warning banner appears.

US-037: EU AI Act checklist (M)

AC: An 8-item checklist allows verification of compliance with automatic pre-checks for Steps 2 and 6.

US-038: Training representation comparison (M)

AC: A chart compares dataset demographics vs. hospital population to detect gaps.

US-039: Real-world AI failure case studies (S)

AC: Three examples are provided explaining risks and mitigation in clinical AI.

🎓 Certificate
US-040: Download summary certificate (M)

AC: Given all steps are complete, When I click download, Then a PDF containing specialty, model, and all findings is generated.