# Flipkart Customer Service Satisfaction Analysis

An end-to-end Data Science and Machine Learning project focused on analyzing customer service interactions and identifying factors affecting customer satisfaction.

This repository contains two separate projects:
1. **Exploratory Data Analysis (EDA)**
2. **Machine Learning – Customer Satisfaction Prediction**

## Project Overview

Customer satisfaction plays an important role in improving customer experience and business performance. This project analyzes Flipkart customer support interaction data to understand satisfaction patterns, discover insights, and build a machine learning classification model to identify potentially low-satisfaction interactions.

## Dataset

- **Dataset:** Customer Support Data
- **Total Records:** 85,907
- **Total Columns:** 20
- **Target Variable:** CSAT (Customer Satisfaction Score)

The same dataset is shared by both EDA and Machine Learning projects through the common `Data` folder.

## Project 1: Exploratory Data Analysis (EDA)

### Objectives
- Understand customer support interaction patterns.
- Analyze customer satisfaction scores.
- Identify trends across support channels and issue categories.
- Examine missing values and data quality.
- Discover factors associated with lower customer satisfaction.

### Key Findings
- Approximately 69.4% of interactions received a CSAT score of 5.
- Around 17.5% of interactions received low CSAT scores (1–3).
- Inbound was the most frequently used support channel.
- Returns was the most common issue category.
- Cancellation and Product Queries showed comparatively lower average satisfaction scores.
- Significant missing values were observed in several dataset columns.

### Tools & Libraries
Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook.

## Project 2: Machine Learning – Customer Satisfaction Classification

### Objective
Build a binary classification model to identify customer support interactions that may result in low customer satisfaction.

### Target Variable Creation
- **Low_CSAT = 1:** Original CSAT scores 1, 2, and 3.
- **Satisfied = 0:** Original CSAT scores 4 and 5.

### Machine Learning Workflow
1. Data preprocessing and cleaning
2. Feature engineering
3. Handling categorical and numerical features
4. Model training and comparison
5. Hyperparameter tuning
6. Model evaluation
7. Saving the trained pipeline using Joblib

### Models Evaluated
- Logistic Regression
- SGD Classifier
- Decision Tree Classifier

**Final Selected Model:** Tuned Logistic Regression

### Model Performance

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 48.67% |
| Precision | 18.01% |
| Recall | 71.10% |
| F1-Score | 28.74% |
| ROC-AUC | 0.6109 |
| PR-AUC | 0.1954 |

The model prioritizes identifying potentially low-satisfaction interactions. Its precision is relatively low, so it should be treated as a preliminary screening model rather than a production-ready prediction system.

## Technology Stack

- **Programming Language:** Python
- **Data Analysis:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Model Serialization:** Joblib
- **Development Environment:** Jupyter Notebook, Anaconda
- **Version Control:** Git and GitHub

## Repository Structure

```text
Flipkart-Customer-Service-Satisfaction-Analysis/
│
├── Data/
│   └── Customer_support_data.csv
│
├── EDA_Project/
│   ├── Flipkart_Customer_Service_(EDA).ipynb
│   ├── PPT_Presentation_EDA_Project/
│   ├── requirements.txt
│   └── environment.yml
│
├── ML_Project/
│   ├── model/
│   │   └── flipkart_customer_satisfaction_model_final.joblib
│   ├── Flipkart_Customer_Service_Satisfaction_ML.ipynb
│   ├── PPT_Presentation_ML_Project/
│   ├── requirements.txt
│   └── environment.yml
│
├── .gitignore
└── README.md
```

## Installation & Setup

### Prerequisites
- Python 3.12
- Anaconda or Miniconda
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Jatinkumar-07/Flipkart-Customer-Service-Satisfaction-Analysis.git
```

```bash
cd Flipkart-Customer-Service-Satisfaction-Analysis
```

### 2. Setup EDA Environment

```bash
cd EDA_Project
conda env create -f environment.yml
conda activate flipkart-eda
jupyter notebook
```

### 3. Setup ML Environment

Open a separate Anaconda Prompt:

```bash
cd path\to\Flipkart-Customer-Service-Satisfaction-Analysis\ML_Project
conda env create -f environment.yml
conda activate flipkart-ml
jupyter notebook
```

**Note:** Both projects use the shared dataset stored in the `Data` folder. Make sure the notebook dataset path points to `../Data/Customer_support_data.csv`.

## Future Improvements

- Improve model precision and overall classification performance.
- Explore advanced classification algorithms.
- Perform additional feature engineering.
- Apply explainable AI techniques to understand model predictions.
- Develop an interactive dashboard for customer satisfaction insights.

## Author

**Jatin Kumar**

B.Tech – Information Technology

GitHub: [Jatinkumar-07](https://github.com/Jatinkumar-07)

---

If you find this project useful, feel free to explore the notebooks and presentations in the repository.

**Thank You!**
