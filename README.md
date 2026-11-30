# SQL Data Warehouse and Analytics Project

A SQL Server data warehouse project focused on integrating, cleaning, and transforming sales data from CRM and ERP source systems using the Medallion Architecture.

## Project Overview

The goal of this project is to build a modern data warehouse that consolidates data from multiple source systems and prepares it for analytical reporting and business insights.

The project follows a structured ETL pipeline and uses three layers: Bronze, Silver, and Gold.

## Data Architecture

### Bronze Layer
- Stores raw data from CRM and ERP source systems.
- Loads source CSV files into SQL Server.
- Maintains data in its original format.

### Silver Layer
- Performs data cleaning and standardization.
- Handles data quality issues.
- Integrates data from multiple source systems.

### Gold Layer
- Contains business-ready data.
- Uses Fact and Dimension tables.
- Follows Star Schema modeling for analytical queries.

## Tech Stack

- Microsoft SQL Server
- T-SQL
- SQL Server Management Studio (SSMS)
- ETL
- Data Warehousing
- Medallion Architecture
- Star Schema

## Repository Structure

```text
sql-data-warehouse-project/
│
├── 00_setup/
├── 01_datasets/
│   ├── source_crm/
│   └── source_erp/
│
├── 02_docs/
│
├── 03_scripts/
│   ├── bronze/
│   ├── silver/
│   └── gold/
│
├── 04_tests/
│
├── LICENSE
└── README.md
```

## Key Objectives

- Integrate CRM and ERP datasets.
- Build structured ETL pipelines.
- Clean and transform raw data.
- Design fact and dimension tables.
- Prepare data for customer behavior, product performance, and sales trend analysis.

## Project Status

Learning and implementation in progress.

## Original Project & Credits

This repository is based on the SQL Data Warehouse project by **Data With Baraa**.

Original Repository: https://github.com/DataWithBaraa/sql-data-warehouse-project

YouTube: https://www.youtube.com/@datawithbaraa

The original MIT License and attribution are retained.