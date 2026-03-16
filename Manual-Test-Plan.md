<h1 style="color: #2c3e50; border-bottom: 2px solid #eee; padding-bottom: 10px;">🧪 Manual Test Plan & Execution Report</h1>

<h3 style="color: #2c3e50; margin-top: 25px;">📈 Quality Metrics & Success Thresholds</h3>
<table style="width: 100%; border-collapse: collapse; margin-bottom: 30px; font-size: 13px; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;">
  <tr style="background-color: #343a40; color: white;">
    <th style="padding: 10px; border: 1px solid #454d55;">Metric</th>
    <th style="padding: 10px; border: 1px solid #454d55;">What to Measure</th>
    <th style="padding: 10px; border: 1px solid #454d55;">Target / Threshold</th>
  </tr>
  <tr>
    <td style="padding: 10px; border: 1px solid #454d55;"><b>CSV Upload Success Rate</b></td>
    <td style="padding: 10px; border: 1px solid #454d55;">Testing with 5 valid + 5 invalid CSV files</td>
    <td style="padding: 10px; border: 1px solid #454d55; color: #2ecc71;"><b>100% Correct Handling</b></td>
  </tr>
  <tr>
    <td style="padding: 10px; border: 1px solid #454d55;"><b>Gating Logic (Security)</b></td>
    <td style="padding: 10px; border: 1px solid #454d55;">Verification of locked steps before required actions</td>
    <td style="padding: 10px; border: 1px solid #454d55; color: #2ecc71;"><b>0 Bypass Bugs</b></td>
  </tr>
  <tr>
    <td style="padding: 10px; border: 1px solid #454d55;"><b>Domain Context Accuracy</b></td>
    <td style="padding: 10px; border: 1px solid #454d55;">Verification of clinical text for all specialties</td>
    <td style="padding: 10px; border: 1px solid #454d55; color: #2ecc71;"><b>20 / 20 Domains Correct</b></td>
  </tr>
  <tr>
    <td style="padding: 10px; border: 1px solid #454d55;"><b>Test Coverage</b></td>
    <td style="padding: 10px; border: 1px solid #454d55;">Total User Stories with passing test cases</td>
    <td style="padding: 10px; border: 1px solid #454d55; color: #2ecc71;"><b>100% Coverage (Sprint 1&2)</b></td>
  </tr>
</table>

<div style="display: flex; gap: 10px; margin-bottom: 20px; flex-wrap: wrap;">
  <div style="flex: 1; min-width: 150px; background-color: #fdf2f2; padding: 10px; border-radius: 5px; border: 1px solid #f5c6cb;">
    <strong style="color: #721c24;">S1 - Critical</strong><br>
    <small>MVP Core Pipeline (Must Have)</small>
  </div>
  <div style="flex: 1; min-width: 150px; background-color: #fff3cd; padding: 10px; border-radius: 5px; border: 1px solid #ffeeba;">
    <strong style="color: #856404;">S2 - High</strong><br>
    <small>Integrity & Safety Guards</small>
  </div>
  <div style="flex: 1; min-width: 150px; background-color: #d1ecf1; padding: 10px; border-radius: 5px; border: 1px solid #bee5eb;">
    <strong style="color: #0c5460;">S3 - Medium</strong><br>
    <small>Data Analysis & Warnings</small>
  </div>
  <div style="flex: 1; min-width: 150px; background-color: #e2e3e5; padding: 10px; border-radius: 5px; border: 1px solid #d6d8db;">
    <strong style="color: #383d41;">S4 - Low</strong><br>
    <small>Post-MVP / Extras</small>
  </div>
</div>

<table style="width: 100%; border-collapse: collapse; font-size: 12px; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;">
  <thead>
    <tr style="background-color: #343a40; color: white; text-align: left;">
      <th style="padding: 10px; border: 1px solid #454d55;">ID</th>
      <th style="padding: 10px; border: 1px solid #454d55;">Step</th>
      <th style="padding: 10px; border: 1px solid #454d55;">Test Title</th>
      <th style="padding: 10px; border: 1px solid #454d55;">Sev.</th>
      <th style="padding: 10px; border: 1px solid #454d55;">Expected Result</th>
      <th style="padding: 10px; border: 1px solid #454d55;">Status</th>
      <th style="padding: 10px; border: 1px solid #454d55;">Evidence</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>TC-001</td><td>Global</td><td>Specialty Select</td><td><b>S1</b></td><td>Clinical context updates</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-001.png</td></tr>
    <tr><td>TC-002</td><td>Global</td><td>Switch Reset</td><td><b>S2</b></td><td>Confirmation resets pipeline</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-002.png</td></tr>
    <tr><td>TC-003</td><td>Global</td><td>Privacy Notice</td><td><b>S4</b></td><td>Visible on all screens</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-003.png</td></tr>
    <tr><td>TC-004</td><td>Step 1</td><td>Context Display</td><td><b>S1</b></td><td>Problem/Population description shown</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-004.png</td></tr>
    <tr><td>TC-005</td><td>Step 2</td><td>Example Data</td><td><b>S1</b></td><td>Example dataset loads successfully</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-005.png</td></tr>
    <tr><td>TC-006</td><td>Step 2</td><td>Custom CSV</td><td><b>S1</b></td><td>Valid CSV loads with summary info</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-006.png</td></tr>
    <tr><td>TC-007</td><td>Step 2</td><td>Format Valid.</td><td><b>S2</b></td><td>Non-CSV files rejected with error</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-007.png</td></tr>
    <tr><td>TC-008</td><td>Step 2</td><td>Size Limit</td><td><b>S2</b></td><td>Files >50MB rejected with error</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-008.png</td></tr>
    <tr><td>TC-009</td><td>Step 2</td><td>Min Row Check</td><td><b>S2</b></td><td>Datasets <10 rows rejected</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-009.png</td></tr>
    <tr style="background-color: #fff5f5;"><td>TC-010</td><td>Step 2</td><td>Numeric Check</td><td><b>S2</b></td><td>Error if no numeric columns found</td><td style="color: #e74c3c;"><b>⏳ Pending</b></td><td align="center">TC-010.png</td></tr>
    <tr><td>TC-011</td><td>Step 2</td><td>Missing Values</td><td><b>S3</b></td><td>Columns with missing values are flagged</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-011.png</td></tr>
    <tr><td>TC-012</td><td>Step 2</td><td>Outcome Dist.</td><td><b>S3</b></td><td>Counts per outcome category shown</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-012.png</td></tr>
    <tr><td>TC-013</td><td>Step 2</td><td>Imbalance Warn</td><td><b>S3</b></td><td>Warning for rare outcome categories</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-013.png</td></tr>
    <tr><td>TC-014</td><td>Step 2</td><td>Column Mapper</td><td><b>S1</b></td><td>Target/Measurement mapped & saved</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-014.png</td></tr>
    <tr><td>TC-015</td><td>Step 2</td><td>Step 3 Gate</td><td><b>S2</b></td><td>Step 3 locked until mapper is saved</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-015.png</td></tr>
    <tr><td>TC-016</td><td>Step 3</td><td>Split Slider</td><td><b>S2</b></td><td>Train/Test % updates via slider</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-016.png</td></tr>
    <tr><td>TC-017</td><td>Step 3</td><td>Missing Strat.</td><td><b>S2</b></td><td>Strategy (Median/Mode/Remove) applied</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-017.png</td></tr>
    <tr><td>TC-018</td><td>Step 3</td><td>Normalization</td><td><b>S2</b></td><td>Z-score, Min-Max, or None applied</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-018.png</td></tr>
    <tr><td>TC-019</td><td>Step 3</td><td>SMOTE Toggle</td><td><b>S4</b></td><td>Synthetic rows created for rare cases</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-019.png</td></tr>
    <tr><td>TC-020</td><td>Step 3</td><td>Prep. Comparison</td><td><b>S1</b></td><td>Before/After dataset comparison shown</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-020.png</td></tr>
    <tr style="background-color: #fff5f5;"><td>TC-021</td><td>Step 3</td><td>Step 4 Gate</td><td><b>S2</b></td><td>Step 4 locked until preparation applied</td><td style="color: #e74c3c;"><b>⏳ Pending</b></td><td align="center">TC-021.png</td></tr>
    <tr><td>TC-022</td><td>Step 4</td><td>Model Selection</td><td><b>S1</b></td><td>Choice of 6 specific ML models</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-022.png</td></tr>
    <tr><td>TC-023</td><td>Step 4</td><td>Auto-Retrain</td><td><b>S2</b></td><td>Metrics update automatically on change</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-023.png</td></tr>
    <tr><td>TC-024</td><td>Step 4</td><td>Manual Train</td><td><b>S1</b></td><td>Manual training trigger executes</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-024.png</td></tr>
    <tr><td>TC-025</td><td>Step 4</td><td>Model Compare</td><td><b>S3</b></td><td>Added to comparison table with metrics</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-025.png</td></tr>
    <tr><td>TC-026</td><td>Step 4</td><td>Step 5 Gate</td><td><b>S2</b></td><td>Step 5 locked until model is trained</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-026.png</td></tr>
    <tr><td>TC-027</td><td>Step 5</td><td>Perf. Measures</td><td><b>S1</b></td><td>6 metrics shown with clinical info</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-027.png</td></tr>
    <tr><td>TC-028</td><td>Step 5</td><td>Confusion Mat.</td><td><b>S1</b></td><td>2x2 matrix with clinical labels</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-028.png</td></tr>
    <tr><td>TC-029</td><td>Step 5</td><td>ROC Curve</td><td><b>S3</b></td><td>ROC curve with interpretation guide</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-029.png</td></tr>
    <tr><td>TC-030</td><td>Step 5</td><td>Sens. Warning</td><td><b>S2</b></td><td>Warning active if Sensitivity < 50%</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-030.png</td></tr>
    <tr><td>TC-031</td><td>Step 6</td><td>Step 6 Gate</td><td><b>S4</b></td><td>Step 6 locked until results ready</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-031.png</td></tr>
    <tr><td>TC-032</td><td>Step 6</td><td>Global Importance</td><td><b>S4</b></td><td>Bar chart uses clinical terminology</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-032.png</td></tr>
    <tr><td>TC-033</td><td>Step 6</td><td>Waterfall Plot</td><td><b>S4</b></td><td>Individual risk factors explained</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-033.png</td></tr>
    <tr><td>TC-034</td><td>Step 6</td><td>Causation Note</td><td><b>S4</b></td><td>Association vs Causation text shown</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-034.png</td></tr>
    <tr><td>TC-035</td><td>Step 7</td><td>Subgroup Table</td><td><b>S4</b></td><td>Performance breakdown by Gender/Age</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-035.png</td></tr>
    <tr><td>TC-036</td><td>Step 7</td><td>Bias Warning</td><td><b>S4</b></td><td>Active for sensitivity gap > 10%</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-036.png</td></tr>
    <tr><td>TC-037</td><td>Step 7</td><td>EU AI Checklist</td><td><b>S4</b></td><td>8-item checklist with pre-checks</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-037.png</td></tr>
    <tr><td>TC-038</td><td>Step 7</td><td>Representation</td><td><b>S4</b></td><td>Demographics comparison shown</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-038.png</td></tr>
    <tr><td>TC-039</td><td>Step 7</td><td>Case Studies</td><td><b>S4</b></td><td>3 failure cases with mitigations</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-039.png</td></tr>
    <tr><td>TC-040</td><td>Certif.</td><td>Summary PDF</td><td><b>S4</b></td><td>Generate PDF certificate with results</td><td style="color: #2ecc71;"><b>✅ Passed</b></td><td align="center">TC-040.png</td></tr>
  </tbody>
</table>