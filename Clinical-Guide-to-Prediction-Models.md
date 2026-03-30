### 1 · KNN — K-Nearest Neighbours

| | |
|---|---|
| **How it works** | Looks at the patient's measurements and finds the **K most similar past patients** in the hospital database. If most of those similar patients were readmitted, the new patient is flagged as high risk. |
| **Clinical analogy** | Like a doctor saying, *"The last 5 patients I saw with these exact vitals were readmitted — so this patient may be too."* |
| **When it shines** | Works well when patients with similar measurements truly do share similar outcomes. |
| **Watch out** | If you set K too low, the prediction relies on very few cases and may be unreliable. If K is too high, it considers patients who aren't truly similar. |

#### Parameter: K (Neighbourhood Size)

| Setting | Clinical Effect |
|---|---|
| **Low K** (e.g., 3) | Bases the prediction on a very small group of the closest matching patients. More responsive to individual cases but less stable. |
| **High K** (e.g., 15) | Considers a broader group of similar patients. Predictions become more stable but may include patients who are less similar. |
| **Default: K = 5** | A balanced starting point — considers 5 of the most similar past patients. |

#### Parameter: Distance Measure (How Similarity Is Calculated)

| Setting | Clinical Effect |
|---|---|
| **Simpler distance rule** | Uses a straightforward comparison of patient values. Easy to interpret and works well when the measurements are on similar scales. |
| **Alternative distance rule** | Changes what the model counts as a “close match.” This can slightly change which past patients are considered most similar. |
| **Practical effect** | The selected distance measure affects which previous patients influence the final prediction most strongly. |

---

### 4 · Random Forest

| | |
|---|---|
| **How it works** | Creates a **committee of many independent decision trees**, each trained on a slightly different subset of patients and measurements. The final prediction is decided by **majority vote** among all the trees. |
| **Clinical analogy** | Like a multidisciplinary team meeting: each specialist sees a slightly different view of the patient, and the group consensus is more reliable than any single opinion. |
| **When it shines** | Usually produces the most stable and accurate predictions. Resistant to noise in the data. |
| **Watch out** | The committee process makes it harder to explain *exactly* why a specific prediction was made. |

#### Parameter: Number of Trees

| Setting | Clinical Effect |
|---|---|
| **Few Trees** (e.g., 10) | A small committee. Predictions may vary between runs and be less consistent. |
| **Many Trees** (e.g., 200+) | A large committee. Predictions become very stable but the model takes longer to run. |
| **Default: Trees = 100** | A good balance between prediction stability and computation speed. |

#### Parameter: Maximum Depth Per Tree

| Setting | Clinical Effect |
|---|---|
| **Low Depth** | Keeps each decision tree simpler. This makes each tree easier to generalise but may miss some detailed patterns. |
| **High Depth** | Allows each tree to ask more detailed questions. This can capture more patterns, but the trees may rely too heavily on past cases. |
| **Practical effect** | This setting controls how detailed each tree in the forest is allowed to become. |

---

### 6 · Naive Bayes

| | |
|---|---|
| **How it works** | Looks at **each measurement independently** and calculates how much it shifts the readmission probability up or down. These individual contributions are then combined into a final prediction. |
| **Clinical analogy** | Like reviewing a checklist of risk factors one by one: *"High blood pressure? +15% risk. Low ejection fraction? +25% risk. Young age? −10% risk."* All adjustments are combined for the final score. |
| **When it shines** | Very fast, easy to understand, and performs surprisingly well when measurements are somewhat independent of each other. |
| **Watch out** | Assumes each measurement contributes to risk independently of the others. If two factors are closely linked, the model may count their combined effect too strongly. |

#### Parameter: Variance Smoothing

| Setting | Clinical Effect |
|---|---|
| **Very low smoothing** | The model reacts more sharply to tiny measurement differences. This can make predictions less stable in edge cases. |
| **Higher smoothing** | Adds more stability when some measurements have very little variation. |
| **Default: 1e-9** | A very small stabilising value that helps the model stay numerically stable without changing the clinical meaning of the prediction. |

#### Visualisation: Feature Contribution Bars

The bar chart shows **how much each measurement shifts** the final probability. Green bars push the prediction towards "safe," and red bars push it towards "readmission risk." The total length of all bars determines the final prediction.

---

## Parameter Tooltip Reference

> Below are the **exact tooltip strings** displayed when clinical staff hover over a parameter control. Each is ≤ 150 characters and uses only plain clinical language.

| Model | Parameter | Tooltip Text |
|---|---|---|
| **KNN** | K | *"How many similar past patients to consider. Low K = fewer, more specific. High K = broader, more stable prediction."* |
| **KNN** | Distance Measure | *"How the model decides which past patients are most alike. Changes what counts as a close clinical match."* |
| **Log. Reg.** | C | *"How much the model relies on individual measurements. Low = even spread. High = focuses on strongest predictors."* |
| **Log. Reg.** | Max Iterations | *"Maximum training cycles. Higher values let the model refine its score but rarely need changing."* |
| **Decision Tree** | Depth | *"How many question layers the model can use. Low = simpler. High = more detailed but may trust past cases too closely."* |
| **Random Forest** | Trees | *"Number of independent decision-makers in the committee. More trees = more stable and consistent predictions."* |
| **Random Forest** | Maximum Depth Per Tree | *"How detailed each tree can become. Deeper trees capture more detail but may trust past cases too closely."* |
| **SVM** | C | *"How strictly the model tries to separate past patients. Low = more flexible. High = stricter fit to training cases."* |
| **SVM** | Kernel | *"Shape of the dividing boundary. Linear = straight line. RBF = curved, flexible boundary."* |
| **Naive Bayes** | Variance Smoothing | *"Adds a tiny safety buffer so very small measurement differences do not make the prediction unstable."* |
| **Naive Bayes** | *(visualisation)* | *"Each bar shows one measurement's contribution to the overall risk score. Green = safer. Red = higher risk."* |

### Character Count Verification

| Tooltip | Characters |
|---|---|
| KNN — K | 115 |
| KNN — Distance Measure | 104 |
| Log. Reg. — C | 112 |
| Log. Reg. — Max Iterations | 95 |
| Decision Tree — Depth | 117 |
| Random Forest — Trees | 108 |
| Random Forest — Maximum Depth Per Tree | 105 |
| SVM — C | 115 |
| SVM — Kernel | 88 |
| Naive Bayes — Variance Smoothing | 100 |
| Naive Bayes — Bars | 106 |

✅ **All tooltips are within the 150-character limit.**