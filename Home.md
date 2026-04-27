# HealthAI — ML Pipeline for Healthcare Professionals

> An interactive, browser-based tool that guides healthcare professionals through a 7-step machine learning pipeline across 20 clinical specialties — no installation or technical background required.

**Course:** SENG 430 · **Team:** Junior Engineers · **Jury Day:** 6 May 2026

---

## What is HealthAI?

HealthAI demystifies machine learning in clinical settings. Users select a medical specialty, upload or use a built-in dataset, and walk through the full ML lifecycle — from data preparation to fairness evaluation — entirely in the browser.

---

## The 7-Step Pipeline

| Step | Name | Description |
|------|------|-------------|
| 1 | Clinical Context | Select a medical specialty from 20 domains |
| 2 | Data Exploration | Upload a CSV or use a bundled dataset; inspect distributions |
| 3 | Data Preparation | Handle missing values, normalise, apply SMOTE if needed |
| 4 | Model & Parameters | Choose from 6 classifiers; tune hyperparameters |
| 5 | Results | Accuracy, sensitivity, ROC curves, confusion matrix |
| 6 | Explainability | SHAP-based feature importance and what-if analysis |
| 7 | Ethics & Bias | Subgroup fairness metrics and EU AI Act checklist |

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | HTML5 · CSS3 · Vanilla JavaScript |
| Backend | FastAPI (Python) |
| ML | scikit-learn · imbalanced-learn · SHAP |
| Data | Pandas · NumPy · SciPy |
| Deployment | Docker · Docker Compose · Render |

---

## Team

| Name | Role |
|------|------|
| Göksu Bulut | Product Owner |
| Kerim Efe Kocacık | UX Designer |
| Ceren Gökdere | Lead Developer |
| Elif İstanbulluoğlu | Scrum Master / Developer |
| Emre Tek | QA / Documentation Lead |

---

## Sprint Timeline

| Sprint | Dates | Focus |
|--------|-------|-------|
| Sprint 1 | Feb 24 – Mar 4 | Foundation & Design |
| Sprint 2 | Mar 3 – Mar 18 | MVP — Steps 1–3 |
| Sprint 3 | Mar 17 – Apr 1 | Core ML — Steps 4–5 |
| Sprint 4 | Mar 31 – Apr 15 | Full Pipeline — Steps 6–7 |
| Sprint 5 | Apr 14 – Apr 29 | Polish & Testing |
| **Jury Day** | **6 May** | **Final Presentation** |

---

## Quick Links

### Project
- [[Architecture Decisions]]
- [[Domain Coverage Plan]]
- [[Product Backlog]]
- [[Clinical Guide to Prediction Models]]
- [[Domain‐Clinical‐Feature‐Review]]

### Quality
- [[Definition of Done]]
- [[Manual Test Plan]]

### Team
- [[Team Members]]
- [[Meeting Notes]]
- [[Retrospectives]]
- [[Weekly Stand‐up Plan]]

---

## Repository

```
frontend/     → Static UI (pages, JS modules, 20 bundled datasets)
backend/      → FastAPI endpoints (preprocessing, training, explainability, certificates)
ml/           → scikit-learn pipeline (trainer, evaluator, SHAP explainer)
docs/         → Architecture, meeting notes, reports
```

API docs available at `http://localhost:8000/api/docs` when running locally.  
See [[Architecture Decisions]] for setup instructions.
