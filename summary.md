# AI Impact on Jobs – Salary Prediction

## Goal

Predicting an employee's salary (salary_usd) based on job and work environment characteristics.
The dataset contained 5,000 rows and 22 columns describing the AI job market from 2010–2025.

## Step 1 – Data Loading

Loaded the dataset and explored its structure – size, column types, and the meaning of each field.

## Step 2 – EDA

Verified there were no missing values or outliers in the salary column.
Examined the relationship between numerical columns and salary_usd using a Heatmap.

## Step 3 – Visualization

- Found that `company_size`, `industry`, and `job_title` have no significant effect on salary (Bar Charts)
- Found that `country` has a strong effect on salary
- Found that `ai_intensity_score` and `automation_risk_score` contradict each other (correlation -0.88) – kept only `ai_intensity_score`

## Step 4 – Preprocessing

- Grouped countries by average salary into 4 groups (`country_group`)
- Encoded `seniority_level` as numbers (1–6)
- Dropped irrelevant text columns

## Step 5 – Model Building

Split the data into 80% train and 20% test.

| Model                       | Train R² | Test R² | RMSE    |
| --------------------------- | -------- | ------- | ------- |
| Linear Regression           | 0.873    | 0.881   | $11,145 |
| Random Forest (max_depth=6) | 0.942    | 0.946   | $7,495  |

## Step 6 – Feature Importance

| Feature            | Importance |
| ------------------ | ---------- |
| country_group      | 0.689      |
| ai_intensity_score | 0.254      |
| posting_year       | 0.055      |
| seniority_level    | 0.001      |

Dropped `seniority_level` – its contribution was negligible and the model improved slightly.

## Conclusion

The final model – Random Forest with max_depth=6 – achieved R²=0.946.
The most influential factor on salary is the country, followed by the AI intensity of the role.
