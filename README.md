# Credit Card Customer Churn Prediction & Analysis

## Project Overview
This repository contains the code, visualisations, and written report for a credit card customer churn prediction project developed for the **Advanced Programming and Data Visualisation (24LLP132)** module (MSc Artificial Intelligence and Data Analytics, Loughborough University).

Using customer demographic, product holding, and transactional behaviour data (`BankChurners.csv`), the notebook (`Individual_project_churn.ipynb`) builds an end-to-end exploratory data analysis (EDA) and machine learning classification pipeline to identify customers at high risk of attrition and support proactive retention strategies[cite: 4].

* **Notebook:** `Individual_project_churn.ipynb` (also hosted on [Google Colab](https://colab.research.google.com/drive/1GZ6-5JOllfJrcK2OHNsNgMc_jJLrrzom?usp=sharing))[cite: 4]
* **Project Report:** [Written Report (`data_visuals_2.docx`)](data_visuals_2.docx)[cite: 4]
* **Dataset Source:** [Kaggle — Credit Card Customers (`BankChurners.csv`)](https://www.kaggle.com/datasets/sakshigoyal7/credit-card-customers/data)[cite: 4]

---

## Repository Structure
* `Individual_project_churn.ipynb` — Main Jupyter/Colab notebook covering data preprocessing, visual EDA, feature encoding/scaling, SMOTE class balancing, model training, evaluation, and feature importance analysis[cite: 4].
* `data_visuals_2.docx` — Accompanying module report detailing the business case, preprocessing decisions, EDA findings, model comparison, conclusion, and business recommendations[cite: 4].
* `README.md` — Project documentation, methodology summary, and model performance results[cite: 4].

---

## Dataset & Preprocessing
* **Dataset Size:** `10,127` customer records across `23` initial columns covering demographic, product, and 12-month transactional attributes
* **Target Variable (`Attrition_Flag`):** Binary classification target (`Existing Customer` vs. `Attrited Customer`) exhibiting significant class imbalance (**83.9%** existing vs. **16.1%** attrited)
* **Feature Pruning:** Dropped `CLIENTNUM` and the two pre-computed `Naive_Bayes_Classifier_...` columns, leaving **20 working features** (`6` categorical and `14` numerical)
* **Missing / `'Unknown'` Values & Integrity:** Checked for duplicates (`0` found) and handled `'Unknown'` entries across `Education_Level` (`1,519`), `Marital_Status` (`749`), and `Income_Category` (`1,112`)
* **Feature Transformation & Resampling:**
  * Numerical features scaled using `StandardScaler`
  * Categorical features encoded using `OneHotEncoder`
  * Training set balanced using **SMOTE (Synthetic Minority Over-sampling Technique)** to prevent majority-class bias[cite: 4]

---

## Exploratory Data Analysis & Key Findings
* **Transactional Engagement is the Primary Driver:** Churned customers exhibit substantially lower total transaction counts (`Total_Trans_Ct`, correlation `-0.37`), lower total transaction amounts (`Total_Trans_Amt`, `-0.17`), lower Q4-to-Q1 transaction count changes (`Total_Ct_Chng_Q4_Q1`, `-0.29`), and lower revolving balances (`Total_Revolving_Bal`, `-0.26`)
* **Inactivity & Service Contacts:** Higher months of inactivity (`Months_Inactive_12_mon`, `+0.15`, peaking at 2–3 months) and more frequent customer service contacts (`Contacts_Count_12_mon`, `+0.20`) correlate positively with churn
* **Product Holdings & Demographics:** Churned customers tend to hold fewer bank products (`Total_Relationship_Count`, `-0.15`), while demographic variables alone have comparatively weaker linear correlations with attrition[cite: 4]

---

## Model Performance Comparison
Three classification models were trained and evaluated on a held-out test set (`2,026` samples: `1,701` existing, `325` attrited)[cite: 4]:

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Logistic Regression** (Baseline) | 0.8593 | 0.5413 | 0.8062 | 0.6477 | 0.9205 |
| **Random Forest** | 0.9531 | 0.8783 | 0.8215 | 0.8490 | 0.9832 |
| **XGBoost** | **0.9645** | **0.8991** | **0.8769** | **0.8879** | **0.9900** |

* **Best Performing Model:** **XGBoost** achieved the highest performance across every metric (**96.45% accuracy**, **0.8879 F1-score**, and **0.9900 ROC-AUC**), outperforming both Random Forest and the linear Logistic Regression baseline and confirming strong non-linear relationships among churn drivers
* **Top Predictive Features (XGBoost Feature Importance):** `Total_Trans_Ct`, `Total_Relationship_Count`, `Total_Revolving_Bal`, `Total_Trans_Amt`, and `Months_Inactive_12_mon`[cite: 4]

---

## Practical Business Recommendations
1. **Deploy a Transaction-Based Early Warning System:** Monitor rolling drops in `Total_Trans_Ct` and `Total_Trans_Amt` to automatically flag at-risk accounts before full disengagement occurs
2. **Targeted Re-Engagement & Retention Offers:** Trigger personalised incentives, cashback promotions, or fee waivers for customers showing 2–3 months of inactivity or elevated customer service contact counts
3. **Cross-Product Bundling:** Encourage single-product cardholders (`Total_Relationship_Count`) to adopt additional banking products, as multi-product relationships demonstrate significantly stronger retention[cite: 4]

---

## Tech Stack & Setup
* **Language:** Python 3
* **Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `imbalanced-learn` (`SMOTE`), `xgboost`[cite: 4]

### Running Locally or in Google Colab
1. Clone the repository:
   ```bash
   git clone [https://github.com/paultaiwoo-data/data_visualisation_and_advanced_programming.git](https://github.com/paultaiwoo-data/data_visualisation_and_advanced_programming.git)
   cd data_visualisation_and_advanced_programming
