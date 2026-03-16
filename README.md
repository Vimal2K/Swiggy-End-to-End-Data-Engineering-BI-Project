# 🚀 Swiggy Data Engineering Pipeline  
### End-to-End Snowflake Data Warehouse with Automated Ingestion & Power BI Analytics

This project demonstrates a **modern end-to-end Data Engineering pipeline** that ingests Swiggy food delivery data from AWS S3 into Snowflake using Snowpipe, performs multi-layer data transformations, builds a dimensional data warehouse, and delivers business insights through Power BI dashboards.

The goal of this project is to simulate a **real production-grade data pipeline used by modern data teams**.

---

# 🧠 Business Problem

Food delivery platforms like Swiggy generate massive amounts of transactional data including:

• Orders  
• Restaurants  
• Dishes  
• Ratings  
• Locations  

Without a structured data pipeline, this data cannot be used effectively for analytics.

This project solves that problem by building a **scalable ELT pipeline that converts raw operational data into analytics-ready datasets.**

---

# 🏗 Architecture Overview

```
AWS S3
   │
   │ (Raw CSV Files)
   ▼
Snowflake External Stage
   │
   ▼
Snowpipe (Auto Ingestion)
   │
   ▼
RAW Layer
   │
   ▼
STREAM (CDC)
   │
   ▼
TASK (Automation)
   │
   ▼
TYPED Layer
   │
   ▼
STANDARDIZED Layer
   │
   ▼
CLEAN Layer
   │
   ▼
STAR SCHEMA
   │
   ▼
Power BI Dashboard
```

---

# ⚙️ Technology Stack

| Technology | Purpose |
|------------|--------|
AWS S3 | Data Lake Storage
Snowflake | Cloud Data Warehouse
Snowpipe | Continuous Data Ingestion
Streams | Change Data Capture
Tasks | Workflow Automation
SQL | Data Transformation
Power BI | Data Visualization

---

# 📥 Data Ingestion Layer

Data is stored in **AWS S3** and automatically ingested into Snowflake using **Snowpipe**.

### Key Snowflake Feature Used
• Auto-ingestion using event-based Snowpipe.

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

This enables **fully automated real-time ingestion of new files.**

---

# 📦 Raw Data Layer

The raw layer stores ingested data exactly as it arrives.

Schema is automatically generated using **Snowflake Infer Schema**.

```sql
CREATE TABLE SWIGGY_ORDERS_RAW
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

# 🔄 Change Data Capture

Snowflake **Streams** track newly inserted records in the RAW table.

```sql
CREATE STREAM swiggy_orders_raw_stream
ON TABLE SWIGGY_ORDERS_RAW
APPEND_ONLY = TRUE;
```

This allows downstream transformations to process **only new data.**

---

# 🧹 Data Transformation Layer

Data flows through multiple transformation layers:

### 1️⃣ Typed Layer

Raw string data is converted to correct data types.

```sql
TRY_TO_DATE("c3",'DD-MM-YYYY') AS order_date
```

---

### 2️⃣ Standardization Layer

Data inconsistencies such as spelling errors and formatting issues are corrected.

Example:

```sql
COALESCE(cm.STANDARD_CITY,
INITCAP(REGEXP_REPLACE(TRIM(city),'\\s+',' '))
) AS city
```

This ensures **consistent dimensional values across the warehouse.**

---

### 3️⃣ Clean Layer

Duplicate and invalid records are removed using **window functions**.

```sql
ROW_NUMBER() OVER (
PARTITION BY
state, city, order_date,
restaurant_name, location,
category, dish_name
ORDER BY order_date
)
```

Only the **first occurrence of each record** is retained.

---

# ⭐ Data Warehouse Design

The final dataset is modeled using a **Star Schema** for optimized analytical queries.

### Dimension Tables

• Dim_Date  
• Dim_Location  
• Dim_Restaurant  
• Dim_Category  
• Dim_Dish  

### Fact Table

• Fact_Swiggy_Orders

Example Fact Table Logic:

```sql
CREATE TABLE fact_swiggy_orders AS
SELECT
ROW_NUMBER() OVER (ORDER BY s.order_date) AS order_id,
d.date_id,
l.location_id,
r.restaurant_id,
c.category_id,
di.dish_id,
s.price_inr,
s.rating,
s.rating_count
FROM swiggy_orders_clean s
JOIN dim_date d
ON s.order_date = d.full_date;
```

This structure supports **fast BI queries and aggregations.**

---

# ⏱ Pipeline Automation

Snowflake **Tasks** automate data transformations.

```sql
CREATE TASK task_raw_to_typed_swiggy
WHEN SYSTEM$STREAM_HAS_DATA('swiggy_orders_raw_stream')
```

Tasks automatically trigger whenever new data arrives.

---

# 📊 Power BI Dashboard

The processed Snowflake warehouse is connected to Power BI for visualization.

### Dashboard Highlights

• Total Orders  
• Average Dish Ratings  
• Top Restaurants  
• Revenue by Category  
• Order Trends Over Time  
• City-level analysis  

The dashboard enables business teams to quickly analyze **customer preferences and restaurant performance.**


Dashboard 1

Bookmark 1 Executive View


<img width="1321" height="792" alt="image" src="https://github.com/user-attachments/assets/f92f1d92-3619-400d-8550-9882efaa2f7e" />


Bookmark 2 Performance Deep dive


<img width="1307" height="731" alt="image" src="https://github.com/user-attachments/assets/db6772ff-e560-48a9-b030-61fbb0fd112c" />


Dashboard 2


<img width="1307" height="735" alt="image" src="https://github.com/user-attachments/assets/1bbb5579-acf6-4825-aea9-95b5c96efc8b" />

 
---

---

# 📁 Repository Structure

```
Swiggy-Data-Engineering-Pipeline

architecture/
data/
sql/
powerbi/

README.md
```

---

# 🚀 Key Data Engineering Concepts Demonstrated

This project showcases multiple industry-grade practices:

✔ Automated Data Ingestion  
✔ Change Data Capture  
✔ ELT Pipeline Design  
✔ Data Standardization  
✔ Data Deduplication  
✔ Dimensional Data Modeling  
✔ Workflow Automation  
✔ BI Dashboarding  

---

# 👨‍💻 Author

**Vimal**

Data Analyst | Aspiring Data Engineer  
Focused on building scalable analytics pipelines using modern data stack technologies.
