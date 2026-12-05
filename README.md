# Employee Attrition Analytics (Power BI)

An interactive Power BI dashboard that analyses employee attrition and retention for about 74,000 employees. It is built on a star-schema data model and lets HR teams explore who leaves by age, gender, job role, overtime, remote work, tenure, and job satisfaction.

![Dashboard](images/dashboard.PNG)

---

## Business Questions

- What is the overall attrition rate, and how many employees stay versus leave?
- Which age groups and job roles have the highest attrition?
- Does overtime affect whether employees leave?
- How does attrition change with years at the company?
- How are job satisfaction and attrition related?
- How much of the total monthly income is tied to each tenure group?

## Dataset

| Item | Detail |
|------|--------|
| Records | About 74,000 employees (one row per employee) |
| Source | [[add the dataset source, e.g. Kaggle link]](https://www.kaggle.com/datasets/saurabhbadole/hr-employee-attrition) |
| Raw columns | Employee ID, age, gender, education level, marital status, number of dependents, company size, job role, job level, monthly income, years at company, number of promotions, distance from home, overtime, remote work, work-life balance, job satisfaction, performance rating, leadership opportunities, innovation opportunities, company reputation, employee recognition, attrition |

## Data Model (Star Schema)

The flat dataset was split into one fact table and four dimension tables, connected by keys.

![Data Model](images/data_model.PNG)

| Table | Type | Columns |
|-------|------|---------|
| **Fact Emp Attrition** | Fact | Employee Id (PK), Years at Company, Monthly Income, No of Promotions, Distance from Home, Attrition, Job Key (FK), Arrangement Key (FK), Experience Key (FK) |
| **Dim Emp** | Dimension | Employee Id (PK), Age, Gender, Education Level, Marital Status, No of Dependents, Company Size |
| **Dim Job** | Dimension | Job Key (PK), Job Role, Job Level |
| **Dim Work Arrangement** | Dimension | Arrangement Key (PK), Overtime, Remote Work |
| **Dim Emp Experience** | Dimension | Experience Key (PK), Work Life Balance, Job Satisfaction, Performance Rating, Leadership Opportunities, Innovation Opportunities, Company Reputation, Employee Recognition |

The primary keys of `Dim Job`, `Dim Work Arrangement`, and `Dim Emp Experience` were created by combining the columns in each table (composite keys), then merged back into the fact table as foreign keys using **Merge Queries** in Power Query.

## Data Cleaning (Power Query)

- Changed the primary key columns to **text** data type
- Deleted the `Company Tenure (in months)` column, which was redundant with `Years at Company`
- Standardised the `Education Level` values (Bachelor's Degree and Master's Degree) that contained inconsistent characters
- Handled missing values in `Distance from Home` (39% null): calculated the median using Transform → Statistics → Median (50) and replaced the nulls with it
- Split the data into fact and dimension tables and connected them with keys using Merge Queries

## Dashboard Features

The report has one dashboard page with six slicers, seven KPI cards, and eight visuals.

**Filters (slicers):** Gender, Age Group, Job Role, Job Level, Overtime, Remote Work

### KPIs

| KPI | Value |
|-----|-------|
| Total Employees | 74K |
| Active Employees | 39K |
| Employees Left | 35K |
| Attrition Rate | 47.48% |
| Retention Rate | 52.52% |
| Average Monthly Income | 7.34K |
| Average Tenure | 15.72 years |

### Visuals

| Visual | What it shows |
|--------|---------------|
| Attrition Distribution (donut) | Share of employees who stayed (52.52%) versus left (47.48%) |
| Attrition by Gender (column) | Number of employees by gender |
| Attrition by Job Role (treemap) | Employees who left, by job role |
| Attrition by Age Group (column) | Attrition rate for each age band |
| Attrition by Overtime (stacked column) | Employees who left and stayed, split by overtime (Yes / No) |
| Attrition Rate by Years at Company (column) | Attrition rate for each tenure group |
| Job Satisfaction vs Attrition (matrix) | Share of employees who left and stayed at each satisfaction level |
| Monthly Income Contribution by Tenure Group (pie) | Each tenure group's share of total monthly income |

**Calculated fields:** Age Group and Tenure Group bands, plus DAX measures for Total Employees, Employees Left, Active Employees, Attrition Rate, Retention Rate, Average Monthly Income, Average Tenure, Total Monthly Income, Income Contribution %, and Attrition Distribution %.

## Key Insights

- **Attrition is very high overall.** About 35K of 74K employees (47.48%) have left, and 39K (52.52%) have stayed.
- **Younger employees leave the most.** The attrition rate is highest for employees below 30 (about 52%) and sits at roughly 45–46% for every older age group.
- **Attrition falls with long tenure.** Employees with up to 10 years at the company leave at about 52–53%, while those with 11–20 years (about 44.7%) and over 20 years (about 43.7%) are noticeably less likely to leave.
- **Job satisfaction does not behave as expected.** Employees with *Very High* satisfaction have the highest attrition (53.03%), almost the same as those with *Low* satisfaction (52.78%), while *High* (45.00%) and *Medium* (45.38%) are lower. Satisfaction alone does not explain who leaves.
- **Long-serving employees carry most of the payroll.** Employees with 11 or more years at the company account for about 60% of total monthly income (30.02% for 11–20 years and 29.75% for over 20 years), so losing them would be costly.
- **Technology loses the most people.** In the job-role treemap, Technology accounts for the largest share of employees who left and Finance the smallest.
- **The workforce is skewed toward men.** There are about 41K male and 34K female employees, roughly 55% and 45%.
- **Most employees do not work overtime.** The "No" overtime group is much larger than the "Yes" group.

## Recommendations

- Focus retention efforts (mentoring, career paths, early promotions) on employees under 30 and in their first 10 years, where attrition is highest.
- Review how job satisfaction is measured, because the highest satisfaction level showing the highest attrition suggests other factors, such as pay, growth, or role, matter more.
- Investigate attrition in Technology roles to see what is driving departures there.
- Protect long-tenured employees, who make up most of the monthly income, with recognition and growth opportunities.

## Dashboard Preview

![Dashboard](images/dashboard.PNG)

## Tools Used

Power BI Desktop, Power Query (data cleaning and Merge Queries), data modelling (star schema, relationships), DAX measures, slicers, and interactive visuals.

## Repository Contents

| File | Description |
|------|-------------|
| `Employee_Attrition_Project.pbix` | Power BI report file (open with Power BI Desktop) |
| `data/` | Raw dataset used in the project |
| `images/` | Dashboard and data model screenshots |
| `Employee_Attrition_Project.docx` | Documentation of the data model and cleaning steps |

## How to Use

1. Download `Employee_Attrition_Project.pbix`.
2. Open it in **Power BI Desktop** (free to download from Microsoft).
3. Use the slicers at the top of the dashboard to filter by gender, age group, job role, job level, overtime, or remote work.

## Author

**Gowri M Ranjit** – M.Sc. Applied Statistics and Data Analytics
GitHub: [gowriranjit03-glitch](https://github.com/gowriranjit03-glitch)
