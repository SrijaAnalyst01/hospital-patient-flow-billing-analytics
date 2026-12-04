# Hospital Patient Flow & Billing Analytics

An end-to-end data engineering project built on **Databricks** using **Medallion Architecture**, **PySpark**, **Delta Lake**, **Lakeflow Spark Declarative Pipelines (SDP)**, **Databricks Workflows**, and **AI/BI Dashboards**.

## 📌 Project Overview & Business Problem
A multi-branch hospital group operating in **Pune, Mumbai, and Bengaluru** tracks patients, outpatient appointments, inpatient bed admissions, and billing across four separate CSV files. Manual reporting left key operational questions unanswered and suffered from data quality issues (duplicate IDs, invalid timestamps, and payment mismatches).

This automated pipeline ingests raw files, enforces strict data-quality validation with quarantine tables, computes business KPIs, and delivers an interactive 3-page executive dashboard.

## 🏗️ Solution Architecture
<img width="642" height="556" alt="image" src="https://github.com/user-attachments/assets/042e7ee1-5521-4078-9ac8-c99b4626d88b" />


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
<img width="559" height="232" alt="image" src="https://github.com/user-attachments/assets/148f09be-86f4-41cc-a7d0-e613200b0634" />
<img width="532" height="227" alt="image" src="https://github.com/user-attachments/assets/b879c2c0-488d-49da-91f4-200c25f8c998" />


### 2. Databricks Workflow Execution
![Workflow Run](screenshots/workflow_run.png)

### 3. AI/BI Dashboard (3 Pages)
- **Page 1: Appointment Experience**
  <img width="901" height="458" alt="image" src="https://github.com/user-attachments/assets/e1a8bc5a-2fd1-4645-8a60-f6ebd77a6e01" />

- **Page 2: Doctors and Bed Use**
  <img width="904" height="483" alt="image" src="https://github.com/user-attachments/assets/9077f19a-88d9-4108-874c-3554d18ce7f2" />

- **Page 3: Billing and Collections**
  <img width="905" height="520" alt="image" src="https://github.com/user-attachments/assets/5b5e13fe-5503-446f-957f-66a14b67f42c" />


