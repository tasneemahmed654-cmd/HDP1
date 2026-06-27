# Heart Disease Prediction Using Python and Machine Learning

This repository contains a Master's project on **Heart Disease Prediction** using Python and machine learning. The project uses the **Heart Disease UCI dataset** to predict whether a patient has heart disease or not based on clinical and demographic features.

The original target column `num` was converted into a binary target column:

- `0` = No heart disease
- `1` = Heart disease

## Repository Contents

```text
Heart-Disease-Prediction/
│
├── Heart_Disease_project.ipynb
├── Heart_Disease_Project_Report.docx
├── heart_disease_uci.csv
└── README.md
```

> Note: If your uploaded files still have names like `Heart_Disease_project(4).ipynb`, `Heart_Disease_Project_Report(1).docx`, or `heart_disease_uci(5).csv`, you can either rename them to the clean names shown above or update this README according to your actual file names.

## Project Overview

Heart disease is one of the major health problems worldwide. Early prediction of heart disease can help support better medical decision-making and timely treatment.

In this project, a complete machine learning workflow was implemented in Python. The dataset was loaded, cleaned, preprocessed, visualized, and then used to train and compare multiple classification models.

## Dataset Description

The dataset used in this project is the **Heart Disease UCI dataset**.

| Property | Value |
|---|---:|
| Total records | 920 |
| Original columns | 16 |
| Original target column | `num` |
| Converted target column | `target` |
| Final feature matrix | 920 rows × 21 features |
| Target classes | 0 = No heart disease, 1 = Heart disease |

### Important Features

Some important features used in the project include:

- `age` - Patient age
- `sex` - Patient gender
- `cp` - Chest pain type
- `trestbps` - Resting blood pressure
- `chol` - Serum cholesterol
- `fbs` - Fasting blood sugar
- `restecg` - Resting ECG result
- `thalch` - Maximum heart rate achieved
- `exang` - Exercise-induced angina
- `oldpeak` - ST depression induced by exercise
- `slope` - Slope of peak exercise ST segment
- `ca` - Number of major vessels
- `thal` - Thalassemia category

## Project Workflow

The project follows these main steps:

1. Import required Python libraries.
2. Load the Heart Disease UCI dataset.
3. Inspect dataset shape, data types, missing values, and statistical summary.
4. Convert the original `num` column into a binary `target` column.
5. Remove unnecessary columns such as `id` and the original `num` column.
6. Handle missing values:
   - Numeric columns were filled using median.
   - Categorical columns were filled using mode.
7. Encode categorical variables using one-hot encoding.
8. Convert Boolean columns into 0/1 values.
9. Split the dataset into training and testing sets using an 80:20 stratified split.
10. Apply feature scaling for KNN using `StandardScaler`.
11. Train and evaluate machine learning models.
12. Compare model performance using accuracy, precision, recall, F1 score, confusion matrix, and classification report.
13. Perform K-Fold and Stratified K-Fold cross-validation.
14. Analyze feature importance using Random Forest.
15. Select the best-performing model.

## Machine Learning Models Used

Three supervised classification models were used in this project:

| Model | Description | Scaling Required |
|---|---|---|
| K-Nearest Neighbors (KNN) | Classifies a patient based on the nearest similar records. | Yes |
| Decision Tree | Uses decision rules and feature splits to classify patients. | No |
| Random Forest | Combines multiple decision trees to improve prediction performance. | No |

## Model Performance

The models were evaluated on the test dataset using accuracy, precision, recall, and F1 score.

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| KNN | 86.41% | 84.68% | 92.16% | 88.26% |
| Decision Tree | 77.72% | 77.48% | 84.31% | 80.75% |
| Random Forest | 85.87% | 85.19% | 90.20% | 87.62% |

## Best Model

The best-performing model in this project was **K-Nearest Neighbors (KNN)**.

KNN achieved:

- **Accuracy:** 86.41%
- **Precision:** 84.68%
- **Recall:** 92.16%
- **F1 Score:** 88.26%

KNN performed well because the dataset patterns were effectively captured after feature scaling. The high recall value also shows that the model was good at identifying actual heart disease cases.

## Cross-Validation Results

Cross-validation was performed to check whether the model performance was stable and reliable.

| Model | K-Fold Mean Accuracy | K-Fold Std | Stratified K-Fold Mean Accuracy | Stratified Std |
|---|---:|---:|---:|---:|
| KNN | 81.85% | 2.37% | 82.28% | 1.48% |
| Decision Tree | 73.59% | 2.76% | 72.93% | 3.94% |
| Random Forest | 81.63% | 2.39% | 81.63% | 2.88% |

The cross-validation results also show that KNN performed slightly better than the other models.

## Feature Importance

Feature importance was calculated using the Random Forest model. The top important features included:

1. `chol`
2. `thalch`
3. `age`
4. `oldpeak`
5. `exang_True`
6. `trestbps`
7. `cp_atypical angina`
8. `sex_Male`
9. `dataset_Switzerland`
10. `thal_normal`

These features contributed more to the prediction decisions in the Random Forest model.

## Technologies and Libraries Used

- Python
- Jupyter Notebook
- pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## How to Run This Project

### 1. Clone the repository

```bash
git clone https://github.com/your-username/Heart-Disease-Prediction.git
cd Heart-Disease-Prediction
```

### 2. Install required libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn notebook
```

### 3. Open Jupyter Notebook

```bash
jupyter notebook
```

### 4. Run the notebook

Open the notebook file:

```text
Heart_Disease_project.ipynb
```

Then run all cells from top to bottom.

## Requirements

You can also create a `requirements.txt` file with the following content:

```text
pandas
numpy
matplotlib
seaborn
scikit-learn
notebook
```

Then install all requirements using:

```bash
pip install -r requirements.txt
```

## Conclusion

This project successfully demonstrates the use of machine learning for heart disease prediction. The dataset was cleaned and preprocessed, categorical variables were encoded, and multiple classification models were trained and evaluated.

Among the three models, **KNN achieved the best performance with 86.41% accuracy**. Random Forest also performed strongly, while Decision Tree showed comparatively lower performance.

The project shows how Python and machine learning can be used to support healthcare-related prediction tasks.

## Group Members

- Tasneem Ahmed Jamil (FA23-MSSE-0010)
- Syed Usama Ahmed (FA23-MSSE-0004)
- Mamta Sajnani (SP26-MSBI-0006)
- Asha M. Toonhar (SP26-MSBI-0009)

## Disclaimer

This project is created for educational and academic purposes only. It should not be used as a replacement for professional medical diagnosis or clinical decision-making.
