# Swiggy Data Engineering Pipeline (Snowflake + AWS + Power BI)

## Project Overview

This project demonstrates an end-to-end modern data engineering pipeline built using:

- AWS S3
- Snowflake
- Snowpipe
- Streams & Tasks
- SQL Transformations
- Star Schema Data Modeling
- Power BI Dashboard

The pipeline ingests Swiggy food delivery data from AWS S3 into Snowflake, performs data cleaning and transformation, builds a dimensional data warehouse, and visualizes insights in Power BI.

---

# Architecture

S3 → Snowpipe → Raw Layer → Typed Layer → Standardized Layer → Clean Layer → Star Schema → Power BI Dashboard

Key Snowflake features used:

- Storage Integration
- External Stage
- Snowpipe Auto Ingestion
- Streams
- Tasks
- Data Standardization
- Dimensional Modeling

---

# Tech Stack

| Technology | Purpose |
|------------|--------|
| AWS S3 | Data Lake storage |
| Snowflake | Cloud Data Warehouse |
| Snowpipe | Continuous ingestion |
| Streams | Change data capture |
| Tasks | Workflow automation |
| SQL | Data transformations |
| Power BI | Data visualization |

---

# Data Pipeline Layers

## 1 Infrastructure Layer

Creates Snowflake connection with AWS S3.

```sql
CREATE OR REPLACE STORAGE INTEGRATION s3_swiggy1
TYPE = EXTERNAL_STAGE
STORAGE_PROVIDER = S3
ENABLED = TRUE
STORAGE_AWS_ROLE_ARN = 'arn:aws:iam::xxxxx:role/snowflake-role'
STORAGE_ALLOWED_LOCATIONS = ('s3://swiggydataset/');
```

---

# 2 Ingestion Layer

Snowpipe automatically ingests files from S3.

```sql
CREATE OR REPLACE PIPE swiggy_orders_pipe
AUTO_INGEST = TRUE
AS
COPY INTO SWIGGY_ORDERS_RAW
FROM (
SELECT
$1,$2,$3,$4,$5,$6,$7,$8,$9,$10,
METADATA$FILENAME,
CURRENT_TIMESTAMP()
FROM @s3_stage1
)
FILE_FORMAT = (FORMAT_NAME = CSV_FF);
```

---

# 3 Raw Layer

Schema is automatically inferred from CSV files.

```sql
CREATE OR REPLACE TABLE SWIGGY_ORDERS_RAW
USING TEMPLATE (
SELECT ARRAY_AGG(OBJECT_CONSTRUCT(*))
FROM TABLE(
INFER_SCHEMA(
LOCATION => '@s3_stage1/swiggy_data.csv',
FILE_FORMAT => 'CSV_FF'
)
)
);
```

---

# 4 Typed Layer

Data types are properly defined.

```sql
CREATE TABLE SWIGGY_ORDERS_RAW_TYPED (
state STRING,
city STRING,
order_date DATE,
restaurant_name STRING,
location STRING,
category STRING,
dish_name STRING,
price_inr NUMBER(10,2),
rating NUMBER(2,1),
rating_count INTEGER
);
```

Streams and Tasks automate data loading from Raw → Typed.

---

# 5 Standardization Layer

Data quality improvements using mapping tables.

Example:

```sql
COALESCE(cm.STANDARD_CITY,
INITCAP(REGEXP_REPLACE(TRIM(city),'\\s+',' '))
) AS city
```

Handles:

- spelling corrections
- formatting
- casing issues
- whitespace errors

---

# 6 Clean Layer

Duplicate records removed using window functions.

```sql
ROW_NUMBER() OVER (
PARTITION BY
state, city, order_date, restaurant_name,
location, category, dish_name,
price_inr, rating, rating_count
ORDER BY order_date
)
```

---

# 7 Data Warehouse (Star Schema)

Dimension Tables:

- Dim_Date
- Dim_Location
- Dim_Restaurant
- Dim_Category
- Dim_Dish

Fact Table:

- Fact_Swiggy_Orders

Example Fact Table:

```sql
CREATE TABLE fact_swiggy_orders AS
SELECT
ROW_NUMBER() OVER (ORDER BY s.order_date) AS order_id,
d.date_id,
s.price_inr,
s.rating,
s.rating_count,
l.location_id,
r.restaurant_id,
c.category_id,
di.dish_id
FROM swiggy_orders_clean s
JOIN dim_date d
ON s.order_date = d.full_date;
```

---

# Automation

Snowflake Tasks run transformations automatically every 24 hours.

```
CREATE TASK task_build_star_schema
SCHEDULE = '24 HOURS'
```

---

# Power BI Dashboard

The cleaned Snowflake warehouse is connected to Power BI for analytics.

Dashboard insights include:

- Top restaurants
- Top dishes
- Category performance
- Ratings analysis
- Price distribution
- City-level trends

Dashboard 1

Bookmark 1 Executive View


<img width="1321" height="792" alt="image" src="https://github.com/user-attachments/assets/f92f1d92-3619-400d-8550-9882efaa2f7e" />


Bookmark 2 Performance Deep dive


<img width="1307" height="731" alt="image" src="https://github.com/user-attachments/assets/db6772ff-e560-48a9-b030-61fbb0fd112c" />


---

# Key Skills Demonstrated

Data Engineering

- Snowflake Data Warehousing
- Data Pipeline Design
- ETL / ELT Development
- Snowpipe ingestion
- Data Cleaning & Standardization
- Dimensional Modeling
- Task Automation

Analytics

- Data Visualization
- KPI dashboards
- Business insights

---

# Author

Vimal  
Data Analyst / Data Engineering Enthusiast
