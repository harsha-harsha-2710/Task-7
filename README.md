# Titanic Survival Prediction using Logistic Regression

## 📌 Overview
This project is part of **AI & ML Internship – Task 7**, where the goal is to build a **binary classification model** using **Logistic Regression** to predict whether a passenger survived the Titanic disaster.

The task focuses on proper data preprocessing, model training, and performance evaluation using reliable metrics such as ROC curve and AUC score.

---

## 📂 Dataset
- **Primary Dataset:** Kaggle Titanic Dataset  
- **Alternative Dataset Used:** Seaborn Titanic Dataset (`load_dataset('titanic')`)

Important features considered:
- Age
- Sex
- Fare
- Passenger Class (Pclass)
- Embarked
- Survived (target variable)

---

## 🛠 Tools & Libraries Used
- Python  
- Pandas  
- NumPy  
- Seaborn  
- Matplotlib  
- Scikit-learn  

---

## ⚙️ Steps Performed

### 1. Data Loading
Loaded the Titanic dataset using Seaborn and explored basic structure and features.

### 2. Data Preprocessing
- Handled missing values:
  - **Age** filled using median
  - **Embarked** filled using mode
- Removed unnecessary columns
- Encoded categorical variables using **One-Hot Encoding**
- Applied **StandardScaler** to numeric features (`Age`, `Fare`)

### 3. Train-Test Split
- Dataset split into training and testing sets
- Used **stratified sampling** to preserve class distribution

### 4. Model Training
- Trained a **Logistic Regression** model for binary classification

### 5. Model Evaluation
Evaluated the model using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- ROC Curve
- AUC Score

---

## 📊 Results
- Confusion Matrix visualizes classification performance
- ROC Curve demonstrates model reliability across thresholds
- AUC score indicates good discriminatory power of the model

---

## 📁 Project Structure
