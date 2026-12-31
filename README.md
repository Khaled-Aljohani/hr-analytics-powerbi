# hr-analytics-powerbi
HR analytics dashboard in Power BI: data cleaning, data modeling and DAX
# HR Workforce & Compensation Risk Dashboard

![Dashboard](dashboard%20HR%20Employees.png)

## Business Questions
- Which employees are in the top 10% by salary but have a Poor performance score?
- How many Excellent performers are in each department?
- How many employees are Active?

## Data Cleaning (Power Query)
- Replaced "N/A" salaries with null and converted the column to a number
- Split Department_Region into Department and Region
- Converted Join_Date using the English (United States) locale
- Removed Phone and Email, which were not needed for the analysis
- Kept missing ages as null

## Data Model and DAX
- Calendar table linked to Join_Date
- Measures: headcount, active employees, excellent employees, salary threshold (90th percentile), high salary and low performance

## Key Findings
- 1,020 employees: 352 Active, 356 Pending, 312 Inactive
- 19 employees are in the top 10% by salary with a Poor score (Sales has the most: 5)
- HR has the most Excellent performers (51); Cloud Tech has the fewest (30)

## Data Source
[Messy Employee Dataset](https://www.kaggle.com/datasets/desolution01/messy-employee-dataset) on Kaggle, [MIT License](https://www.mit.edu/~amini/LICENSE.md). Synthetic data for practice.

## Tools
Power BI, Power Query, DAX
