<h1>🏗️ Architecture Decisions</h1>
<p><strong>Lead Developer:</strong> Ceren Gökdere | <strong>Developer:</strong> Elif İstanbulluoğlu</p>

<div style="background-color: #f0f7ff; padding: 15px; border-left: 5px solid #007bff; margin-bottom: 20px;">
  <strong>Overview:</strong> This document outlines the technical stack, system layers, and API configurations for the ML Visualization Tool project.
</div>

<hr>

<h3>🛠️ Tech Stack</h3>
<p>The following tools were selected to support the 7-step guided pipeline and machine learning requirements:</p>

<table style="width: 100%; border-collapse: collapse; margin-bottom: 25px;">
  <thead>
    <tr style="background-color: #e9ecef;">
      <th style="padding: 12px; text-align: left; border: 1px solid #dee2e6;">Layer</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #dee2e6;">Technology</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #dee2e6;">Reason</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding: 10px; border: 1px solid #dee2e6;"><b>Frontend</b></td>
      <td style="padding: 10px; border: 1px solid #dee2e6;">React 18 + Vite</td>
      <td style="padding: 10px; border: 1px solid #dee2e6;">Fast HMR and component-based UI suitable for a 7-step pipeline.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #dee2e6;"><b>Backend</b></td>
      <td style="padding: 10px; border: 1px solid #dee2e6;">FastAPI (Python)</td>
      <td style="padding: 10px; border: 1px solid #dee2e6;">Auto-generated /docs endpoint and seamless scikit-learn integration.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #dee2e6;"><b>ML Engine</b></td>
      <td style="padding: 10px; border: 1px solid #dee2e6;">scikit-learn</td>
      <td style="padding: 10px; border: 1px solid #dee2e6;">Includes all 6 required models out of the box.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #dee2e6;"><b>Storage</b></td>
      <td style="padding: 10px; border: 1px solid #dee2e6;">Browser Session Storage</td>
      <td style="padding: 10px; border: 1px solid #dee2e6;">Zero backend cost and high privacy (state clears on tab close).</td>
    </tr>
  </tbody>
</table>

<hr>

<h3>🔌 API Endpoints (Planned)</h3>
<p>The core endpoints enabling communication between Frontend and Backend:</p>

<table style="width: 100%; border-collapse: collapse; margin-bottom: 25px;">
  <thead>
    <tr style="background-color: #f8f9fa;">
      <th style="padding: 10px; text-align: left; border: 1px solid #dee2e6;">Method</th>
      <th style="padding: 10px; text-align: left; border: 1px solid #dee2e6;">Endpoint</th>
      <th style="padding: 10px; text-align: left; border: 1px solid #dee2e6;">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr><td><code>POST</code></td><td><code>/api/preprocess</code></td><td>Clean and split uploaded CSV dataset.</td></tr>
    <tr><td><code>POST</code></td><td><code>/api/train</code></td><td>Train selected model with given parameters.</td></tr>
    <tr><td><code>POST</code></td><td><code>/api/predict</code></td><td>Run predictions on the test set.</td></tr>
    <tr><td><code>GET</code></td><td><code>/api/explain</code></td><td>Return feature importance and SHAP values.</td></tr>
    <tr><td><code>GET</code></td><td><code>/api/bias-check</code></td><td>Provide subgroup fairness metrics.</td></tr>
    <tr><td><code>GET</code></td><td><code>/api/metrics</code></td><td>Return model evaluation metrics.</td></tr>
    <tr><td><code>GET</code></td><td><code>/api/certificate</code></td><td>Generate the summary PDF certificate.</td></tr>
  </tbody>
</table>

<hr>

<h3>📦 System Layers</h3>
<div style="display: flex; gap: 10px; flex-wrap: wrap;">
  <div style="flex: 1; min-width: 250px; padding: 15px; border: 1px solid #dee2e6; border-radius: 5px;">
    <h4>🖥️ Frontend Layer</h4>
    <ul>
      <li>7-step guided pipeline UI.</li>
      <li>Domain pill bar with 20 clinical specialties.</li>
      <li>Dynamic charts and Confusion Matrix display.</li>
      <li>Application state stored in Session Storage.</li>
    </ul>
  </div>
  <div style="flex: 1; min-width: 250px; padding: 15px; border: 1px solid #dee2e6; border-radius: 5px;">
    <h4>🤖 ML Engine</h4>
    <p>Supported Models:</p>
    <ul>
      <li>K-Nearest Neighbors (KNN)</li>
      <li>Support Vector Machine (SVM)</li>
      <li>Decision Tree</li>
      <li>Random Forest</li>
      <li>Logistic Regression</li>
      <li>Naive Bayes</li>
    </ul>
  </div>
</div>

<hr>

<h3>🌿 Branching Strategy</h3>
<p>The following workflow is used for repository management:</p>
<ul>
  <li><code>main</code>: Production-ready, protected branch.</li>
  <li><code>develop</code>: Integration branch, protected.</li>
  <li><code>feature/sprint[N]-[desc]</code>: Active feature development.</li>
</ul>
<div style="padding: 10px; background-color: #fff3cd; border: 1px solid #ffeeba; border-radius: 5px;">
  <strong>Review Policy:</strong> All merges to <code>main</code> and <code>develop</code> require 1 PR approval from the Lead Developer.
</div>