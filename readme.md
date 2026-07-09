# Instructor Effectiveness Modeling
![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)

![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)

![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-F7931E?logo=scikitlearn)

![License](https://img.shields.io/badge/License-MIT-green)

An end-to-end **Machine Learning** project that estimates instructor effectiveness for an EdTech platform using learner outcomes, engagement metrics, and learner feedback.

The project demonstrates a complete data science workflow, including:

- Exploratory Data Analysis (EDA)
- Feature Engineering
- Instructor-Level Aggregation
- Machine Learning Classification
- Model Evaluation
- Business Interpretation

The primary objective is to build a predictive model that classifies instructors into **Low**, **Medium**, and **High** effectiveness tiers while providing actionable insights for educational decision-making.

---

# Project Overview

Online learning platforms generate large amounts of learner performance, engagement, and feedback data. However, measuring instructor effectiveness remains a challenging task because no single metric can accurately capture teaching quality.

This project develops a custom **Instructor Effectiveness Score (IES)** by combining learner outcomes, engagement metrics, and learner feedback. Batch-level observations are aggregated to instructor-level summaries before training machine learning models to predict instructor effectiveness.

Rather than focusing solely on model accuracy, the project emphasizes structured reasoning, feature engineering, model interpretation, and business insights that can support data-driven decision-making in educational environments.

---

# Problem Statement

The dataset contains batch-level information from an EdTech platform where instructors teach multiple batches across different courses.

Since instructor effectiveness is not explicitly available, the project aims to:

- Define an Instructor Effectiveness Score (IES).
- Aggregate batch-level information into instructor-level features.
- Build a machine learning model to predict instructor effectiveness tiers.
- Evaluate multiple models and compare their performance.
- Interpret the results and provide actionable business insights.

---

# Dataset

The dataset consists of:

| Attribute | Value |
|-----------|-------|
| Total Course Batches | **2000** |
| Unique Instructors | **120** |
| Unique Courses | **25** |

The available features are grouped into three categories.

## Learner Outcome Metrics

- Completion Rate
- Dropout Rate
- Average Score Improvement
- Average Quiz Score

## Engagement Metrics

- Average Watch Time
- Assignment Submission Rate
- Forum Activity Rate

## Feedback Metrics

- Average Feedback Score
- Feedback Response Rate

---

# Project Workflow

```text
Raw Batch Data
        │
        ▼
Exploratory Data Analysis
        │
        ▼
Feature Normalization
        │
        ▼
Instructor-Level Aggregation
        │
        ▼
Instructor Effectiveness Score (IES)
        │
        ▼
Low / Medium / High Labels
        │
        ▼
Machine Learning Models
        │
        ▼
Model Evaluation
        │
        ▼
Business Insights
```

---

# Repository Structure

```text
Instructor-Effectiveness-Modeling/
│
├── notebook/
│   └── IES_ml.ipynb
│
├── dataset/
│   └── instructor_effectiveness_dataset.csv
│
├── images/
│   ├── correlation_heatmap.png
│   ├── confusion_matrix.png
│   ├── feature_importance.png
│   └── batch_distribution.png
│
├── README.md
├── requirements.txt
└── LICENSE
```

---

# Methodology

The project follows a structured data science pipeline:

- Data Loading
- Exploratory Data Analysis (EDA)
- Missing Value & Duplicate Analysis
- Correlation Analysis
- Feature Normalization
- Instructor-Level Aggregation
- Instructor Effectiveness Score (IES) Calculation
- Quantile-Based Tier Generation
- Machine Learning Model Training
- Model Evaluation
- Feature Importance Analysis
- Business Recommendations

---

# Machine Learning Models

Two supervised learning models were trained and compared.

| Model | Purpose |
|---------|----------|
| Decision Tree Classifier | Baseline Model |
| Random Forest Classifier | Final Model |

The Random Forest classifier was selected because it demonstrated better generalization performance while maintaining the same test accuracy as the Decision Tree.

---

# Model Performance

| Model | Test Accuracy | Cross Validation Accuracy |
|---------|--------------:|--------------------------:|
| Decision Tree | **91.67%** | **88.33%** |
| Random Forest | **91.67%** | **94.17%** |

### Model Selection

Although both models achieved identical test accuracy, the **Random Forest** classifier demonstrated better generalization during cross-validation, making it the preferred model for this project.

---

# Feature Importance

The Random Forest model identified the following features as the strongest predictors of instructor effectiveness:

| Rank | Feature |
|------|----------|
| 1 | Completion Rate |
| 2 | Adjusted Dropout Rate |
| 3 | Feedback Response Rate |
| 4 | Average Score Improvement |
| 5 | Average Quiz Score |

The results indicate that learner retention and academic outcomes contribute more strongly to instructor effectiveness than engagement metrics alone.

> **Note:** Feature importance indicates association rather than causation. Highly important features contribute significantly to the model's predictions but do not necessarily cause higher instructor effectiveness.

---

# Key Findings

- The dataset was clean, containing **no missing values** or **duplicate records**.
- Every instructor had multiple batches, enabling reliable instructor-level aggregation.
- Completion Rate showed the highest influence on instructor effectiveness.
- Adjusted Dropout Rate was the second most important predictor.
- Feedback Response Rate contributed more than Feedback Score.
- Random Forest achieved the best overall generalization performance.
- Engagement metrics contributed moderately but were less influential than learner outcomes.

---

# Project Visualizations

The following visualizations summarize the key findings from the exploratory data analysis, model evaluation, and feature interpretation.

## 1 Correlation Heatmap

Understanding the relationships between learner outcome, engagement, and feedback metrics.

<p align="center">
  <img src="images/correlation_heatmap.png" alt="Correlation Heatmap" width="750"/>
</p>

---

## 2 Distribution of Batches per Instructor

Distribution of the number of batches taught by each instructor before aggregation.

<p align="center">
  <img src="images/batch_distribution.png" alt="Batch Distribution" width="700"/>
</p>

---

## 3 Distribution of Numerical Features

Visualization of the distributions of learner outcome, engagement, and feedback metrics.

<p align="center">
  <img src="images/distribution.png" alt="Feature Distribution" width="800"/>
</p>

---

## 4 Confusion Matrix

Performance of the final Random Forest classifier on the test dataset.

<p align="center">
  <img src="images/confusion_matrix.png" alt="Confusion Matrix" width="650"/>
</p>

---

## 5 Feature Importance

The most influential features used by the Random Forest model to predict instructor effectiveness.

<p align="center">
  <img src="images/feature_importance.png" alt="Feature Importance" width="700"/>
</p>

---

#  Business Impact

The proposed framework can support EdTech organizations by:

- Identifying high-performing instructors.
- Detecting instructors who may require mentoring or additional training.
- Monitoring learner retention.
- Improving instructional quality through data-driven insights.
- Supporting instructor development programs.
- Assisting academic decision-making using objective analytics.

> This model is intended to support decision-making and should not replace human evaluation.

---

#  Limitations

Although the model performs well on the available dataset, several limitations should be considered.

- The Instructor Effectiveness Score (IES) was manually designed using the available features.
- The effectiveness tiers were derived from the same variables used as model inputs, meaning the model learns to approximate the defined scoring system rather than an independently observed target.
- Important contextual variables such as course difficulty, instructor experience, learner demographics, and class size were unavailable.
- Feature importance reflects statistical relationships rather than causal effects.

Future versions of the model could incorporate additional contextual information to improve robustness and fairness.

---

# Future Improvements

Potential extensions include:

- Incorporating instructor teaching experience.
- Including course difficulty levels.
- Using learner demographic information.
- Predicting continuous effectiveness scores.
- Hyperparameter optimization.
- Explainability using SHAP values.
- Deploying the model using Streamlit or Flask.
- Building an interactive instructor analytics dashboard.

---

# Installation

Clone the repository:

```bash
git clone https://github.com/soumallyasarkar/Instructor-Effectiveness-Modeling.git
```

Navigate to the project directory:

```bash
cd Instructor-Effectiveness-Modeling
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

---

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

# License

This project is licensed under the **MIT License**.

---

# Google Collab Link

- notebook: https://drive.google.com/file/d/1tTPR7ZobEOKNlE5kq5wMg991XIaeffpr/view?usp=sharing

---

#  Author

## **Soumallya Sarkar**

- Email: soumallyasarkar9@gmail.com
- LinkedIn: https://www.linkedin.com/in/soumallya-sarkar-29aa8626b/
- GitHub: https://github.com/soumallyasarkar

If you found this project useful, consider giving it a ⭐ on GitHub!