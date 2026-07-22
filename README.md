# 🎓 Student Performance Prediction using Regression Analysis

## 📌 Project Overview

This project aims to predict students' **Final Exam Scores** using **Regression Analysis**. The dataset contains academic, behavioral, and lifestyle information for **3,000 students**, including study habits, attendance, social media usage, sleep patterns, stress levels, motivation, family support, and other factors that may influence academic performance.

The project follows a complete machine learning workflow, starting with **Exploratory Data Analysis (EDA)**, followed by data preprocessing, feature engineering, model building, evaluation, and comparison. Two regression models—**Multiple Linear Regression** and **Polynomial Regression**—were implemented and evaluated to determine the most suitable model for predicting student performance.

---

## 🎯 Objectives

* Perform Exploratory Data Analysis (EDA) to understand the dataset.
* Clean and preprocess the data.
* Handle missing values and outliers.
* Encode categorical variables.
* Build regression models to predict final exam scores.
* Compare model performance using evaluation metrics.
* Identify the best-performing regression model.

---

## 📊 Dataset Information

The dataset contains **3,000 student records** with **31 features**, including:

* Student ID
* Age
* Gender
* City Type
* Study Hours per Day
* Deep Work Sessions
* Assignment Completion Rate
* Attendance Percentage
* Social Media Hours
* Doomscrolling Before Sleep
* AI Tool Usage Hours
* Gaming Hours
* Stress Level
* Motivation Level
* Focus Score
* Procrastination Index
* Mental State
* Sleep Hours
* Caffeine Intake
* Physical Activity Hours
* Internet Quality
* Family Support
* Financial Stress
* Learning Style
* Career Goal
* Productivity After Midnight
* Revision Efficiency
* Burnout Risk
* Consistency Score

**Target Variable**

* **Final Exam Score**

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

---

## 📈 Project Workflow

```text
Dataset
   │
   ▼
Exploratory Data Analysis (EDA)
   │
   ▼
Data Preprocessing
• Handle Missing Values
• Remove Outliers
• Encode Categorical Features
• Feature Selection
   │
   ▼
Train-Test Split
(X_train, X_test, y_train, y_test)
   │
   ▼
Build Regression Models
├── Multiple Linear Regression
└── Polynomial Regression
   │
   ▼
Model Training
   │
   ▼
Prediction
   │
   ▼
Model Evaluation
• R² Score
• MAE
• MSE
• RMSE
   │
   ▼
Model Comparison
   │
   ▼
Best Model Selection
```

---

## 🔍 Exploratory Data Analysis (EDA)

The following analyses were performed:

* Dataset inspection
* Data type verification
* Missing value analysis
* Duplicate detection
* Outlier detection
* Descriptive statistics
* Correlation analysis
* Distribution analysis
* Data visualization using:

  * Histograms
  * Box Plots
  * Scatter Plots
  * Correlation Heatmap
  * Count Plots

---

## 🤖 Machine Learning Models

### 1. Multiple Linear Regression

Predicts the final exam score using a linear relationship between the target and multiple independent variables.

### 2. Polynomial Regression

Captures non-linear relationships by transforming the input features into polynomial terms before fitting the regression model.

---

## 📏 Model Evaluation Metrics

The models were evaluated using:

* **R² Score (Coefficient of Determination)**
* **Mean Absolute Error (MAE)**
* **Mean Squared Error (MSE)**
* **Root Mean Squared Error (RMSE)**

These metrics were used to compare the predictive performance of both regression models.

---

## 🏆 Results

After comparing the regression models:

* ✅ Multiple Linear Regression achieved the better overall performance.
* ✅ Polynomial Regression was also evaluated but did not outperform the Multiple Linear Regression model on this dataset.

The comparison was based on **R² Score**, **MAE**, **MSE**, and **RMSE**.

---

## 📂 Project Structure

```text
Student-Performance-Regression/
│
├── Student_Performance_Regression.ipynb
├── dataset.csv
├── README.md
├── requirements.txt
└── images/
    ├── heatmap.png
    ├── boxplot.png
    ├── histogram.png
    └── scatterplot.png
```

---

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/your-username/student-performance-regression.git
```

Navigate to the project directory:

```bash
cd student-performance-regression
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

---

## 💡 Future Improvements

* Implement additional regression models such as:

  * Decision Tree Regressor
  * Random Forest Regressor
  * Support Vector Regressor (SVR)
  * XGBoost Regressor
* Perform hyperparameter tuning.
* Apply feature selection techniques.
* Deploy the best-performing model as a web application using Streamlit or Flask.

---

## 📚 Learning Outcomes

This project demonstrates:

* Exploratory Data Analysis (EDA)
* Data Cleaning & Preprocessing
* Feature Engineering
* Regression Modeling
* Model Evaluation
* Model Comparison
* Data Visualization
* End-to-End Machine Learning Workflow

---

## 👨‍💻 Author

**Benson Mathew**

If you found this project useful or interesting, consider giving the repository a ⭐ on GitHub!
