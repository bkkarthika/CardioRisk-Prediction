# CardioRisk Prediction — Cardiovascular Disease Risk Classification

## 📌 Project Overview

This project develops a machine learning classification model to predict the likelihood of cardiovascular disease using patient demographic, clinical, lifestyle, and physiological information.

The project focuses on understanding the factors associated with cardiovascular disease and comparing multiple machine learning models to identify a suitable predictive approach.

---

## 🎯 Business Objective

Cardiovascular disease is one of the major causes of mortality worldwide. Early identification of individuals at higher risk can support preventive healthcare and enable timely medical intervention.

The objective of this project is to:

- Identify important factors associated with cardiovascular disease.
- Perform exploratory data analysis to understand patient characteristics.
- Engineer relevant features such as BMI.
- Build and compare multiple classification models.
- Evaluate models using metrics beyond accuracy, including ROC-AUC, precision, recall, and F1-score.
- Select a suitable model for cardiovascular risk classification.

---

## 📊 Dataset

The analysis uses a cardiovascular health dataset containing patient-level demographic, clinical, and lifestyle information.

The dataset includes variables such as:

| Feature | Description |
|---|---|
| `age` | Patient age |
| `gender` | Gender |
| `height` | Height in cm |
| `weight` | Weight in kg |
| `ap_hi` | Systolic blood pressure |
| `ap_lo` | Diastolic blood pressure |
| `cholesterol` | Cholesterol level |
| `gluc` | Glucose level |
| `smoke` | Smoking status |
| `alco` | Alcohol consumption |
| `active` | Physical activity |
| `cardio` | Target variable indicating cardiovascular disease |

The target variable is:

- `0` — No cardiovascular disease
- `1` — Cardiovascular disease

> The original CSV dataset is not included in this repository because of its file size.

---

## 🔍 Project Workflow

The analysis follows the complete machine learning workflow:

1. Data Understanding
2. Data Cleaning
3. Exploratory Data Analysis
4. Feature Engineering
5. Train-Test Split
6. Model Building
7. Model Evaluation
8. Hyperparameter Tuning
9. Final Model Selection
10. Business and Model Insights

---

## 📈 Exploratory Data Analysis

The exploratory analysis examines:

- Distribution of numerical variables
- Distribution of categorical variables
- Target class balance
- Correlation between numerical variables
- Relationship between categorical variables and cardiovascular disease
- Relationship between numerical variables and cardiovascular disease

### Key EDA Insights

- The target variable is approximately balanced:
  - No cardiovascular disease: ~50.5%
  - Cardiovascular disease: ~49.5%
- Systolic blood pressure (`ap_hi`) shows a strong relationship with cardiovascular risk.
- Age is an important factor associated with cardiovascular disease.
- Weight contributes to risk and is further represented through BMI.
- Cholesterol shows a meaningful association with the target.
- Glucose level and physical activity also show differences between target groups.
- Gender, smoking, and alcohol consumption show comparatively weaker individual relationships in this dataset.

---

## 🛠️ Feature Engineering

### BMI

BMI was derived using height and weight:

**BMI = Weight (kg) / Height (m)²**

BMI was included as an additional feature to capture the relationship between body weight and height more effectively.

---

## 🤖 Machine Learning Models

The following models were evaluated:

### 1. Linear SVM

A Linear Support Vector Machine was used as a baseline classification model.

### 2. Decision Tree

A Decision Tree classifier was developed to capture non-linear relationships between the input variables and the target.

The initial Decision Tree showed signs of overfitting, with substantially better training performance than test performance.

### 3. Tuned Decision Tree

Grid Search with cross-validation was used to tune the Decision Tree hyperparameters.

Best parameters:

- Criterion: `entropy`
- Max depth: `7`
- Min samples leaf: `10`
- Min samples split: `2`
- Max features: `None`

### 4. Tuned Random Forest

A Random Forest model was also tuned using Grid Search.

Selected parameters:

- Number of estimators: `200`
- Max depth: `10`
- Min samples leaf: `2`
- Min samples split: `2`
- Max features: `sqrt`

---

## 📊 Model Performance

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Linear SVM | ~0.73 | ~0.73 | ~0.71 | ~0.72 | ~0.793 |
| Tuned Decision Tree | ~0.73 | ~0.72 | ~0.73 | ~0.73 | ~0.795 |
| Tuned Random Forest | ~0.73 | ~0.73 | ~0.73 | ~0.73 | **~0.803** |

*Values are based on the test-set evaluation from the notebook and may be rounded.*

### Final Model

The **Tuned Random Forest** achieved the highest ROC-AUC among the evaluated models at approximately **0.803**.

It was therefore selected as the preferred model from the models evaluated in this project.

---

## 🌳 Feature Importance

The Decision Tree analysis highlighted several important predictors.

Key features included:

| Feature | Approx. Importance |
|---|---:|
| Age | 0.298 |
| Systolic BP (`ap_hi`) | 0.226 |
| BMI | 0.218 |
| Height | 0.123 |
| Diastolic BP (`ap_lo`) | 0.039 |
| Cholesterol | 0.022 |

These results indicate that **age, systolic blood pressure, and BMI** are particularly important predictors in the classification models.

---

## 📉 Model Evaluation Visualizations

The repository includes selected visualizations from the analysis:

- Target class distribution
- Numerical feature correlation heatmap
- Linear SVM ROC curve
- Decision Tree ROC curve

Additional evaluation in the notebook includes:

- ROC curves
- Accuracy vs cutoff
- Sensitivity vs cutoff
- Specificity vs cutoff
- Precision-recall trade-off
- Tuned Decision Tree evaluation
- Tuned Random Forest evaluation

---

## 🧠 Key Takeaways

1. **Age, systolic blood pressure, and BMI** were among the most important predictive variables.
2. The baseline Decision Tree demonstrated clear overfitting.
3. Hyperparameter tuning substantially improved Decision Tree generalization.
4. The tuned Random Forest achieved the highest ROC-AUC among the evaluated models.
5. Accuracy alone is not sufficient for evaluating healthcare classification problems, so ROC-AUC, precision, recall, and F1-score were also considered.
6. The model provides predictive insights for this dataset but should not be interpreted as a clinical diagnostic system.

---

## ⚠️ Limitations

- The dataset represents a specific population and may not generalize to all populations.
- Model performance depends on the quality and representativeness of the available data.
- The project is intended for educational and analytical purposes.
- Predictions should not be used as a substitute for professional medical diagnosis.
- Further validation on independent datasets would be required before considering real-world clinical use.

---

## 🧰 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📁 Repository Structure

```text
CardioRisk-Prediction/
│
├── CardioRisk_Prediction_<karthika>.ipynb
│
├── plots/
│   ├── class_dis.png
│   ├── corre.png
│   ├── roc_dt.png
│   └── roc_linear_svm.png
│
├── .gitignore
└── README.md
```

The original dataset is intentionally excluded from the repository using `.gitignore`.

---

## ▶️ How to Run

1. Clone the repository.
2. Install the required Python libraries.
3. Obtain the dataset separately.
4. Place the dataset in the appropriate local project directory.
5. Open the Jupyter Notebook.
6. Run the notebook cells sequentially to reproduce the analysis.

---

## 📌 Project Outcome

This project demonstrates an end-to-end machine learning workflow for a binary classification problem, including:

**Data Cleaning → EDA → Feature Engineering → Model Building → Hyperparameter Tuning → Model Evaluation → Model Selection**

The analysis shows how machine learning techniques can be applied to identify patterns associated with cardiovascular disease risk while emphasizing appropriate model evaluation and the limitations of predictive healthcare applications.