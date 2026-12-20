# sql-data-warehouse-project
Building a modern data warehouse with SQL Server, including ETL processes, data modeling, and analytics.
# Data Warehouse and Analytics Project

Welcome to the **Data Warehouse and Analytics Project** repository!  
This project demonstrates a comprehensive data warehousing and analytics solution, from building a SQL Server data warehouse to generating actionable insights. Designed as a portfolio project, it follows industry best practices in data engineering, ETL, data modeling, and documentation.

## Architecture Overview

This repository follows a medallion-style SQL Server data warehouse design:

* **Bronze Layer:** Raw ingestion of source CRM and ERP datasets with minimal transformation.
* **Silver Layer:** Data cleansing, standardization, deduplication, and enrichment via stored procedures.
* **Gold Layer:** Business-ready dimensional modeling (star schema with fact and dimension tables) for analytics and reporting.

## Repository Structure

```text
sql-data-warehouse-project/
├── datasets/       # Source CRM and ERP sample files
├── docs/           # Architecture diagrams, data catalog, and data flow docs
├── scripts/        # Database setup, DDL, load scripts, and stored procedures
│   ├── bronze/
│   ├── silver/
│   └── gold/
├── tests/          # Data quality and validation SQL checks
├── LICENSE
└── README.md
```

## Getting Started

1. **Create database and schemas:** Run the initialization scripts under `scripts/` in SQL Server Management Studio (SSMS) or Azure Data Studio.
2. **Load Bronze layer:** Execute the Bronze DDL and load stored procedure using the files in `datasets/`.
3. **Transform to Silver layer:** Run the Silver DDL and cleansing/load stored procedure.
4. **Build Gold layer:** Create the Gold views/tables for dimension and fact modeling.
5. **Validate:** Run the checks in `tests/` to verify row counts, keys, and data quality.

## Reference

Walkthrough inspired by [Data with Baraa](https://www.youtube.com/@DataWithBaraa) — *SQL Data Warehouse from Scratch*.

## License

This project is licensed under the [MIT License](LICENSE).
