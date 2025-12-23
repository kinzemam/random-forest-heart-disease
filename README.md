# Heart Disease Prediction using Machine Learning

This project focuses on predicting the presence of heart disease using clinical and demographic data.  
Decision Tree and Random Forest classifiers were implemented and evaluated to analyze model performance using multiple metrics beyond accuracy.

---

## 📌 Project Overview

- Performed detailed **Exploratory Data Analysis (EDA)** to understand feature distributions and relationships.
- Built a **Decision Tree** model as a baseline classifier.
- Improved performance and generalization using a **Random Forest** ensemble model.
- Evaluated models using **Accuracy, Confusion Matrix, Precision, Recall, F1-score, and Classification Report**.
- Analyzed **feature importance** to identify key predictors of heart disease.

---

## 📊 Dataset

- Heart Disease dataset containing clinical attributes such as age, sex, chest pain type, cholesterol level, maximum heart rate, and more.
- Target variable:
  - `0` → No heart disease  
  - `1` → Presence of heart disease  

---

## 🛠️ Technologies Used

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  

---

## ⚙️ Machine Learning Models

### 🔹 Decision Tree Classifier
- Used as an initial baseline model.
- Easy to interpret but prone to overfitting.

### 🔹 Random Forest Classifier
- Ensemble of multiple decision trees.
- Reduced overfitting and improved overall performance.
- Provided more stable and reliable predictions.

---

## 📈 Model Evaluation

The models were evaluated using:
- Accuracy
- Confusion Matrix
- Precision
- Recall
- F1-score
- Classification Report

Random Forest achieved better generalization and balanced performance across metrics compared to the Decision Tree model.

---

## 🔍 Key Insights

- Features such as **chest pain type (cp)**, **maximum heart rate (thalach)**, and **ST depression (oldpeak)** were among the most influential predictors.
- The Random Forest model demonstrated strong predictive capability with minimal misclassification.

---

## 🚀 Conclusion

This project demonstrates the effectiveness of ensemble learning techniques like Random Forest for medical classification problems.  
It also highlights the importance of using multiple evaluation metrics instead of relying solely on accuracy when assessing model performance.

Preview:

<img width="1483" height="1041" alt="image" src="https://github.com/user-attachments/assets/9f23cdca-3ba2-435b-8e30-040cc29e5d0c" />
<img width="1497" height="913" alt="image" src="https://github.com/user-attachments/assets/bc4d08ec-44ed-411a-9b3b-cd3443cfe7a6" />
