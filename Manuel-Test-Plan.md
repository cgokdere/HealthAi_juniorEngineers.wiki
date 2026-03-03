<h1>🧪 Manual Test Plan</h1>
<p><strong>Comprehensive Quality Assurance Suite with Severity & Story Points</strong></p>

<div style="background-color: #f8f9fa; padding: 15px; border-left: 5px solid #6c757d; margin-bottom: 25px;">
  <strong>Objective:</strong> This test plan ensures that all 41 user stories meet the defined acceptance criteria across the 7-step clinical pipeline. Severity levels are assigned based on MVP impact.
</div>

<h3>🚥 Severity Legend</h3>
<table style="width: 100%; border-collapse: collapse; margin-bottom: 20px; font-size: 14px;">
  <tr style="background-color: #fcfcfc;">
    <td style="padding: 8px; border: 1px solid #dee2e6;"><span style="color: #d9534f; font-weight: bold;">S1 - Critical</span></td>
    <td style="padding: 8px; border: 1px solid #dee2e6;">Highest Priority (MVP Core Pipeline)</td>
    <td style="padding: 8px; border: 1px solid #dee2e6;"><span style="color: #f0ad4e; font-weight: bold;">S2 - High</span></td>
    <td style="padding: 8px; border: 1px solid #dee2e6;">High Priority (Integrity & Safeguards)</td>
  </tr>
  <tr style="background-color: #fcfcfc;">
    <td style="padding: 8px; border: 1px solid #dee2e6;"><span style="color: #5bc0de; font-weight: bold;">S3 - Medium</span></td>
    <td style="padding: 8px; border: 1px solid #dee2e6;">Medium Priority (Data Enhancements)</td>
    <td style="padding: 8px; border: 1px solid #dee2e6;"><span style="color: #777; font-weight: bold;">S4 - Low</span></td>
    <td style="padding: 8px; border: 1px solid #dee2e6;">Lower Priority (Ethics & Extras)</td>
  </tr>
</table>

<hr>

<h3>📋 Master Test Suite</h3>
<table style="width: 100%; border-collapse: collapse; font-size: 13px;">
  <thead>
    <tr style="background-color: #e9ecef; text-align: left;">
      <th style="padding: 10px; border: 1px solid #dee2e6;">ID</th>
      <th style="padding: 10px; border: 1px solid #dee2e6;">Step</th>
      <th style="padding: 10px; border: 1px solid #dee2e6;">Test Title</th>
      <th style="padding: 10px; border: 1px solid #dee2e6;">Severity</th>
      <th style="padding: 10px; border: 1px solid #dee2e6;">Est. (SP)</th>
      <th style="padding: 10px; border: 1px solid #dee2e6;">Expected Result</th>
      <th style="padding: 10px; border: 1px solid #dee2e6;">Status</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>TC-001</td><td>Global</td><td>Specialty Select</td><td><b style="color:#d9534f">S1</b></td><td><b>3</b></td><td>Clinical context updates</td><td>🟡</td></tr>
    <tr><td>TC-002</td><td>Global</td><td>Switch Reset</td><td><b style="color:#f0ad4e">S2</b></td><td><b>3</b></td><td>Confirmation resets pipeline</td><td>🟡</td></tr>
    <tr><td>TC-003</td><td>Global</td><td>Privacy Notice</td><td><b style="color:#777">S4</b></td><td><b>2</b></td><td>Visible on all screens</td><td>🟡</td></tr>
    <tr><td>TC-004</td><td>Step 1</td><td>Context Display</td><td><b style="color:#d9534f">S1</b></td><td><b>2</b></td><td>Problem and population shown</td><td>🟡</td></tr>
    <tr><td>TC-041</td><td>Step 1</td><td>Domain PDF</td><td><b style="color:#777">S4</b></td><td><b>2</b></td><td>Domain Plan PDF is downloaded</td><td>🟡</td></tr>
    <tr><td>TC-005</td><td>Step 2</td><td>Example Data</td><td><b style="color:#d9534f">S1</b></td><td><b>3</b></td><td>Specialty data loads</td><td>🟡</td></tr>
    <tr><td>TC-006</td><td>Step 2</td><td>Custom CSV</td><td><b style="color:#d9534f">S1</b></td><td><b>5</b></td><td>Success banner with counts</td><td>🟡</td></tr>
    <tr><td>TC-007</td><td>Step 2</td><td>Format Valid.</td><td><b style="color:#f0ad4e">S2</b></td><td><b>3</b></td><td>Error: Invalid file format</td><td>🟡</td></tr>
    <tr><td>TC-008</td><td>Step 2</td><td>Size Limit</td><td><b style="color:#f0ad4e">S2</b></td><td><b>1</b></td><td>Error: File too large</td><td>🟡</td></tr>
    <tr><td>TC-009</td><td>Step 2</td><td>Min Row Check</td><td><b style="color:#f0ad4e">S2</b></td><td><b>1</b></td><td>Error: Min 10 rows required</td><td>🟡</td></tr>
    <tr><td>TC-010</td><td>Step 2</td><td>Numeric Check</td><td><b style="color:#f0ad4e">S2</b></td><td><b>1</b></td><td>Error: Numeric col required</td><td>🟡</td></tr>
    <tr><td>TC-011</td><td>Step 2</td><td>Missing Values</td><td><b style="color:#5bc0de">S3</b></td><td><b>3</b></td><td>Missing indicators highlighted</td><td>🟡</td></tr>
    <tr><td>TC-012</td><td>Step 2</td><td>Outcome Dist.</td><td><b style="color:#5bc0de">S3</b></td><td><b>2</b></td><td>Counts per category shown</td><td>🟡</td></tr>
    <tr><td>TC-013</td><td>Step 2</td><td>Imbalance Warn</td><td><b style="color:#5bc0de">S3</b></td><td><b>2</b></td><td>Risk warning banner active</td><td>🟡</td></tr>
    <tr><td>TC-014</td><td>Step 2</td><td>Column Mapper</td><td><b style="color:#d9534f">S1</b></td><td><b>5</b></td><td>Mapping saves; Step 3 unlocks</td><td>🟡</td></tr>
    <tr><td>TC-015</td><td>Step 2</td><td>Step 3 Gate</td><td><b style="color:#f0ad4e">S2</b></td><td><b>3</b></td><td>Step 3 remains locked</td><td>🟡</td></tr>
    <tr><td>TC-016</td><td>Step 3</td><td>Split Slider</td><td><b style="color:#f0ad4e">S2</b></td><td><b>3</b></td><td>Train/Test % updates</td><td>🟡</td></tr>
    <tr><td>TC-017</td><td>Step 3</td><td>Missing Strat.</td><td><b style="color:#f0ad4e">S2</b></td><td><b>3</b></td><td>Strategy applied to dataset</td><td>🟡</td></tr>
    <tr><td>TC-018</td><td>Step 3</td><td>Normalization</td><td><b style="color:#f0ad4e">S2</b></td><td><b>3</b></td><td>Values are rescaled</td><td>🟡</td></tr>
    <tr><td>TC-019</td><td>Step 3</td><td>SMOTE Toggle</td><td><b style="color:#777">S4</b></td><td><b>5</b></td><td>Synthetic rows added</td><td>🟡</td></tr>
    <tr><td>TC-020</td><td>Step 3</td><td>Prep. Comparison</td><td><b style="color:#d9534f">S1</b></td><td><b>5</b></td><td>Before/After stats displayed</td><td>🟡</td></tr>
    <tr><td>TC-021</td><td>Step 3</td><td>Step 4 Gate</td><td><b style="color:#f0ad4e">S2</b></td><td><b>2</b></td><td>Step 4 remains locked</td><td>🟡</td></tr>
    <tr><td>TC-022</td><td>Step 4</td><td>Model Selection</td><td><b style="color:#d9534f">S1</b></td><td><b>3</b></td><td>6 models available</td><td>🟡</td></tr>
    <tr><td>TC-023</td><td>Step 4</td><td>Auto-Retrain</td><td><b style="color:#f0ad4e">S2</b></td><td><b>3</b></td><td>Metrics update automatically</td><td>🟡</td></tr>
    <tr><td>TC-024</td><td>Step 4</td><td>Manual Train</td><td><b style="color:#d9534f">S1</b></td><td><b>5</b></td><td>Model trains on manual trigger</td><td>🟡</td></tr>
    <tr><td>TC-025</td><td>Step 4</td><td>Model Compare</td><td><b style="color:#5bc0de">S3</b></td><td><b>3</b></td><td>Added to comparison table</td><td>🟡</td></tr>
    <tr><td>TC-026</td><td>Step 4</td><td>Step 5 Gate</td><td><b style="color:#f0ad4e">S2</b></td><td><b>2</b></td><td>Step 5 remains locked</td><td>🟡</td></tr>
    <tr><td>TC-027</td><td>Step 5</td><td>Perf. Measures</td><td><b style="color:#d9534f">S1</b></td><td><b>5</b></td><td>6 metrics with explanations</td><td>🟡</td></tr>
    <tr><td>TC-028</td><td>Step 5</td><td>Confusion Mat.</td><td><b style="color:#d9534f">S1</b></td><td><b>3</b></td><td>Matrix with clinical labels</td><td>🟡</td></tr>
    <tr><td>TC-029</td><td>Step 5</td><td>ROC Curve</td><td><b style="color:#5bc0de">S3</b></td><td><b>3</b></td><td>ROC Curve with AUC displayed</td><td>🟡</td></tr>
    <tr><td>TC-030</td><td>Step 5</td><td>Sens. Warning</td><td><b style="color:#f0ad4e">S2</b></td><td><b>2</b></td><td>Red warning for Sens. < 50%</td><td>🟡</td></tr>
    <tr><td>TC-031</td><td>Step 6</td><td>Step 6 Gate</td><td><b style="color:#777">S4</b></td><td><b>2</b></td><td>Locked until results ready</td><td>🟡</td></tr>
    <tr><td>TC-032</td><td>Step 6</td><td>Global Importance</td><td><b style="color:#777">S4</b></td><td><b>5</b></td><td>Bar chart uses clinical terms</td><td>🟡</td></tr>
    <tr><td>TC-033</td><td>Step 6</td><td>Waterfall Plot</td><td><b style="color:#777">S4</b></td><td><b>5</b></td><td>Individual risk factors shown</td><td>🟡</td></tr>
    <tr><td>TC-034</td><td>Step 6</td><td>Causation Note</td><td><b style="color:#777">S4</b></td><td><b>1</b></td><td>Association vs Causation text</td><td>🟡</td></tr>
    <tr><td>TC-035</td><td>Step 7</td><td>Subgroup Table</td><td><b style="color:#777">S4</b></td><td><b>5</b></td><td>Performance by Gender/Age</td><td>🟡</td></tr>
    <tr><td>TC-036</td><td>Step 7</td><td>Bias Warning</td><td><b style="color:#777">S4</b></td><td><b>3</b></td><td>Active for gap > 10%</td><td>🟡</td></tr>
    <tr><td>TC-037</td><td>Step 7</td><td>EU AI Checklist</td><td><b style="color:#777">S4</b></td><td><b>5</b></td><td>8-item compliance checklist</td><td>🟡</td></tr>
    <tr><td>TC-038</td><td>Step 7</td><td>Representation</td><td><b style="color:#777">S4</b></td><td><b>5</b></td><td>Demographics comparison shown</td><td>🟡</td></tr>
    <tr><td>TC-039</td><td>Step 7</td><td>Case Studies</td><td><b style="color:#777">S4</b></td><td><b>3</b></td><td>3 failure cases displayed</td><td>🟡</td></tr>
    <tr><td>TC-040</td><td>Certif.</td><td>Summary PDF</td><td><b style="color:#777">S4</b></td><td><b>5</b></td><td>PDF generated with all results</td><td>🟡</td></tr>
  </tbody>
</table>