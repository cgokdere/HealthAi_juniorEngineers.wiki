<html>
<body>
<!--StartFragment--><h1 data-start="243" data-end="282">Healthcare ML Visualization Tool</h1>
<h2 data-start="283" data-end="324">Project Requirements &amp; Product Backlog</h2>
<p data-start="326" data-end="432">This document defines the complete functional requirements for the <strong data-start="393" data-end="429">Healthcare ML Visualization Tool</strong>.</p>
<p data-start="434" data-end="507">Each User Story includes explicit <strong data-start="468" data-end="496">Acceptance Criteria (AC)</strong> to ensure:</p>
<ul data-start="508" data-end="594">
<li data-start="508" data-end="534">
<p data-start="510" data-end="534">Functional correctness</p>
</li>
<li data-start="535" data-end="564">
<p data-start="537" data-end="564">Clinical interpretability</p>
</li>
<li data-start="565" data-end="594">
<p data-start="567" data-end="594">Patient safety compliance</p>
</li>
</ul>
<hr data-start="596" data-end="599">
<h2 data-start="601" data-end="629">🚦 MoSCoW Priority Legend</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Priority | Meaning
-- | --
Must Have (M) | Critical for core functionality and Sprint 1 delivery
Should Have (S) | Important features for next iterations
Could Have (C) | Enhancements for UX and polish

</div></div>
<hr data-start="877" data-end="880">
<h1 data-start="882" data-end="912">🌐 Step 1 — Clinical Context</h1>
<h2 data-start="914" data-end="954">US-001 — Select Medical Specialty (M)</h2>
<p data-start="956" data-end="1025"><strong data-start="956" data-end="972">Description:</strong><br data-start="972" data-end="975">
User selects a clinical specialty before starting.</p>
<p data-start="1027" data-end="1050"><strong data-start="1027" data-end="1050">Acceptance Criteria</strong></p>
<ul data-start="1051" data-end="1157">
<li data-start="1051" data-end="1084">
<p data-start="1053" data-end="1084">Given I am on the home screen</p>
</li>
<li data-start="1085" data-end="1118">
<p data-start="1087" data-end="1118">When I click a specialty pill</p>
</li>
<li data-start="1119" data-end="1157">
<p data-start="1121" data-end="1157">Then that specialty becomes active</p>
</li>
</ul>
<hr data-start="1159" data-end="1162">
<h2 data-start="1164" data-end="1204">US-002 — Confirm Specialty Switch (M)</h2>
<p data-start="1206" data-end="1229"><strong data-start="1206" data-end="1229">Acceptance Criteria</strong></p>
<ul data-start="1230" data-end="1366">
<li data-start="1230" data-end="1265">
<p data-start="1232" data-end="1265">Given progress is beyond Step 1</p>
</li>
<li data-start="1266" data-end="1304">
<p data-start="1268" data-end="1304">When I click a different specialty</p>
</li>
<li data-start="1305" data-end="1366">
<p data-start="1307" data-end="1366">Then a confirmation dialog warns that progress will reset</p>
</li>
</ul>
<hr data-start="1368" data-end="1371">
<h2 data-start="1373" data-end="1414">US-003 — Privacy Notice Visibility (M)</h2>
<p data-start="1416" data-end="1439"><strong data-start="1416" data-end="1439">Acceptance Criteria</strong></p>
<ul data-start="1440" data-end="1581">
<li data-start="1440" data-end="1460">
<p data-start="1442" data-end="1460">Given any screen</p>
</li>
<li data-start="1461" data-end="1581">
<p data-start="1463" data-end="1486">Then a notice stating</p>
<blockquote data-start="1489" data-end="1581">
<p data-start="1491" data-end="1581">"Uploaded data remains in browser and is never stored externally."<br data-start="1557" data-end="1560">
is always visible</p>
</blockquote>
</li>
</ul>
<hr data-start="1583" data-end="1586">
<h2 data-start="1588" data-end="1628">US-004 — Display Clinical Context (M)</h2>
<p data-start="1630" data-end="1653"><strong data-start="1630" data-end="1653">Acceptance Criteria</strong></p>
<ul data-start="1654" data-end="1807">
<li data-start="1654" data-end="1687">
<p data-start="1656" data-end="1687">Given a specialty is selected</p>
</li>
<li data-start="1688" data-end="1710">
<p data-start="1690" data-end="1710">When I open Step 1</p>
</li>
<li data-start="1711" data-end="1807">
<p data-start="1713" data-end="1724">Then I see:</p>
<ul data-start="1727" data-end="1807">
<li data-start="1727" data-end="1759">
<p data-start="1729" data-end="1759">Clinical problem description</p>
</li>
<li data-start="1762" data-end="1783">
<p data-start="1764" data-end="1783">Target population</p>
</li>
<li data-start="1786" data-end="1807">
<p data-start="1788" data-end="1807">Predicted outcome</p>
</li>
</ul>
</li>
</ul>
<hr data-start="1809" data-end="1812">
<h2 data-start="1814" data-end="1850">US-041 — Domain Reference PDF (M)</h2>
<p data-start="1852" data-end="1875"><strong data-start="1852" data-end="1875">Acceptance Criteria</strong></p>
<ul data-start="1876" data-end="2046">
<li data-start="1876" data-end="1905">
<p data-start="1878" data-end="1905">Given Step 1 or Help menu</p>
</li>
<li data-start="1906" data-end="1952">
<p data-start="1908" data-end="1952">When I click <strong data-start="1921" data-end="1950">Download Domain Reference</strong></p>
</li>
<li data-start="1953" data-end="2046">
<p data-start="1955" data-end="1997">Then a 1-page PDF is generated containing:</p>
<ul data-start="2000" data-end="2046">
<li data-start="2000" data-end="2028">
<p data-start="2002" data-end="2028">20 healthcare AI domains</p>
</li>
<li data-start="2031" data-end="2046">
<p data-start="2033" data-end="2046">Source URLs</p>
</li>
</ul>
</li>
</ul>
<hr data-start="2048" data-end="2051">
<h1 data-start="2053" data-end="2083">📊 Step 2 — Data Exploration</h1>
<h2 data-start="2085" data-end="2129">US-005 — Use Built-in Example Dataset (M)</h2>
<p data-start="2131" data-end="2154"><strong data-start="2131" data-end="2154">Acceptance Criteria</strong></p>
<ul data-start="2155" data-end="2263">
<li data-start="2155" data-end="2171">
<p data-start="2157" data-end="2171">Given Step 2</p>
</li>
<li data-start="2172" data-end="2203">
<p data-start="2174" data-end="2203">When I select “Use Example”</p>
</li>
<li data-start="2204" data-end="2263">
<p data-start="2206" data-end="2263">Then the specialty-specific dataset loads automatically</p>
</li>
</ul>
<hr data-start="2265" data-end="2268">
<h2 data-start="2270" data-end="2311">US-006 — Upload Custom CSV Dataset (M)</h2>
<p data-start="2313" data-end="2336"><strong data-start="2313" data-end="2336">Acceptance Criteria</strong></p>
<ul data-start="2337" data-end="2498">
<li data-start="2337" data-end="2353">
<p data-start="2339" data-end="2353">Given Step 2</p>
</li>
<li data-start="2354" data-end="2431">
<p data-start="2356" data-end="2391">When I upload a valid <code data-start="2378" data-end="2384">.csv</code> file</p>
<ul data-start="2394" data-end="2431">
<li data-start="2394" data-end="2412">
<p data-start="2396" data-end="2412">Max size: 50MB</p>
</li>
<li data-start="2415" data-end="2431">
<p data-start="2417" data-end="2431">Min rows: 10</p>
</li>
</ul>
</li>
<li data-start="2432" data-end="2498">
<p data-start="2434" data-end="2463">Then a success message shows:</p>
<ul data-start="2466" data-end="2498">
<li data-start="2466" data-end="2479">
<p data-start="2468" data-end="2479">Row count</p>
</li>
<li data-start="2482" data-end="2498">
<p data-start="2484" data-end="2498">Column count</p>
</li>
</ul>
</li>
</ul>
<hr data-start="2500" data-end="2503">
<h2 data-start="2505" data-end="2540">US-007 — Validate CSV Format (M)</h2>
<p data-start="2542" data-end="2565"><strong data-start="2542" data-end="2565">Acceptance Criteria</strong></p>
<ul data-start="2566" data-end="2653">
<li data-start="2566" data-end="2590">
<p data-start="2568" data-end="2590">Given a non-CSV file</p>
</li>
<li data-start="2591" data-end="2608">
<p data-start="2593" data-end="2608">When uploaded</p>
</li>
<li data-start="2609" data-end="2653">
<p data-start="2611" data-end="2653">Then upload is rejected with explanation</p>
</li>
</ul>
<hr data-start="2655" data-end="2658">
<h2 data-start="2660" data-end="2694">US-008 — Enforce 50MB Limit (M)</h2>
<p data-start="2696" data-end="2719"><strong data-start="2696" data-end="2719">Acceptance Criteria</strong></p>
<ul data-start="2720" data-end="2787">
<li data-start="2720" data-end="2741">
<p data-start="2722" data-end="2741">Given file &gt; 50MB</p>
</li>
<li data-start="2742" data-end="2759">
<p data-start="2744" data-end="2759">When uploaded</p>
</li>
<li data-start="2760" data-end="2787">
<p data-start="2762" data-end="2787">Then upload is rejected</p>
</li>
</ul>
<hr data-start="2789" data-end="2792">
<h2 data-start="2794" data-end="2833">US-009 — Enforce Minimum 10 Rows (M)</h2>
<p data-start="2835" data-end="2858"><strong data-start="2835" data-end="2858">Acceptance Criteria</strong></p>
<ul data-start="2859" data-end="2933">
<li data-start="2859" data-end="2886">
<p data-start="2861" data-end="2886">Given dataset &lt; 10 rows</p>
</li>
<li data-start="2887" data-end="2904">
<p data-start="2889" data-end="2904">When uploaded</p>
</li>
<li data-start="2905" data-end="2933">
<p data-start="2907" data-end="2933">Then dataset is rejected</p>
</li>
</ul>
<hr data-start="2935" data-end="2938">
<h2 data-start="2940" data-end="2990">US-010 — Require Numeric Measurement Column (M)</h2>
<p data-start="2992" data-end="3015"><strong data-start="2992" data-end="3015">Acceptance Criteria</strong></p>
<ul data-start="3016" data-end="3097">
<li data-start="3016" data-end="3050">
<p data-start="3018" data-end="3050">Given no numeric columns exist</p>
</li>
<li data-start="3051" data-end="3068">
<p data-start="3053" data-end="3068">When uploaded</p>
</li>
<li data-start="3069" data-end="3097">
<p data-start="3071" data-end="3097">Then dataset is rejected</p>
</li>
</ul>
<hr data-start="3099" data-end="3102">
<h2 data-start="3104" data-end="3144">US-011 — Missing Value Indicators (M)</h2>
<p data-start="3146" data-end="3169"><strong data-start="3146" data-end="3169">Acceptance Criteria</strong></p>
<ul data-start="3170" data-end="3262">
<li data-start="3170" data-end="3201">
<p data-start="3172" data-end="3201">When viewing column summary</p>
</li>
<li data-start="3202" data-end="3262">
<p data-start="3204" data-end="3262">Then columns with missing values are clearly highlighted</p>
</li>
</ul>
<hr data-start="3264" data-end="3267">
<h2 data-start="3269" data-end="3305">US-012 — Outcome Distribution (M)</h2>
<p data-start="3307" data-end="3330"><strong data-start="3307" data-end="3330">Acceptance Criteria</strong></p>
<ul data-start="3331" data-end="3401">
<li data-start="3331" data-end="3354">
<p data-start="3333" data-end="3354">When data is loaded</p>
</li>
<li data-start="3355" data-end="3401">
<p data-start="3357" data-end="3401">Then outcome category counts are displayed</p>
</li>
</ul>
<hr data-start="3403" data-end="3406">
<h2 data-start="3408" data-end="3447">US-013 — Class Imbalance Warning (M)</h2>
<p data-start="3449" data-end="3472"><strong data-start="3449" data-end="3472">Acceptance Criteria</strong></p>
<ul data-start="3473" data-end="3571">
<li data-start="3473" data-end="3503">
<p data-start="3475" data-end="3503">Given a rare outcome class</p>
</li>
<li data-start="3504" data-end="3527">
<p data-start="3506" data-end="3527">When viewing Step 2</p>
</li>
<li data-start="3528" data-end="3571">
<p data-start="3530" data-end="3571">Then a warning explains imbalance risks</p>
</li>
</ul>
<hr data-start="3573" data-end="3576">
<h2 data-start="3578" data-end="3608">US-014 — Column Mapping (M)</h2>
<p data-start="3610" data-end="3633"><strong data-start="3610" data-end="3633">Acceptance Criteria</strong></p>
<ul data-start="3634" data-end="3772">
<li data-start="3634" data-end="3650">
<p data-start="3636" data-end="3650">Given Step 2</p>
</li>
<li data-start="3651" data-end="3681">
<p data-start="3653" data-end="3681">When opening Column Mapper</p>
</li>
<li data-start="3682" data-end="3772">
<p data-start="3684" data-end="3699">Then user must:</p>
<ul data-start="3702" data-end="3772">
<li data-start="3702" data-end="3736">
<p data-start="3704" data-end="3736">Assign exactly 1 Target column</p>
</li>
<li data-start="3739" data-end="3772">
<p data-start="3741" data-end="3772">Assign 1+ Measurement columns</p>
</li>
</ul>
</li>
</ul>
<hr data-start="3774" data-end="3777">
<h2 data-start="3779" data-end="3806">US-015 — Gate Step 3 (M)</h2>
<p data-start="3808" data-end="3831"><strong data-start="3808" data-end="3831">Acceptance Criteria</strong></p>
<ul data-start="3832" data-end="3898">
<li data-start="3832" data-end="3867">
<p data-start="3834" data-end="3867">When Column Mapper is not saved</p>
</li>
<li data-start="3868" data-end="3898">
<p data-start="3870" data-end="3898">Then Step 3 remains locked</p>
</li>
</ul>
<hr data-start="3900" data-end="3903">
<h1 data-start="3905" data-end="3935">⚙️ Step 3 — Data Preparation</h1>
<h2 data-start="3937" data-end="3983">US-016 — Training/Test Split Adjustment (M)</h2>
<p data-start="3985" data-end="4008"><strong data-start="3985" data-end="4008">Acceptance Criteria</strong></p>
<ul data-start="4009" data-end="4103">
<li data-start="4009" data-end="4033">
<p data-start="4011" data-end="4033">When slider is moved</p>
</li>
<li data-start="4034" data-end="4103">
<p data-start="4036" data-end="4041">Then:</p>
<ul data-start="4044" data-end="4103">
<li data-start="4044" data-end="4066">
<p data-start="4046" data-end="4066">Percentages update</p>
</li>
<li data-start="4069" data-end="4103">
<p data-start="4071" data-end="4103">Row counts update in real time</p>
</li>
</ul>
</li>
</ul>
<hr data-start="4105" data-end="4108">
<h2 data-start="4110" data-end="4148">US-017 — Missing Value Strategy (M)</h2>
<p data-start="4150" data-end="4166">User can select:</p>
<ul data-start="4168" data-end="4229">
<li data-start="4168" data-end="4189">
<p data-start="4170" data-end="4189">Median Imputation</p>
</li>
<li data-start="4190" data-end="4209">
<p data-start="4192" data-end="4209">Mode Imputation</p>
</li>
<li data-start="4210" data-end="4229">
<p data-start="4212" data-end="4229">Remove Patients</p>
</li>
</ul>
<hr data-start="4231" data-end="4234">
<h2 data-start="4236" data-end="4272">US-018 — Normalization Method (M)</h2>
<p data-start="4274" data-end="4290">User can select:</p>
<ul data-start="4292" data-end="4324">
<li data-start="4292" data-end="4303">
<p data-start="4294" data-end="4303">Z-score</p>
</li>
<li data-start="4304" data-end="4315">
<p data-start="4306" data-end="4315">Min-Max</p>
</li>
<li data-start="4316" data-end="4324">
<p data-start="4318" data-end="4324">None</p>
</li>
</ul>
<hr data-start="4326" data-end="4329">
<h2 data-start="4331" data-end="4359">US-019 — Enable SMOTE (S)</h2>
<p data-start="4361" data-end="4384"><strong data-start="4361" data-end="4384">Acceptance Criteria</strong></p>
<ul data-start="4385" data-end="4493">
<li data-start="4385" data-end="4404">
<p data-start="4387" data-end="4404">Given imbalance</p>
</li>
<li data-start="4405" data-end="4427">
<p data-start="4407" data-end="4427">When SMOTE enabled</p>
</li>
<li data-start="4428" data-end="4493">
<p data-start="4430" data-end="4466">Then synthetic samples are created</p>
<ul data-start="4469" data-end="4493">
<li data-start="4469" data-end="4493">
<p data-start="4471" data-end="4493">Only in training set</p>
</li>
</ul>
</li>
</ul>
<hr data-start="4495" data-end="4498">
<h2 data-start="4500" data-end="4551">US-020 — Apply Preparation &amp; Show Comparison (M)</h2>
<p data-start="4553" data-end="4576"><strong data-start="4553" data-end="4576">Acceptance Criteria</strong></p>
<ul data-start="4577" data-end="4693">
<li data-start="4577" data-end="4604">
<p data-start="4579" data-end="4604">When clicking <strong data-start="4593" data-end="4602">Apply</strong></p>
</li>
<li data-start="4605" data-end="4693">
<p data-start="4607" data-end="4644">Then a before/after comparison shows:</p>
<ul data-start="4647" data-end="4693">
<li data-start="4647" data-end="4666">
<p data-start="4649" data-end="4666">Scaling effects</p>
</li>
<li data-start="4669" data-end="4693">
<p data-start="4671" data-end="4693">Missing value impact</p>
</li>
</ul>
</li>
</ul>
<hr data-start="4695" data-end="4698">
<h2 data-start="4700" data-end="4727">US-021 — Gate Step 4 (M)</h2>
<p data-start="4729" data-end="4752"><strong data-start="4729" data-end="4752">Acceptance Criteria</strong></p>
<ul data-start="4753" data-end="4816">
<li data-start="4753" data-end="4785">
<p data-start="4755" data-end="4785">When preparation not applied</p>
</li>
<li data-start="4786" data-end="4816">
<p data-start="4788" data-end="4816">Then Step 4 remains locked</p>
</li>
</ul>
<hr data-start="4818" data-end="4821">
<h1 data-start="4823" data-end="4855">🤖 Step 4 — Model &amp; Parameters</h1>
<h2 data-start="4857" data-end="4888">US-022 — Select ML Model (M)</h2>
<p data-start="4890" data-end="4906">User can select:</p>
<ul data-start="4908" data-end="4999">
<li data-start="4908" data-end="4915">
<p data-start="4910" data-end="4915">KNN</p>
</li>
<li data-start="4916" data-end="4923">
<p data-start="4918" data-end="4923">SVM</p>
</li>
<li data-start="4924" data-end="4941">
<p data-start="4926" data-end="4941">Decision Tree</p>
</li>
<li data-start="4942" data-end="4959">
<p data-start="4944" data-end="4959">Random Forest</p>
</li>
<li data-start="4960" data-end="4983">
<p data-start="4962" data-end="4983">Logistic Regression</p>
</li>
<li data-start="4984" data-end="4999">
<p data-start="4986" data-end="4999">Naive Bayes</p>
</li>
</ul>
<hr data-start="5001" data-end="5004">
<h2 data-start="5006" data-end="5053">US-023 — Auto-Retrain Enabled by Default (M)</h2>
<p data-start="5055" data-end="5078"><strong data-start="5055" data-end="5078">Acceptance Criteria</strong></p>
<ul data-start="5079" data-end="5174">
<li data-start="5079" data-end="5100">
<p data-start="5081" data-end="5100">When Step 4 opens</p>
</li>
<li data-start="5101" data-end="5123">
<p data-start="5103" data-end="5123">Auto-Retrain is ON</p>
</li>
<li data-start="5124" data-end="5174">
<p data-start="5126" data-end="5174">Model updates instantly when parameters change</p>
</li>
</ul>
<hr data-start="5176" data-end="5179">
<h2 data-start="5181" data-end="5219">US-024 — Manual Training Option (M)</h2>
<p data-start="5221" data-end="5244"><strong data-start="5221" data-end="5244">Acceptance Criteria</strong></p>
<ul data-start="5245" data-end="5316">
<li data-start="5245" data-end="5270">
<p data-start="5247" data-end="5270">When Auto-Retrain OFF</p>
</li>
<li data-start="5271" data-end="5316">
<p data-start="5273" data-end="5316">Then “Train Model” button triggers update</p>
</li>
</ul>
<hr data-start="5318" data-end="5321">
<h2 data-start="5323" data-end="5361">US-025 — Model Comparison Table (M)</h2>
<p data-start="5363" data-end="5386"><strong data-start="5363" data-end="5386">Acceptance Criteria</strong></p>
<ul data-start="5387" data-end="5517">
<li data-start="5387" data-end="5416">
<p data-start="5389" data-end="5416">When clicking “+ Compare”</p>
</li>
<li data-start="5417" data-end="5517">
<p data-start="5419" data-end="5455">Then metrics are added side-by-side:</p>
<ul data-start="5458" data-end="5517">
<li data-start="5458" data-end="5470">
<p data-start="5460" data-end="5470">Accuracy</p>
</li>
<li data-start="5473" data-end="5488">
<p data-start="5475" data-end="5488">Sensitivity</p>
</li>
<li data-start="5491" data-end="5506">
<p data-start="5493" data-end="5506">Specificity</p>
</li>
<li data-start="5509" data-end="5517">
<p data-start="5511" data-end="5517">etc.</p>
</li>
</ul>
</li>
</ul>
<hr data-start="5519" data-end="5522">
<h2 data-start="5524" data-end="5551">US-026 — Gate Step 5 (M)</h2>
<p data-start="5553" data-end="5576"><strong data-start="5553" data-end="5576">Acceptance Criteria</strong></p>
<ul data-start="5577" data-end="5633">
<li data-start="5577" data-end="5602">
<p data-start="5579" data-end="5602">When no model trained</p>
</li>
<li data-start="5603" data-end="5633">
<p data-start="5605" data-end="5633">Then Step 5 remains locked</p>
</li>
</ul>
<hr data-start="5635" data-end="5638">
<h1 data-start="5640" data-end="5661">📈 Step 5 — Results</h1>
<h2 data-start="5663" data-end="5716">US-027 — Performance Metrics with Explanations (M)</h2>
<p data-start="5718" data-end="5769">Display 6 metrics with plain-language explanations:</p>
<ul data-start="5771" data-end="5850">
<li data-start="5771" data-end="5783">
<p data-start="5773" data-end="5783">Accuracy</p>
</li>
<li data-start="5784" data-end="5799">
<p data-start="5786" data-end="5799">Sensitivity</p>
</li>
<li data-start="5800" data-end="5815">
<p data-start="5802" data-end="5815">Specificity</p>
</li>
<li data-start="5816" data-end="5829">
<p data-start="5818" data-end="5829">Precision</p>
</li>
<li data-start="5830" data-end="5842">
<p data-start="5832" data-end="5842">F1-score</p>
</li>
<li data-start="5843" data-end="5850">
<p data-start="5845" data-end="5850">AUC</p>
</li>
</ul>
<hr data-start="5852" data-end="5855">
<h2 data-start="5857" data-end="5910">US-028 — Confusion Matrix with Clinical Labels (M)</h2>
<p data-start="5912" data-end="5931">Display 2x2 matrix:</p>
<ul data-start="5933" data-end="6010">
<li data-start="5933" data-end="5951">
<p data-start="5935" data-end="5951">True Positives</p>
</li>
<li data-start="5952" data-end="5971">
<p data-start="5954" data-end="5971">False Positives</p>
</li>
<li data-start="5972" data-end="5990">
<p data-start="5974" data-end="5990">True Negatives</p>
</li>
<li data-start="5991" data-end="6010">
<p data-start="5993" data-end="6010">False Negatives</p>
</li>
</ul>
<p data-start="6012" data-end="6057">Each cell includes clinical risk explanation.</p>
<hr data-start="6059" data-end="6062">
<h2 data-start="6064" data-end="6089">US-029 — ROC Curve (S)</h2>
<p data-start="6091" data-end="6114"><strong data-start="6091" data-end="6114">Acceptance Criteria</strong></p>
<ul data-start="6115" data-end="6191">
<li data-start="6115" data-end="6148">
<p data-start="6117" data-end="6148">Interactive ROC visualization</p>
</li>
<li data-start="6149" data-end="6191">
<p data-start="6151" data-end="6191">Includes discrimination interpretation</p>
</li>
</ul>
<hr data-start="6193" data-end="6196">
<h2 data-start="6198" data-end="6237">US-030 — Low Sensitivity Warning (M)</h2>
<p data-start="6239" data-end="6262"><strong data-start="6239" data-end="6262">Acceptance Criteria</strong></p>
<ul data-start="6263" data-end="6337">
<li data-start="6263" data-end="6290">
<p data-start="6265" data-end="6290">Given Sensitivity &lt; 50%</p>
</li>
<li data-start="6291" data-end="6337">
<p data-start="6293" data-end="6337">Then red warning suggests parameter tuning</p>
</li>
</ul>
<hr data-start="6339" data-end="6342">
<h1 data-start="6344" data-end="6372">💡 Step 6 — Explainability</h1>
<h2 data-start="6374" data-end="6401">US-031 — Gate Step 6 (M)</h2>
<p data-start="6403" data-end="6426"><strong data-start="6403" data-end="6426">Acceptance Criteria</strong></p>
<ul data-start="6427" data-end="6465">
<li data-start="6427" data-end="6465">
<p data-start="6429" data-end="6465">Step locked until Step 5 completed</p>
</li>
</ul>
<hr data-start="6467" data-end="6470">
<h2 data-start="6472" data-end="6513">US-032 — Global Feature Importance (M)</h2>
<p data-start="6515" data-end="6538"><strong data-start="6515" data-end="6538">Acceptance Criteria</strong></p>
<ul data-start="6539" data-end="6595">
<li data-start="6539" data-end="6559">
<p data-start="6541" data-end="6559">Ranked bar chart</p>
</li>
<li data-start="6560" data-end="6595">
<p data-start="6562" data-end="6595">Readable clinical feature names</p>
</li>
</ul>
<hr data-start="6597" data-end="6600">
<h2 data-start="6602" data-end="6654">US-033 — Single-Patient Waterfall Explanation (M)</h2>
<p data-start="6656" data-end="6679"><strong data-start="6656" data-end="6679">Acceptance Criteria</strong></p>
<ul data-start="6680" data-end="6768">
<li data-start="6680" data-end="6723">
<p data-start="6682" data-end="6723">Selecting patient shows waterfall chart</p>
</li>
<li data-start="6724" data-end="6768">
<p data-start="6726" data-end="6768">Shows factors increasing/decreasing risk</p>
</li>
</ul>
<hr data-start="6770" data-end="6773">
<h2 data-start="6775" data-end="6824">US-034 — Association vs Causation Reminder (M)</h2>
<p data-start="6826" data-end="6849"><strong data-start="6826" data-end="6849">Acceptance Criteria</strong></p>
<ul data-start="6850" data-end="6941">
<li data-start="6850" data-end="6941">
<p data-start="6852" data-end="6869">Notice displayed:</p>
<blockquote data-start="6872" data-end="6941">
<p data-start="6874" data-end="6941">AI identifies statistical associations, not biological causation.</p>
</blockquote>
</li>
</ul>
<hr data-start="6943" data-end="6946">
<h1 data-start="6948" data-end="6975">⚖️ Step 7 — Ethics &amp; Bias</h1>
<h2 data-start="6977" data-end="7019">US-035 — Subgroup Performance Table (M)</h2>
<p data-start="7021" data-end="7048">Performance broken down by:</p>
<ul data-start="7050" data-end="7116">
<li data-start="7050" data-end="7075">
<p data-start="7052" data-end="7075">Gender: Male / Female</p>
</li>
<li data-start="7076" data-end="7116">
<p data-start="7078" data-end="7082">Age:</p>
<ul data-start="7085" data-end="7116">
<li data-start="7085" data-end="7094">
<p data-start="7087" data-end="7094">18–60</p>
</li>
<li data-start="7097" data-end="7106">
<p data-start="7099" data-end="7106">61–75</p>
</li>
<li data-start="7109" data-end="7116">
<p data-start="7111" data-end="7116">76+</p>
</li>
</ul>
</li>
</ul>
<hr data-start="7118" data-end="7121">
<h2 data-start="7123" data-end="7151">US-036 — Bias Warning (M)</h2>
<p data-start="7153" data-end="7176"><strong data-start="7153" data-end="7176">Acceptance Criteria</strong></p>
<ul data-start="7177" data-end="7245">
<li data-start="7177" data-end="7208">
<p data-start="7179" data-end="7208">Given sensitivity gap &gt; 10%</p>
</li>
<li data-start="7209" data-end="7245">
<p data-start="7211" data-end="7245">Then bias warning banner appears</p>
</li>
</ul>
<hr data-start="7247" data-end="7250">
<h2 data-start="7252" data-end="7287">US-037 — EU AI Act Checklist (M)</h2>
<p data-start="7289" data-end="7312"><strong data-start="7289" data-end="7312">Acceptance Criteria</strong></p>
<ul data-start="7313" data-end="7430">
<li data-start="7313" data-end="7344">
<p data-start="7315" data-end="7344">8-item compliance checklist</p>
</li>
<li data-start="7345" data-end="7430">
<p data-start="7347" data-end="7372">Automatic pre-checks for:</p>
<ul data-start="7375" data-end="7430">
<li data-start="7375" data-end="7400">
<p data-start="7377" data-end="7400">Step 2 (Data Quality)</p>
</li>
<li data-start="7403" data-end="7430">
<p data-start="7405" data-end="7430">Step 6 (Explainability)</p>
</li>
</ul>
</li>
</ul>
<hr data-start="7432" data-end="7435">
<h2 data-start="7437" data-end="7487">US-038 — Training Representation Comparison (M)</h2>
<p data-start="7489" data-end="7512"><strong data-start="7489" data-end="7512">Acceptance Criteria</strong></p>
<ul data-start="7513" data-end="7583">
<li data-start="7513" data-end="7583">
<p data-start="7515" data-end="7530">Chart compares:</p>
<ul data-start="7533" data-end="7583">
<li data-start="7533" data-end="7557">
<p data-start="7535" data-end="7557">Dataset demographics</p>
</li>
<li data-start="7560" data-end="7583">
<p data-start="7562" data-end="7583">Hospital population</p>
</li>
</ul>
</li>
</ul>
<hr data-start="7585" data-end="7588">
<h2 data-start="7590" data-end="7640">US-039 — Real-World AI Failure Case Studies (S)</h2>
<p data-start="7642" data-end="7665"><strong data-start="7642" data-end="7665">Acceptance Criteria</strong></p>
<ul data-start="7666" data-end="7753">
<li data-start="7666" data-end="7684">
<p data-start="7668" data-end="7684">Three examples</p>
</li>
<li data-start="7685" data-end="7753">
<p data-start="7687" data-end="7696">Includes:</p>
<ul data-start="7699" data-end="7753">
<li data-start="7699" data-end="7707">
<p data-start="7701" data-end="7707">Risk</p>
</li>
<li data-start="7710" data-end="7727">
<p data-start="7712" data-end="7727">Failure cause</p>
</li>
<li data-start="7730" data-end="7753">
<p data-start="7732" data-end="7753">Mitigation strategy</p>
</li>
</ul>
</li>
</ul>
<hr data-start="7755" data-end="7758">
<h1 data-start="7760" data-end="7776">🎓 Certificate</h1>
<h2 data-start="7778" data-end="7822">US-040 — Download Summary Certificate (M)</h2>
<p data-start="7824" data-end="7847"><strong data-start="7824" data-end="7847">Acceptance Criteria</strong></p>
<ul data-start="7848" data-end="8048">
<li data-start="7848" data-end="7876">
<p data-start="7850" data-end="7876">Given all steps complete</p>
</li>
<li data-start="7877" data-end="7903">
<p data-start="7879" data-end="7903">When clicking Download</p>
</li>
<li data-start="7904" data-end="8048">
<p data-start="7906" data-end="7936">Then PDF generated containing:</p>
<ul data-start="7939" data-end="8048">
<li data-start="7939" data-end="7952">
<p data-start="7941" data-end="7952">Specialty</p>
</li>
<li data-start="7955" data-end="7964">
<p data-start="7957" data-end="7964">Model</p>
</li>
<li data-start="7967" data-end="7990">
<p data-start="7969" data-end="7990">Performance metrics</p>
</li>
<li data-start="7993" data-end="8020">
<p data-start="7995" data-end="8020">Explainability findings</p>
</li>
<li data-start="8023" data-end="8048">
<p data-start="8025" data-end="8048">Bias analysis summary</p></li></ul></li></ul><!--EndFragment-->
</body>
</html>