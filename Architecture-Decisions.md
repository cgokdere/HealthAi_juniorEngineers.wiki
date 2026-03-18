<h1 style="color: #2c3e50; border-bottom: 2px solid #eee; padding-bottom: 10px;">
🏗️ Architecture Decisions
</h1>

<div style="background-color: #f8f9fa; padding: 15px; border-radius: 8px; border: 1px solid #dee2e6; margin-bottom: 20px;">
  <strong>Lead Developer:</strong> Ceren Gökdere | 
  <strong>Developer:</strong> Elif İstanbulluoğlu <br>
  <strong>Scope:</strong> Privacy-Aware ML Web Application Architecture
</div>

<h2 style="color: #2980b9;">🛠️ Technical Stack</h2>
<p>
Our stack is selected to provide a seamless, secure, and interactive experience 
for healthcare professionals navigating the 7-step clinical pipeline.
</p>

<table style="width: 100%; border-collapse: collapse; margin-bottom: 25px; font-size: 13px;">
  <tr style="background-color: #f2f2f2;">
    <th style="padding: 10px; border: 1px solid #ddd;">Layer</th>
    <th style="padding: 10px; border: 1px solid #ddd;">Technology</th>
    <th style="padding: 10px; border: 1px solid #ddd;">Implementation Details</th>
  </tr>

  <tr>
    <td style="padding: 10px; border: 1px solid #ddd;"><b>Frontend</b></td>
    <td style="padding: 10px; border: 1px solid #ddd;">HTML/CSS/JS</td>
    <td style="padding: 10px; border: 1px solid #ddd;">
      Browser-based UI with stepper-driven workflow and dynamic visualizations.
    </td>
  </tr>

  <tr>
    <td style="padding: 10px; border: 1px solid #ddd;"><b>Backend</b></td>
    <td style="padding: 10px; border: 1px solid #ddd;">FastAPI (Python)</td>
    <td style="padding: 10px; border: 1px solid #ddd;">
      Asynchronous REST APIs for preprocessing, training, and prediction.
    </td>
  </tr>

  <tr>
    <td style="padding: 10px; border: 1px solid #ddd;"><b>ML Engine</b></td>
    <td style="padding: 10px; border: 1px solid #ddd;">scikit-learn</td>
    <td style="padding: 10px; border: 1px solid #ddd;">
      Supports KNN, SVM, Decision Tree, Random Forest, Logistic Regression, Naive Bayes.
    </td>
  </tr>

  <tr>
    <td style="padding: 10px; border: 1px solid #ddd;"><b>Security</b></td>
    <td style="padding: 10px; border: 1px solid #ddd;">HTTPS / PII Filtering</td>
    <td style="padding: 10px; border: 1px solid #ddd;">
      Secure communication with server-side anonymization.
    </td>
  </tr>
</table>

<h2 style="color: #2980b9;">🔌 API & Data Management</h2>

<h4 style="color: #2c3e50;">API Endpoints Reference</h4>

<table style="width: 100%; border-collapse: collapse; font-size: 13px; margin-bottom: 25px;">
  <tr style="background-color: #f2f2f2;">
    <th style="padding: 8px; border: 1px solid #ddd;">Method</th>
    <th style="padding: 8px; border: 1px solid #ddd;">Endpoint</th>
    <th style="padding: 8px; border: 1px solid #ddd;">Description</th>
  </tr>

  <tr><td style="padding: 8px; border: 1px solid #ddd;">POST</td><td style="padding: 8px; border: 1px solid #ddd;"><code>/api/preprocess</code></td><td style="padding: 8px; border: 1px solid #ddd;">Clean and split uploaded CSV</td></tr>
  <tr><td style="padding: 8px; border: 1px solid #ddd;">POST</td><td style="padding: 8px; border: 1px solid #ddd;"><code>/api/train</code></td><td style="padding: 8px; border: 1px solid #ddd;">Train selected model with given parameters</td></tr>
  <tr><td style="padding: 8px; border: 1px solid #ddd;">POST</td><td style="padding: 8px; border: 1px solid #ddd;"><code>/api/predict</code></td><td style="padding: 8px; border: 1px solid #ddd;">Run prediction on test set</td></tr>
  <tr><td style="padding: 8px; border: 1px solid #ddd;">GET</td><td style="padding: 8px; border: 1px solid #ddd;"><code>/api/explain</code></td><td style="padding: 8px; border: 1px solid #ddd;">Feature importance / SHAP values</td></tr>
  <tr><td style="padding: 8px; border: 1px solid #ddd;">GET</td><td style="padding: 8px; border: 1px solid #ddd;"><code>/api/bias-check</code></td><td style="padding: 8px; border: 1px solid #ddd;">Subgroup fairness metrics</td></tr>
  <tr><td style="padding: 8px; border: 1px solid #ddd;">GET</td><td style="padding: 8px; border: 1px solid #ddd;"><code>/api/metrics</code></td><td style="padding: 8px; border: 1px solid #ddd;">Model evaluation metrics</td></tr>
  <tr><td style="padding: 8px; border: 1px solid #ddd;">GET</td><td style="padding: 8px; border: 1px solid #ddd;"><code>/api/certificate</code></td><td style="padding: 8px; border: 1px solid #ddd;">Generate PDF summary certificate</td></tr>
  <tr><td style="padding: 8px; border: 1px solid #ddd;">GET</td><td style="padding: 8px; border: 1px solid #ddd;"><code>/api/docs</code></td><td style="padding: 8px; border: 1px solid #ddd;">Auto-generated FastAPI documentation</td></tr>
  <tr><td style="padding: 8px; border: 1px solid #ddd;">POST</td><td style="padding: 8px; border: 1px solid #ddd;"><code>/api/schema/validate</code></td><td style="padding: 8px; border: 1px solid #ddd;">Validate data schema</td></tr>
  <tr><td style="padding: 8px; border: 1px solid #ddd;">POST</td><td style="padding: 8px; border: 1px solid #ddd;"><code>/api/model/train</code></td><td style="padding: 8px; border: 1px solid #ddd;">Train model with parameters</td></tr>
  <tr><td style="padding: 8px; border: 1px solid #ddd;">POST</td><td style="padding: 8px; border: 1px solid #ddd;"><code>/api/model/metrics</code></td><td style="padding: 8px; border: 1px solid #ddd;">Compute confusion matrix</td></tr>
</table>

<div style="background-color: #fff9db; padding: 15px; border-radius: 8px; border: 1px solid #fab005; margin-bottom: 25px;">
  <h4 style="margin-top: 0; color: #856404;">Privacy First Storage</h4>
  <p style="font-size: 0.9em;">
    All application state is stored in <b>Browser Session Storage</b>. 
    No personal data is permanently stored on the server.
  </p>
</div>

<h2 style="color: #2980b9;">📊 Project Management & QA Framework</h2>

<table style="width: 100%; border-collapse: collapse; margin-bottom: 25px; font-size: 13px;">
  <tr style="background-color: #f2f2f2;">
    <th style="padding: 10px; border: 1px solid #ddd;">Tool</th>
    <th style="padding: 10px; border: 1px solid #ddd;">Purpose</th>
  </tr>

  <tr><td style="padding: 10px; border: 1px solid #ddd;"><b>Jira</b></td><td style="padding: 10px; border: 1px solid #ddd;">Backlog & sprint tracking</td></tr>
  <tr><td style="padding: 10px; border: 1px solid #ddd;"><b>GitHub Actions</b></td><td style="padding: 10px; border: 1px solid #ddd;">CI pipeline</td></tr>
  <tr><td style="padding: 10px; border: 1px solid #ddd;"><b>axe Engine</b></td><td style="padding: 10px; border: 1px solid #ddd;">Accessibility testing</td></tr>
  <tr><td style="padding: 10px; border: 1px solid #ddd;"><b>Miro</b></td><td style="padding: 10px; border: 1px solid #ddd;">Retrospectives</td></tr>
</table>

<h2 style="color: #2980b9;">🌿 Repository & Review Policy</h2>

<ul>
  <li><b>Branching:</b> Feature → develop → main</li>
  <li><b>Pull Requests:</b> Minimum 1 approval required</li>
  <li><b>Documentation:</b> Maintained in GitHub Wiki</li>
</ul>