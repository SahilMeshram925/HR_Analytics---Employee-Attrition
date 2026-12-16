# HR_Analytics---Employee-Attrition

Hello! In this project, I analyzed an HR workforce dataset of **1,480 employee records** to understand what drives employee attrition and how turnover varies across departments, salary slabs, and working hours.

My goal was to take raw employee data, validate it using SQL and Excel, and build a clean one-page Power BI dashboard that HR teams can use to filter and explore retention risks.

## Questions I Explored
- What is the overall employee attrition rate in the company?
- Which departments and job roles are losing the most employees?
- Does working overtime or falling into a lower salary bracket affect whether employees leave?

## About the Dataset
- **File:** `HR_Analytics1.xlsx` (`HR_Analytics` sheet)
- **Size:** 1,480 rows and 38 columns covering employee demographics, job roles, satisfaction scores, tenure, and compensation
- **Key Columns:** `EmpID`, `Age`, `AgeGroup`, `Attrition`, `Department`, `JobRole`, `MonthlyIncome`, `SalarySlab`, `OverTime`, and `YearsAtCompany`

## Tools I Used
- **Power BI:** Interactive charts, funnel visual, pivot table, KPI cards, and slicers (`HrAnalytics1.pbix`)
- **SQL:** Queries to break down attrition rates by department, overtime, and salary slab (`hr_analytics.sql`)
- **Excel:** Initial data exploration and column checks

## What I Did During Data Prep
- Explored all 38 columns and noticed there are **1,480 rows** but **1,470 unique `EmpID` values** (10 duplicate IDs), which I flagged in my SQL audit script so headcount numbers stay transparent.
- Checked summary statistics for age (average **36.9 years**), monthly income (average **$6,504.99**, median **$4,933.00**), and company tenure (average **7.01 years**).
- Designed `Page 1` in Power BI with slicers and multiple chart types so viewers can easily compare attrition across departments, age groups, and pay slabs.

## Dashboard Preview

<img width="1341" height="745" alt="Screenshot 2026-12-16 155400" src="https://github.com/user-attachments/assets/ecc04633-94c0-4893-8504-1fa40a1d36fc" />


## Key Findings from My Analysis
- **Overall Attrition:** Out of 1,480 records, **238 employees left**, giving an overall attrition rate of **16.08%**.
- **Overtime Makes a Big Difference:** Employees working overtime had a **30.62%** attrition rate (128 out of 418), nearly **3x higher** than employees not working overtime (**10.36%**).
- **Higher Turnover in Lower Pay Brackets:** Employees in the `Upto 5k` monthly salary slab had the highest attrition rate at **21.65%** (163 out of 753), while the `15k+` bracket had only **3.76%**.
- **Department Breakdown:** **Sales** had the highest attrition rate at **20.67%**, followed by **Human Resources** (**19.05%**) and **Research & Development** (**13.75%**).

## My Recommendations
- **Monitor Overtime Workload:** Look into why employees in high-attrition teams like Sales are working heavy overtime and redistribute workloads where possible to prevent burnout.
- **Review Entry-Level Pay & Growth Paths:** Since most turnover happens in the `Upto 5k` salary slab, clearer promotion timelines and compensation reviews for early-career staff could improve retention.
- **Clean Up Duplicate Employee IDs:** Before using this table for official HR reporting, verify whether the 10 duplicate `EmpID` rows are data-entry repeats or rehired employees.

## Files in This Repository
```text
hr-analytics-powerbi/
├── README.md
├── HR_Analytics1.xlsx
├── HrAnalytics1.pbix
