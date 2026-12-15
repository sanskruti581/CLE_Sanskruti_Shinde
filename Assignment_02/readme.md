# Week 02 – PySpark and Databricks Fundamentals

## Overview

This assignment was completed as part of the **Celebal Technologies CLE Data Engineering Training**. It focuses on learning Databricks, PySpark fundamentals, data processing and the implementation of Medallion Architecture.

## Topics Covered

### 1. Databricks Fundamentals
- Databricks Workspace, Compute, Catalog and Notebooks
- Unity Catalog and Three-Level Namespace
- Tables and Volumes
- SparkSession and SparkContext

### 2. PySpark and Bronze Layer
- CSV and JSON data ingestion
- Schema inference and explicit schema definition
- PySpark DataFrame operations
- Data ingestion metadata
- Delta tables and write modes

### 3. Silver Layer – Data Cleaning and Transformation
- NULL value identification and handling
- Data standardization
- Derived columns using `withColumn()`
- NULL handling using `coalesce()`
- Window functions and deduplication
- Joins: Inner, Left, Left Anti and Left Semi

### 4. Gold Layer – Data Aggregation
- `groupBy()` and `agg()`
- Sales and revenue calculations
- Average order value
- Cancellation count and cancellation rate
- Saving aggregated results as Delta tables

### 5. Medallion Architecture
Implemented an end-to-end data processing workflow using:

- **Bronze:** Raw data ingestion
- **Silver:** Data cleaning, standardization and joining
- **Gold:** Business-ready analytical datasets

## Repository Structure

```text
Assignment_02/
│
├── Notebooks/
│   ├── 01_Bronze
│   ├── 02_Silver
│   └── 03_Gold
│
├── PySpark_Databricks_Assignment_Report.pdf
├── key_learning_week_02.pdf
└── readme.md
```

## Final Outputs

The assignment includes the following Gold-layer Delta tables:

- `daily_sales`
- `category_sales`
- `customer_summary`

## Learning Outcome

Gained hands-on experience with Databricks and PySpark, including data ingestion, schema management, data cleaning, transformations, joins, window functions, aggregations and Delta table operations.

Implemented the Medallion Architecture to understand how raw data can be transformed into clean, structured and business-ready datasets.

---

**Training:** Celebal Technologies – CLE Data Engineering Training  
**Assignment:** Week 02 – PySpark and Databricks Fundamentals
