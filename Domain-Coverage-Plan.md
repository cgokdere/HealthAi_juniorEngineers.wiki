<div style="text-align: right; margin-bottom: 20px;">
  <a href="https://raw.githubusercontent.com/cgokdere/HealthAi_juniorEngineers/main/docs/DOMAIN-COVERAGE-PLAN.pdf" 
     style="background-color: #007bff; color: white; padding: 10px 20px; text-decoration: none; border-radius: 5px; font-weight: bold; display: inline-block;">
     📥 Download Domain Coverage Plan (PDF)
  </a>
</div>
<h1>📋 Domain Coverage Plan (Updated)</h1>
<p><strong>ML Visualization Tool - Full Clinical Specialty Mapping</strong></p>

<div style="background-color: #f4f9f4; padding: 15px; border-left: 5px solid #28a745; margin-bottom: 20px;">
  <strong>Objective:</strong> To provide a comprehensive mapping of all 20 clinical specialties, their specific prediction targets, and verified functional links to medical datasets.
</div>

<hr>

<h3>🏥 Clinical Specialties, Goals, and Verified Data Sources</h3>
<p>The following table outlines the 20 medical domains with updated, functional repository links as per the project requirements:</p>

<table style="width: 100%; border-collapse: collapse; margin-bottom: 25px;">
  <thead>
    <tr style="background-color: #e9ecef;">
      <th style="padding: 12px; text-align: left; border: 1px solid #dee2e6;">#</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #dee2e6;">Specialty (Domain)</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #dee2e6;">Clinical Prediction Goal</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #dee2e6;">Data Source URL (Verified)</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #dee2e6;">Target Variable</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td><b>Cardiology</b></td>
      <td>30-day readmission risk</td>
      <td><a href="https://archive.ics.uci.edu/dataset/519/heart+failure+clinical+records">UCI Heart Failure</a></td>
      <td><code>DEATH_EVENT (binary)</code></td>
    </tr>
    <tr>
      <td>2</td>
      <td><b>Radiology</b></td>
      <td>Normal vs. pneumonia</td>
      <td><a href="https://www.kaggle.com/datasets/nih-chest-xrays/data">NIH Chest X-Ray</a></td>
      <td><code>Finding Label (binary/multi)</code></td>
    </tr>
    <tr>
      <td>3</td>
      <td><b>Nephrology</b></td>
      <td>Chronic kidney disease</td>
      <td><a href="https://archive.ics.uci.edu/dataset/336/chronic+kidney+disease">UCI CKD Dataset</a></td>
      <td><code>classification (CKD / not CKD)</code></td>
    </tr>
    <tr>
      <td>4</td>
      <td><b>Oncology - Breast</b></td>
      <td>Malignancy of biopsy</td>
      <td><a href="https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic">UCI Breast Cancer</a></td>
      <td><code>diagnosis (M/B)</code></td>
    </tr>
    <tr>
      <td>5</td>
      <td><b>Neurology - Parkinson's</b></td>
      <td>Disease from voice markers</td>
      <td><a href="https://archive.ics.uci.edu/dataset/174/parkinsons">UCI Parkinson's</a></td>
      <td><code>status (0/1)</code></td>
    </tr>
    <tr>
      <td>6</td>
      <td><b>Endocrinology - Diabetes</b></td>
      <td>Diabetes onset (5 years)</td>
      <td><a href="https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database">Kaggle Pima Diabetes</a></td>
      <td><code>Outcome (0/1)</code></td>
    </tr>
    <tr>
      <td>7</td>
      <td><b>Hepatology - Liver</b></td>
      <td>Liver disease presence</td>
      <td><a href="https://archive.ics.uci.edu/dataset/225/ilpd+indian+liver+patient+dataset">UCI Liver Patient</a></td>
      <td><code>Dataset (liver disease y/n)</code></td>
    </tr>
    <tr>
      <td>8</td>
      <td><b>Cardiology - Stroke</b></td>
      <td>Stroke risk factors</td>
      <td><a href="https://www.kaggle.com/datasets/fedesoriano/stroke-prediction-dataset">Kaggle Stroke Dataset</a></td>
      <td><code>stroke (0/1)</code></td>
    </tr>
    <tr>
      <td>9</td>
      <td><b>Mental Health</b></td>
      <td>Depression severity</td>
      <td><a href="https://www.kaggle.com/datasets/sumansharmadataworld/depression-surveydataset-for-analysis">Kaggle Depression</a></td>
      <td><code>severity class</code></td>
    </tr>
    <tr>
      <td>10</td>
      <td><b>Pulmonology - COPD</b></td>
      <td>Exacerbation risk</td>
      <td><a href="https://www.kaggle.com/datasets/prakharrathi25/copd-student-dataset">Kaggle COPD</a></td>
      <td><code>exacerbation (y/n)</code></td>
    </tr>
    <tr>
      <td>11</td>
      <td><b>Haematology - Anaemia</b></td>
      <td>Type of anaemia</td>
      <td><a href="https://www.kaggle.com/datasets/biswaranjanrao/anemia-dataset">Kaggle Anaemia</a></td>
      <td><code>anemia_type (multi-class)</code></td>
    </tr>
    <tr>
      <td>12</td>
      <td><b>Dermatology</b></td>
      <td>Skin lesion diagnosis</td>
      <td><a href="https://www.kaggle.com/datasets/kmader/skin-cancer-mnist-ham10000">Kaggle HAM10000</a></td>
      <td><code>dx_type (benign / malignant)</code></td>
    </tr>
    <tr>
      <td>13</td>
      <td><b>Ophthalmology</b></td>
      <td>Retinopathy severity</td>
      <td><a href="https://archive.ics.uci.edu/dataset/329/diabetic+retinopathy+debrecen">UCI Retinopathy</a></td>
      <td><code>severity_grade</code></td>
    </tr>
    <tr>
      <td>14</td>
      <td><b>Orthopaedics - Spine</b></td>
      <td>Normal vs. abnormality</td>
      <td><a href="https://archive.ics.uci.edu/dataset/212/vertebral+column">UCI Vertebral Column</a></td>
      <td><code>class (Normal / Abnormal)</code></td>
    </tr>
    <tr>
      <td>15</td>
      <td><b>ICU / Sepsis</b></td>
      <td>Sepsis onset risk</td>
      <td><a href="https://physionet.org/content/challenge-2019/1.0.0/">PhysioNet Sepsis</a></td>
      <td><code>SepsisLabel (0/1)</code></td>
    </tr>
    <tr>
      <td>16</td>
      <td><b>Obstetrics - Fetal Health</b></td>
      <td>Fetal CTG classification</td>
      <td><a href="https://www.kaggle.com/datasets/andrewmvd/fetal-health-classification">Kaggle Fetal Health</a></td>
      <td><code>fetal_health (1/2/3)</code></td>
    </tr>
    <tr>
      <td>17</td>
      <td><b>Cardiology - Arrhythmia</b></td>
      <td>Arrhythmia presence</td>
      <td><a href="https://archive.ics.uci.edu/dataset/5/arrhythmia">UCI Arrhythmia</a></td>
      <td><code>arrhythmia (0/1)</code></td>
    </tr>
    <tr>
      <td>18</td>
      <td><b>Oncology - Cervical</b></td>
      <td>Biopsy risk factors</td>
      <td><a href="https://archive.ics.uci.edu/dataset/383/cervical+cancer+risk+factors">UCI Cervical Cancer</a></td>
      <td><code>Biopsy (0/1)</code></td>
    </tr>
    <tr>
      <td>19</td>
      <td><b>Thyroid / Endocrinology</b></td>
      <td>Thyroid function</td>
      <td><a href="https://archive.ics.uci.edu/dataset/102/thyroid+disease">UCI Thyroid Disease</a></td>
      <td><code>class (3 types)</code></td>
    </tr>
    <tr>
      <td>20</td>
      <td><b>Pharmacy - Readmission</b></td>
      <td>Readmission risk (Diabetes)</td>
      <td><a href="https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008">UCI Diabetes 130-US</a></td>
      <td><code>readmitted (&lt;30/&gt;30/NO)</code></td>
    </tr>
  </tbody>
</table>

<hr>
<p style="text-align: center; color: #6c757d;">
  <strong>Privacy & Ethics:</strong> No patient data is stored on external servers; all processing is handled within the local browser session.
</p>