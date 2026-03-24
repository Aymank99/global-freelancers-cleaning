# 🌍 Global Freelancers — Data Cleaning & ML Imputation

> A complete data cleaning and preprocessing project on a real-world-style freelancer dataset,
> showcasing pandas pipelines, regex-based standardization, and machine learning imputation.

---

## 📌 Project Overview

This project cleans and preprocesses the **Global Freelancers** dataset — 1,000 freelancer profiles
spanning 21 countries and 10 primary skills. The raw data contains inconsistencies, mixed formats,
and missing values across several columns.

The goal is to produce a clean, analysis-ready CSV using a reproducible Python pipeline that
combines classical imputation strategies with machine learning models.

---

## 📁 Dataset

| Property | Value |
|----------|-------|
| File | `global_freelancers_raw.csv` |
| Rows | 1,000 |
| Columns | 12 |
| Countries | 21 |
| Skills | 10 (DevOps, Web Dev, AI, ML, Blockchain, etc.) |

### Columns

| Column | Type | Description |
|--------|------|-------------|
| `freelancer_ID` | string | Unique identifier |
| `name` | string | Full name (with noise) |
| `gender` | string | Gender (inconsistent formats) |
| `age` | int | Age in years |
| `country` | string | Country of residence |
| `language` | string | Primary spoken language |
| `primary_skill` | string | Main technical skill |
| `years_of_experience` | int | Years in the field |
| `hourly_rate (USD)` | float | Hourly billing rate |
| `rating` | float | Client rating (0–5) |
| `is_active` | string | Active status (yes/no) |
| `client_satisfaction_percentage` | float | Client satisfaction score |

---

## 🧹 Cleaning Steps

### Text & Format Standardization
- **Name**: removed prefixes (`Mr.`, `Mrs.`, `Ms.`, `Dr.`) and truncated to two words
- **Gender**: normalized all variants (`male`, `MALE`, `M`, `f`, `Female`, etc.) to `m` / `f`
- **is_active**: mapped all representations (`1`, `0`, `True`, `False`, `Y`, `N`) to `yes` / `no`
- **hourly_rate**: stripped currency symbols and text (`$`, `USD `) using regex `[^\d.]`
- **client_satisfaction**: removed `%` signs and renamed to `client_satisfaction_percentage`
- **primary_skill**: renamed `AI` → `Artificial Intelligence` for clarity

### Type Conversion
- `age` and `years_of_experience`: converted to pandas nullable integer `Int64`

### Deduplication
- Dropped any exact duplicate rows

---

## 🤖 Machine Learning Imputation

| Column | Missing | Strategy | Algorithm |
|--------|---------|----------|-----------|
| `age` | 30 | Mean fill | — |
| `years_of_experience` | 51 | ML prediction | **Linear Regression** (feature: `age`) |
| `rating` | 101 | Mean fill (1 decimal) | — |
| `hourly_rate (USD)` | 94 | ML prediction | **Linear Regression** (features: skill, experience, rating, country) |
| `is_active` | 89 | Mode fill | — |
| `client_satisfaction_percentage` | 176 | ML prediction | **Random Forest Regressor** (features: rating, rate, experience) |

> **Why ML imputation?**  
> Classical mean/median fills ignore relationships between columns.  
> Using a model trained on existing data preserves the natural correlations in the dataset
> — a technique used in real production data pipelines.

---

## 📊 Key Findings

- **Age ↔ Experience correlation: r = 0.62** — the strongest relationship in the dataset,
  used as the basis for Linear Regression imputation of `years_of_experience`
- **Other correlations are weak (< 0.10)** — typical for freelancer data where
  geography and skill type don't linearly predict hourly rate
- **No logical inconsistencies** — no freelancer has more years of experience than their age
- **No significant outliers** — freelancers with 35+ years of experience are plausible senior profiles (ages 53–60)

---

## 🗂️ Project Structure

```
global-freelancers-cleaning/
│
├── freelancers_cleaning.ipynb     ← Main Jupyter notebook (with markdown)
├── global_freelancers_raw.csv     ← Raw input dataset
├── global_freelancers_cleaned.csv ← Cleaned output dataset
└── README.md                      ← This file
```

---

## 🛠️ Technologies Used

| Tool | Purpose |
|------|---------|
| Python 3.12 | Core language |
| pandas | Data manipulation |
| scikit-learn | Label encoding, Linear Regression, Random Forest |
| seaborn / matplotlib | Heatmap and boxplot visualization |
| regex | Text cleaning |

---

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/global-freelancers-cleaning.git
   cd global-freelancers-cleaning
   ```

2. Install dependencies:
   ```bash
   pip install pandas scikit-learn seaborn matplotlib jupyter
   ```

3. Launch the notebook:
   ```bash
   jupyter notebook freelancers_cleaning.ipynb
   ```

4. Update the file path in cell 1 to point to your local copy of `global_freelancers_raw.csv`.

---

## 👤 Author

**Ayman** — AI student at OFPPT | BSc Mathematics & Computer Science

---

## 📄 License

This project is for educational purposes. The dataset is synthetic/fictional.
