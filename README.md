# 🏦 Loan Approval Prediction System

An end-to-end Supervised Machine Learning project that automates the assessment of loan application risks and predicts whether an applicant's loan will be approved or rejected.

---

## 🎯 Project Overview
Evaluating loan applications manually can be time-consuming and inconsistent. This system utilizes data preprocessing, exploratory analysis, and multiple classification algorithms to evaluate credit risk accurately, prioritizing high **Precision** and **Recall** to minimize bad loan approvals while maximizing legitimate loan grants.

---

## 🛠️ Key Features & Machine Learning Pipeline
* **Data Cleaning & Imputation:** Handled missing numerical values using Mean Imputation and categorical values using Most Frequent Imputation (`SimpleImputer`).
* **Exploratory Data Analysis (EDA):** Visualized distribution of income, debt-to-income (DTI) ratio, credit scores, and correlations using Seaborn & Matplotlib.
* **Feature Engineering & Encoding:** Applied `LabelEncoder` for ordinal/binary features and `OneHotEncoder` for multi-category variables.
* **Feature Scaling:** Standardized features using `StandardScaler` to optimize distance-based and linear models.
* **Model Training & Comparison:** Evaluated multiple machine learning algorithms:
  * Logistic Regression
  * K-Nearest Neighbors (KNN)
  * Naive Bayes (GaussianNB)
  * Random Forest Classifier

---

## 📊 Performance Metrics
Models are evaluated on:
* **Precision** & **Recall** *(Primary focus for risk management)*
* **Accuracy**
* **F1-Score**
* **Confusion Matrix**

---

## 🛠️ Tech Stack
* **Language:** Python
* **Libraries:** Pandas, NumPy, Scikit-learn, Seaborn, Matplotlib
* **Environment:** Jupyter Notebook / JupyterLab
