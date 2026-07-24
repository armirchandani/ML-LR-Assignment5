# 🏡 Airbnb Superhost Prediction using Logistic Regression

This machine learning project predicts whether an Airbnb host is a **Superhost** using a Logistic Regression classifier. The project follows the complete machine learning lifecycle, including data preparation, model training, hyperparameter tuning, evaluation, feature selection, and model persistence.

The model is trained on a preprocessed Airbnb listings dataset and demonstrates how model selection can improve predictive performance through cross-validation and hyperparameter optimization. :contentReference[oaicite:0]{index=0}

---

## 📑 Table of Contents

- Overview
- Features
- Machine Learning Workflow
- Results
- Tech Stack
- Installation
- Usage
- Project Structure
- Future Improvements
- Contributors

---

# 📖 Overview

The objective of this project is to predict whether an Airbnb host qualifies as a **Superhost**, a binary classification problem.

The notebook covers the full evaluation and deployment stage of the ML lifecycle by:

- Building a Logistic Regression classifier
- Splitting data into training and testing sets
- Performing GridSearchCV for hyperparameter tuning
- Comparing default and optimized models
- Evaluating model performance using multiple metrics
- Selecting important features
- Saving the trained model for future use :contentReference[oaicite:1]{index=1}

---

# ✨ Features

- Binary classification with Logistic Regression
- Train/test data split
- Hyperparameter tuning using GridSearchCV
- Confusion matrix evaluation
- Precision-Recall Curve
- ROC Curve and AUC Score
- Feature selection
- Model serialization for deployment

---

# 🤖 Machine Learning Workflow

1. Load the preprocessed Airbnb dataset.
2. Define the label (`host_is_superhost`) and features.
3. Split the data into training and testing sets.
4. Train a baseline Logistic Regression model.
5. Evaluate the baseline model.
6. Perform GridSearchCV to find the optimal regularization parameter (**C**).
7. Train the optimized Logistic Regression model.
8. Compare both models using:
   - Confusion Matrix
   - Precision-Recall Curve
   - ROC Curve
   - AUC Score
9. Perform feature selection.
10. Save the trained model for future use. :contentReference[oaicite:2]{index=2}

---

# 📊 Results

The optimized Logistic Regression model achieved better performance than the default model after tuning the regularization parameter.

Project highlights include:

- Hyperparameter optimization with **GridSearchCV**
- Best regularization parameter: **C = 100**
- Binary classification of Airbnb Superhosts
- Performance comparison using Precision-Recall and ROC curves
- Model persistence for future deployment :contentReference[oaicite:3]{index=3}

---

# 🛠 Tech Stack

### Programming Language

- Python

### Libraries

- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

### Machine Learning

- Logistic Regression
- GridSearchCV
- Precision-Recall Curve
- ROC Curve
- Confusion Matrix

### Development Environment

- Jupyter Notebook

---

# ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/armirchandani/Airbnb-Superhost-Prediction.git
```

Install dependencies:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

Run the notebook:

```bash
jupyter notebook
```

---

# 🚀 Usage

Run the notebook from start to finish to:

- Load the Airbnb dataset
- Train the baseline Logistic Regression model
- Tune hyperparameters using GridSearchCV
- Evaluate model performance
- Visualize Precision-Recall and ROC curves
- Save the trained model for deployment

---

# 📂 Project Structure

```
Airbnb-Superhost-Prediction/
│
├── Assignment5_LogisticRegression.ipynb
├── data_LR/
│   └── airbnbData_train.csv
├── README.md
└── requirements.txt
```

---

# 🔮 Future Improvements

- Compare Logistic Regression with Random Forest and XGBoost
- Perform automated feature engineering
- Optimize classification thresholds
- Deploy the trained model using Streamlit or Flask
- Build an interactive dashboard for predictions

---

# 👩‍💻 Contributors

**Aastha Mirchandani**

Business Analytics Student | University of San Francisco

Interested in Machine Learning, Data Analytics, Artificial Intelligence, Financial Technology, and Cybersecurity.

---

⭐ If you found this project helpful, consider giving the repository a star!
