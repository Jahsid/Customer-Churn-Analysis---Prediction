# Customer Churn Analysis & Prediction
This project analyzes telecom customer churn using Excel, SQL, Python, and Power BI.
It includes data cleaning, exploratory analysis, dashboard visualization, and machine learning prediction.

Tools: Excel | Python (Pandas, Scikit-learn) | SQL | Power BI
Dataset: Telco Customer Churn (IBM Sample)
---

## 🧩 Project Folder Name:

**`Customer_Churn_Analysis_and_Prediction/`**

---

## 📁 Folder Structure Overview

```
Customer_Churn_Analysis_and_Prediction/
│
├── 📄 README.md
├── 📁 data/
│   ├── raw/
│   │   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
│   ├── cleaned/
│   │   └── churn_cleaned.csv
│   └── processed/
│       └── churn_model_input.csv
│
├── 📁 notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_data_visualization.ipynb
│   ├── 04_model_training.ipynb
│   └── 05_model_evaluation.ipynb
│
├── 📁 scripts/
│   ├── data_cleaning.py
│   ├── churn_model.py
│   └── utils.py
│
├── 📁 dashboards/
│   ├── powerbi/
│   │   └── churn_dashboard.pbix
│   └── tableau/
│       └── churn_dashboard.twbx
│
├── 📁 reports/
│   ├── churn_analysis_summary.xlsx
│   ├── churn_insights_presentation.pptx
│   └── churn_findings.pdf
│
├── 📁 sql/
│   ├── create_tables.sql
│   ├── load_data.sql
│   └── churn_queries.sql
│
├── 📁 excel_exploration/
│   └── Telco_Churn_Exploration.xlsx
│
└── 📁 models/
    ├── churn_model.pkl
    └── scaler.pkl
```

---

## 📘 Explanation of Each Folder

### 🗂️ **1. `/data/`**

* **`raw/`** → Original dataset (from Kaggle). *Never modify this file.*
* **`cleaned/`** → Data after removing missing values, fixing types, encoding categories.
* **`processed/`** → Final version used for ML model input (train/test split).

---

### 📒 **2. `/notebooks/`**

Each Jupyter notebook focuses on **one logical step**:

* `01_data_exploration.ipynb` → EDA, describe(), visual check.
* `02_data_cleaning.ipynb` → Handle NaNs, convert types.
* `03_data_visualization.ipynb` → Charts, correlations.
* `04_model_training.ipynb` → Logistic regression, Random Forest.
* `05_model_evaluation.ipynb` → Confusion matrix, ROC curve, metrics.

💡 *Tip:* Prefix notebooks with numbers to keep them ordered.

---

### ⚙️ **3. `/scripts/`**

Contains reusable Python code (once your notebooks are stable):

* `data_cleaning.py` → Cleaning functions.
* `churn_model.py` → Training + saving model.
* `utils.py` → Helper functions (e.g., load data, split sets).

---

### 📊 **4. `/dashboards/`**

Store BI dashboards:

* **Power BI:** `.pbix` file (connects to cleaned dataset)
* **Tableau:** `.twbx` file

💡 Each dashboard shows KPIs like:

* Churn Rate by Contract Type
* Avg Monthly Charge by Internet Service
* Churn by Tenure Range

---

### 🧮 **5. `/sql/`**

All your SQL work:

* `create_tables.sql` → Table schema
* `load_data.sql` → Insert cleaned data
* `churn_queries.sql` → Practice queries (aggregations, joins, window functions)

---

### 📈 **6. `/excel_exploration/`**

Keep your Step 1 Excel analysis here:

* Pivot tables
* Charts (contract vs churn, monthly charges, etc.)
* Basic summary sheet

---

### 🧾 **7. `/reports/`**

For presentation and storytelling:

* Excel summary
* PowerPoint presentation (for interview/demo)
* Final PDF report with findings

---

### 🤖 **8. `/models/`**

Stores trained ML models & preprocessing objects:

* `churn_model.pkl` → Serialized model
* `scaler.pkl` → StandardScaler used during preprocessing

---

## 🧰 Optional: Folder for Automation (if you grow it later)

```
automation/
 ├── data_refresh.py
 ├── dashboard_updater.py
```

(Useful if you learn Airflow or want to schedule ETL pipelines)

---
