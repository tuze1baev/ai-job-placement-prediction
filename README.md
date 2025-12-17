# 💼📊 Data Science Job Market Analysis & Salary Prediction

> 🎯 **Machine Learning–based salary prediction project**  
> Full data science pipeline from raw data to interpretable models

---

## 🚀 Project Overview

This project explores the **Data Science job market** and builds machine learning models to **predict salaries** based on professional and company-related factors.

🔍 The goal is to:
- Understand what drives salary differences
- Compare multiple ML models
- Interpret model decisions using feature importance

The project demonstrates a **complete end-to-end data science workflow** suitable for academic defense or portfolio presentation.

---

## 📂 Dataset Information

| Item | Description |
|----|----|
| 📌 Source | Data Science Salaries Dataset (2020–2024) |
| 📊 Records | 9,000+ |
| 🧩 Features | 10+ |
| 🎯 Target | `salary_in_usd` |

### Key Variables
- `experience_level`
- `employment_type`
- `job_title`
- `company_size`
- `company_location`
- `remote_ratio`
- `work_year`

---

## 🛠 Technologies & Tools

- 🐍 **Python**
- 📦 Pandas, NumPy
- 📊 Matplotlib, Seaborn
- 🤖 Scikit-learn
- 📓 Jupyter Notebook

---

## 🔄 Project Workflow

### 🧹 1. Data Cleaning
- Missing value checks
- Duplicate removal
- Data type correction
- Category normalization

---

### 📊 2. Exploratory Data Analysis (EDA)
- Salary distribution analysis
- Salary comparison by:
  - Experience level
  - Company size
  - Remote work ratio
- Correlation analysis

📈 All plots are saved automatically to:

>**images/visualizations/**


---

### 🧠 3. Feature Engineering
- One-hot encoding for categorical variables
- Feature scaling
- Train/Test split (80% / 20%)

Processed datasets are saved in:

>**data/processed/**


---

### 🤖 4. Machine Learning Models

The following regression models were trained:

| Model | Description |
|----|----|
| Linear Regression | Baseline model |
| Random Forest Regressor | Tree-based ensemble |
| Gradient Boosting Regressor | Boosted trees |

---

### 📏 5. Model Evaluation

Models were evaluated using:

- RMSE — Root Mean Squared Error
- MAE — Mean Absolute Error
- R² — Explained Variance

✅ **Tree-based models outperform Linear Regression**, indicating non-linear relationships in salary prediction.

---

## 🔍 Model Interpretation

- Feature importance analysis shows that the most influential factors are:
  - 🎓 Experience level
  - 🌍 Company location
  - 🏢 Company size
  - 🏠 Remote work availability

📊 Feature importance plots are saved automatically.

---

## 📁 Project Structure

```text
ai-job-placement-prediction/
├── data/
│   ├── raw/                  # Original dataset
│   └── processed/            # Cleaned & engineered data
│
├── notebooks/
│   └── EDA_and_Modeling.ipynb
│
├── images/
│   └── visualizations/       # Saved plots
│
├── src/
│   └── train.py              # Model training script
│
├── .gitignore
├── requirements.txt
└── README.md
```

---

## ▶️ How to Run the Project


### 1️⃣ Clone the repository
```bash
git clone <repository-url>
cd ai-job-placement-prediction
```

### 2️⃣ Install dependencies
```bash
pip install -r requirements.txt
```
### 3️⃣ Launch Jupyter Notebook
```bash
jupyter notebook
```
### 4️⃣ Open notebook
```bash
notebooks/EDA_and_Modeling.ipynb
```
## 👤 Author
# **Suiindik Tuzelbayev**