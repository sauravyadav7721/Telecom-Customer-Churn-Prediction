# 📞 Telecom Customer Churn Prediction using Machine Learning

![Python](https://img.shields.io/badge/Python-3.10-blue.svg)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange)
![Streamlit](https://img.shields.io/badge/Streamlit-WebApp-red)
![XGBoost](https://img.shields.io/badge/XGBoost-Model-green)
![CatBoost](https://img.shields.io/badge/CatBoost-GradientBoosting-yellow)
![License](https://img.shields.io/badge/License-MIT-green)

## 📌 Project Overview

Customer churn is one of the biggest challenges in the telecom industry. Acquiring a new customer is significantly more expensive than retaining an existing one. Therefore, identifying customers who are likely to leave the company helps businesses take proactive retention measures.

This project develops a complete Machine Learning pipeline to predict whether a telecom customer is likely to churn based on customer demographics, account information, and service usage.

The project covers the complete Data Science lifecycle:

- Data Collection
- Exploratory Data Analysis (EDA)
- Data Cleaning & Preprocessing
- Feature Engineering
- Handling Imbalanced Data
- Model Building
- Hyperparameter Optimization
- Model Evaluation
- Model Deployment using Streamlit

---

## 🎯 Business Problem

Telecom companies lose millions of dollars every year because customers switch to competitors.

The objective of this project is to build a predictive model that identifies customers at high risk of churn so the business can:

- Improve customer retention
- Reduce revenue loss
- Increase customer lifetime value
- Design personalized retention campaigns

---

## 📂 Dataset

The dataset contains customer information such as:

- Customer Demographics
- Internet Services
- Phone Services
- Contract Type
- Monthly Charges
- Total Charges
- Payment Method
- Tenure
- Churn Status (Target Variable)

Target Variable:

```
Churn

0 → Customer stays
1 → Customer leaves
```

---

# 📁 Project Structure

```
Telecom-Customer-Churn-Prediction/
│
├── Churn Analysis - EDA (1).ipynb          # Exploratory Data Analysis
├── ML_Model_Building.ipynb                 # Model Development
├── Customer-Churn (1).csv                  # Dataset
│
├── streamlit_app.py                        # Streamlit Application
│
├── best_optuna_churn_model.pkl             # Best Optimized Model
├── best_xgboost_churn_model.pkl            # XGBoost Model
├── ada_boost_churn_model.pkl               # AdaBoost Model
│
├── catboost_info/
│
├── LICENSE
└── README.md
```

---

# ⚙️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- XGBoost
- CatBoost
- AdaBoost
- Optuna
- Imbalanced-Learn (SMOTE / SMOTEENN)
- Streamlit
- Pickle

---

# 📊 Exploratory Data Analysis (EDA)

The EDA phase includes:

- Missing Value Analysis
- Duplicate Detection
- Univariate Analysis
- Bivariate Analysis
- Correlation Analysis
- Feature Distribution
- Churn Distribution
- Customer Segmentation
- Business Insights

Visualizations include:

- Count Plots
- Histograms
- Boxplots
- Heatmaps
- Pie Charts
- KDE Plots
- Correlation Matrix

---

# 🔄 Data Preprocessing

The preprocessing pipeline includes:

- Missing Value Handling
- Label Encoding
- One-Hot Encoding
- Feature Scaling
- Handling Outliers
- Feature Selection
- Handling Class Imbalance
- Train-Test Split

---

# 🤖 Machine Learning Models

Multiple machine learning algorithms were trained and compared.

Models include:

- Logistic Regression
- Decision Tree
- Random Forest
- AdaBoost
- Gradient Boosting
- XGBoost
- CatBoost

The best-performing models were saved for deployment.

---

# ⚡ Hyperparameter Optimization

Hyperparameter tuning was performed using **Optuna** to improve model performance.

Optimized parameters include:

- Learning Rate
- Maximum Depth
- Number of Estimators
- Subsample Ratio
- Regularization Parameters

---

# 📈 Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC Score
- Confusion Matrix
- Classification Report
- ROC Curve

The best model was selected based on overall predictive performance.

---

# 🚀 Streamlit Web Application

The project includes an interactive Streamlit application where users can:

- Enter customer information
- Predict customer churn
- View prediction results instantly

Run the application using:

```bash
streamlit run streamlit_app.py
```

---

# 💻 Installation

Clone the repository:

```bash
git clone https://github.com/sauravyadav7721/Telecom-Customer-Churn-Prediction.git
```

Move into the project directory:

```bash
cd Telecom-Customer-Churn-Prediction
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch the Streamlit application:

```bash
streamlit run streamlit_app.py
```

---

# 📌 Workflow

```
Dataset
      │
      ▼
Data Cleaning
      │
      ▼
EDA
      │
      ▼
Feature Engineering
      │
      ▼
Data Preprocessing
      │
      ▼
Train-Test Split
      │
      ▼
Model Training
      │
      ▼
Hyperparameter Tuning
      │
      ▼
Model Evaluation
      │
      ▼
Best Model Selection
      │
      ▼
Save Model
      │
      ▼
Deploy with Streamlit
```

---

# 📊 Future Improvements

- Docker Deployment
- AWS Deployment
- CI/CD Pipeline
- MLflow Experiment Tracking
- Feature Store
- Explainable AI (SHAP/LIME)
- REST API using FastAPI
- Model Monitoring

---

# 📚 Learning Outcomes

This project demonstrates practical experience in:

- End-to-End Machine Learning
- Data Cleaning
- Exploratory Data Analysis
- Feature Engineering
- Classification Algorithms
- Hyperparameter Optimization
- Model Evaluation
- Model Deployment
- Streamlit Development

---

# 📜 License

This project is licensed under the **MIT License**.

---

# 🙋‍♂️ Author

### Saurav Yadav

**LinkedIn:** https://www.linkedin.com/in/sauravyadav7721/

**GitHub:** https://github.com/sauravyadav7721

---

## ⭐ If you found this project useful

Please consider giving this repository a ⭐ on GitHub!

It motivates me to build and share more Machine Learning and AI projects.