# Detroit-Blight-Violations-Analytics-End-to-End-Data-Analytics-Project
# 🏙️ Detroit Blight Violations Analytics | SQL & Power BI

<p align="center">

![SQL](https://img.shields.io/badge/SQL-SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-orange?style=for-the-badge)
![EDA](https://img.shields.io/badge/EDA-Business%20Analysis-success?style=for-the-badge)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen?style=for-the-badge)

</p>

---

#  Project Overview

This project presents a complete **End-to-End Data Analytics** solution built using **SQL (SQLite)** and **Power BI** to analyze the **Detroit Blight Violations** dataset.

The project demonstrates the full analytics lifecycle—from understanding raw data and assessing its quality to cleaning, transforming, analyzing, and visualizing the data to generate actionable business insights.

Rather than focusing only on dashboard creation, this project emphasizes **data preparation, business-oriented analysis, KPI development, and data storytelling**, reflecting the workflow commonly followed by Data Analysts in real business environments.

---

#  Business Objective

The primary objective of this project is to transform raw violation records into meaningful business insights that support operational and financial decision-making.

The analysis aims to answer key business questions, including:

- Which agencies issue the highest number of violations?
- Which violation categories occur most frequently?
- Which cities record the highest violation activity?
- How effective is the current payment and collection process?
- What is the total financial impact of issued violations?
- Which violators have the highest outstanding balances?
- How can decision-makers improve payment compliance and collection performance?

---

# Dataset Overview

The analysis is based on the **Detroit Blight Violations** dataset, containing information about civil violations issued across the City of Detroit.

### Dataset Size

| Metric | Value |
|:-------|------:|
| Total Records | **250,306** |
| Related Tables | **3** |
| Final Analytical Dataset | **1** |
| Interactive Dashboards | **2** |
| Business KPIs | **10+** |
| SQL Analysis Queries | **20+** |

The dataset contains information about:

- Violation Tickets
- Agencies
- Violation Descriptions
- Fine Amounts
- Judgment Amounts
- Payment Information
- Collection Status
- Compliance Status
- Geographic Information
- Property Information

---

#  Tools & Technologies

| Category | Technologies |
|----------|--------------|
| Database | SQLite |
| Query Language | SQL |
| Business Intelligence | Power BI |
| Calculations | DAX |
| Data Preparation | SQL |
| Data Visualization | Power BI |

---

#  Analytics Workflow

The project follows a complete End-to-End Data Analytics workflow:

```text
Raw Data
    │
    ▼
Data Understanding
    │
    ▼
Data Quality Assessment
    │
    ▼
Data Cleaning
    │
    ▼
Data Transformation
    │
    ▼
Data Integration
    │
    ▼
Exploratory Data Analysis (SQL)
    │
    ▼
Business Question Analysis
    │
    ▼
KPI Development (DAX)
    │
    ▼
Power BI Dashboard Development
    │
    ▼
Business Insights
    │
    ▼
Business Recommendations
```

---

#  Project Deliverables

Throughout this project, the following deliverables were produced:

- SQL scripts for data understanding and exploration.
- Data cleaning and preprocessing pipeline.
- Data quality assessment and validation.
- Integrated analytical dataset.
- Exploratory Data Analysis (EDA).
- Business-oriented SQL analysis.
- DAX measures for KPI calculation.
- Two interactive Power BI dashboards.
- Business insights based on analytical findings.
- Actionable business recommendations.
---

#  Data Cleaning & Preparation

Before starting the analysis, the dataset underwent a comprehensive data preparation process to ensure data quality and reliability.

The following data cleaning tasks were performed using SQL:

- Identified and handled missing (NULL) values.
- Removed duplicate records where applicable.
- Standardized categorical values for consistency.
- Corrected inconsistent text formatting.
- Validated numerical fields.
- Fixed data type inconsistencies.
- Cleaned payment and compliance information.
- Standardized geographic values to improve reporting accuracy.
- Validated the final dataset before analysis.

These preprocessing steps ensured that the dataset was analysis-ready and suitable for building reliable business reports.

---

#  Data Integration

The project involved integrating multiple related tables into a single analytical dataset.

SQL JOIN operations were used to combine information related to:

- Violation Tickets
- Geographic Information
- Property Information

The final integrated dataset enabled comprehensive operational and financial analysis while eliminating the need to query multiple tables separately.

---

#  Exploratory Data Analysis (EDA)

After preparing the dataset, SQL was used to explore the data and answer business-oriented questions.

The analysis focused on identifying operational trends, financial performance, and compliance behavior.

---

# ❓ Business Questions

The project was designed to answer several important business questions:

### Agency Performance

- Which agencies issue the highest number of violations?
- Which agencies generate the highest total fines?

### Geographic Analysis

- Which cities have the highest number of violations?
- Which cities generate the largest financial penalties?

### Violation Analysis

- What are the most common violation types?
- Which violations should receive higher enforcement priority?

### Financial Analysis

- What is the total value of issued fines?
- How much money has been collected?
- What is the current outstanding balance?
- Which violators owe the highest balances?

### Payment & Collection

- How are payment statuses distributed?
- How are collection statuses distributed?
- What percentage of violations remain unpaid?

---

#  SQL Techniques Applied

Throughout the project, various SQL techniques were used, including:

### Data Preparation

- Data Understanding
- Data Cleaning
- Data Validation
- NULL Handling
- Data Standardization
- Data Type Validation

### SQL Queries

- SELECT
- WHERE
- ORDER BY
- GROUP BY
- HAVING
- LIMIT

### SQL Functions

- COUNT()
- SUM()
- AVG()
- MAX()
- MIN()

### Conditional Logic

- CASE WHEN
- IFNULL()
- COALESCE()

### Data Integration

- INNER JOIN
- LEFT JOIN

### Business Analysis

- Aggregations
- Filtering
- Ranking
- KPI Calculations
- Exploratory Data Analysis (EDA)

---

#  Dashboard Development

The cleaned and integrated dataset was imported into **Power BI** to build interactive dashboards.

The dashboards were designed to answer business questions and provide actionable insights for decision-makers.

Two dashboards were developed.

---

#  Dashboard 1 — Executive Overview

### Objective

Provide executives with a high-level operational overview of violation activities across Detroit.

### KPIs

- Total Violations
- Total Fine Amount
- Total Payments
- Outstanding Balance
- Total Judgment Amount
- Average Fine

### Visualizations

- Top Agencies by Violations
- Top Cities by Violations
- Payment Status Distribution
- Collection Status Distribution
- Most Common Violation Types

---

#  Dashboard 2 — Financial Analysis

### Objective

Analyze the financial impact of blight violations and evaluate collection performance.

### KPIs

- Payment Rate
- Highest Fine
- Highest Judgment
- Average Balance Due

### Visualizations

- Total Fine Amount by Agency
- Total Fine Amount by City
- Top Outstanding Violators
- Fine Amount vs Judgment Amount
- Financial Summary Table

---

#  DAX Measures

Several business KPIs were developed using DAX, including:

- Total Violations
- Total Fine Amount
- Total Payments
- Outstanding Balance
- Total Judgment Amount
- Average Fine
- Payment Rate
- Highest Fine
- Highest Judgment
- Average Balance Due

These measures provide a quick overview of operational and financial performance through interactive KPI cards.
---

#  Project Results

The project successfully transformed raw violation records into meaningful business insights through SQL analysis and interactive Power BI dashboards.

### Project Statistics

| Metric | Value |
|:--------|------:|
| Records Analyzed | **250,306** |
| Dashboards Developed | **2** |
| Business KPIs | **10+** |
| SQL Queries | **20+** |
| Business Questions Answered | **10+** |

---

# 📌 Key Findings

##  Agency Performance

The **Buildings, Safety Engineering & Environmental Department** issued the highest number of violations.

- **157,784 violations**
- Approximately **63%** of all recorded violations.

The **Department of Public Works** ranked second with:

- **74,717 violations**
- Approximately **30%** of total violations.

Together, these two agencies account for more than **90%** of all issued violations.

---

##  Violation Trends

The most common violation was:

**Failure to Obtain a Certificate of Compliance**

- **99,091 violations**
- Approximately **40%** of all recorded violations.

This indicates that certificate compliance remains one of the city's primary enforcement challenges.

---

##  Financial Performance

The analysis revealed significant financial insights:

| Financial Metric | Value |
|-----------------|-------:|
| Total Fine Amount | **$93.72 Million** |
| Total Payments | **$12.24 Million** |
| Outstanding Balance | **$55.68 Million** |

Only a small portion of issued fines has been collected, highlighting opportunities to improve payment compliance and collection performance.

---

##  Payment Analysis

Approximately

**83.6%**

of all violation tickets have **No Payment Applied**.

This indicates that a significant proportion of issued violations remain unpaid.

---

##  Geographic Analysis

Detroit recorded the highest concentration of violations compared with surrounding cities, making it the primary focus area for enforcement activities.

---

#  Business Recommendations

Based on the analytical findings, the following recommendations can support operational and financial improvements:

### Improve Collection Performance

Increase collection efforts to reduce outstanding balances and improve payment compliance.

---

### Prioritize High-Volume Agencies

Focus operational improvements on agencies responsible for issuing the majority of violations.

---

### Increase Compliance Awareness

Develop awareness campaigns related to Certificate of Compliance requirements to reduce recurring violations.

---

### Monitor Financial KPIs

Track payment rates, outstanding balances, and collection performance through regularly updated dashboards.

---

### Improve Data Quality

Standardize categorical values and validation rules during data entry to improve reporting consistency and analytical accuracy.

---

#  Project Highlights

 Performed complete End-to-End Data Analytics workflow.

 Cleaned and prepared over **250K** records using SQL.

 Built an integrated analytical dataset from multiple related tables.

 Conducted comprehensive Exploratory Data Analysis (EDA).

 Answered key business questions using SQL.

 Developed **10+** DAX business KPIs.

 Designed **2** interactive Power BI dashboards.

 Generated business insights and actionable recommendations.

---

#  Technical Skills Demonstrated

### SQL

- Data Cleaning
- Data Validation
- NULL Handling
- Joins
- CASE Statements
- Aggregate Functions
- Data Transformation
- Exploratory Data Analysis

### Power BI

- Data Modeling
- DAX Measures
- KPI Development
- Dashboard Design
- Interactive Filtering
- Data Visualization

### Business Skills

- Business Analysis
- KPI Design
- Dashboard Storytelling
- Executive Reporting
- Business Recommendations

---

# 📷 Dashboard Preview

## Executive Overview

> *(<img width="1626" height="845" alt="Screenshot 2026-07-16 162657" src="https://github.com/user-attachments/assets/b508bda3-63ce-4608-8514-b239e78ef76a" />
)*

---

## Financial Analysis

> *(<img width="1624" height="847" alt="image" src="https://github.com/user-attachments/assets/35a90c0b-060c-4f5b-a168-f546a22f7d58" />
)*

```


#  Connect With Me

If you have any feedback, suggestions, or would like to connect, feel free to reach out.

- **LinkedIn:** *(Add your LinkedIn profile link)*
- **GitHub:** *(Add your GitHub profile link)*

---

# 📌 Conclusion

This project demonstrates a complete **End-to-End Data Analytics** workflow using SQL and Power BI, covering every stage from raw data exploration and cleaning to business analysis, KPI development, dashboard creation, and actionable recommendations.

The analysis highlights key operational and financial patterns within Detroit Blight Violations, showcasing how data-driven insights can support more informed decision-making and improve organizational performance.

If you found this project helpful or interesting, feel free to ⭐ star this repository and share your feedback!
