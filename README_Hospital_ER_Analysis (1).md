# 🏥 Hospital ER Analysis | Power BI

> **An interactive Power BI dashboard for analyzing Emergency Room patient flow, wait times, satisfaction, referrals, admissions, demographics, and demand patterns.**

[![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/DAX-Analytics-4472C4)](https://learn.microsoft.com/dax/)
[![Healthcare Analytics](https://img.shields.io/badge/Domain-Healthcare%20Analytics-2E8B57)](#)

---

## 📊 Dashboard Preview

### Consolidated View

The main dashboard brings the core Emergency Room KPIs and analysis together for a quick operational overview.

<p align="center">
  <img src="Dashboard/02_Consolidated_View.png" alt="Hospital ER Analysis - Consolidated View" width="95%">
</p>

---

### Monthly View

The Monthly View focuses on patient volume, wait time, satisfaction, referrals, admissions, demographics, and demand patterns across time.

<p align="center">
  <img src="Dashboard/01_Monthly_View.png" alt="Hospital ER Analysis - Monthly View" width="95%">
</p>

---

### Patient Details

The Patient Details page provides a granular view of individual patient records for deeper investigation.

<p align="center">
  <img src="Dashboard/03_Patient_Details.png" alt="Hospital ER Analysis - Patient Details" width="95%">
</p>

---

### Key Insights

The Key Insights page summarizes the major findings identified from the Emergency Room analysis.

<p align="center">
  <img src="Dashboard/04_Key_Insights.png" alt="Hospital ER Analysis - Key Insights" width="95%">
</p>

---

## 🎯 Project Objective

The objective of this project is to use Power BI to transform Emergency Room patient data into an interactive analytical dashboard that helps stakeholders understand:

- Patient demand and volume
- Waiting time and patient experience
- Admission patterns
- Department referrals
- Patient demographics
- Peak demand periods
- Operational trends

The dashboard is designed as a decision-support tool rather than simply a collection of visualizations.

---

## 📌 Key KPIs

| KPI | Purpose |
|---|---|
| **Total Patients** | Measures overall Emergency Room visit volume |
| **Average Wait Time** | Measures the average time patients wait before treatment |
| **Average Satisfaction Score** | Provides an indicator of patient experience |
| **Patients Referred** | Measures the number of visits resulting in department referrals |
| **Admissions** | Tracks patients admitted for further treatment |
| **Discharges** | Tracks patients treated and discharged |

---

## 🔍 Key Business Questions

### Patient Experience
- What is the average patient wait time?
- How does patient satisfaction vary with Emergency Room activity?
- Which periods experience higher patient demand?

### Operations
- Which days and hours experience the highest patient volume?
- When should operational capacity be closely monitored?
- How are admissions distributed across patient visits?

### Referrals
- Which departments receive the most referrals?
- How significant is referral activity within total patient visits?

### Demographics
- Which age groups contribute the highest patient volumes?
- What does the patient demographic distribution look like?

---

# 📑 Dashboard Pages

## 1. Monthly View

The Monthly View provides a detailed look at Emergency Room activity across the reporting period.

### Analysis includes

- Patient volume
- Average wait time
- Patient satisfaction
- Referral activity
- Admission status
- Age-group distribution
- Wait-time status
- Gender distribution
- Department referrals
- Race distribution
- Day-wise patient volume
- Hour × day demand patterns

This page is intended for identifying operational trends and changes in patient demand.

---

## 2. Consolidated View

The Consolidated View provides an executive-level summary of the Emergency Room.

It brings together the major KPIs and analytical dimensions so that users can quickly evaluate:

- Patient volume
- Wait times
- Satisfaction
- Referrals
- Admissions
- Demographics
- Demand patterns

---

## 3. Patient Details

The Patient Details page provides granular patient-level information.

It allows users to move from summarized dashboard metrics to individual records for further investigation.

The analysis includes fields such as:

- Patient ID
- Admission date
- Gender
- Age
- Race
- Department referral
- Admission status
- Satisfaction score
- Wait time

---

## 4. Key Insights

The Key Insights page converts the dashboard analysis into concise findings that can be used to understand the main operational patterns in the Emergency Room.

The page focuses on:

- Patient volume
- Waiting time
- Patient satisfaction
- Referral patterns
- Peak demand
- Demographic distribution
- Admission outcomes

---

# 💡 Key Findings

The analysis covers **19 months of Emergency Room activity**, from **April 2023 to October 2024**, and contains **9,216 patient visits**.

### Patient Experience

- Average patient wait time: **35.3 minutes**
- Average satisfaction score: **4.99 / 10**

These metrics provide a starting point for evaluating the relationship between Emergency Room demand, waiting time, and patient experience.

### Referral Analysis

- **5,400 patients** did not require a department referral.
- **General Practice** recorded the highest number of referrals with **1,840 cases**.
- **Orthopedics** followed with **995 referrals**.
- **Physiotherapy** recorded **276 referrals**.
- **Cardiology** recorded **248 referrals**.

### Peak Demand

The highest patient volumes were observed on:

| Day | Patient Visits |
|---|---:|
| Monday | **1,377** |
| Saturday | **1,322** |
| Tuesday | **1,318** |

The analysis also identifies **11 AM, 1 PM, 7 PM, and 11 PM** as notable high-volume hours.

### Age Distribution

The **30–39 age group** represented the largest patient segment with **1,200 visits**, followed by the **20–29 age group** with **1,188 visits**.

### Admission Outcomes

The analysis recorded:

- **4,612 admissions**
- **4,604 treated/discharged visits**

The near-even distribution provides an important view of Emergency Room patient outcomes.

---

# ⚙️ Power BI Features Demonstrated

This project demonstrates practical Power BI and business intelligence capabilities, including:

- KPI cards
- Interactive slicers
- DAX measures
- Data modeling
- Time-based analysis
- Matrix / heatmap analysis
- Conditional visual analysis
- Patient-level detail tables
- Dashboard navigation
- Data storytelling
- Interactive filtering

---

# 🧮 DAX & Analytical Logic

DAX was used to build the measures required for the dashboard and KPI analysis.

The project includes calculations for areas such as:

- Patient counts
- Average wait time
- Average satisfaction
- Referral analysis
- Admission analysis
- Time-based analysis
- Percentage comparisons

> Detailed measures can be documented separately in `DAX/Measures.md`.

---

# 🛠️ Tools & Technologies

| Technology | Purpose |
|---|---|
| **Power BI** | Dashboard development and visualization |
| **DAX** | KPI calculations and analytical measures |
| **Power Query** | Data preparation and transformation |
| **Data Modeling** | Structuring the analytical model |
| **CSV** | Source data |
| **GitHub** | Versioning and portfolio documentation |

---

# 📐 Analytical Workflow

```text
Raw ER Data
     │
     ▼
Data Preparation
     │
     ▼
Data Modeling
     │
     ▼
DAX Measures
     │
     ▼
KPI Development
     │
     ▼
Exploratory Analysis
     │
     ▼
Interactive Power BI Dashboard
     │
     ▼
Key Findings
     │
     ▼
Operational Insights
```

---

# 💼 Business Value

The dashboard can help hospital stakeholders investigate:

- Peak Emergency Room demand
- Potential staffing pressure periods
- Patient waiting-time patterns
- Patient experience indicators
- Department referral demand
- Admission patterns
- Demographic demand distribution

The overall goal is to connect operational data with practical decision-making.

---

# 📁 Repository Structure

```text
Hospital-ER-Analysis-PowerBI/
│
├── README.md
│
├── PowerBI/
│   └── Hospital_Analysis.pbix
│
├── Dashboard/
│   ├── 01_Monthly_View.png
│   ├── 02_Consolidated_View.png
│   ├── 03_Patient_Details.png
│   └── 04_Key_Insights.png
│
├── DAX/
│   └── Measures.md
│
└── Dataset/
    └── README.md
```

---

# ⭐ Project Highlights

- 🏥 Healthcare / Emergency Room analytics
- 📊 Interactive Power BI dashboard
- 👥 9,216 patient visits analyzed
- 📅 19 months of Emergency Room activity
- ⏱️ Wait-time analysis
- 😊 Patient satisfaction analysis
- 🔄 Admission and discharge analysis
- 🏥 Department referral analysis
- 👨‍👩‍👧 Demographic analysis
- 🕐 Day and hour demand analysis
- 🧮 DAX-based KPI development
- 📈 Business-focused data storytelling

---

## 👨‍💻 Author

**Shreyas Samrutwar**

**Data Analyst | Power BI | SQL | Python**

---

> **This project demonstrates how Power BI can transform operational healthcare data into an interactive analytical solution for understanding patient demand, service efficiency, and Emergency Room performance.**
