# 📊 Data Warehouse and Power BI Project
![SQL](https://img.shields.io/badge/SQL-Data%20Modeling-red)
![SSIS](https://img.shields.io/badge/SSIS-ETL%20Orchestration-lightgrey)
![Power BI](https://img.shields.io/badge/Power%20BI-Data%20Analytics-yellow)
![DAX](https://img.shields.io/badge/DAX-Measures-blue)
![Sales](https://img.shields.io/badge/Sales-Analytics-orange)
![Release](https://img.shields.io/badge/Release-1-brightgreen)

Hi everyone! Welcome to the **Data Warehouse and Power BI Project** repository.

This project builds a complete **data warehouse** for sales analysis, from the raw operational database to the reports: it is built with **Microsoft SQL Server**, orchestrated by **SQL Server Integration Services (SSIS)**, and meant to feed **Power BI** dashboards.

**Quick navigation:** [The project in 30 seconds](#-the-project-in-30-seconds) · [Requirements](#-project-requirements) · [Architecture](#-architecture) · [Pipeline](#-data-orchestration) · [Roadmap](#-roadmap) · [Repository structure](#-repository-structure) · [How to run](#-how-to-run-the-scripts) · [Documentation](#-documentation)

---

## ⚡ The project in 30 seconds

| | |
|---|---|
| **The problem** | AdventureWorks keeps its sales data in an operational database (OLTP): many tables, no history, not made for analysis |
| **The solution** | A data warehouse that collects, cleans and organizes that data, and keeps its history |
| **The source** | SQL Server database `AdventureWorks2025` (15 tables: orders, customers, products, sales people, territories...) |
| **The method** | **Medallion architecture**: Bronze (raw) → Silver (clean) → Gold (star schema) |
| **The orchestration** | One SSIS pipeline, driven by a configuration table, refreshed every night by SQL Server Agent |
| **The goal** | Answer questions on **sales trends**, **product performance** and **customer behavior** |

### Where the project is (Release 1)

| Part                                   | Status          |
|----------------------------------------|-----------------|
| Source analysis and documentation      | ✅ Done         |
| Bronze layer (raw data)                | ✅ Done         |
| Quality checks and quarantine          | ✅ Done: column, structure and business rule screens; only unidentifiable rows are set aside |
| Error event schema (Kimball)           | ✅ Done: screen dimension, error event fact and detail fact, filled automatically |
| Audit dimension (Kimball)              | ✅ Done: `gold.dim_audit` tells how every fact row was loaded |
| Run log (audit of every run and step)  | ✅ Done         |
| Change Data Capture (incremental loads)| ✅ Done: 11 tables, deletes as soft delete |
| Silver layer (clean data, history)     | ✅ Done         |
| Gold layer (star schema)               | ✅ Done: fact table, 5 dimension views, small dimensions |
| Power BI dashboards                    | 🚧 In progress  |

---

## 🚀 Project Requirements

**Building the Data Warehouse (Data Engineering)**

**Objective**

Develop a modern data warehouse using SQL Server and SSIS for the ETL orchestration, to consolidate sales and orders data and enable analytical reporting and informed decision-making.

**Specifications**

* **Data Sources:** Import data from the SQL Server OLTP database AdventureWorks2025.
* **Data Quality:** Check and clean the data before analysis. Every error is recorded in a Kimball error event schema; only rows that cannot be identified go to a quarantine table.
* **Integration:** Data enrichment (a configuration table drives the load, derived columns) and denormalization, to provide an efficient star schema to BI tools and analytical queries.
* **Scope:** Keep the history of the data with SCD type 1 and 2, and detect anomalies with quality checks.
* **Documentation:** Provide clear documentation of the data model for business stakeholders and for the analytics team.

**BI: Analytics & Reporting (Data Analysis)**

**Objective**

Develop SQL-based analytics and Power BI reports that give detailed insight into:

* **Customer behavior**
* **Product performance**
* **Sales trends**

These insights give stakeholders the key business metrics for strategic decisions.

For the full analysis of the source system and the business rules, read the [Source System Analysis](Docs/Source_System_Analysis.md).

---

## 📐 Architecture

![Data Architectures Approach](Images/Data_Architectures_Approach.png)

I decided to build a **data warehouse** because the data is **highly structured** and comes from well-defined operational systems. A data warehouse is the best place to organize this kind of information, apply governance and keep the analytics consistent.

A practical reason is the **technology available to the customer**: SQL Server and SSIS. They are reliable, widely adopted and a natural fit for a classical data warehouse.

To design the **data pipeline** I used the **Medallion architecture**, because it is simple to understand, easy to maintain and scales well when new domains or sources are added. It separates the responsibilities and simplifies the whole ETL lifecycle:

| Layer      | What it holds                                                                               |
|------------|---------------------------------------------------------------------------------------------|
| 🥉 **Bronze** | Raw data **exactly as received** from the source: traceability and reproducibility        |
| 🥈 **Silver** | Cleaned and standardized data, with business rules, surrogate keys and history (SCD 1 and 2) |
| 🥇 **Gold**   | Analytics-ready **star schema**, optimized for reports, dashboards and queries            |

### Logical steps

![DWH_Medallion_Steps.png](Images/DWH_Medallion_Steps.png)

### High-level architecture

![DWH_Architecture_High_Level](Images/DWH_Architecture_High_Level.jpg)

The data warehouse is **orchestrated** by SQL Server Integration Services (**SSIS**) and **refreshed on a schedule** by **SQL Server Agent**.

### Workflow

![DWH_Architecture_DataFlow](Images/DWH_Architecture_DataFlow.png)

---

## 🎻 Data Orchestration

One SSIS pipeline runs the whole load, in this order:

![SSIS pipeline](Images/SSIS_Pipeline_Flow.png)

| Step | What happens                                                                              |
|-----:|-------------------------------------------------------------------------------------------|
| 1    | **Start Batch**: a new run is created, so every row can be traced to one execution        |
| 2    | **Get Config Objects**: the active tables are read from the configuration table           |
| 3    | **Bronze**: small tables are copied in full; the others receive only their changes (inserts, updates, deletes) from SQL Server CDC |
| 4    | **Silver**: for each table, the rows not yet processed are checked, cleaned, historized (SCD1/SCD2) and merged; a register records the last batch processed |
| 5    | **Gold**: the fact table is loaded from Silver                                            |
| 6    | **End Batch**: the run is closed as succeeded or failed (also on any error)               |

Every step of every run is written to a **run log** (`etl.load_audit`): status, duration, row counts and errors, from Bronze to Gold.

The pipeline contains **no business logic**: it only calls stored procedures. A new table is added with **one row in the configuration table**, without changing the package. Details in [SSIS Pipeline](Docs/SSIS_Pipeline.md).

---

## ✨ What makes it solid

| Feature                    | What it means                                                                                  |
|----------------------------|------------------------------------------------------------------------------------------------|
| **Metadata-driven**        | Objects, order, load type and on/off switch live in a configuration table                       |
| **Full and incremental**   | 4 small lookup tables are reloaded; the other 11 are loaded with **SQL Server Change Data Capture**: every change is captured from the transaction log, also when it is made by a script or is a delete |
| **Data quality**           | Quality screens of three types (column, structure, business rule); every error recorded in the error event schema; quarantine only for rows without a usable key; a stop when too many rows are bad |
| **History**                | SCD type 2 for product, customer and sales person; type 1 for everything else. The first version of a row covers the past (from `1900-01-01`), so old orders find the version that was valid on their date. The sales figures of the sales person (`sales_ytd`, `sales_last_year`) are type 1 inside the type 2 table |
| **Traceability**           | Every row carries the run (`batch_id`) and the load date                                        |
| **Run log (audit)**        | Every step of every run is logged: status, duration, row counts and errors                     |
| **Change detection**       | CDC tells which rows changed; in Silver a hash of each row tells whether a new version is needed. NULLs are part of the hash (`#`), so no change is lost |
| **Deletes**                | Soft delete: a row deleted in the source is flagged in Silver, excluded from the Gold fact, kept in the dimensions |
| **Recovery**               | Two bookmarks (`last_lsn`, `last_silver_batch_id`) move only when their step succeeds: a failed run is caught up by the next one |
| **Safe by design**         | Volume checks before every Bronze load: an empty or shrunken source, or a mass delete, stops the load and keeps the previous data |
| **Reconciliation**         | After every Bronze load the rows of the source and of Bronze are compared; differences are logged |

---

## 🗺 Roadmap

Release 1 delivers the full path from the source to the star schema. The next releases:

| Area                | Next step                                                                              |
|---------------------|----------------------------------------------------------------------------------------|
| **SSIS pipeline**   | Notifications on failure, Gold dimensions in the flow                                  |
| **Gold fact**       | Incremental load, a backup table before every reload, partitioning by order date       |
| **Quality**         | Automatic reconciliation of Gold, Silver and the source                                |
| **Power BI**        | Semantic model and dashboards on the star schema                                       |

---

## 📁 Repository structure

```
.
├── Docs/        Documentation (analysis, naming rules, pipeline)
├── Images/      Diagrams used in the documents
├── Scripts/
│   ├── ETL/       Database, schemas and configuration
│   │   ├── Audit/        Run log: runs, steps and their procedures
│   │   ├── CDC/          Change Data Capture on the source
│   │   ├── Error_Event/  Error event schema and quarantine
│   │   └── Profiling/    Source profiling
│   ├── Bronze/    Raw tables and the generic Bronze load
│   ├── Silver/    Clean tables
│   │   ├── Data_Quality/ One quality check per entity
│   │   └── Load/         One Silver load per entity
│   └── Gold/      Fact table, audit dimension, calendar, dimension views and Gold load
└── README.md
```

> The SSIS project files and the connection settings are not published. The pipeline is documented in [`Docs/SSIS_Pipeline.md`](Docs/SSIS_Pipeline.md).

---

## 🛠 How to run the scripts

The scripts are of two kinds, always in separate files:

| Prefix | Content |
|---|---|
| `DDL_` | Tables, views, sequences (the structure) |
| `usp_` | One stored procedure per file, named as the procedure |

The installation order is in [Installation Order](Docs/Installation_Order.md).

---

## 📚 Documentation

| Document                                                       | What you find                                                              |
|----------------------------------------------------------------|----------------------------------------------------------------------------|
| [Installation Order](Docs/Installation_Order.md)               | The order in which to run the scripts on an empty database                 |
| [Source System Analysis](Docs/Source_System_Analysis.md)   | The kick-off with the business and IT: ER diagram, business rules, load strategy, and the follow-up on Change Data Capture |
| [Naming Conventions](Docs/Naming_Conventions.md)                 | Every naming and design rule used in the data warehouse                    |
| [SSIS Pipeline](Docs/SSIS_Pipeline.md)                         | How the pipeline works, step by step                                       |
| [Data Quality](Docs/Data_Quality.md)                           | Quality screens, response policy and the Kimball error event schema         |

---

## 🧰 Tech stack

| Tool                              | Used for                                  |
|-----------------------------------|-------------------------------------------|
| Microsoft SQL Server (T-SQL)      | Data warehouse and stored procedures      |
| SQL Server Integration Services   | ETL orchestration                         |
| SQL Server Agent                  | Scheduled nightly refresh                 |
| Power BI and DAX                  | Reports and measures (in progress)        |
