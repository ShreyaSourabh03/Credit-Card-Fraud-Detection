# 💳 Credit Card Fraud Detection

>  **Detecting fraudulent transactions using Machine Learning**

>  Logistic Regression | SMOTE | ROC-AUC Analysis | Robust Scaling

---

## 🚀 **Overview**

This project focuses on building a **fraud detection model** capable of identifying suspicious credit card transactions from highly imbalanced financial data.

The challenge? Fraud cases make up **less than 0.2%** of all transactions.

The solution? **Advanced preprocessing**, **class balancing**, and **feature selection** techniques to ensure accurate and reliable detection.

---

## 📊 **Project Highlights**

* 🔍 **Exploratory Data Analysis (EDA)** to understand transaction patterns and fraud distribution
  
* 📈 **Univariate ROC-AUC Feature Selection** for identifying the most predictive variables
  
* ⚖ **Class Imbalance Handling** using **SMOTE** (oversampling)
  
* 📏 **Outlier-Resistant Scaling** with **RobustScaler**
  
* 🤖 **Model Training** using **Logistic Regression**
  
* 📉 **Performance Evaluation** with ROC-AUC and accuracy metrics
  
* 📊 **ROC Curve Visualization** to assess model trade-offs

---

## 📂 **Dataset**

* **Source:** [Kaggle – Credit Card Fraud Detection](https://www.kaggle.com/mlg-ulb/creditcardfraud)
  
* **Transactions:** 284,807
  
* **Fraud Cases:** \~0.17%
  
* **Features:**

  * `V1` to `V28`: Anonymized PCA features
    
  * `Amount`: Transaction amount
    
  * `Class`: Target variable (0 = Legitimate, 1 = Fraudulent)

---

## 🛠 **Workflow**

### **1️⃣ Data Loading & Inspection**

* Imported and inspected the dataset
* Checked fraud-to-legit transaction ratio to confirm imbalance

### **2️⃣ Feature Selection**

* Ran **Univariate Logistic Regression** for each feature
* Calculated **ROC-AUC scores** individually
* Dropped features with low predictive power (`V22`, `Amount`, `V15`, `V26`, `V25`)

### **3️⃣ Data Preprocessing**

* Scaled features using **RobustScaler** to minimize outlier influence
* Split data into **67% training** and **33% testing**
* Balanced the training set using **SMOTE** for synthetic fraud sample generation

### **4️⃣ Model Training**

* Trained a **Logistic Regression** classifier
* Fitted on the balanced dataset for better minority class recall

### **5️⃣ Model Evaluation**

* Measured accuracy for both train and test sets
* Computed **ROC-AUC score** for classification strength
* Plotted **ROC Curve** to visualize fraud detection capability

---

## 📈 **Results**

* Achieved **high ROC-AUC score**, indicating strong fraud detection performance
* Maintained **high accuracy** on both training and testing sets
* The ROC curve showed a clear separation between fraudulent and legitimate transactions

---

## 🖥 **Technologies Used**

* **Python**: Pandas, NumPy, Matplotlib
* **Machine Learning**: Scikit-learn, Imbalanced-learn
* **Model**: Logistic Regression
* **Techniques**: SMOTE, ROC-AUC Analysis, Robust Scaling

---



## 🙏 **Acknowledgments**

* Dataset: [Kaggle – Credit Card Fraud Detection](https://www.kaggle.com/mlg-ulb/creditcardfraud)
* Thanks to the open-source ML community for tools and techniques used in this project
