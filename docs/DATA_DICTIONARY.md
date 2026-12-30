# Data Dictionary — students.csv

| Column | Meaning | Type | Role |
|---|---|---|---|
| student_id | Anonymous ID (never a feature) | number | identifier |
| study_time_hours | Hours studied per week | number | input feature |
| attendance_rate | Share of school days present, in percent | number | input feature |
| previous_score | Score on previous exam (0–100) | number | input feature |
| assignments_completed | Number of assignments completed | number | input feature |
| parent_education | Parent's highest education level | category | input feature |
| result | Final outcome (Pass or Fail) | category | target variable |

## Why this target is useful

`result` is the final academic outcome we want to predict. Early prediction helps the school give extra support to at-risk students before final exams. The features (study time, attendance, previous score, assignments, parent education) are known throughout the term, so a model can use them to make a realistic prediction before the final exam.