# Titanic Survival Prediction using Machine Learning

## 📌 Project Overview
This project builds a machine learning classification model to predict whether a passenger survived the Titanic disaster based on demographic and ticket-related features.

The task is a **binary classification problem**, where:

- 0 → Did not survive  
- 1 → Survived  

The objective was to design a complete ML pipeline including data preprocessing, feature engineering, model comparison, and robust performance evaluation.

---

## 📊 Dataset

- Source: Kaggle Titanic Dataset  
- Total Records: 891 passengers  
- Original Features: 12  
- Final Features After Preprocessing: 7  

The dataset includes attributes such as passenger class, age, gender, fare, and embarkation port.

---

## 🧹 Data Preprocessing

### Removed Columns
- PassengerId  
- Name  
- Ticket  
- Cabin (dropped due to excessive missing values)  

### Handling Missing Values
- Age → Filled using median  
- Embarked → Filled using mode  

### Encoding
- Sex → male = 0, female = 1  
- Embarked → Label encoded  

### Feature Engineering
- Created `FamilySize = SibSp + Parch + 1`  
- Dropped `SibSp` and `Parch` after combination  

These steps ensured consistent, model-ready input data.

---

## 🤖 Models Implemented

### 1. Logistic Regression
- Test Accuracy: **79.88%**
- Used as baseline linear classifier  

### 2. Random Forest Classifier
- Test Accuracy: **82.68%**
- Captures nonlinear relationships  
- Outperformed Logistic Regression  

---

## 📈 Model Evaluation

### Train-Test Split
- 80% Training  
- 20% Testing  

### Cross-Validation
- 5-fold cross-validation performed  
- Provided more reliable performance estimates  

### Metrics Used
- Accuracy  
- ROC-AUC Score  
- Confusion Matrix  

The confusion matrix helped analyze:
- True Positives  
- True Negatives  
- False Positives  
- False Negatives  

---

## ⚠️ Overfitting Analysis

Random Forest Performance:
- Training Accuracy: 97.89%  
- Test Accuracy: 82.68%  

The gap suggests mild overfitting, which is common in ensemble tree-based models on small datasets. However, strong test accuracy indicates acceptable generalization.

---

## 🔍 Key Insights

- Gender was the strongest predictor of survival.  
- Passenger class significantly influenced survival probability.  
- Higher fare passengers had better survival rates.  
- Family size showed noticeable impact on outcomes.  

---

## 🛠️ Tech Stack

- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib  

---

## 🚀 How to Run

1. Clone the repository  
2. Install dependencies  
   ```
   pip install -r requirements.txt
   ```
3. Open and run the notebook  

---

## 📌 Conclusion

This project demonstrates a complete structured-data ML workflow:

- Data cleaning and preprocessing  
- Feature engineering  
- Model training and comparison  
- Cross-validation  
- ROC-AUC evaluation  
- Overfitting analysis  
- Model interpretation  

It reflects practical understanding of classification modeling and evaluation techniques.
