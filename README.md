# End-to-End Business Analytics Capstone

## 📊 Project Overview

This capstone demonstrates an end-to-end business analytics workflow, transforming raw business data into actionable insights for decision-making.

The project covers key stages of the analytics lifecycle:

**Data Cleaning → Data Quality Assessment → Experiment Analysis → Regression Modeling → Business Intelligence Dashboarding → Recommendations**

The capstone consists of four interconnected projects, each focusing on a different stage of the data analytics process.

---

## 🎯 Capstone Objectives

The objective of this capstone was to demonstrate practical skills in:

* Data cleaning and data quality assessment
* Business rule validation
* KPI and experiment analysis
* Statistical hypothesis testing and A/B testing
* Regression analysis and interpretation
* Business insight generation
* Interactive dashboard development
* Data-driven business recommendations

---

# 🗂️ Capstone Projects

## 1️⃣ Sales Data Cleaning & Quality Assessment

The first stage focused on preparing raw sales transaction data for reliable reporting and analysis.

### Key Activities

* Identified and handled missing values
* Standardized inconsistent text and categorical values
* Detected exact duplicate records and duplicate Order IDs
* Validated Order Date and Ship Date fields
* Identified invalid discounts and shipping records
* Applied business rules for cancelled, failed, and refunded transactions
* Created calculated fields including Sales, Profit, Profit Margin, and Shipping Delay Days
* Generated data quality flags and pivot-based reporting outputs

### Key Results

* Processed **912 sales records**
* Identified data quality issues including duplicates, missing values, invalid discounts, and invalid shipping records
* Classified records into **Clean, Warning, and Invalid** categories
* Generated pivot reports to analyze sales, profitability, customer segments, and monthly trends

🔗 **[View Project Repository](https://github.com/OshinMankar/sales-data-cleaning-quality-assessment.git)**

---

## 2️⃣ KPI & A/B Testing Experiment Analysis

This stage focused on evaluating business performance through KPIs and statistical experimentation.

### Key Activities

* Defined primary business KPIs and supporting metrics
* Designed an A/B testing framework
* Compared experimental groups using statistical testing
* Evaluated business impact alongside potential guardrail metrics
* Interpreted statistical results for business decision-making

### Business Value

The analysis demonstrated how controlled experiments can help organizations evaluate whether a business change produces a meaningful improvement while monitoring potential negative effects.

🔗 **[View Project Repository](https://github.com/OshinMankar/ab-testing-kpi-experiment-analysis.git)**

---

## 3️⃣ Retail Sales Regression Analysis

Regression analysis was used to identify the key factors associated with monthly retail sales.

### Models Developed

* Simple Linear Regression
* Multiple Linear Regression
* Regional dummy variable analysis
* Residual analysis

### Key Variables Analyzed

* Marketing Spend
* Customer Footfall
* Inventory Availability
* Average Discount Percentage
* Customer Rating
* Regional differences

### Key Findings

* **Footfall** was identified as the strongest predictor of monthly sales.
* **Marketing Spend** demonstrated a positive relationship with sales.
* **Inventory Availability** positively influenced sales performance.
* Regional differences provided additional insights into store performance.
* The final multiple regression model achieved an **R² of 80.74%**.

### Business Recommendations

The analysis highlighted opportunities to:

* Improve customer footfall
* Optimize marketing investment
* Maintain inventory availability
* Investigate regional performance differences

🔗 **[View Project Repository](https://github.com/OshinMankar/retail-sales-regression-analysis.git)**

---

## 4️⃣ Retail Sales Performance Dashboard

The final stage transformed retail transaction data into an interactive executive dashboard for business monitoring and decision-making.

### Dashboard Components

#### KPI Cards

* Total Sales
* Total Profit
* Total Orders
* Profit Margin

#### Business Analysis Views

* Sales Trend Analysis
* Regional Performance
* Category Profitability
* Customer Segment Performance
* Discount vs Profit Analysis
* Shipping Performance
* Return Analysis

### Interactive Features

The dashboard includes filters for:

* Order Date
* Region
* Customer Segment
* Sub-Category

Interactive dashboard actions allow users to explore relationships between different business metrics.

### Key Insights

* Regional and product performance varied across the business.
* Higher discounts were associated with lower profitability.
* Shipping performance revealed opportunities for operational improvement.
* Return patterns varied across customer segments.
* The dashboard provides leadership with a centralized view of business performance.

🔗 **[View Project Repository](https://github.com/OshinMankar/retail-sales-tableau-dashboard.git)**

---

# 🔄 End-to-End Analytics Workflow

```text
Raw Business Data
       │
       ▼
Data Cleaning & Validation
       │
       ▼
Data Quality Assessment
       │
       ▼
KPI & Experiment Analysis
       │
       ▼
Regression Modeling
       │
       ▼
Business Insights
       │
       ▼
Interactive Tableau Dashboard
       │
       ▼
Data-Driven Recommendations
```

---

# 🛠️ Tools & Technologies

| Area                  | Tools & Techniques                     |
| --------------------- | -------------------------------------- |
| Data Cleaning         | Microsoft Excel                        |
| Data Validation       | Excel Functions & Business Rules       |
| Analysis              | Pivot Tables                           |
| Experimentation       | A/B Testing & Statistical Testing      |
| Statistical Modeling  | Regression Analysis                    |
| Data Visualization    | Tableau                                |
| Business Intelligence | KPI Reporting & Interactive Dashboards |

### Key Excel Techniques

* TRIM
* SUBSTITUTE
* COUNTIF
* IF
* ISNUMBER
* YEAR
* MONTH
* TEXT
* TEXTJOIN
* Pivot Tables
* Excel Data Analysis ToolPak

---

# 📈 Key Capstone Outcomes

This capstone demonstrates the ability to work across the complete analytics workflow.

### Data Quality

Processed and validated **912 sales records**, identifying missing values, duplicate records, invalid discounts, and date-related data issues.

### Statistical Analysis

Applied regression analysis to identify key business drivers, with the final multiple regression model achieving an **R² of 80.74%**.

### Business Intelligence

Developed an interactive Tableau dashboard combining sales, profitability, customer, regional, shipping, discount, and return analysis into a centralized executive reporting solution.

---

# 💡 Key Business Skills Demonstrated

* Data Cleaning
* Data Quality Assessment
* Business Rule Implementation
* Exploratory Data Analysis
* KPI Analysis
* A/B Testing
* Statistical Analysis
* Regression Modeling
* Residual Analysis
* Business Intelligence
* Dashboard Development
* Data Visualization
* Business Insight Generation
* Data-Driven Decision Making

---

# 🎯 Business Impact

The capstone demonstrates how business data can be transformed into decision-support insights through a structured analytics process.

The workflow supports organizations in:

* Improving data reliability before analysis
* Measuring business performance through KPIs
* Evaluating changes through experimentation
* Identifying important sales drivers
* Monitoring business performance through dashboards
* Supporting strategic and operational decision-making

---

# 👤 Author

**Oshin Mankar**

This repository serves as the central portfolio for the **End-to-End Business Analytics Capstone**, bringing together projects across data cleaning, experimentation, statistical modeling, and business intelligence.
