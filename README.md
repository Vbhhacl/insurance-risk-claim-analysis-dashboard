# Insurance Risk & Claims Analysis Dashboard

## Project Overview
This project is a **Power BI interactive dashboard** designed to help an insurance company analyze car insurance policies and claims. The goal is to provide a **centralized, data-driven view** of policyholder behavior, claim patterns, and risk factors, enabling informed business decisions.

Currently, policy and claims data are scattered across multiple sources, making it difficult for stakeholders to track performance and identify trends. This dashboard consolidates data into **key metrics and visualizations** to support risk assessment, customer segmentation, and policy optimization.

## Business Requirements
The dashboard delivers insights through the following **KPIs**:
* **Total Policies:** Size of the active customer base.
* **Total Claim Amount:** Overall financial impact of claims.
* **Claim Frequency:** How often claims are made.
* **Average Claim Amount:** Assess claim severity and risk exposure.
* **Gender-wise Total Policies:** Customer distribution across genders.

## Data Overview
The dataset contains detailed information about policyholders, their vehicles, and claims history. Key attributes include:
* **Demographics:** Birthdate, Gender, Marital Status, Education, Household Income, Parental Status.
* **Vehicle Information:** Car Make, Model, Color, Year, Usage Type (Personal, Commercial, Commute), Coverage Zone.
* **Claims Data:** Claim Amount, Claim Frequency, Kids Driving.

These fields enable segmentation, risk profiling, and identification of patterns across customer and vehicle attributes.

## Visualizations
The dashboard provides **dynamic, interactive visualizations** to explore policies and claims:

*  **By Car Use (Donut Chart):** Policies and claims by usage type.
*  **By Car Make (Bar Chart):** Identify high-risk car brands.
*  **By Coverage Zone (Donut Chart):** Regional analysis of claims.
*  **By Age Group (Histogram):** Assess which age brackets file more claims.
*  **By Car Year (Area Chart):** Impact of car age on claims.
* **By Kids Driving (Ribbon Chart):** Household risk analysis with young drivers.
* **By Education (Pie Chart):** Correlation of education with insurance adoption.
* **By Education & Marital Status (Matrix Heat Grid):** Combined effect on claims and policies.

*All visuals are built around two dynamic measures: **Total Policies** and **Total Claim Amount**, enabling effective filtering, comparison, and segmentation.*
<img width="1918" height="1032" alt="INSURANCE RISK " src="https://github.com/user-attachments/assets/34c14b9b-582b-4e3a-8de4-446b80caf953" />

## Business Value
* **Risk Assessment:** Identify high-risk customer segments and vehicle types.
* **Claims Analysis:** Monitor claim frequency and severity.
* **Customer Segmentation:** Tailor policies based on demographics, vehicle use, and household profile.
* **Premium Optimization:** Design data-driven pricing strategies.
* **Fraud Detection:** Spot unusual claim patterns based on demographics and vehicle attributes.

## Tools & Technologies
* **Power BI Desktop:** Data visualization and dashboard creation.
* **DAX (Data Analysis Expressions):** For dynamic calculations and measures.
* **Data Cleaning & Transformation:** Power Query and modeling.

## How to Use
1.  Load the dataset into Power BI.
2.  Use slicers and filters to explore specific demographics, car types, or geographic zones.
3.  Interact with charts to uncover insights about claims, risk, and policy distribution.
4.  Export dashboards for stakeholder presentations and reports.

## Dataset Fields Summary

| Field | Description | Business Use |
| :--- | :--- | :--- |
| **ID** | Unique policyholder identifier | Track individual records |
| **Birthdate** | Date of birth | Age-based risk profiling |
| **Car Color** | Vehicle color | Explore patterns, fraud detection |
| **Car Make/Model** | Vehicle brand & model | Assess claim frequency & cost |
| **Car Use** | Personal/Commercial/Commute | Risk-based pricing |
| **Car Year** | Year of manufacture | Vehicle age vs claim risk |
| **Coverage Zone** | Geographic risk area | Regional risk analysis |
| **Education** | Highest education level | Segmentation & marketing |
| **Gender** | Male/Female/Other | Demographic analysis |
| **Marital Status** | Single/Married/Divorced | Risk profiling |
| **Parent** | Has children | Household driving behavior |
| **Claim Amt** | Total claim cost | KPI for financial impact |
| **Claim Freq** | Number of claims | KPI for risk frequency |
| **Household Income** | Annual income | Customer segmentation |
| **Kids Driving** | Number of licensed kids | Family risk assessment |

## Author
**Vaibhavi Halloli**

This project is for **educational and professional portfolio purposes**. All data is anonymized for privacy.

MIT License
