HR Attrition & Workforce Analytics Dashboard (FY 2026)

📌 Project Overview

An interactive HR People Analytics & Employee Retention Dashboard built in Microsoft Excel. Designed for HR Leadership and Talent Acquisition teams, this workbook analyzes a 300-employee workforce across departments, work modes, compensation bands, and tenure to uncover the root causes of employee turnover.




 #Project Overview

An interactive HR People Analytics & Employee Retention Dashboard built in Microsoft Excel. Designed for HR Leadership and Talent Acquisition teams, this workbook analyzes a 300-employee workforce across departments, work modes, compensation bands, and tenure to uncover the root causes of employee turnover.

📸 Dashboard Preview:

<img width="688" height="595" alt="Screenshot 2026" src="https://github.com/user-attachments/assets/02223ceb-e7c9-40dc-8052-e204e615d7ff" />


🎯 Business Problem & Objectives

High employee turnover increases recruitment costs and disrupts operational continuity. HR leadership required a self-service analytical tool to answer key workforce questions:

What is the overall Attrition Rate (%) across the organization, and which departments are experiencing the highest turnover?

How do Work Modes (Remote, Hybrid, On-Site) and Overtime impact employee retention?

Which Age Groups and Salary Slabs are most vulnerable to attrition?

What are the primary Exit Reasons driving voluntary resignations?

🛠️ Excel Skills & Technical Architecture

This workbook combines structured data engineering, dynamic Pivot-style cross-tabulations, and executive visualization:

Dynamic Pivot & Cross-Tab Engine: Built multi-dimensional summary tables using COUNTIFS, AVERAGEIFS, and IFERROR to power real-time KPIs and visual charts without manual recalculation.

Feature Engineering (Data Enrichment): Used nested IF logic to automatically bucket raw employee ages into Age Bands (18–25, 26–35, 36–45, 46+) and monthly compensation into Salary Slabs (< ₹40K, ₹40K–₹70K, ₹70K–₹1L, > ₹1L).

Interactive Slicers / Filters: Linked Data Validation Dropdowns (Department & Work Mode) directly to the calculation layer for instant segment filtering.

Risk Matrix & Exception Highlighting: Created a Job Level vs. Overtime Attrition Matrix alongside automated Conditional Formatting to flag Attrition = Yes records and low job satisfaction scores (<= 2).

📂 Workbook Structure

Dashboard: Executive front-end featuring 5 KPI scorecards, dynamic Department & Work Mode filters, 4 interactive charts, and an Overtime Risk Matrix.

HR_Employee_Data: Clean dataset of 300 employee records (₹ INR compensation, satisfaction ratings, tenure, performance scores, and attrition status).

Pivot_Summary: Backend analytical engine containing 5 cross-tabulated Pivot summary tables driving the dashboard visuals.

Pivot_Guide_&_Docs: Technical documentation, analytical insights, and a step-by-step guide for adding native Desktop Excel Slicer buttons.

💡 Key HR & Workforce Insights

Overtime Burnout Risk: Employees working regular overtime exhibit a significantly higher attrition rate compared to non-overtime staff—especially at the Junior and Mid-Level tiers.

Compensation Sensitivity: Early-career professionals in the 26–35 Age Group and < ₹40K / ₹40K–₹70K Salary Slabs account for the largest share of exits, with Better Pay and Career Growth being top exit drivers.

Work Mode Retention: Hybrid and Remote employees demonstrate stronger retention stability compared to strictly On-Site roles in high-pressure departments like Sales and Operations.

🚀 How to Use This Project

Download HR_Attrition_Analytics_Dashboard_Pivot_Portfolio.xlsx from this repository.

Open the file in Microsoft Excel.

Go to the Dashboard tab and use the Department (Cell C5) and Work Mode (Cell G5) dropdown filters to slice the workforce metrics dynamically.

(Optional) Follow the instructions in the Pivot_Guide_&_Docs tab to insert native clickable Pivot Slicer buttons in Desktop Excel.

👤 Author

[SHIVAM MAURYA]

Data Analyst | HR & Business Intelligence Portfolio

🔗 LinkedIn Profile _ aj-shivam-899422347

💻 GitHub Portfolio
