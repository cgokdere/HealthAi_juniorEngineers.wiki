<h1 style="color: #2c3e50; border-bottom: 2px solid #eee; padding-bottom: 10px;">📋 Product Backlog</h1>

<p>This document defines the functional requirements and complexity estimations for the 7-step clinical pipeline. All User Stories are designed to ensure functional correctness, clinical interpretability, and patient safety compliance.</p>

<div style="background-color: #f8f9fa; padding: 15px; border-radius: 8px; border: 1px solid #dee2e6; margin-bottom: 20px;">
  <strong>Sprint 1 Velocity Note:</strong> All tasks are estimated using Story Points (SP) based on technical complexity and clinical risk.
</div>

<h2 style="color: #2980b9;">🚦 MoSCoW Priority Legend</h2>
<table style="width: 100%; border-collapse: collapse; margin-bottom: 25px; font-size: 14px;">
  <tr style="background-color: #f2f2f2;">
    <th style="padding: 10px; border: 1px solid #ddd; width: 25%;">Priority</th>
    <th style="padding: 10px; border: 1px solid #ddd;">Meaning</th>
  </tr>
  <tr>
    <td style="padding: 10px; border: 1px solid #ddd;"><b>Must Have (M)</b></td>
    <td style="padding: 10px; border: 1px solid #ddd;">Critical for core functionality and MVP delivery.</td>
  </tr>
  <tr>
    <td style="padding: 10px; border: 1px solid #ddd;"><b>Should Have (S)</b></td>
    <td style="padding: 10px; border: 1px solid #ddd;">Important features for next iterations.</td>
  </tr>
  <tr>
    <td style="padding: 10px; border: 1px solid #ddd;"><b>Could Have (C)</b></td>
    <td style="padding: 10px; border: 1px solid #ddd;">Post-MVP / Nice-to-Have enhancements.</td>
  </tr>
</table>

<h2 style="color: #2c3e50;">🛡️ Wrapper (Global UI)</h2>
<table style="width: 100%; border-collapse: collapse; margin-bottom: 20px; font-size: 13px;">
  <tr style="background-color: #f2f2f2;">
    <th style="padding: 8px; border: 1px solid #ddd; width: 80px;">ID</th>
    <th style="padding: 8px; border: 1px solid #ddd;">User Story Description</th>
    <th style="padding: 8px; border: 1px solid #ddd; width: 60px;">Priority</th>
    <th style="padding: 8px; border: 1px solid #ddd; width: 60px;">Est. (SP)</th>
  </tr>
  <tr><td>US-001</td><td>Select medical specialty from domain pill bar</td><td align="center">M</td><td align="center">3</td></tr>
  <tr><td>US-002</td><td>Confirm specialty switch and reset pipeline</td><td align="center">M</td><td align="center">3</td></tr>
  <tr><td>US-003</td><td>Display privacy notice on all screens</td><td align="center">C</td><td align="center">2</td></tr>
</table>

<h2 style="color: #27ae60;">🌐 Step 1: Clinical Context (US-004)</h2>
<table style="width: 100%; border-collapse: collapse; margin-bottom: 20px; font-size: 13px;">
  <tr><td style="width: 80px;">US-004</td><td>Display clinical problem, population, and predicted outcome</td><td align="center" style="width: 60px;">M</td><td align="center" style="width: 60px;">2</td></tr>
</table>

<h2 style="color: #27ae60;">📊 Step 2: Data Upload & Exploration (US-006 - US-015)</h2>
<p><small><i>Note: US-005 (Built-in Dataset) acts as the motor for this step.</i></small></p>
<table style="width: 100%; border-collapse: collapse; margin-bottom: 20px; font-size: 13px;">
  <tr style="background-color: #e9f7ef;">
    <th style="padding: 8px; border: 1px solid #ddd; width: 80px;">ID</th>
    <th style="padding: 8px; border: 1px solid #ddd;">User Story Description</th>
    <th style="padding: 8px; border: 1px solid #ddd; width: 60px;">Priority</th>
    <th style="padding: 8px; border: 1px solid #ddd; width: 60px;">Est. (SP)</th>
  </tr>
  <tr><td>US-005</td><td>Use built-in example dataset</td><td align="center">M</td><td align="center">3</td></tr>
  <tr><td>US-006</td><td>Upload custom CSV dataset</td><td align="center">M</td><td align="center">5</td></tr>
  <tr><td>US-007</td><td>Validate CSV file format and requirements</td><td align="center">M</td><td align="center">3</td></tr>
  <tr><td>US-008</td><td>Enforce CSV size limit (50MB)</td><td align="center">M</td><td align="center">1</td></tr>
  <tr><td>US-009</td><td>Enforce minimum dataset size (10 rows)</td><td align="center">M</td><td align="center">1</td></tr>
  <tr><td>US-010</td><td>Require at least one numeric measurement column</td><td align="center">M</td><td align="center">1</td></tr>
  <tr><td>US-011</td><td>Display column summary with missing value indicators</td><td align="center">C</td><td align="center">3</td></tr>
  <tr><td>US-012</td><td>Display outcome distribution</td><td align="center">C</td><td align="center">2</td></tr>
  <tr><td>US-013</td><td>Display class imbalance warning</td><td align="center">C</td><td align="center">2</td></tr>
  <tr><td>US-014</td><td>Map target and measurement columns (Column Mapper)</td><td align="center">M</td><td align="center">5</td></tr>
  <tr><td>US-015</td><td>Gate Step 3 until Column Mapper is saved</td><td align="center">M</td><td align="center">3</td></tr>
</table>

<h2 style="color: #27ae60;">⚙️ Step 3: Data Preparation (US-016 - US-021)</h2>
<table style="width: 100%; border-collapse: collapse; margin-bottom: 20px; font-size: 13px;">
  <tr style="background-color: #e9f7ef;">
    <th style="padding: 8px; border: 1px solid #ddd; width: 80px;">ID</th>
    <th style="padding: 8px; border: 1px solid #ddd;">User Story Description</th>
    <th style="padding: 8px; border: 1px solid #ddd; width: 60px;">Priority</th>
    <th style="padding: 8px; border: 1px solid #ddd; width: 60px;">Est. (SP)</th>
  </tr>
  <tr><td>US-016</td><td>Adjust training and testing split</td><td align="center">M</td><td align="center">3</td></tr>
  <tr><td>US-017</td><td>Select missing value handling strategy</td><td align="center">M</td><td align="center">3</td></tr>
  <tr><td>US-018</td><td>Select normalization method</td><td align="center">M</td><td align="center">3</td></tr>
  <tr><td>US-019</td><td>Enable SMOTE for class imbalance</td><td align="center">C</td><td align="center">5</td></tr>
  <tr><td>US-020</td><td>Apply preparation settings and show comparison</td><td align="center">M</td><td align="center">5</td></tr>
  <tr><td>US-021</td><td>Gate Step 4 until Step 3 is validated</td><td align="center">M</td><td align="center">2</td></tr>
</table>

<h2 style="color: #27ae60;">🤖 Step 4: ML Model Training & Hyperparameter Tuning (US-022 - US-026)</h2>
<table style="width: 100%; border-collapse: collapse; margin-bottom: 20px; font-size: 13px;">
  <tr style="background-color: #e9f7ef;">
    <th style="padding: 8px; border: 1px solid #ddd; width: 80px;">ID</th>
    <th style="padding: 8px; border: 1px solid #ddd;">User Story Description</th>
    <th style="padding: 8px; border: 1px solid #ddd; width: 60px;">Priority</th>
    <th style="padding: 8px; border: 1px solid #ddd; width: 60px;">Est. (SP)</th>
  </tr>
  <tr><td>US-022</td><td>Select one of six ML models</td><td align="center">M</td><td align="center">3</td></tr>
  <tr><td>US-023</td><td>Enable Auto-Retrain by default</td><td align="center">M</td><td align="center">3</td></tr>
  <tr><td>US-024</td><td>Provide manual training option when Auto-Retrain is disabled</td><td align="center">M</td><td align="center">5</td></tr>
  <tr><td>US-025</td><td>Add trained models to comparison table</td><td align="center">C</td><td align="center">3</td></tr>
  <tr><td>US-026</td><td>Gate Step 5 until a model is trained</td><td align="center">M</td><td align="center">2</td></tr>
</table>

<h2 style="color: #27ae60;">📈 Step 5: Model Evaluation & Visualization (US-027 - US-030)</h2>
<table style="width: 100%; border-collapse: collapse; margin-bottom: 20px; font-size: 13px;">
  <tr style="background-color: #e9f7ef;">
    <th style="padding: 8px; border: 1px solid #ddd; width: 80px;">ID</th>
    <th style="padding: 8px; border: 1px solid #ddd;">User Story Description</th>
    <th style="padding: 8px; border: 1px solid #ddd; width: 60px;">Priority</th>
    <th style="padding: 8px; border: 1px solid #ddd; width: 60px;">Est. (SP)</th>
  </tr>
  <tr><td>US-027</td><td>Display performance measures with explanations</td><td align="center">M</td><td align="center">5</td></tr>
  <tr><td>US-028</td><td>Display confusion matrix with clinical labels</td><td align="center">M</td><td align="center">3</td></tr>
  <tr><td>US-029</td><td>Display ROC curve with interpretation guidance</td><td align="center">S</td><td align="center">3</td></tr>
  <tr><td>US-030</td><td>Display low-sensitivity warning (<50%)</td><td align="center">M</td><td align="center">2</td></tr>
</table>

<h2 style="color: #7f8c8d;">💡 Step 6: Explainability System (Post-MVP - US-031 - US-034)</h2>
<table style="width: 100%; border-collapse: collapse; margin-bottom: 20px; font-size: 13px;">
  <tr style="background-color: #f8f9fa;">
    <th style="padding: 8px; border: 1px solid #ddd; width: 80px;">ID</th>
    <th style="padding: 8px; border: 1px solid #ddd;">User Story Description</th>
    <th style="padding: 8px; border: 1px solid #ddd; width: 60px;">Priority</th>
    <th style="padding: 8px; border: 1px solid #ddd; width: 60px;">Est. (SP)</th>
  </tr>
  <tr><td>US-031</td><td>Gate Step 6 until Step 5 results are available</td><td align="center">C</td><td align="center">2</td></tr>
  <tr><td>US-032</td><td>Display global feature importance (Bar Chart)</td><td align="center">C</td><td align="center">5</td></tr>
  <tr><td>US-033</td><td>Display single-patient explanation (waterfall)</td><td align="center">C</td><td align="center">5</td></tr>
  <tr><td>US-034</td><td>Display association-not-causation reminder</td><td align="center">C</td><td align="center">1</td></tr>
</table>

<h2 style="color: #7f8c8d;">⚖️ Step 7: Ethics & Bias (Post-MVP - US-035 - US-039)</h2>
<table style="width: 100%; border-collapse: collapse; margin-bottom: 20px; font-size: 13px;">
  <tr style="background-color: #f8f9fa;">
    <th style="padding: 8px; border: 1px solid #ddd; width: 80px;">ID</th>
    <th style="padding: 8px; border: 1px solid #ddd;">User Story Description</th>
    <th style="padding: 8px; border: 1px solid #ddd; width: 60px;">Priority</th>
    <th style="padding: 8px; border: 1px solid #ddd; width: 60px;">Est. (SP)</th>
  </tr>
  <tr><td>US-035</td><td>Display subgroup performance by gender/age</td><td align="center">C</td><td align="center">5</td></tr>
  <tr><td>US-036</td><td>Display bias warning for sensitivity gap > 10%</td><td align="center">C</td><td align="center">3</td></tr>
  <tr><td>US-037</td><td>Display EU AI Act compliance checklist</td><td align="center">C</td><td align="center">5</td></tr>
  <tr><td>US-038</td><td>Display training data representation comparison</td><td align="center">C</td><td align="center">5</td></tr>
  <tr><td>US-039</td><td>Display real-world AI failure case studies</td><td align="center">C</td><td align="center">3</td></tr>
</table>

<h2 style="color: #2c3e50;">🎓 Wrapper (Certificate): US-040</h2>
<table style="width: 100%; border-collapse: collapse; margin-bottom: 20px; font-size: 13px;">
  <tr><td style="width: 80px;">US-040</td><td>Download summary certificate after completion</td><td align="center" style="width: 60px;">C</td><td align="center" style="width: 60px;">5</td></tr>
</table>