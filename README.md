# The-Hospital-Pulse-Real-Time-Patient-Analytics

Healthcare organizations need data-driven insights to improve patient care, reduce waiting time, and optimize hospital resources.   This project analyzes hospital data to track key metrics like patient count, admission trends, billing, and doctor performance

## Objectives:
- Analyze patient admission trends
- Monitor hospital revenue and billing
- Identify peak admission periods
- Evaluate doctor/department performance
- Improve decision-making using dashboards

## Dataset Description
- Source: Kaggle 
- Rows: 9216
- Columns: Patient ID, Admission Date, Department, Doctor, Billing Amount, etc.

## Tools & Technologies
- Power BI
- Power Query
- DAX (Data Analysis Expressions)

## Data Cleaning Steps
- Removed null values
- Changed data types
- Created new columns (Age Group, Admission Month)
- Removed duplicates

## Data Modeling
- Hospital_data Table
- Date Table
- Both are connected 1 to many relationship

## Key DAX Measures
- No Of Patient = DISTINCTCOUNT(Hospital_Data[Patient Id])
- No of Patient Referred = CALCULATE(COUNTROWS(Hospital_Data),Hospital_Data[Department Referral] <> "None")
- Patient Admin Date = DATE(YEAR(Hospital_Data[Patient Admission Date]),MONTH(Hospital_Data[Patient Admission Date]),DAY(Hospital_Data[Patient Admission Date]))
- Satisfaction Score = AVERAGE(Hospital_Data[Patient Satisfaction Score])
- Waiting status = IF(Hospital_Data[Patient Waittime] <= 30, "Within Target","Target Missed")
- Date Table = CALENDAR(MIN(Hospital_Data[Patient Admission Date]),MAX(Hospital_Data[Patient Admission Date]))

## Dashboard Features
- KPI Cards (Total Patients, Avg Wait Time,Patient Satisfaction,No of Patients Referred)
- Bar Chart (No of patient by age group, No of patient by department referral)
- Pie Chart (Patient by gender)
- Slicers (year,month,in between timeperiod)

## Key Insights
-The Average wait time was approximately 35.3 minutes, indicating a need for improvement to enhance patient flow. The average satisfaction score was 4.99 out of 10, suggesting moderate satisfaction and highlighting areas for improving patient experiences. 
-The busiest day were Mondays (1377 Patients), Saturdays (1322 Patients), and Tuesdays (1318 Patients). The busiest hours were 11 AM, 7 PM, 01 PM, and 11 PM indicating need of ample staffing during these periods
-Age Groups: Adults (30 - 39 Years) formed a large group (1200 Patients), followed by young adults (20 - 29 Years) with 1188 Patients. Other significant groups included middle aged as well (40 - 50 Years).
-Nearly half of the patients (4612) were admitted, while the rest (4604) were treated and released.








