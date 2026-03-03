<h1 style="color: #2c3e50; border-bottom: 2px solid #eee; padding-bottom: 10px;">🏗️ Architecture Decisions</h1>

<div style="background-color: #f8f9fa; padding: 15px; border-radius: 8px; border: 1px solid #dee2e6; margin-bottom: 20px;">
  <strong>Lead Developer:</strong> Ceren Gökdere | <strong>Developer:</strong> Elif İstanbulluoğlu <br>
  <strong>Scope:</strong> Privacy-Aware ML Web Application Architecture
</div>

<h2 style="color: #2980b9;">🛠️ Technical Stack</h2>
<p>Our stack is selected to provide a seamless, secure, and interactive experience for healthcare professionals navigating the 7-step clinical pipeline.</p>

<table style="width: 100%; border-collapse: collapse; margin-bottom: 25px; font-size: 13px;">
  <tr style="background-color: #f2f2f2;">
    <th style="padding: 10px; border: 1px solid #ddd; width: 25%;">Layer</th>
    <th style="padding: 10px; border: 1px solid #ddd;">Technology</th>
    <th style="padding: 10px; border: 1px solid #ddd;">Implementation Details</th>
  </tr>
  <tr>
    <td style="padding: 10px; border: 1px solid #ddd;"><b>Frontend</b></td>
    <td style="padding: 10px; border: 1px solid #ddd;">React 18 + Vite</td>
    <td style="padding: 10px; border: 1px solid #ddd;">Browser-based UI, stepper-driven workflow, and dynamic visualization charts.</td>
  </tr>
  <tr>
    <td style="padding: 10px; border: 1px solid #ddd;"><b>Backend</b></td>
    <td style="padding: 10px; border: 1px solid #ddd;">FastAPI (Python)</td>
    <td style="padding: 10px; border: 1px solid #ddd;">Asynchronous REST API endpoints for training, prediction, and preprocessing.</td>
  </tr>
  <tr>
    <td style="padding: 10px; border: 1px solid #ddd;"><b>ML Engine</b></td>
    <td style="padding: 10px; border: 1px solid #ddd;">scikit-learn</td>
    <td style="padding: 10px; border: 1px solid #ddd;">Supports KNN, SVM, Decision Tree, Random Forest, Logistic Regression, and Naive Bayes.</td>
  </tr>
  <tr>
    <td style="padding: 10px; border: 1px solid #ddd;"><b>Security</b></td>
    <td style="padding: 10px; border: 1px solid #ddd;">HTTPS / PII Filtering</td>
    <td style="padding: 10px; border: 1px solid #ddd;">Secure communication with server-side PII removal and anonymization.</td>
  </tr>
</table>



<h2 style="color: #2980b9;">🔌 API & Data Management</h2>
<div style="display: flex; gap: 20px; flex-wrap: wrap; margin-bottom: 20px;">
  <div style="flex: 1; min-width: 300px;">
    <h4 style="color: #2c3e50;">Core API Endpoints</h4>
    <ul style="font-size: 0.9em;">
      <li><code>POST /api/schema/validate</code>: Validates dataset integrity.</li>
      <li><code>POST /api/preprocess</code>: Handles data cleaning and splitting.</li>
      <li><code>POST /api/train</code>: Executes model training.</li>
      <li><code>GET /api/explain</code>: Returns interpretability (SHAP/Waterfall) results.</li>
      <li><code>GET /api/metrics</code>: Fetches accuracy, sensitivity, and specificity.</li>
      <li><code>GET /api/certificate</code>: Generates the final PDF summary.</li>
    </ul>
  </div>
  <div style="flex: 1; min-width: 300px; background-color: #fff9db; padding: 15px; border-radius: 8px; border: 1px solid #fab005;">
    <h4 style="margin-top: 0; color: #856404;">Privacy First Storage</h4>
    <p style="font-size: 0.85em;">All application states are stored in <b>Browser Session Storage</b>. This ensures no personal data is permanently stored on the server, and all local data is cleared once the session ends.</p>
  </div>
</div>

<h2 style="color: #2980b9;">📊 Project Management & QA Framework</h2>
<table style="width: 100%; border-collapse: collapse; margin-bottom: 25px; font-size: 13px;">
  <tr style="background-color: #f2f2f2; text-align: left;">
    <th style="padding: 10px; border: 1px solid #ddd;">Tool</th>
    <th style="padding: 10px; border: 1px solid #ddd;">Purpose</th>
  </tr>
  <tr>
    <td style="padding: 10px; border: 1px solid #ddd;"><b>Jira</b></td>
    <td style="padding: 10px; border: 1px solid #ddd;">Backlog management, Story Points, Velocity tracking, and Burndown charts.</td>
  </tr>
  <tr>
    <td style="padding: 10px; border: 1px solid #ddd;"><b>GitHub Actions</b></td>
    <td style="padding: 10px; border: 1px solid #ddd;">CI pipeline management (ESLint, Prettier, Lighthouse reports).</td>
  </tr>
  <tr>
    <td style="padding: 10px; border: 1px solid #ddd;"><b>axe Engine</b></td>
    <td style="padding: 10px; border: 1px solid #ddd;">Automated accessibility scans to ensure WCAG compliance.</td>
  </tr>
  <tr>
    <td style="padding: 10px; border: 1px solid #ddd;"><b>Miro</b></td>
    <td style="padding: 10px; border: 1px solid #ddd;">Sprint Retrospectives using "Keep / Improve / Try" boards.</td>
  </tr>
</table>

<h2 style="color: #2980b9;">🌿 Repository & Review Policy</h2>
<ul>
  <li><b>Branching:</b> Development occurs in dedicated feature branches, merged into <code>develop</code>, and finally <code>main</code> for production releases.</li>
  <li><b>Pull Requests:</b> All merges require mandatory code review and at least one approval from the Lead Developer.</li>
  <li><b>Documentation:</b> All architecture updates and meeting notes are maintained systematically in the GitHub Wiki.</li>
</ul>