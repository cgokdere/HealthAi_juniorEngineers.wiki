📅 Weekly Meeting Notes (Sprint 1)
Date: February 26, 2026

Topic: Project Foundation, Development Workflow, and UI/UX Standards

👥 Participants & Roles

Elif İstanbulluoğlu: Product Owner 
+2


Emre Tek: QA / Documentation Lead 
+2


Kerim Efe Kocacık: UX Designer 
+2


Ceren Gökdere: Lead Developer 
+2


Göksu Bulut: Scrum Master / Developer 
+2

📝 Key Decisions
1. Development Workflow & Git Flow
To ensure code quality and stability, direct pushing to the main branch is prohibited.

The team will follow a branch-per-feature strategy; all code must be merged via Pull Requests (PR) after a peer review.

Weekly progress reports and technical documentation will be maintained systematically in the GitHub Wiki and the /documents directory.

2. Project Management (Jira & Miro)
A total of 32 User Stories have been identified based on the features listed in the User Manual.

The project will strictly follow the 7-step clinical pipeline:
+1

Clinical Context

Data Exploration

Data Preparation

Model & Parameters

Results

Explainability

Ethics & Bias

Jira "Pages" and Miro boards will be used to track sprint retrospectives and brainstorming sessions.

3. UI/UX & Design Standards
The application will feature a consistent green theme as per the sample designs.
+1

The team approved the implementation of accessibility features, including a High Contrast (B&W) Mode and Text Scaling for users with visual impairments.

Special attention will be given to SVG/CVG animations to enhance the interactivity of the ML visualization components.

4. Technical Architecture
The project will use FastAPI for the backend and React 18 for the frontend.
+1

The ML Engine will be powered by scikit-learn, implementing six specific models: KNN, SVM, Decision Tree, Random Forest, Logistic Regression, and Naive Bayes.

🏗️ Action Items

Kerim Efe: Finalize the 7-step high-fidelity wireframes in Figma and share the link with the dev team.
+1


Emre (QA): Initialize the GitHub Wiki Home and Team pages and document all Sprint 1 technical decisions.
+1

Development Team: Set up the repository structure and begin feature development on individual branches.


Product Owner: Finalize the acceptance criteria for the top 20 user stories in Jira.
+1