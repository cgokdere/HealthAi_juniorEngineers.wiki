<h1>🧪 Manual Test Plan </h1>
<p>Official manual testing documentation for the ML Visualization Tool. Derived from 41 User Stories.</p>

<h3>🚥 Legend</h3>
<table>
  <tr><td style="background-color: #fff3cd;">🟡 Pending</td><td>Not developed.</td></tr>
  <tr><td style="background-color: #d4edda;">✅ Passed</td><td>Criteria met.</td></tr>
</table>

<hr>

<table width="100%">
  <thead>
    <tr style="background-color: #e9ecef;">
      <th>ID</th>
      <th>Step</th>
      <th>Title</th>
      <th>Execution Steps</th>
      <th>Expected Result (Pass Criteria)</th>
      <th>Status</th>
    </tr>
  </thead>
  <tbody>
    <tr><td><b>TC-001</b></td><td>Global</td><td>Specialty Select</td><td>Click a specialty pill.</td><td>Clinical context updates.</td><td>🟡</td></tr>
    <tr><td><b>TC-002</b></td><td>Global</td><td>Switch Reset</td><td>Switch specialty mid-progress.</td><td>Confirmation dialog resets pipeline.</td><td>🟡</td></tr>
    <tr><td><b>TC-003</b></td><td>Global</td><td>Privacy Notice</td><td>Navigate between steps.</td><td>Notice is visible on every screen.</td><td>🟡</td></tr>
    <tr><td><b>TC-004</b></td><td>Step 1</td><td>Context Display</td><td>Open Step 1.</td><td>Problem and population shown.</td><td>🟡</td></tr>
    <tr><td><b>TC-041</b></td><td>Step 1</td><td>Domain PDF</td><td>Click Download in Help.</td><td>1-page Domain Plan PDF downloaded.</td><td>🟡</td></tr>
    <tr><td><b>TC-005</b></td><td>Step 2</td><td>Example Data</td><td>Select "Use Example".</td><td>Specialty-specific data loads.</td><td>🟡</td></tr>
    <tr><td><b>TC-006</b></td><td>Step 2</td><td>Custom CSV</td><td>Upload valid CSV (<50MB).</td><td>Success banner with row/col count.</td><td>🟡</td></tr>
    <tr><td><b>TC-007</b></td><td>Step 2</td><td>Format Valid.</td><td>Upload .txt or .pdf.</td><td>Error: Invalid file format.</td><td>🟡</td></tr>
    <tr><td><b>TC-008</b></td><td>Step 2</td><td>Size Limit</td><td>Upload CSV > 50MB.</td><td>Error: File too large.</td><td>🟡</td></tr>
    <tr><td><b>TC-009</b></td><td>Step 2</td><td>Min Row Check</td><td>Upload CSV with 5 rows.</td><td>Error: Minimum 10 rows required.</td><td>🟡</td></tr>
    <tr><td><b>TC-010</b></td><td>Step 2</td><td>Numeric Check</td><td>Upload text-only CSV.</td><td>Error: Numeric column required.</td><td>🟡</td></tr>
    <tr><td><b>TC-011</b></td><td>Step 2</td><td>Missing Values</td><td>View summary table.</td><td>Missing values are highlighted.</td><td>🟡</td></tr>
    <tr><td><b>TC-012</b></td><td>Step 2</td><td>Outcome Dist.</td><td>View outcome chart.</td><td>Counts per category displayed.</td><td>🟡</td></tr>
    <tr><td><b>TC-013</b></td><td>Step 2</td><td>Imbalance Warn</td><td>Load imbalanced data.</td><td>Risk warning banner appears.</td><td>🟡</td></tr>
    <tr><td><b>TC-014</b></td><td>Step 2</td><td>Column Mapper</td><td>Assign Target/Features.</td><td>Mapping saves; Step 3 unlocks.</td><td>🟡</td></tr>
    <tr><td><b>TC-015</b></td><td>Step 2</td><td>Step 3 Gate</td><td>Try Step 3 w/o Mapper.</td><td>Step 3 remains locked.</td><td>🟡</td></tr>
    <tr><td><b>TC-016</b></td><td>Step 3</td><td>Split Slider</td><td>Adjust slider.</td><td>Train/Test % updates.</td><td>🟡</td></tr>
    <tr><td><b>TC-017</b></td><td>Step 3</td><td>Missing Strat.</td><td>Select Median/Mode.</td><td>Strategy applied to dataset.</td><td>🟡</td></tr>
    <tr><td><b>TC-018</b></td><td>Step 3</td><td>Normalization</td><td>Select Z-score/Min-Max.</td><td>Values are rescaled.</td><td>🟡</td></tr>
    <tr><td><b>TC-019</b></td><td>Step 3</td><td>SMOTE Toggle</td><td>Enable SMOTE.</td><td>Synthetic rows added to training.</td><td>🟡</td></tr>
    <tr><td><b>TC-020</b></td><td>Step 3</td><td>Prep. Comparison</td><td>Click Apply.</td><td>Before/After stats displayed.</td><td>🟡</td></tr>
    <tr><td><b>TC-021</b></td><td>Step 3</td><td>Step 4 Gate</td><td>Try Step 4 w/o Apply.</td><td>Step 4 remains locked.</td><td>🟡</td></tr>
    <tr><td><b>TC-022</b></td><td>Step 4</td><td>Model Selection</td><td>Choose from 6 models.</td><td>Model-specific parameters show.</td><td>🟡</td></tr>
    <tr><td><b>TC-023</b></td><td>Step 4</td><td>Auto-Retrain</td><td>Change a parameter.</td><td>Metrics update automatically.</td><td>🟡</td></tr>
    <tr><td><b>TC-024</b></td><td>Step 4</td><td>Manual Train</td><td>Toggle Auto-Off; Click Train.</td><td>Model trains on manual trigger.</td><td>🟡</td></tr>
    <tr><td><b>TC-025</b></td><td>Step 4</td><td>Model Compare</td><td>Click "+ Compare".</td><td>Added to side-by-side table.</td><td>🟡</td></tr>
    <tr><td><b>TC-026</b></td><td>Step 4</td><td>Step 5 Gate</td><td>Try Step 5 w/o Training.</td><td>Step 5 remains locked.</td><td>🟡</td></tr>
    <tr><td><b>TC-027</b></td><td>Step 5</td><td>Perf. Measures</td><td>View results.</td><td>6 metrics with clinical text.</td><td>🟡</td></tr>
    <tr><td><b>TC-028</b></td><td>Step 5</td><td>Confusion Mat.</td><td>View matrix.</td><td>TP/TN/FP/FN with risk labels.</td><td>🟡</td></tr>
    <tr><td><b>TC-029</b></td><td>Step 5</td><td>ROC Curve</td><td>View plot.</td><td>ROC Curve with AUC displayed.</td><td>🟡</td></tr>
    <tr><td><b>TC-030</b></td><td>Step 5</td><td>Sens. Warning</td><td>Train Sensitivity < 50%.</td><td>Red warning banner appears.</td><td>🟡</td></tr>
    <tr><td><b>TC-031</b></td><td>Step 6</td><td>Step 6 Gate</td><td>Try Step 6 w/o Results.</td><td>Step 6 remains locked.</td><td>🟡</td></tr>
    <tr><td><b>TC-032</b></td><td>Step 6</td><td>Global Importance</td><td>View bar chart.</td><td>Features use clinical names.</td><td>🟡</td></tr>
    <tr><td><b>TC-033</b></td><td>Step 6</td><td>Waterfall Plot</td><td>Select patient.</td><td>Individual risk factors shown.</td><td>🟡</td></tr>
    <tr><td><b>TC-034</b></td><td>Step 6</td><td>Causation Note</td><td>Read Step 6.</td><td>Causation vs Association note.</td><td>🟡</td></tr>
    <tr><td><b>TC-035</b></td><td>Step 7</td><td>Subgroup Table</td><td>View by Gender/Age.</td><td>Accuracy/Sens per subgroup.</td><td>🟡</td></tr>
    <tr><td><b>TC-036</b></td><td>Step 7</td><td>Bias Warning</td><td>Check gap > 10%.</td><td>Subgroup bias warning active.</td><td>🟡</td></tr>
    <tr><td><b>TC-037</b></td><td>Step 7</td><td>EU AI Checklist</td><td>Open checklist.</td><td>8 items with pre-checks.</td><td>🟡</td></tr>
    <tr><td><b>TC-038</b></td><td>Step 7</td><td>Representation</td><td>View demographics.</td><td>Warnings for gaps > 15%.</td><td>🟡</td></tr>
    <tr><td><b>TC-039</b></td><td>Step 7</td><td>Case Studies</td><td>Read bottom of Step 7.</td><td>3 AI failure cases shown.</td><td>🟡</td></tr>
    <tr><td><b>TC-040</b></td><td>Step 7</td><td>Summary PDF</td><td>Click Download.</td><td>PDF generated with all results.</td><td>🟡</td></tr>
  </tbody>
</table>