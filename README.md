# Online Retail Data Engineering and Analytics using PySpark

A PySpark-based data engineering and analytics project using an online retail transaction dataset. The project demonstrates data ingestion, ETL, data quality validation, Spark partition management, Parquet storage, bucketing, query-plan analysis, and retail analytics.

## Overview

This project processes online retail transaction data using Apache Spark and PySpark. It focuses on preparing transaction data, examining Spark execution behaviour, exploring storage optimizations, and extracting customer and sales insights.

The notebook also includes a local workload-size experiment and a small historical sales forecasting exercise.

## Technology Stack

- Python
- Apache Spark 3.5.7
- PySpark
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Parquet

## Project Architecture

```text
          Online Retail Dataset
               (Excel)
                  |
                  v
          Data Ingestion
             (PySpark)
                  |
                  v
         Data Quality Checks
       (NULLs, missing values,
        invalid quantities/prices)
                  |
                  v
             ETL Pipeline
       (Filtering and cleaning,
        sales feature creation)
                  |
                  v
          Processed DataFrames
                  |
          +-------+--------+
          |                |
          v                v
   Spark Engineering   Retail Analytics
          |                |
          |                +------------------+
          |                |                  |
          v                v                  v
   Repartitioning     Customer RFM       Sales Analysis
   and Coalescing     and Cohorts        and Forecasting
          |
          v
   Parquet Storage
          |
          v
   Partition Pruning
   and Bucketing
          |
          v
   Execution Plan
   and Performance
   Analysis
```

## Key Components

### 1. Data Ingestion

- Loads the Excel transaction dataset.
- Converts the Pandas DataFrame into a Spark DataFrame.
- Standardizes column names.
- Examines the schema and initial records.

### 2. Data Quality and ETL

- Checks missing and NULL values.
- Identifies missing customer IDs and invalid unit prices.
- Filters transactions with non-positive quantities or prices.
- Calculates transaction-level sales using quantity multiplied by unit price.
- Maintains separate datasets for purchase-level and customer-level analysis.

### 3. Data Distribution and Sampling

- Examines transaction distribution across countries.
- Creates a 15% random sample of UK customer records for exploratory comparisons.
- Retains non-UK customer records in the exploratory sample.
- Keeps the complete valid purchase dataset for country revenue analysis and forecasting.

The downsampled dataset is exploratory and is not treated as a population-representative sample.

### 4. Spark Partition Management

Compares two Spark partition operations:

- **Repartition:** Redistributes data across partitions using a shuffle.
- **Coalesce:** Reduces the number of partitions with less data movement.

The notebook compares partition counts, execution plans, and local execution timings.

### 5. Parquet Storage and Partition Pruning

- Writes processed data in Parquet format.
- Uses country-based partitioning.
- Reads the stored Parquet dataset back into Spark.
- Applies country filters to examine partition pruning.
- Compares execution plans for partition-column and non-partition-column filters.

### 6. Bucketing and Join Analysis

- Creates customer-keyed bucketed Parquet tables.
- Uses eight buckets and sorts records by customer ID.
- Compares bucketed and unbucketed customer-level joins.
- Checks whether Spark uses bucketed scans and avoids a join shuffle.
- Measures repeated local execution timings and verifies that both join results match.

The observed performance difference applies to the tested workload and local environment; it is not a general performance guarantee.

### 7. Workload-Size Experiment

Runs synthetic aggregation workloads with:

- 100,000 rows
- 500,000 rows
- 1,000,000 rows

Measures median execution time and throughput.

This is a single-machine workload-size experiment, not a distributed cluster scaling benchmark.

### 8. Retail Analytics

The notebook also explores:

- Monthly and hourly transaction patterns.
- Top products by revenue.
- Quantity and unit-price outlier filtering using approximate quantiles.
- Customer RFM analysis:
  - Recency
  - Frequency
  - Monetary value
- Customer cohort retention.
- Country-level revenue comparisons.
- Weekday and hourly transaction patterns.
- Transaction basket-size categories.

### 9. Sales Forecasting

- Aggregates monthly revenue from valid purchase records.
- Excludes the incomplete trailing month.
- Uses Holt's additive-trend model.
- Compares it against a last-observation baseline.
- Performs a four-origin expanding-window, one-month-ahead validation.
- Produces an exploratory six-month projection.

The historical dataset contains only about one year of observations. The forecast is therefore exploratory and should not be interpreted as a validated long-term prediction.

## Dataset

Input file expected by the notebook:

```text
Online Retail.xlsx
```

The dataset contains transaction-level retail information, including invoice numbers, product codes, descriptions, quantities, invoice dates, unit prices, customer IDs, and countries.

Place the dataset in the working directory before running the notebook.

## Running the Project

### Prerequisites

- Python 3.9+
- Java
- Apache Spark / PySpark
- Jupyter Notebook or Google Colab
- Required Python libraries

### Install Dependencies

```bash
pip install pyspark findspark openpyxl pandas numpy matplotlib seaborn statsmodels
```

### Run

1. Clone the repository.
2. Place `Online Retail.xlsx` in the notebook's working directory.
3. Open `Online_Retail_BDA_Notebook_FINAL.ipynb`.
4. Install the dependencies.
5. Execute the notebook cells sequentially.

The notebook was developed with a local Spark master (`local[*]`). A multi-worker cluster is not configured in this project.

## Validation and Limitations

The notebook includes explicit checks for transaction totals, bucketed versus unbucketed join-result equality, and Spark execution plans.

Some observed results from the recorded run:

- 530,104 valid purchase rows.
- Total purchase sales of 10,666,684.54 in the workbook's currency.
- Bucketed join scans were active in the tested join benchmark.
- The bucketed join avoided an `Exchange` in the recorded physical plan.
- Distributed scaling was not established because execution used `local[*]`.
- Holt's trend model did not outperform the last-observation baseline in the four-point historical validation.

Performance timings are machine- and workload-dependent. Re-run the notebook to obtain updated results.
