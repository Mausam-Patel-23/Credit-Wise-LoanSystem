# Credit Wise Loan System 💳

## 📌 Project Overview
The Credit Wise Loan System is a machine learning project focused on predicting loan approval using classification algorithms. The project involves data preprocessing, feature engineering, model training, and performance evaluation to identify the best-performing model.

## 🛠️ Technologies & Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## ⚙️ Project Workflow

### 1. Data Preprocessing
- Applied Label Encoding and One-Hot Encoding.
- Performed feature scaling.
- Prepared data for machine learning models.

### 2. Initial Model Building
Implemented three classification algorithms:
- Logistic Regression
- K-Nearest Neighbors (KNN)
- Naive Bayes

### 3. Feature Engineering
- Performed feature engineering to improve model performance.
- Retrained all three classification models.
- Compared their performance after feature engineering.

## 📊 Model Evaluation (After Feature Engineering)

| Evaluation Metric | Logistic Regression | KNN | Naive Bayes |
|---|---:|---:|---:|
| Precision | 0.8182 | 0.6000 | 0.7895 |
| Recall | 0.7377 | 0.4918 | 0.7377 |
| Accuracy | 0.8700 | 0.7450 | 0.8600 |
| F1 Score | 0.7759 | 0.5405 | 0.7627 |

### Confusion Matrices

**Logistic Regression**
```text
[[129, 10],
 [16, 45]]
```

**KNN Classifier**
```text
[[119, 20],
 [31, 30]]
```

**Naive Bayes**
```text
[[127, 12],
 [16, 45]]
```

## 🏆 Best Performing Model

**Logistic Regression**

- Precision: 81.82%
- Recall: 73.77%
- Accuracy: 87%
- F1 Score: 77.59%

Logistic Regression achieved the highest precision and accuracy among the three evaluated models, making it the best-performing model for this project based on the selected evaluation metrics.

## 🎯 Key Learnings
- Data preprocessing and categorical encoding.
- Feature scaling and feature engineering.
- Implementation of classification algorithms.
- Model evaluation and performance comparison.
- Understanding classification evaluation metrics.

## 👩‍💻 Author
Mausam Patel