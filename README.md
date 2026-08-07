# 🏥 Hospital Emergency Room Analysis | Power BI

> **An interactive Power BI analytics solution designed to analyze Emergency Room patient flow, wait times, satisfaction, referrals, admissions, demographics, and operational demand patterns.**

---

## 📊 Project Overview

The **Hospital Emergency Room Analysis** project uses Power BI to analyze patient visits and identify patterns in emergency department activity, service efficiency, patient satisfaction, referral requirements, and admission outcomes.

The analysis covers **19 months of Emergency Room activity from April 2023 to October 2024**, with **9,216 unique patient visits**.

The dashboard is designed to help hospital stakeholders understand patient demand, identify operational pressure points, and support data-driven decisions around staffing, resource allocation, and emergency department operations.

---

## 🎯 Business Objectives

The project focuses on answering key operational and patient-service questions:

* How many patients are visiting the Emergency Room?
* When does patient demand reach its highest levels?
* How long do patients wait before receiving treatment?
* How satisfied are patients with their experience?
* Which departments receive the most referrals?
* What proportion of patients are admitted versus discharged?
* Which age groups represent the largest patient population?
* How does patient volume vary across days and hours?
* What demographic patterns can be observed across patient visits?

---

# 📌 Key Performance Indicators

| KPI                            | Description                                       |
| ------------------------------ | ------------------------------------------------- |
| **Total Patients**             | Total number of Emergency Room visits             |
| **Average Wait Time**          | Average time patients wait before treatment       |
| **Average Satisfaction Score** | Average patient satisfaction rating               |
| **Patients Referred**          | Number of patients requiring department referrals |
| **Admissions**                 | Number of patients admitted for further treatment |
| **Discharges**                 | Number of patients treated and discharged         |

---

# 📊 Dashboard Preview

### Monthly View

![Monthly View](Dashboard/Monthly_View.png)

The Monthly View provides a time-based perspective of Emergency Room activity, including patient volume, wait time, satisfaction, referrals, admission status, age groups, and hourly demand.

---

### Consolidated View

![Consolidated View](Dashboard/Consolidated_View.png)

The Consolidated View brings the major Emergency Room KPIs and analytical dimensions together into a single overview for quick performance assessment.

---

### Patient Details

![Patient Details](Dashboard/Patient_Details.png)

The Patient Details page provides granular patient-level information for deeper investigation and filtered analysis.

---

### Key Insights

![Key Insights](Dashboard/Key_Insights.png)

The Key Insights page summarizes the major findings from the analysis and translates the dashboard results into operational observations.

---

# 📑 Dashboard Pages

## 1. Monthly View

The Monthly View focuses on understanding how Emergency Room activity changes over time.

### Analysis includes:

* Average patient wait time
* Patient referrals
* Patient satisfaction
* Total patient volume
* Admission status
* Patient age groups
* Wait-time status
* Gender distribution
* Department referrals
* Race distribution
* Day-wise patient volume
* Hour × day patient demand

This page provides a detailed view of patient flow and operational patterns throughout the reporting period.

---

## 2. Consolidated View

The Consolidated View provides a centralized summary of Emergency Room performance.

It combines the major KPIs and analytical dimensions into an executive-level dashboard that allows stakeholders to quickly assess:

* Patient volume
* Wait times
* Satisfaction
* Referral activity
* Admission outcomes
* Demographics
* Demand patterns

---

## 3. Patient Details

The Patient Details page provides access to granular patient-level records.

This allows users to move from aggregated dashboard metrics into detailed records for further investigation.

The underlying dataset contains fields covering:

* Patient ID
* Admission date
* Gender
* Age
* Race
* Department referral
* Admission status
* Satisfaction score
* Wait time

---

## 4. Key Insights

The Key Insights page converts the dashboard analysis into concise business findings.

It summarizes the most important observations around:

* Patient wait time
* Patient satisfaction
* Referral patterns
* Peak demand
* Patient demographics
* Race distribution
* Admission outcomes

---

# 🔍 Key Business Questions

The dashboard was designed around practical Emergency Room operational questions.

### Patient Experience

* What is the average patient wait time?
* How does patient satisfaction compare with service demand?
* Which periods experience higher patient volumes?

### Operations

* Which days have the highest patient demand?
* Which hours require greater operational capacity?
* How balanced are admissions and discharges?

### Referrals

* Which departments receive the highest number of referrals?
* What proportion of patients require referrals?

### Demographics

* Which age groups account for the highest patient volumes?
* What does the patient demographic distribution look like?

---

# 💡 Key Insights

The analysis produced several notable findings.

### Patient Volume

The dataset contains **9,216 unique patient visits** across the 19-month reporting period.

### Wait Time & Satisfaction

Patients experienced an average wait time of **35.3 minutes**, while the average patient satisfaction score was **4.99 out of 10**.

This indicates an opportunity to investigate the relationship between waiting time and overall patient experience.

### Referral Patterns

**5,400 patients** completed their visit without requiring a referral.

Among referred patients, **General Practice** recorded the highest number of referrals with **1,840 cases**, followed by:

* Orthopedics — **995**
* Physiotherapy — **276**
* Cardiology — **248**

### Peak Demand

The highest patient volumes were observed on:

1. **Monday — 1,377 patients**
2. **Saturday — 1,322 patients**
3. **Tuesday — 1,318 patients**

The busiest hours were identified as:

* **11 AM**
* **1 PM**
* **7 PM**
* **11 PM**

These periods may warrant closer consideration when planning staffing and resource allocation.

### Patient Demographics

The **30–39 age group** represented the largest patient segment with **1,200 visits**, followed by the **20–29 age group** with **1,188 visits**.

### Admission Outcomes

The Emergency Room recorded:

* **4,612 admissions**
* **4,604 non-admissions/discharges**

This represents an almost evenly balanced admission outcome.

---

# ⚙️ Power BI Features Demonstrated

This project demonstrates practical Power BI capabilities including:

* KPI cards
* Interactive slicers
* Time-based analysis
* Matrix / heatmap analysis
* Conditional visual analysis
* Drill-down style exploration
* Detailed patient-level tables
* Dashboard navigation
* Data storytelling
* DAX-based calculations
* Data modeling
* Interactive dashboard design

---

# 🧮 DAX & Analytical Calculations

DAX was used to create the analytical measures required for the dashboard, including calculations related to:

* Patient counts
* Average wait time
* Average satisfaction
* Referral counts
* Admission analysis
* Time-based analysis
* Percentage-based comparisons

Detailed DAX measures can be documented separately in:

**`DAX/Measures.md`**

---

# 🛠️ Tools & Technologies

| Tool              | Purpose                                 |
| ----------------- | --------------------------------------- |
| **Power BI**      | Dashboard development and visualization |
| **DAX**           | Measures and analytical calculations    |
| **Power Query**   | Data preparation and transformation     |
| **Data Modeling** | Structuring data for analysis           |
| **CSV**           | Source dataset                          |
| **GitHub**        | Project documentation and portfolio     |

---

# 📈 Analytical Approach

The project follows a structured analytics workflow:

```text
Raw Patient Data
       ↓
Data Preparation
       ↓
Data Modeling
       ↓
DAX Calculations
       ↓
KPI Development
       ↓
Exploratory Analysis
       ↓
Interactive Dashboard
       ↓
Business Insights
       ↓
Operational Recommendations
```

---

# 💼 Business Value

The analysis can support Emergency Room management in identifying areas that may require operational attention.

Potential applications include:

* Staffing around high-demand periods
* Resource allocation
* Monitoring patient wait times
* Improving patient experience
* Understanding referral demand
* Monitoring admission patterns
* Planning capacity around peak hours

The dashboard therefore connects **patient-level data with operational decision-making** rather than functioning only as a visualization report.

---

# ⭐ Project Highlights

* 📊 Interactive Power BI dashboard
* 🏥 Healthcare / Emergency Room analytics
* 📈 19 months of patient visit data
* 👥 9,216 patient visits analyzed
* ⏱️ Wait-time analysis
* 😊 Patient satisfaction analysis
* 🔄 Admission vs. discharge analysis
* 🏥 Department referral analysis
* 👨‍👩‍👧 Age and demographic analysis
* 🕐 Day and hour demand analysis
* 🔎 Patient-level detail analysis
* 🧮 DAX-based KPIs
* 📑 Business-focused insights

---

# 👨‍💻 Author

**Shreyas Samrutwar**

**Data Analyst | Power BI | SQL | Python**

---

## ⭐ Portfolio Project

This project demonstrates the use of **Power BI, DAX, data modeling, visualization, and business analysis** to transform operational healthcare data into an interactive decision-support dashboard.
