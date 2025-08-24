# SSIS Sales Data ETL Demo

## Overview
This project demonstrates a small but realistic **ETL pipeline** built using **SQL Server Integration Services (SSIS)**.  
It simulates a common data engineering scenario: ingesting daily CSV sales data, validating and cleaning it, handling errors, and loading only valid rows into a SQL Server database.  

The pipeline also includes **incremental loads** and **logging**, making it closer to what you would expect in a real-world setup.  

---

## Features
- **Extract**: Reads daily sales CSV files from a source folder.  
- **Transform**:  
  - Converts missing quantities → `0`  
  - Converts invalid prices → `0.00`  
  - Validates dates → bad rows redirected to error file  
- **Load**: Inserts only new rows into the `Sales_Cleaned` table.  
- **Error Handling**: Invalid rows redirected into `error_rows.csv` for review.  
- **Logging**: Each pipeline run logs row counts, errors, and status into `ETL_RunLog` table.  

---
## Project Structure
ssis-sales-etl-demo/
│
├── ETL_SalesData.dtsx # Main SSIS package
├── data/
│ ├── sales_data_2025-08-01.csv # Sample input file
│ ├── sales_data_2025-08-02.csv
│ └── error_rows.csv # Example error output
├── sql/
│ ├── create_sales_table.sql # Destination table
│ ├── create_log_table.sql # Logging table
│ └── query_reports.sql # Example reporting queries
├── docs/
│ └── architecture.png # ETL flow diagram
└── README.md

## Database Setup

### Sales Table
```sql
CREATE TABLE Sales_Cleaned (
    OrderId INT PRIMARY KEY,
    Product NVARCHAR(100),
    Quantity INT,
    Price DECIMAL(10,2),
    OrderDate DATE,
    LoadDate DATETIME DEFAULT GETDATE()
);

CREATE TABLE ETL_RunLog (
    RunId INT IDENTITY(1,1) PRIMARY KEY,
    PackageName NVARCHAR(100),
    StartTime DATETIME,
    EndTime DATETIME,
    RowsInserted INT,
    RowsRejected INT,
    Status NVARCHAR(20)
);