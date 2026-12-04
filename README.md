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
<img width="584" height="417" alt="image" src="https://github.com/user-attachments/assets/bbc8d877-2e3a-48f7-af50-1169fb74c0c8" />

### 2. Databricks Workflow Execution
<img width="806" height="577" alt="image" src="https://github.com/user-attachments/assets/6e2f8f33-2866-49ab-8b44-667bd637a5c3" />

### 3. AI/BI Dashboard (3 Pages)
- **Page 1: Appointment Experience**
  <img width="901" height="458" alt="image" src="https://github.com/user-attachments/assets/e1a8bc5a-2fd1-4645-8a60-f6ebd77a6e01" />

- **Page 2: Doctors and Bed Use**
  <img width="904" height="483" alt="image" src="https://github.com/user-attachments/assets/9077f19a-88d9-4108-874c-3554d18ce7f2" />

- **Page 3: Billing and Collections**
  <img width="905" height="520" alt="image" src="https://github.com/user-attachments/assets/5b5e13fe-5503-446f-957f-66a14b67f42c" />

## 📋 Business Questions Answered

| # | Business Question | Answer / Key Finding | Source |
| :--- | :--- | :--- | :--- |
| **1** | **How many appointments were booked, completed, missed, or cancelled?** | **2,958** total valid appointments booked: **2,347** Completed (79.34%), **305** No-show (10.31%), and **306** Cancelled (10.34%). | `gold_appointment_performance` |
| **2** | **What is the average waiting time before a consultation?** | **18.45 minutes** overall across completed visits (Cardiology experiences the longest average wait at **23.0 minutes**). | `gold_appointment_performance` |
| **3** | **Which branch or department has the highest no-show rate?** | **Mumbai** has the highest branch no-show rate (**12.58%**), compared to Pune and Bengaluru (~9.1%–9.3%). | `gold_appointment_performance` |
| **4** | **Which doctors handle the highest workload?** | Evaluated across all **36** doctors using `SUM(total_appointments)` and `SUM(completed_appointments)` per physician (`doctor_name`) in `gold_doctor_workload`. | `gold_doctor_workload` |
| **5** | **What is the average consultation time for each doctor?** | Computed per doctor using weighted consultation time (`SUM(total_consultation_minutes) / SUM(completed_appointments)`), averaging ~15–25 minutes depending on specialty. | `gold_doctor_workload` |
| **6** | **Which ward types have the most admissions?** | Out of **676** valid inpatient admissions, **General Ward** accounts for the highest volume of admissions, followed by Semi-Private, Private, and ICU. | `gold_bed_utilization` |
| **7** | **What is the average length of stay in each ward type?** | Overall average stay is **84.9 hours** (~3.5 days), with **ICU** having the longest average stay at **147.4 hours** (~6.1 days). | `gold_bed_utilization` |
| **8** | **How many patients are admitted right now?** | Tracked via `SUM(currently_admitted)` in `gold_bed_utilization` (identifying all active inpatient records where `discharge_date IS NULL`). | `gold_bed_utilization` |
| **9** | **How much was billed, covered by insurance, and paid by patients?** | **₹42,389,839.91** total billed: **₹25,174,987.62** covered by insurance (59.39%), **₹12,702,556.98** paid by patients (29.97%), and **₹4,512,295.31** outstanding. | `gold_billing_summary` |
| **10** | **How much is outstanding for each branch?** | Total outstanding balance is **₹4,512,295.31**, with **Pune** holding the highest branch-level unpaid balance (~₹1.66M), followed by Bengaluru and Mumbai (~₹1.42M each). | `gold_billing_summary` |
| **11** | **Which insurance type has the lowest collection rate?** | **Self-Pay** has the lowest collection rate at **72.89%** (compared to **96.73%** for Corporate insurance and **89.36%** overall). | `gold_billing_summary` |
| **12** | **How many records were rejected and why?** | **147** total records quarantined across Silver rejected tables (26 patients, 50 appointments, 28 admissions, 43 billing) due to duplicate IDs, null keys, invalid statuses, or payment/date mismatches. | Silver rejected tables |
| **13** | **How much source data was successfully processed?** | **97.94%** (**6,971** valid rows out of **7,118** raw Bronze rows) passed validation, achieving **100% reconciliation** (`Bronze = Valid + Rejected`). | Bronze & Silver reconciliation |

## ⚙️ Assumptions & Design Constraints

| Item | Assumption | Impact if Different |
| :--- | :--- | :--- |
| **Patient key** | `patient_id` is unique | Patient counts and billing joins may be incorrect |
| **Appointment key** | `appointment_id` is unique | Appointment metrics may be overstated |
| **Admission key** | `admission_id` is unique | Bed use metrics may be overstated |
| **Bill key** | `bill_id` is unique | Revenue may be overstated |
| **Date format** | `yyyy-MM-dd` | Parsing rules must change if different |
| **Timestamp format** | `yyyy-MM-dd HH:mm:ss` | Timestamp parsing must change if different |
| **Optional links** | `appointment_id` in admissions, and `appointment_id` or `admission_id` in billing, are optional; emergency admissions have no appointment | Admission-to-appointment analysis covers only linked records |
| **Referential checks** | Silver does not check that a `patient_id` exists in patients; Gold uses a left join | Bills for unknown patients show the insurance type `UNKNOWN` |
| **Bed capacity** | The dataset has no bed capacity, so bed use is measured by distinct beds and stay hours | An occupancy rate needs a capacity table |
| **Load pattern** | Files are appended to the landing location | Replacing existing files requires an appropriate ingestion and refresh strategy |
| **Patient privacy** | The data is synthetic | Real patient data needs masking, access control, and governance |
| **Reporting** | AI/BI Dashboard is primary | Power BI can be used as an alternative |
