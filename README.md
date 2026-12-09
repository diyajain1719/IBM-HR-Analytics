**IBM HR Analytics - Dashboard
📊 Project Overview**
Employee attrition is a major challenge for organizations because it affects workforce stability, productivity, and recruitment costs. This project analyzes IBM HR Analytics employee data to understand employee attrition patterns, workforce demographics, salary distribution, job satisfaction, and employee performance. An interactive Power BI dashboard is developed to help HR teams identify attrition trends, compare departments, and make data-driven workforce management decisions.

**Dataset Source**
IBM HR Analytics Employee Attrition & Performance dataset, obtained from the source used for this project.
Original source link: [https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset?resource=download]

**🎯 Business Problem**
The company is experiencing a 16.12% attrition rate, resulting in:

-High recruitment and training costs
-Loss of institutional knowledge
-Decreased team productivity
-Impact on company culture
**Goal**: Identify key factors driving attrition and provide actionable insights for retention.

**🛠️ Tools & Technologies**
-	Power BI Desktop: Dashboard development and data visualization
-   Power Query: Data cleaning and transformation
-	DAX: KPI calculations and analytical measures
-	Data Modeling: Star schema design
-	Microsoft Excel / CSV: Dataset handling

**📈 Key Insights**

**🚨 Critical Findings:
1.High-Risk Segment Identified:**

-63.75% attrition among employees who are:
   -Young (18-35 age)
   -Low salary (< ₹3000)
   -Working overtime

**2.Overtime Impact:**

-Overtime employees: 30.53% attrition
-Non-overtime employees: 10.44% attrition
-3x higher risk with overtime!

**3.Department Analysis:**

-Sales: 20.63% attrition (highest)
-HR: 19.05% attrition
-R&D: 13.84% attrition

**4.Age Group Vulnerability:**

-18-25 age: 35.77% attrition (early career exits)
-26-35 age: 19.14% attrition
-46+ age: 9.19% attrition (most stable)

**5.Salary Correlation:**

-Low salary: 28.61% attrition
-Very high salary: 8.93% attrition

**6.Tenure Patterns:**

-New employees (0-2 years): 29.82% attrition
-Veteran employees (10+ years): 8.13% attrition

**7.Work-Life Balance:**

-Bad balance: 31.25% attrition
-Good balance: 14.22% attrition

**8.Job Satisfaction:**

-Very dissatisfied: 22.84% attrition
-Very satisfied: 11.33% attrition

**Data Preparation**

The following data preparation activities were performed:
-	Corrected column data types.
-	Checked missing and duplicate records.
-	Removed unnecessary constant columns.
-	Created an AttritionFlag column.
-	Created a TenureBand column.
-  Prepared dimension and fact tables.
-  Established relationships between tables.

**Key KPIs**

The dashboard focuses on the following KPIs:
1.	Total Employees
2.	Total Attrition Employees
3.	Attrition Rate
4.	Average Age
5.	Average Monthly Income
6.	Average Years at Company
7.	Average Job Satisfaction
8.	Average Performance Rating
   
**DAX Measures**

DAX was used to create analytical measures using:
-	SUM
-  CALCULATE
-	DIVIDE
-	DISTINCTCOUNT
-	AVERAGE
-	RANKX

**Dashboard Preview**
![IBM HR Dashboard](Screenshots/Screenshot 2026-12-09 095602.png)


**How to Run the Project**
1.	Download or clone this repository.
2.	Install Microsoft Power BI Desktop.
3.	Open the .pbix file.
4.	If prompted, update the source file path to the location of the dataset.
5.	Refresh the data.
6.	Explore the interactive dashboard using available filters and slicers.

**🎓 Skills Demonstrated**

-Data Cleaning & Transformation - Excel formulas, data validation
-SQL - Complex queries, aggregations, window functions, CTEs
-Power BI - DAX measures, interactive visualizations, slicers
-Data Visualization - Color theory, layout design, storytelling
-Business Intelligence - KPI identification, trend analysis
-Statistical Analysis - Correlation, segmentation
-Problem-Solving - Root cause analysis, actionable recommendations
-Communication - Data storytelling, executive summaries



