# 📅 Weekly Meeting Notes – Sprint 1

**Date:** February 26, 2026  

---

## 👥 Participants & Roles

- **Elif İstanbulluoğlu** — Scrum Master / Developer    
- **Emre Tek** — QA / Documentation Lead  
- **Kerim Efe Kocacık** — UX Designer  
- **Ceren Gökdere** — Lead Developer  
- **Göksu Bulut** — Product Owner  

---

## 📝 Key Decisions

### 🔹 Git Workflow & Development
To ensure structured development and maintain code quality, the team decided:

- Each member will work on their own feature branch.  
- Code will be integrated into the main project via Pull Requests (PR) instead of direct pushes to the `main` branch.  

---

### 🔹 Jira Management
- A total of **32 User Stories** have been entered into Jira.  
- The Jira **Pages** section will be actively used for task tracking and process documentation.  

---

### 🔹 UI/UX & Design
- The color palette of the main HTML page has been updated.  
- The following accessibility features will be implemented:
  - Light & Dark Theme  
  - Text Scaling support  

---

### 🔹 Technical Details
- API endpoints will be updated.  
- The architectural diagram will be revised.  
- CVG/SVG animations will be used to enhance the overall user experience (UX).  

---

### 🔹 Reporting
- Weekly documentation will be systematically maintained in:
  - GitHub Wiki  
  - `/docs` directory  

<h1 style="color: #2c3e50; border-bottom: 2px solid #eee; padding-bottom: 10px;">📅 Meeting Notes 2 — March 3, 2026</h1>

<div style="background-color: #f8f9fa; padding: 15px; border-left: 5px solid #2ecc71; margin-bottom: 25px;">
  <strong>Participants:</strong> Elif İstanbulluoğlu, Emre Tek, Kerim Efe Kocacık, Ceren Gökdere, Göksu Bulut. <br>
  <strong>Objective:</strong> Final synchronization for Gate 1, UI accessibility review, and architecture validation.
</div>

<h2 style="color: #2980b9;">🏗️ Technical & Architecture</h2>
<ul>
  <li><strong>New Architectural Diagram:</strong> Elif and Ceren presented the revised architecture diagram, which was officially approved by the team.</li>
  <li><strong>Algorithm Stability:</strong> Discussed strategies for fixing errors encountered during the implementation of additional algorithms.</li>
</ul>

<h2 style="color: #2980b9;">🎨 UI/UX & Accessibility</h2>
<p>Göksu demonstrated the latest visual updates and accessibility features:</p>
<ul>
  <li><strong>Themes:</strong> Implementation of 4 distinct UI themes for user personalization.</li>
  <li><strong>Accessibility:</strong> Integration of colorblind-friendly modes and dynamic text scaling.</li>
  <li><strong>GUI Animations:</strong> Review of new animations designed for clinical pipeline transitions.</li>
</ul>

<h2 style="color: #c0392b;">🐛 Bug Tracking & Quality Assurance</h2>
<ul>
  <li><strong>Dataset Summary:</strong> Identified a layout overflow issue in the summary display.</li>
  <li><strong>SVM Visualization:</strong> Discovered a display error in the SVM algorithm visualization.</li>
  <li><strong>GUI Glitches:</strong> Minor graphical user interface issues were reported to Efe for fixing.</li>
</ul>

<h2 style="color: #2980b9;">📋 Backlog & Documentation Strategy</h2>
<ul>
  <li><strong>Scope Expansion:</strong> The total number of User Stories has been officially increased from 32 to 40 to ensure full requirement coverage.</li>
  <li><strong>Centralized Documentation:</strong> All core files (DoD, Test Plan, etc.) will be pushed to the GitHub <code>docs/</code> directory for centralized management.</li>
</ul>

<hr>

<h3 style="color: #7f8c8d;">✅ Action Items</h3>
<table style="width: 100%; border-collapse: collapse; font-size: 14px;">
  <thead>
    <tr style="background-color: #f2f2f2; text-align: left;">
      <th style="padding: 10px; border: 1px solid #ddd;">Owner</th>
      <th style="padding: 10px; border: 1px solid #ddd;">Task</th>
      <th style="padding: 10px; border: 1px solid #ddd;">Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><b>Efe</b></td>
      <td style="padding: 10px; border: 1px solid #ddd;">Fix Dataset Summary overflow and SVM visualization display.</td>
      <td style="padding: 10px; border: 1px solid #ddd;">🏃 In Progress</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><b>Team</b></td>
      <td style="padding: 10px; border: 1px solid #ddd;">Synchronize all project documentation within the <code>docs/</code> folder.</td>
      <td style="padding: 10px; border: 1px solid #ddd;">📅 Pending</td>
    </tr>
  </tbody>
</table>