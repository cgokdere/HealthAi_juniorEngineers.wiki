<h1 style="color: #2c3e50;">📋 Project Requirements & Product Backlog</h1>
<p><strong>Healthcare ML Visualization Tool</strong></p>

<p>This document defines the complete functional requirements and complexity estimations for the 7-step clinical pipeline. Every User Story is designed to ensure functional correctness, clinical interpretability, and patient safety compliance.</p>

<div style="background-color: #f8f9fa; padding: 15px; border-left: 5px solid #007bff; margin: 20px 0;">
  <strong>Sprint 1 Velocity Note:</strong> All tasks are estimated using Story Points (SP) based on technical complexity and clinical risk.
</div>

<h2 style="color: #2980b9; border-bottom: 2px solid #eee; padding-bottom: 5px;">🚦 MoSCoW Priority Legend</h2>
<table style="width: 100%; border-collapse: collapse; margin-bottom: 25px;">
  <tr style="background-color: #f2f2f2;">
    <th style="padding: 10px; border: 1px solid #ddd; text-align: left;">Priority</th>
    <th style="padding: 10px; border: 1px solid #ddd; text-align: left;">Meaning</th>
  </tr>
  <tr>
    <td style="padding: 10px; border: 1px solid #ddd;"><strong>Must Have (M)</strong></td>
    <td style="padding: 10px; border: 1px solid #ddd;">Critical for core functionality and Sprint 1 delivery.</td>
  </tr>
  <tr>
    <td style="padding: 10px; border: 1px solid #ddd;"><strong>Should Have (S)</strong></td>
    <td style="padding: 10px; border: 1px solid #ddd;">Important features for next iterations.</td>
  </tr>
  <tr>
    <td style="padding: 10px; border: 1px solid #ddd;"><strong>Could Have (C)</strong></td>
    <td style="padding: 10px; border: 1px solid #ddd;">Enhancements for UX and polish.</td>
  </tr>
</table>

<hr>

<h3 style="color: #16a085;">🌐 Step 1 — Clinical Context</h3>
<table style="width: 100%; border-collapse: collapse; font-size: 13px; margin-bottom: 20px;">
  <thead>
    <tr style="background-color: #e9ecef;">
      <th style="padding: 10px; border: 1px solid #dee2e6;">ID</th>
      <th style="padding: 10px; border: 1px solid #dee2e6;">User Story Description</th>
      <th style="padding: 10px; border: 1px solid #dee2e6; text-align: center;">Priority</th>
      <th style="padding: 10px; border: 1px solid #dee2e6; text-align: center;">Est. (SP)</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>US-001</td><td>Select medical specialty from domain pill bar</td><td align="center"><b>M</b></td><td align="center"><b>3</b></td></tr>
    <tr><td>US-002</td><td>Confirm specialty switch and reset pipeline</td><td align="center"><b>M</b></td><td align="center"><b>3</b></td></tr>
    <tr><td>US-003</td><td>Display privacy notice on all screens</td><td align="center"><b>M</b></td><td align="center"><b>2</b></td></tr>
    <tr><td>US-004</td><td>Display clinical problem, population, and outcome</td><td align="center"><b>M</b></td><td align="center"><b>2</b></td></tr>
    <tr><td>US-041</td><td>Generate/Download Domain Reference PDF (20 domains)</td><td align="center"><b>M</b></td><td align="center"><b>2</b></td></tr>
  </tbody>
</table>

<h3 style="color: #d35400;">📊 Step 2 — Data Exploration</h3>
<table style="width: 100%; border-collapse: collapse; font-size: 13px; margin-bottom: 20px;">
  <thead>
    <tr style="background-color: #e9ecef;">
      <th style="padding: 10px; border: 1px solid #dee2e6;">ID</th>
      <th style="padding: 10px; border: 1px solid #dee2e6;">User Story Description</th>
      <th style="padding: 10px; border: 1px solid #dee2e6; text-align: center;">Priority</th>
      <th style="padding: 10px; border: 1px solid #dee2e6; text-align: center;">Est. (SP)</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>US-005</td><td>Use built-in example dataset</td><td align="center"><b>M</b></td><td align="center"><b>3</b></td></tr>
    <tr><td>US-006</td><td>Upload custom CSV dataset (Max 50MB, Min 10 rows)</td><td align="center"><b>M</b></td><td align="center"><b>5</b></td></tr>
    <tr><td>US-007</td><td>Validate CSV file format and requirements</td><td align="center"><b>M</b></td><td align="center"><b>3</b></td></tr>
    <tr><td>US-008</td><td>Enforce 50MB CSV size limit</td><td align="center"><b>M</b></td><td align="center"><b>1</b></td></tr>
    <tr><td>US-009</td><td>Enforce minimum 10 row dataset size</td><td align="center"><b>M</b></td><td align="center"><b>1</b></td></tr>
    <tr><td>US-010</td><td>Require at least one numeric measurement column</td><td align="center"><b>M</b></td><td align="center"><b>1</b></td></tr>
    <tr><td>US-011</td><td>Display column summary with missing value indicators</td><td align="center"><b>M</b></td><td align="center"><b>3</b></td></tr>
    <tr><td>US-012</td><td>Display outcome category distribution</td><td align="center"><b>M</b></td><td align="center"><b>2</b></td></tr>
    <tr><td>US-013</td><td>Display class imbalance warning banner</td><td align="center"><b>M</b></td><td align="center"><b>2</b></td></tr>
    <tr><td>US-014</td><td>Map target and measurement columns (Column Mapper)</td><td align="center"><b>M</b></td><td align="center"><b>5</b></td></tr>
    <tr><td>US-015</td><td>Gate Step 3 until Column Mapper is saved</td><td align="center"><b>M</b></td><td align="center"><b>3</b></td></tr>
  </tbody>
</table>

<h3 style="color: #7f8c8d;">⚙️ Step 3 — Data Preparation</h3>
<table style="width: 100%; border-collapse: collapse; font-size: 13px; margin-bottom: 20px;">
  <thead>
    <tr style="background-color: #e9ecef;">
      <th style="padding: 10px; border: 1px solid #dee2e6;">ID</th>
      <th style="padding: 10px; border: 1px solid #dee2e6;">User Story Description</th>
      <th style="padding: 10px; border: 1px solid #dee2e6; text-align: center;">Priority</th>
      <th style="padding: 10px; border: 1px solid #dee2e6; text-align: center;">Est. (SP)</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>US-016</td><td>Adjust training/testing split with real-time row count</td><td align="center"><b>M</b></td><td align="center"><b>3</b></td></tr>
    <tr><td>US-017</td><td>Select missing value handling strategy (Median/Mode/Remove)</td><td align="center"><b>M</b></td><td align="center"><b>3</b></td></tr>
    <tr><td>US-018</td><td>Select normalization method (Z-score, Min-Max, None)</td><td align="center"><b>M</b></td><td align="center"><b>3</b></td></tr>
    <tr><td>US-019</td><td>Enable SMOTE for class imbalance (Training set only)</td><td align="center"><b>S</b></td><td align="center"><b>5</b></td></tr>
    <tr><td>US-020</td><td>Apply preparation settings and show comparison</td><td align="center"><b>M</b></td><td align="center"><b>5</b></td></tr>
    <tr><td>US-021</td><td>Gate Step 4 until Step 3 is validated</td><td align="center"><b>M</b></td><td align="center"><b>2</b></td></tr>
  </tbody>
</table>

<h3 style="color: #c0392b;">🤖 Step 4 — Model & Parameters</h3>
<table style="width: 100%; border-collapse: collapse; font-size: 13px; margin-bottom: 20px;">
  <thead>
    <tr style="background-color: #e9ecef;">
      <th style="padding: 10px; border: 1px solid #dee2e6;">ID</th>
      <th style="padding: 10px; border: 1px solid #dee2e6;">User Story Description</th>
      <th style="padding: 10px; border: 1px solid #dee2e6; text-align: center;">Priority</th>
      <th style="padding: 10px; border: 1px solid #dee2e6; text-align: center;">Est. (SP)</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>US-022</td><td>Select one of six ML models (KNN, SVM, DT, RF, LR, NB)</td><td align="center"><b>M</b></td><td align="center"><b>3</b></td></tr>
    <tr><td>US-023</td><td>Auto-Retrain enabled by default (Instant updates)</td><td align="center"><b>M</b></td><td align="center"><b>3</b></td></tr>
    <tr><td>US-024</td><td>Provide manual training option when Auto-Retrain is OFF</td><td align="center"><b>M</b></td><td align="center"><b>5</b></td></tr>
    <tr><td>US-025</td><td>Add trained models to comparison table (+Compare)</td><td align="center"><b>M</b></td><td align="center"><b>3</b></td></tr>
    <tr><td>US-026</td><td>Gate Step 5 until a model is trained</td><td align="center"><b>M</b></td><td align="center"><b>2</b></td></tr>
  </tbody>
</table>

<h3 style="color: #8e44ad;">📈 Step 5 — Results</h3>
<table style="width: 100%; border-collapse: collapse; font-size: 13px; margin-bottom: 20px;">
  <thead>
    <tr style="background-color: #e9ecef;">
      <th style="padding: 10px; border: 1px solid #dee2e6;">ID</th>
      <th style="padding: 10px; border: 1px solid #dee2e6;">User Story Description</th>
      <th style="padding: 10px; border: 1px solid #dee2e6; text-align: center;">Priority</th>
      <th style="padding: 10px; border: 1px solid #dee2e6; text-align: center;">Est. (SP)</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>US-027</td><td>Display 6 metrics with plain-language explanations</td><td align="center"><b>M</b></td><td align="center"><b>5</b></td></tr>
    <tr><td>US-028</td><td>Display 2x2 confusion matrix with clinical labels</td><td align="center"><b>M</b></td><td align="center"><b>3</b></td></tr>
    <tr><td>US-029</td><td>Display interactive ROC curve with guidance</td><td align="center"><b>S</b></td><td align="center"><b>3</b></td></tr>
    <tr><td>US-030</td><td>Display red warning for low sensitivity (<50%)</td><td align="center"><b>M</b></td><td align="center"><b>2</b></td></tr>
  </tbody>
</table>

<h3 style="color: #f39c12;">💡 Step 6 — Explainability</h3>
<table style="width: 100%; border-collapse: collapse; font-size: 13px; margin-bottom: 20px;">
  <thead>
    <tr style="background-color: #e9ecef;">
      <th style="padding: 10px; border: 1px solid #dee2e6;">ID</th>
      <th style="padding: 10px; border: 1px solid #dee2e6;">User Story Description</th>
      <th style="padding: 10px; border: 1px solid #dee2e6; text-align: center;">Priority</th>
      <th style="padding: 10px; border: 1px solid #dee2e6; text-align: center;">Est. (SP)</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>US-031</td><td>Gate Step 6 until Step 5 results are available</td><td align="center"><b>M</b></td><td align="center"><b>2</b></td></tr>
    <tr><td>US-032</td><td>Display global feature importance (Bar Chart)</td><td align="center"><b>M</b></td><td align="center"><b>5</b></td></tr>
    <tr><td>US-033</td><td>Display single-patient waterfall explanation</td><td align="center"><b>M</b></td><td align="center"><b>5</b></td></tr>
    <tr><td>US-034</td><td>Display "Association vs Causation" reminder notice</td><td align="center"><b>M</b></td><td align="center"><b>1</b></td></tr>
  </tbody>
</table>

<h3 style="color: #27ae60;">⚖️ Step 7 — Ethics & Bias</h3>
<table style="width: 100%; border-collapse: collapse; font-size: 13px; margin-bottom: 20px;">
  <thead>
    <tr style="background-color: #e9ecef;">
      <th style="padding: 10px; border: 1px solid #dee2e6;">ID</th>
      <th style="padding: 10px; border: 1px solid #dee2e6;">User Story Description</th>
      <th style="padding: 10px; border: 1px solid #dee2e6; text-align: center;">Priority</th>
      <th style="padding: 10px; border: 1px solid #dee2e6; text-align: center;">Est. (SP)</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>US-035</td><td>Display subgroup performance table (Gender, Age)</td><td align="center"><b>M</b></td><td align="center"><b>5</b></td></tr>
    <tr><td>US-036</td><td>Display bias warning for sensitivity gap > 10%</td><td align="center"><b>M</b></td><td align="center"><b>3</b></td></tr>
    <tr><td>US-037</td><td>EU AI Act compliance checklist (8 items)</td><td align="center"><b>M</b></td><td align="center"><b>5</b></td></tr>
    <tr><td>US-038</td><td>Display training data representation comparison</td><td align="center"><b>M</b></td><td align="center"><b>5</b></td></tr>
    <tr><td>US-039</td><td>Display real-world AI failure case studies</td><td align="center"><b>S</b></td><td align="center"><b>3</b></td></tr>
  </tbody>
</table>

<h3 style="color: #2c3e50;">🎓 Reporting & Certificate</h3>
<table style="width: 100%; border-collapse: collapse; font-size: 13px; margin-bottom: 20px;">
  <thead>
    <tr style="background-color: #e9ecef;">
      <th style="padding: 10px; border: 1px solid #dee2e6;">ID</th>
      <th style="padding: 10px; border: 1px solid #dee2e6;">User Story Description</th>
      <th style="padding: 10px; border: 1px solid #dee2e6; text-align: center;">Priority</th>
      <th style="padding: 10px; border: 1px solid #dee2e6; text-align: center;">Est. (SP)</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>US-040</td><td>Download summary certificate after completing all steps</td><td align="center"><b>M</b></td><td align="center"><b>5</b></td></tr>
  </tbody>
</table>