# Telecom Customer Churn Analytics Dashboard (Power BI)

## Project Overview

Customer churn is one of the most important challenges for telecom providers, as losing customers directly impacts recurring revenue and customer lifetime value.

This project explores **customer churn drivers using a telecom dataset containing over 7,000 customers**. The goal was to build a **decision-support Power BI dashboard** that helps stakeholders understand churn risk, identify key behavioural drivers, and highlight opportunities for improving retention strategies.

The dashboard combines **data modelling, KPI analysis, and interactive visualisation** to translate raw customer data into actionable business insights.

---

## Tools & Technologies

- Power BI
- DAX
- Power Query
- Data Modelling (Star Schema)
- Data Visualisation

---

## Data Overview

The dataset contains customer-level information including:

- Customer demographics
- Internet service type
- Contract structure
- Tenure
- Add-on services
- Satisfaction scores
- Revenue and billing metrics

These attributes were analysed to understand **which factors influence churn behaviour**.

---

## Data Model

A **star schema data model** was implemented to support scalable analytics and efficient dashboard performance.

Key components:

Fact Table  
- Customer metrics including churn status, revenue, tenure, and satisfaction score

Dimension Tables  
- Contract type  
- Internet service type  
- Payment method  
- Geographic attributes

This structure allows flexible slicing of churn metrics across multiple business dimensions.

---

## Dashboard Structure

The Power BI report is organised into five analytical pages.

### 1. Executive Summary
Provides a high-level overview of key KPIs including:

- Total Customers
- Churn Rate
- Total Revenue
- Net Revenue
- ARPU
- Revenue at Risk

This page helps stakeholders quickly understand **overall churn performance and financial impact**.

---

### 2. Customer Experience Analysis

Explores how customer satisfaction influences churn behaviour.

Key analysis includes:

- Customer satisfaction score distribution
- Churn rate by satisfaction level
- Top customer churn reasons

This section highlights the relationship between **customer experience and churn risk**.

---

### 3. Churn Driver Analysis

Investigates behavioural and product-level factors that influence churn.

Key drivers analysed include:

- Internet service type
- Contract type
- Customer tenure
- Add-on services such as online security

These insights help identify **which customer segments are most vulnerable to churn**.

---

### 4. Pricing Simulator

A **What-If scenario analysis** was developed to simulate CPI-based price increases and estimate their impact on revenue.

The simulator allows users to:

- Adjust pricing increase assumptions
- Compare current vs simulated revenue
- Evaluate revenue impact across different contract types

This feature demonstrates how analytics can support **pricing strategy decisions**.

---

### 5. Retention Targeting

Customers were segmented based on **Customer Lifetime Value (CLTV) and churn risk**.

This analysis identified:

**843 high-value customers at high risk of churn**

This segment represents a critical retention opportunity for the business.

---

## Key Insights

The analysis revealed several important churn patterns:

- Customers within their **first 6 months** show the highest churn rates.
- **Month-to-month contracts** are significantly more prone to churn than longer-term agreements.
- **Fiber optic internet customers** demonstrate higher churn rates compared with other service types.
- Customer satisfaction scores strongly correlate with churn behaviour.
- A segment of **843 high-value customers was identified as high churn risk**, representing a significant revenue retention opportunity.

---

## Business Implications

The findings suggest several potential strategies for telecom providers:

- Improve onboarding experiences for new customers during the first six months.
- Encourage migration from month-to-month contracts to longer-term agreements.
- Investigate service quality or pricing issues associated with fiber optic customers.
- Implement targeted retention campaigns for high-value at-risk customers.

---

## Repository Contents
telco power bi project.pbix  
Power BI dashboard file containing the full interactive report.

telco power bi project.pdf  
PDF export of the dashboard for quick viewing without opening Power BI.

telco.csv  
Dataset used for the churn analysis and dashboard development.

README.md  
Project documentation explaining the analysis, methodology, and insights.

## Author

**Serena Vyuha Chintala**

Reporting & Business Intelligence Analyst  

LinkedIn  
https://www.linkedin.com/in/serenavyuhachintala/
