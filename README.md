# 🩺 Diabetes Prediction System using Machine Learning – Day 9

## 📌 Project Overview
This project focuses on predicting whether a patient is likely to have diabetes based on medical and demographic features such as glucose level, BMI, age, and blood pressure.  
Multiple machine learning models were trained and evaluated to identify the most effective approach for diabetes prediction.

This project is part of my **30 Days Real-World Data Science Project Challenge**.

---

## 🎯 Problem Statement
A healthcare organization wants to:
- Predict diabetes at an early stage  
- Identify key risk factors influencing diabetes  
- Compare machine learning models for classification performance  

Target variable:
- **Outcome** (0 = No Diabetes, 1 = Diabetes)

---

## 🗂 Dataset
The dataset contains medical attributes including:
- Pregnancies  
- Glucose  
- BloodPressure  
- SkinThickness  
- Insulin  
- BMI  
- DiabetesPedigreeFunction  
- Age  
- Outcome (Target)

---

## 🛠 Tools & Technologies Used
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  
- XGBoost  
- Jupyter Notebook  

---

## 🔍 Exploratory Data Analysis (EDA)

Key analyses performed:
- Distribution of diabetes vs non-diabetes patients  
- Correlation heatmap between features  
- BMI vs Diabetes  
- Blood Pressure vs Diabetes  
- Age vs Diabetes  

Visualizations included:
- Diabetes distribution bar chart  
- Feature correlation heatmap  
- BMI vs Outcome plot  
- Blood Pressure vs Outcome plot  
- Age vs Outcome plot  

---

## 🤖 Model Building
The following machine learning models were trained and evaluated:

- Logistic Regression  
- Decision Tree Classifier  
- Random Forest Classifier  
- XGBoost Classifier  

---

## 📊 Model Performance

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|------|----------|-----------|--------|----------|---------|
| Logistic Regression | 71.4% | 0.61 | 0.52 | 0.56 | 0.82 |
| Decision Tree | 72.1% | 0.63 | 0.48 | 0.55 | 0.67 |
| Random Forest | **74.7%** | 0.65 | **0.59** | **0.62** | **0.81** |
| XGBoost | 73.4% | 0.62 | 0.61 | 0.62 | 0.81 |

**Best Performing Model:** Random Forest (highest accuracy and balanced recall & F1-score)

---

## 📈 Key Insights

- The dataset contains more more non-diabetic patients than diabetic patients, indicating mild class imbalance.  
- Glucose level shows the strongest correlation with diabetes occurrence.  
- Higher BMI is associated with a higher likelihood of diabetes.  
- Older age groups have a higher probability of diabetes.  
- Random Forest and XGBoost outperform Logistic Regression and Decision Tree models.  

---

## 📊 Business & Healthcare Impact

- Early diabetes detection can support preventive healthcare strategies.  
- Machine learning models can assist doctors in screening high-risk patients.  
- Identifying key features like glucose and BMI helps in targeted health interventions.  

---

## 🚀 Future Work
- Handle class imbalance using SMOTE  
- Hyperparameter tuning for Random Forest and XGBoost  
- Feature importance analysis  
- Deploy the model using Streamlit for real-time predictions  

---

## 👤 Author
**Akshay Kumar**  
30 Days Real-World Data Science Project Challenge  
Aspiring Data Scientist  
