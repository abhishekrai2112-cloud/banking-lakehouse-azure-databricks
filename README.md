# Banking Customer 360 & Loan Risk Lakehouse
### Legacy SSIS / SQL Server to Azure Databricks Medallion Architecture

![Azure](https://img.shields.io/badge/Azure-ADF%20%7C%20ADLS%20Gen2%20%7C%20Synapse-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-PySpark%20%7C%20Delta%20Lake-FF3621?style=flat-square&logo=databricks&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Executive%20Dashboard-F2C811?style=flat-square&logo=powerbi&logoColor=black)

---

## 📌 Project Overview
This project demonstrates an end-to-end **Legacy-to-Cloud Data Modernization** for a Retail Bank. It migrates traditional **SQL Server / SSIS ETL workloads** into a governed, incremental **Azure Databricks Lakehouse** using the **Medallion Architecture (Bronze → Silver → Gold)**, with PII masking, SCD Type 2 dimensions, loan delinquency marts, and a Power BI executive dashboard.

> **Data Privacy Note:** All datasets used in this repository are **synthetic / anonymized banking records** generated for portfolio purposes. No real client data, credentials, or confidential bank PII are stored here.

---

## 🎯 Business Problem Statement
The bank's legacy SQL Server/SSIS warehouse processed customer, account, transaction, and loan data through nightly batch jobs taking **4+ hours**. Key business issues:
- **Siloed Data:** Customer profiles, KYC status, transactions, and loan delinquency (DPD) lived in separate schemas.
- **SLA Breaches:** Full-load nightly ETL delayed morning risk and branch performance reporting.
- **PII Risk:** Sensitive columns (PAN, email, customer name) were staged in plaintext without masking.
- **High Cost:** On-prem SQL Server licensing and monolithic SSIS packages could not scale for 1.5M+ daily transactions.

**Solution:** Incremental ingestion via **Azure Data Factory** into **ADLS Gen2 (Bronze)**, PySpark transformations in **Databricks (Silver/Gold)** with **Delta Lake**, Unity Catalog governance, and **Power BI** dashboards.

---

## 🏗️ Architecture Flow

```text
[SQL Server / CSV Feeds]
        │
        ▼ (Azure Data Factory + Integration Runtime)
[ADLS Gen2 — Bronze Layer] (Raw Delta Tables + Audit Columns)
        │
        ▼ (Databricks PySpark + Delta MERGE)
[Silver Layer] (Cleansed, Deduplicated, PII Masked, SCD Type 2 Customer)
        │
        ▼ (PySpark Star Schema + Incremental Aggregations)
[Gold Layer] (Fact Transactions, Fact Loan Delinquency, Mart Customer 360)
        │
        ├──► [Power BI] Executive Customer 360 & Loan Risk Dashboard
        └──► [AI/GenAI Ready] Governed Gold Data for Embeddings / Vector DB
