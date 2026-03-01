# 📅 Weekly Meeting Notes – Sprint 1

**Date:** March 1, 2026  
**Topic:** Project Foundation, Development Workflow, and UI/UX Standards  

---

## 👥 Participants & Roles

- **Elif İstanbulluoğlu** — Product Owner  
- **Emre Tek** — QA / Documentation Lead  
- **Kerim Efe Kocacık** — UX Designer  
- **Ceren Gökdere** — Lead Developer  
- **Göksu Bulut** — Scrum Master / Developer  

---

## 📝 Key Decisions

### 1️⃣ Development Workflow & Git Flow

- Direct pushes to the `main` branch are strictly prohibited.  
- The team will follow a **branch-per-feature strategy**.  
- All code must be merged via **Pull Requests (PR)** after peer review.  
- Weekly progress reports and technical documentation will be maintained in:
  - GitHub Wiki  
  - `/documents` directory  

---

### 2️⃣ Project Management (Jira & Miro)

- A total of **32 User Stories** were identified based on the User Manual.  
- The project will strictly follow the **7-step clinical pipeline**:

  1. Clinical Context  
  2. Data Exploration  
  3. Data Preparation  
  4. Model & Parameters  
  5. Results  
  6. Explainability  
  7. Ethics & Bias  

- Jira Pages and Miro boards will be used to:
  - Track sprint retrospectives  
  - Document brainstorming sessions  

---

### 3️⃣ UI/UX & Design Standards

- The application will implement a consistent **green theme** aligned with the sample designs.  
- Accessibility features approved:
  - High Contrast (Black & White) Mode  
  - Text Scaling support for visually impaired users  

- SVG/CVG animations will be integrated to enhance interactivity within ML visualization components.  

---

### 4️⃣ Technical Architecture

- **Backend:** FastAPI  
- **Frontend:** React 18  
- **ML Engine:** scikit-learn  

The following six ML models will be implemented:

- K-Nearest Neighbors (KNN)  
- Support Vector Machine (SVM)  
- Decision Tree  
- Random Forest  
- Logistic Regression  
- Naive Bayes  

---

## 🏗️ Action Items

- **Kerim Efe (UX Designer):**  
  Finalize the 7-step high-fidelity Figma wireframes and share the link with the development team.

- **Emre (QA / Documentation Lead):**  
  Initialize the GitHub Wiki (Home & Team pages) and document all Sprint 1 technical decisions.

- **Development Team:**  
  Set up the repository structure and begin feature development using individual branches.

- **Product Owner:**  
  Finalize the acceptance criteria for the top 20 prioritized user stories in Jira.

---
