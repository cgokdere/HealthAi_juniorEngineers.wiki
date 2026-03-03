<h1>🧪 Manual Test Plan with Severity (Full Suite)</h1>
<p>Severity levels are assigned based on the <b>Backlog Prioritization</b> document[cite: 4, 7].</p>

<h3>🚥 Severity Legend</h3>
<table>
  <tr><td style="background-color: #dc3545; color: white;"><b>S1 - Critical</b></td><td>Highest Priority (MVP Core Pipeline) </td></tr>
  <tr><td style="background-color: #fd7e14; color: white;"><b>S2 - High</b></td><td>High Priority (Integrity & Safeguards) </td></tr>
  <tr><td style="background-color: #ffc107;"><b>S3 - Medium</b></td><td>Medium Priority (Data Enhancements) </td></tr>
  <tr><td style="background-color: #007bff; color: white;"><b>S4 - Low</b></td><td>Lower/Low/Lowest Priority (Ethics & Extras) </td></tr>
</table>

<hr>

<table width="100%">
  <thead>
    <tr style="background-color: #e9ecef;">
      <th>ID</th>
      <th>Step</th>
      <th>Title</th>
      <th>Severity</th>
      <th>Expected Result (Pass Criteria)</th>
      <th>Status</th>
    </tr>
  </thead>
  <tbody>
    <tr><td><b>TC-001</b></td><td>Global</td><td>Specialty Select</td><td style="color: #dc3545;"><b>S1</b></td><td>Clinical context updates[cite: 12].</td><td>🟡</td></tr>
    <tr><td><b>TC-002</b></td><td>Global</td><td>Switch Reset</td><td style="color: #fd7e14;"><b>S2</b></td><td>Confirmation resets pipeline[cite: 23].</td><td>🟡</td></tr>
    <tr><td><b>TC-003</b></td><td>Global</td><td>Privacy Notice</td><td style="color: #007bff;"><b>S4</b></td><td>Visible on all screens[cite: 55].</td><td>🟡</td></tr>
    <tr><td><b>TC-004</b></td><td>Step 1</td><td>Context Display</td><td style="color: #dc3545;"><b>S1</b></td><td>Problem and population shown[cite: 21].</td><td>🟡</td></tr>
    <tr><td><b>TC-041</b></td><td>Step 1</td><td>Domain PDF</td><td style="color: #007bff;"><b>S4</b></td><td>Domain Plan PDF is downloaded[cite: 54].</td><td>🟡</td></tr>
    <tr><td><b>TC-005</b></td><td>Step 2</td><td>Example Data</td><td style="color: #dc3545;"><b>S1</b></td><td>Specialty data loads[cite: 14].</td><td>🟡</td></tr>
    <tr><td><b>TC-006</b></td><td>Step 2</td><td>Custom CSV</td><td style="color: #dc3545;"><b>S1</b></td><td>Success banner with counts[cite: 13].</td><td>🟡</td></tr>
    <tr><td><b>TC-007</b></td><td>Step 2</td><td>Format Valid.</td><td style="color: #fd7e14;"><b>S2</b></td><td>Error: Invalid file format[cite: 24].</td><td>🟡</td></tr>
    <tr><td><b>TC-008</b></td><td>Step 2</td><td>Size Limit</td><td style="color: #fd7e14;"><b>S2</b></td><td>Error: File too large[cite: 25].</td><td>🟡</td></tr>
    <tr><td><b>TC-009</b></td><td>Step 2</td><td>Min Row Check</td><td style="color: #fd7e14;"><b>S2</b></td><td>Error: Min 10 rows required[cite: 26].</td><td>🟡</td></tr>
    <tr><td><b>TC-010</b></td><td>Step 2</td><td>Numeric Check</td><td style="color: #fd7e14;"><b>S2</b></td><td>Error: Numeric col required[cite: 27].</td><td>🟡</td></tr>
    <tr><td><b>TC-011</b></td><td>Step 2</td><td>Missing Values</td><td style="color: #ffc107;"><b>S3</b></td><td>Missing indicators highlighted[cite: 37].</td><td>🟡</td></tr>
    <tr><td><b>TC-012</b></td><td>Step 2</td><td>Outcome Dist.</td><td style="color: #ffc107;"><b>S3</b></td><td>Counts per category shown[cite: 38].</td><td>🟡</td></tr>
    <tr><td><b>TC-013</b></td><td>Step 2</td><td>Imbalance Warn</td><td style="color: #ffc107;"><b>S3</b></td><td>Risk warning banner active[cite: 39].</td><td>🟡</td></tr>
    <tr><td><b>TC-014</b></td><td>Step 2</td><td>Column Mapper</td><td style="color: #dc3545;"><b>S1</b></td><td>Mapping saves; Step 3 unlocks[cite: 15].</td><td>🟡</td></tr>
    <tr><td><b>TC-015</b></td><td>Step 2</td><td>Step 3 Gate</td><td style="color: #fd7e14;"><b>S2</b></td><td>Step 3 remains locked[cite: 28].</td><td>🟡</td></tr>
    <tr><td><b>TC-016</b></td><td>Step 3</td><td>Split Slider</td><td style="color: #fd7e14;"><b>S2</b></td><td>Train/Test % updates[cite: 31].</td><td>🟡</td></tr>
    <tr><td><b>TC-017</b></td><td>Step 3</td><td>Missing Strat.</td><td style="color: #fd7e14;"><b>S2</b></td><td>Strategy applied to dataset[cite: 32].</td><td>🟡</td></tr>
    <tr><td><b>TC-018</b></td><td>Step 3</td><td>Normalization</td><td style="color: #fd7e14;"><b>S2</b></td><td>Values are rescaled[cite: 33].</td><td>🟡</td></tr>
    <tr><td><b>TC-019</b></td><td>Step 3</td><td>SMOTE Toggle</td><td style="color: #007bff;"><b>S4</b></td><td>Synthetic rows added[cite: 56].</td><td>🟡</td></tr>
    <tr><td><b>TC-020</b></td><td>Step 3</td><td>Prep. Comparison</td><td style="color: #dc3545;"><b>S1</b></td><td>Before/After stats displayed[cite: 16].</td><td>🟡</td></tr>
    <tr><td><b>TC-021</b></td><td>Step 3</td><td>Step 4 Gate</td><td style="color: #fd7e14;"><b>S2</b></td><td>Step 4 remains locked[cite: 29].</td><td>🟡</td></tr>
    <tr><td><b>TC-022</b></td><td>Step 4</td><td>Model Selection</td><td style="color: #dc3545;"><b>S1</b></td><td>6 models available[cite: 17].</td><td>🟡</td></tr>
    <tr><td><b>TC-023</b></td><td>Step 4</td><td>Auto-Retrain</td><td style="color: #fd7e14;"><b>S2</b></td><td>Metrics update automatically[cite: 34].</td><td>🟡</td></tr>
    <tr><td><b>TC-024</b></td><td>Step 4</td><td>Manual Train</td><td style="color: #dc3545;"><b>S1</b></td><td>Model trains on manual trigger[cite: 18].</td><td>🟡</td></tr>
    <tr><td><b>TC-025</b></td><td>Step 4</td><td>Model Compare</td><td style="color: #ffc107;"><b>S3</b></td><td>Added to comparison table[cite: 40].</td><td>🟡</td></tr>
    <tr><td><b>TC-026</b></td><td>Step 4</td><td>Step 5 Gate</td><td style="color: #fd7e14;"><b>S2</b></td><td>Step 5 remains locked[cite: 30].</td><td>🟡</td></tr>
    <tr><td><b>TC-027</b></td><td>Step 5</td><td>Perf. Measures</td><td style="color: #dc3545;"><b>S1</b></td><td>6 metrics with explanations[cite: 19].</td><td>🟡</td></tr>
    <tr><td><b>TC-028</b></td><td>Step 5</td><td>Confusion Mat.</td><td style="color: #dc3545;"><b>S1</b></td><td>Matrix with clinical labels[cite: 20].</td><td>🟡</td></tr>
    <tr><td><b>TC-029</b></td><td>Step 5</td><td>ROC Curve</td><td style="color: #ffc107;"><b>S3</b></td><td>ROC Curve with AUC displayed[cite: 41].</td><td>🟡</td></tr>
    <tr><td><b>TC-030</b></td><td>Step 5</td><td>Sens. Warning</td><td style="color: #fd7e14;"><b>S2</b></td><td>Red warning for Sens. < 50%[cite: 35].</td><td>🟡</td></tr>
    <tr><td><b>TC-031</b></td><td>Step 6</td><td>Step 6 Gate</td><td style="color: #007bff;"><b>S4</b></td><td>Locked until results ready[cite: 43].</td><td>🟡</td></tr>
    <tr><td><b>TC-032</b></td><td>Step 6</td><td>Global Importance</td><td style="color: #007bff;"><b>S4</b></td><td>Bar chart uses clinical terms[cite: 44].</td><td>🟡</td></tr>
    <tr><td><b>TC-033</b></td><td>Step 6</td><td>Waterfall Plot</td><td style="color: #007bff;"><b>S4</b></td><td>Individual risk factors shown[cite: 45].</td><td>🟡</td></tr>
    <tr><td><b>TC-034</b></td><td>Step 6</td><td>Causation Note</td><td style="color: #007bff;"><b>S4</b></td><td>Association vs Causation text[cite: 46].</td><td>🟡</td></tr>
    <tr><td><b>TC-035</b></td><td>Step 7</td><td>Subgroup Table</td><td style="color: #007bff;"><b>S4</b></td><td>Performance by Gender/Age[cite: 48].</td><td>🟡</td></tr>
    <tr><td><b>TC-036</b></td><td>Step 7</td><td>Bias Warning</td><td style="color: #007bff;"><b>S4</b></td><td>Active for gap > 10%[cite: 49].</td><td>🟡</td></tr>
    <tr><td><b>TC-037</b></td><td>Step 7</td><td>EU AI Checklist</td><td style="color: #007bff;"><b>S4</b></td><td>8-item compliance checklist[cite: 50].</td><td>🟡</td></tr>
    <tr><td><b>TC-038</b></td><td>Step 7</td><td>Representation</td><td style="color: #007bff;"><b>S4</b></td><td>Demographics comparison shown[cite: 51].</td><td>🟡</td></tr>
    <tr><td><b>TC-039</b></td><td>Step 7</td><td>Case Studies</td><td style="color: #007bff;"><b>S4</b></td><td>3 failure cases displayed[cite: 52].</td><td>🟡</td></tr>
    <tr><td><b>TC-040</b></td><td>Certificate</td><td>Summary PDF</td><td style="color: #007bff;"><b>S4</b></td><td>PDF generated with all results[cite: 54].</td><td>🟡</td></tr>
  </tbody>
</table>