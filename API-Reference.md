# API Reference

> **Base URL (Production):** `https://healthai-juniorengineers-1.onrender.com`
> **Base URL (Local):** `http://127.0.0.1:8000`
> **Interactive Docs:** `http://127.0.0.1:8000/api/docs` (FastAPI Swagger UI)
> **Backend:** FastAPI (Python) · **Auth:** None (session-scoped, stateless)

---

## Overview

| Method | Endpoint | Description | Status |
|--------|----------|-------------|--------|
| POST | `/api/prepare` | Imputation, normalisation, train/test split, optional SMOTE | ✅ Implemented |
| POST | `/api/train` | Train one of 6 classifiers, returns metrics + ROC points | ✅ Implemented |
| POST | `/api/explain` | SHAP-based global feature importance | ✅ Implemented |
| POST | `/api/explain/local` | Single-patient waterfall explanation | ✅ Implemented |
| POST | `/api/bias-check` | Subgroup fairness metrics (gender, age) | ✅ Implemented |
| GET | `/api/certificate` | Generate PDF summary certificate | ✅ Implemented |
| POST | `/api/schema/validate` | Validate uploaded CSV schema | ✅ Implemented |
| GET | `/api/docs` | Auto-generated FastAPI documentation | ✅ Always available |

---

## Endpoints

### POST `/api/prepare`

Preprocesses the uploaded dataset: handles missing values, normalises features, splits into train/test sets, and optionally applies SMOTE for class imbalance.

**Request Body**

```json
{
  "dataset": [...],
  "columnRoles": {
    "age": "numeric",
    "gender": "category",
    "patient_id": "ignore",
    "outcome": "target"
  },
  "targetCol": "outcome",
  "missingStrategy": "mean",
  "normalization": "minmax",
  "testSize": 0.2,
  "applySmote": true
}
```

| Field | Type | Values | Description |
|-------|------|--------|-------------|
| `dataset` | array | — | Parsed CSV rows as JSON objects |
| `columnRoles` | object | `numeric` / `category` / `ignore` / `target` | Role assigned to each column |
| `targetCol` | string | — | Name of the target column |
| `missingStrategy` | string | `mean` / `median` / `mode` / `drop` | Missing value imputation strategy |
| `normalization` | string | `minmax` / `standard` / `none` | Feature scaling method |
| `testSize` | float | 0.1 – 0.5 | Fraction of data for test set |
| `applySmote` | boolean | `true` / `false` | Apply SMOTE oversampling to training set only |

**Response**

```json
{
  "trainSize": 240,
  "testSize": 60,
  "features": ["age", "bmi", "glucose"],
  "classDistribution": { "0": 180, "1": 60 },
  "smoteApplied": true,
  "normalizer": "minmax"
}
```

---

### POST `/api/train`

Trains one of six scikit-learn classifiers on the preprocessed dataset and returns evaluation metrics and ROC curve data.

**Request Body**

```json
{
  "modelType": "rf",
  "params": {
    "n_estimators": 100,
    "max_depth": 5
  }
}
```

| Field | Type | Values | Description |
|-------|------|--------|-------------|
| `modelType` | string | `knn` / `svm` / `dt` / `rf` / `lr` / `nb` | Classifier to train |
| `params` | object | — | Model-specific hyperparameters (see below) |

**Model Parameters**

| Model | Key Parameters |
|-------|---------------|
| `knn` | `n_neighbors` (int) |
| `svm` | `C` (float), `kernel` (`linear` / `rbf` / `poly`) |
| `dt` | `max_depth` (int), `min_samples_split` (int) |
| `rf` | `n_estimators` (int), `max_depth` (int) |
| `lr` | `C` (float), `max_iter` (int) |
| `nb` | *(no tunable params)* |

**Response**

```json
{
  "modelType": "rf",
  "accuracy": 0.883,
  "sensitivity": 0.791,
  "specificity": 0.921,
  "f1": 0.834,
  "auc": 0.912,
  "confusionMatrix": [[55, 5], [12, 48]],
  "rocPoints": [
    { "fpr": 0.0, "tpr": 0.0 },
    { "fpr": 0.05, "tpr": 0.62 },
    ...
  ]
}
```

> **Safety note:** If `sensitivity` < 0.70, the frontend displays a low-sensitivity warning to alert clinicians that high-risk patients may be missed.

---

### POST `/api/explain`

Returns global feature importance using SHAP values, with clinical display names instead of raw column names.

**Request Body**

```json
{
  "modelType": "rf",
  "topN": 10
}
```

**Response**

```json
{
  "features": [
    { "name": "Blood Glucose Level", "importance": 0.312 },
    { "name": "BMI", "importance": 0.241 },
    { "name": "Age", "importance": 0.198 }
  ]
}
```

---

### POST `/api/explain/local`

Returns a single-patient SHAP waterfall explanation showing which features pushed the prediction toward or away from the positive class.

**Request Body**

```json
{
  "modelType": "rf",
  "patientIndex": 3
}
```

**Response**

```json
{
  "baseValue": 0.42,
  "patientPrediction": 0.81,
  "contributions": [
    { "name": "Blood Glucose Level", "value": 0.28 },
    { "name": "BMI", "value": 0.11 },
    { "name": "Age", "value": -0.05 }
  ]
}
```

---

### POST `/api/bias-check`

Evaluates model fairness by computing sensitivity and specificity across subgroups (gender, age band). Returns a bias warning if the sensitivity gap between any two subgroups exceeds 10 percentage points.

**Request Body**

```json
{
  "modelType": "rf",
  "sensitiveFeatures": ["gender", "age_group"]
}
```

**Response**

```json
{
  "subgroups": [
    { "group": "Female", "sensitivity": 0.84, "specificity": 0.91, "n": 72 },
    { "group": "Male",   "sensitivity": 0.71, "specificity": 0.88, "n": 48 }
  ],
  "biasWarning": true,
  "sensitivityGap": 0.13
}
```

> **Warning trigger:** `biasWarning: true` when `sensitivityGap > 0.10`.

---

### GET `/api/certificate`

Generates a downloadable PDF summary certificate containing domain, model type, key metrics, bias check result, and EU AI Act checklist status.

**Query Parameters**

| Param | Type | Description |
|-------|------|-------------|
| `domain` | string | Clinical specialty (e.g. `Cardiology`) |
| `model` | string | Model type used (e.g. `rf`) |

**Response**

Returns a `application/pdf` binary stream. Certificate generation time target: **< 10 seconds**.

---

### POST `/api/schema/validate`

Validates an uploaded CSV against minimum requirements before proceeding to the Column Mapper.

**Request Body**

```json
{
  "columns": ["age", "bmi", "glucose", "outcome"],
  "rowCount": 320,
  "fileSizeMb": 1.2
}
```

**Response**

```json
{
  "valid": true,
  "errors": [],
  "warnings": ["Class imbalance detected: 75% negative class"]
}
```

**Validation Rules**

| Rule | Threshold |
|------|-----------|
| Minimum rows | 50 |
| Minimum numeric columns | 1 |
| Maximum file size | 10 MB |
| Required: at least one target-eligible column | — |

---

## Error Responses

All endpoints return standard HTTP status codes with a JSON error body:

```json
{
  "detail": "Insufficient data: dataset must have at least 50 rows after preprocessing."
}
```

| Code | Meaning |
|------|---------|
| 400 | Bad request — invalid input (wrong model type, missing fields) |
| 422 | Validation error — FastAPI schema mismatch |
| 500 | Internal server error — model training or SHAP failure |

---

## CORS

Allowed origins are controlled by the `FRONTEND_ORIGINS` environment variable (comma-separated). Defaults in local dev:

- `http://localhost:8080`
- `http://127.0.0.1:8080`
- Live Server ports (5500, 5501)

---

## Notes

- **No authentication** — the API is stateless; all session data lives in browser `sessionStorage`.
- **No persistent storage** — no patient data is stored server-side between requests.
- Categorical features are **one-hot encoded at training time** inside the backend; the frontend sends raw string values.
- The `/api/prepare` response is held in memory for the duration of the session and re-used by `/api/train`, `/api/explain`, and `/api/bias-check`.
