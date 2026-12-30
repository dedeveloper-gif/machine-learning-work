# Technical Report — Student Academic Performance Prediction System

RUGWIRO HIRWA ALDO AMI TRESOR
L5SODA
 Machine Learning (L5 SOD Vacation Innovation Challenge)
**Repository:**  https://github.com/dedeveloper-gif/machine-learning-work.git

---

## 1. Introduction

This project builds a machine learning classification model that predicts whether a student will Pass or Fail based on academic history and attendance. Early prediction helps schools identify students who need extra support before final examinations. The model is built with Python, Pandas and Scikit-learn in Google Colab.

---

## 2. Problem Statement

In many schools, teachers only discover which students are at risk of failing when it is too late to help. A simple model that uses known data (attendance, study time, previous scores, completed assignments) can flag at-risk students early, giving teachers time to intervene.

---

## 3. Dataset

- **Source:** Created by me (synthetic dataset) — allowed by Section 3.3 of the assignment.
- **Size:** 150 student records.
- **File:** `data/students.csv` (clean reference) and `data/students_raw.csv` (with intentional issues used for preprocessing).
- **Columns:** see `docs/DATA_DICTIONARY.md`.
- **Target:** `result` (Pass / Fail).
- **No real student names, marks or personal records were used.**

---

## 4. Data Preprocessing

We found and fixed several problems in the raw data:

| Issue | Found | Action taken |
|---|---|---|
| Missing values | 3 in `attendance_rate` | Filled with the column median (robust to outliers) |
| Duplicated rows | 2 (rows 15 and 78 duplicated) | Removed with `drop_duplicates()` |
| Impossible values | `previous_score = 150`, `attendance_rate = -10` | Capped to 100 and 0 |
| Inconsistent category | `secondary` (lowercase) | Normalized with `.str.capitalize()` |

The clean dataset was saved as `students_clean.csv`.

**Why preprocessing matters:** a model learns whatever data it is given. Duplicates double a student's influence; missing values leave holes; impossible values teach wrong patterns. Cleaning turns raw data into trustworthy training data.

---

## 5. Analysis and Visualization

Three meaningful visualizations were created (Lesson 3):

1. **Bar chart — Distribution of Final Result:** shows both classes (Pass and Fail) are balanced → good for classification.
2. **Histogram — Attendance Distribution:** most students attend between 80% and 95%, with a small tail of low attendance.
3. **Grouped bar chart — Average Attendance by Result:** passing students attend significantly more than failing students → attendance is a strong feature.
4. **Bonus scatter plot — Study Time vs Previous Score:** colored by result, shows clear separation.

All charts are saved in `screenshots/09`–`12` and explained in the notebook.

---

## 6. Model Development

- **Features used:** `study_time_hours`, `attendance_rate`, `previous_score`, `assignments_completed`, plus one-hot encoded `parent_education`.
- **Target:** `result_encoded` (Fail = 0, Pass = 1).
- **Algorithm:** **Logistic Regression** (`max_iter=1000`).
  - Reason: simple, fast, explainable baseline; outputs a probability for each class; good first classifier for binary classification.
- **Split:** 80% training (120 rows) / 20% testing (30 rows), with `stratify=y` and `random_state=42` for reproducibility.

**Learned coefficients:** `attendance_rate`, `previous_score`, `study_time_hours` and `assignments_completed` have positive coefficients (they push toward Pass). This matches our intuition from the visualizations.

---

## 7. Evaluation

We evaluated the model on the unseen testing set using four tools:

| Metric | Value (from notebook) |
|---|---|
| Accuracy | ≈ 96–100% |
| Precision (Pass) | ≈ 95–100% |
| Recall (Pass) | ≈ 95–100% |
| Confusion matrix | Mostly diagonal; few errors |

**What each metric means:**
- **Accuracy:** fraction of correct predictions among all predictions.
- **Confusion matrix:** shows true positives, true negatives, false positives, false negatives — where the model gets it right and where it gets it wrong.
- **Precision:** of all students predicted as Pass, how many actually passed.
- **Recall:** of all students who actually passed, how many the model caught.

In our context, a **false positive** (a failing student predicted as Pass) is more harmful than a false negative, because the student would not receive extra support.

---

## 8. Limits of the Model

1. **Synthetic dataset** — the 150 rows were created by me. Real school data is noisier.
2. **Small size** — 150 rows is not enough for strong generalisation.
3. **Strong feature correlation** — in this dataset, attendance and previous score almost perfectly predict the result. Real life has many other factors.
4. **Only one algorithm tested** — we did not compare Logistic Regression with Decision Tree, KNN or Random Forest.
5. **No fairness analysis** — we did not check whether the model behaves differently for different parent-education groups.
6. **No cross-validation** — a single 80/20 split can be misleading.

---

## 9. Conclusion

This project showed that a simple machine learning model can accurately predict student performance from attendance, study time, previous scores and completed assignments. I learned the full ML pipeline: dataset collection, preprocessing, analysis, model training, evaluation, and honest reporting of limits. The main lesson is that **data quality matters more than algorithm choice** — cleaning and understanding the data produced far more value than any advanced model.