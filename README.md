# Hospital Patient Flow & Billing Analytics

An end-to-end data engineering project built on **Databricks** using **Medallion Architecture**, **PySpark**, **Delta Lake**, **Lakeflow Spark Declarative Pipelines (SDP)**, **Databricks Workflows**, and **AI/BI Dashboards**.

## 📌 Project Overview & Business Problem
A multi-branch hospital group operating in **Pune, Mumbai, and Bengaluru** tracks patients, outpatient appointments, inpatient bed admissions, and billing across four separate CSV files. Manual reporting left key operational questions unanswered and suffered from data quality issues (duplicate IDs, invalid timestamps, and payment mismatches).

This automated pipeline ingests raw files, enforces strict data-quality validation with quarantine tables, computes business KPIs, and delivers an interactive 3-page executive dashboard.

## 🏗️ Solution Architecture
`4 CSV Files (Unity Catalog Volume)` ➔ `Bronze (Auto Loader Streaming Tables)` ➔ `Silver (Validated, Valid & Rejected Tables)` ➔ `Gold (4 Aggregated Materialized Views)` ➔ `Databricks Workflows` ➔ `AI/BI Dashboard`

### Tech Stack
- **Platform & Governance:** Databricks, Unity Catalog (`healthcare.default`)
- **Ingestion & Processing:** Auto Loader (`cloudFiles`), PySpark, Lakeflow Spark Declarative Pipelines (SDP)
- **Storage:** Delta Lake (Streaming Tables & Materialized Views)
- **Orchestration:** Databricks Workflows (`healthcare_analytics_workflow`)
- **Reporting:** Databricks AI/BI Dashboard

## 🛡️ Data Quality & Silver Reconciliation
Every source dataset passes through a shared Silver validation layer that standardizes text/dates, flags duplicate business keys, and routes failed rows to `*_rejected` tables with detailed `validation_reason` codes:

| Dataset | Bronze Rows | Valid Silver Rows | Rejected Rows | Reconciliation |
| :--- | :---: | :---: | :---: | :---: |
| **Patients** | 606 | 580 | 26 | 100% |
| **Appointments** | 3,008 | 2,958 | 50 | 100% |
| **Admissions** | 704 | 676 | 28 | 100% |
| **Billing** | 2,800 | 2,757 | 43 | 100% |

## 📊 Key Business Insights
- **Appointment Experience:** **2,958** valid visits with a **10.31%** overall no-show rate (highest in Mumbai at 12.58%) and an average wait time of **18.45 minutes** (Cardiology longest at 23.0 mins).
- **Doctors & Bed Utilization:** **676** valid inpatient admissions across **36** doctors, with an overall average length of stay of **84.9 hours** (**147.4 hours** in ICU).
- **Billing & Collections:** **₹42,389,839.91** total billed with an **89.36%** collection rate (**₹4,512,295.31** outstanding). Corporate insurance had the highest collection rate (**96.73%**), while Self-Pay was lowest (**72.89%**).

## 📸 Pipeline, Orchestration & Dashboard Previews

### 1. Lakeflow SDP Dependency Graph
![Pipeline Graph](screenshots/pipeline_graph.png)

### 2. Databricks Workflow Execution
![Workflow Run](screenshots/workflow_run.png)

### 3. AI/BI Dashboard (3 Pages)
- **Page 1: Appointment Experience**
  ![Dashboard Page 1](screenshots/dashboard_page1_appointments.png)
- **Page 2: Doctors and Bed Use**
  ![Dashboard Page 2](screenshots/dashboard_page2_doctors_beds.png)
- **Page 3: Billing and Collections**
  ![Dashboard Page 3](screenshots/dashboard_page3_billing.png)

