# Credit Card Customer Churn Analysis (`Individual_project_churn.ipynb`)

## Overview
This Jupyter/Colab notebook (`Individual_project_churn.ipynb`) explores customer churn using the `BankChurners.csv` dataset (**10,127 records**, **23 initial columns**). It covers initial data inspection, preprocessing and handling of `'Unknown'` categorical values, and early exploratory data analysis (EDA) focused on churn (`Attrition_Flag`) distribution.

> **Note:** This README reflects the sections visible in the notebook content provided so far (up through the start of Section 4: Exploratory Data Analysis). If your full notebook includes additional EDA plots, feature engineering, class balancing (`SMOTE`), or model training/evaluation (`LogisticRegression`, `RandomForestClassifier`, `XGBClassifier`), expand the relevant sections below once finalised.

---

## Repository & File Structure
* `Individual_project_churn.ipynb` — Main analysis notebook containing:
  * **Introduction**
  * **1. Imports**
  * **2. Data Description**
  * **3. Data Cleaning / Data Preprocessing**
  * **4. Exploratory Data Analysis**

---

## Dataset & Preprocessing Summary
* **Source File:** `BankChurners.csv` (loaded from Google Drive path `/content/drive/MyDrive/BankChurners.csv` in the notebook).
* **Initial Shape:** `10,127` rows × `23` columns, with `0` standard null values reported by `.info()` / `.isnull().sum()`.
* **Dropped Columns:** Removes `CLIENTNUM` and the two `Naive_Bayes_Classifier_...` columns, leaving **20 working columns** (`6` categorical `object` columns and `14` numerical columns).
* **Handling `'Unknown'` Values:** Inspects `'Unknown'` entries in categorical columns (`Education_Level`: `1,519`, `Marital_Status`: `749`, `Income_Category`: `1,112`) and imputes them using the column mode.
* **Duplicates:** Checks for duplicate rows (`0` duplicates found in the inspected run).

---

## Exploratory Data Analysis (In Progress)
* **Churn Proportion (`Attrition_Flag`):** Visualises `Existing Customer` vs. `Attrited Customer` shares and highlights class imbalance in the target variable.
* **Further Visualisations:** Additional multi-panel figures begin in Section 4 (`1500x1800` multi-axis layout).

---

## Requirements & Setup
Typical Python libraries imported in the notebook include:
* **Data & Visualisation:** `pandas`, `numpy`, `matplotlib`, `seaborn`
* **Preprocessing & Imbalance:** `scikit-learn` (`train_test_split`, `StandardScaler`, `OneHotEncoder`, `ColumnTransformer`), `imbalanced-learn` (`SMOTE`)
* **Modelling & Metrics:** `scikit-learn` (`LogisticRegression`, `RandomForestClassifier`), `xgboost` (`XGBClassifier`), and standard classification/ROC-AUC evaluation metrics

### Running the Notebook
1. Open `Individual_project_churn.ipynb` in **Google Colab** (or a local Jupyter/VS Code environment).
2. Place `BankChurners.csv` in your working directory or Google Drive (`/content/drive/MyDrive/BankChurners.csv`), updating the file path if running locally.
3. Run cells sequentially from top to bottom. *(Tip: Verify cell order in Section 3 so that `'Unknown'` replacement and `dropna()` do not inadvertently alter already-imputed values.)*
