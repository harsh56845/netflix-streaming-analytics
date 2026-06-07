# 🎬 Netflix Streaming Analytics

A modern Data Engineering project built on Databricks using the **Medallion Architecture (Bronze → Silver → Gold)** to process and analyze Netflix streaming watch logs.

This project demonstrates real-world ETL pipelines, data transformation, KPI generation, job orchestration, and dashboard creation using Databricks.

---

## 🚀 Project Overview

Netflix generates millions of watch events every day. This project simulates a streaming analytics platform that:

- Ingests raw watch logs
- Cleans and transforms streaming data
- Generates business KPIs
- Creates dashboard-ready datasets
- Automates execution using Databricks Jobs

The architecture follows the industry-standard **Bronze → Silver → Gold** pattern used in modern Data Lakes.

---

## 🏗️ Architecture

```text
                Netflix Watch Logs (CSV)
                           │
                           ▼
                 ┌─────────────────┐
                 │     Bronze      │
                 │ Raw Ingestion   │
                 └─────────────────┘
                           │
                           ▼
                 ┌─────────────────┐
                 │     Silver      │
                 │ Data Cleaning   │
                 │ Transformations │
                 └─────────────────┘
                           │
                           ▼
                 ┌─────────────────┐
                 │      Gold       │
                 │ KPI Generation  │
                 │ Business Metrics│
                 └─────────────────┘
                           │
                           ▼
                    Dashboard Layer
```

---

## 📂 Project Structure

```text
Netflix-Streaming-Analytics/
│
├── data/
│   └── netflix_watch_logs.csv
│
├── notebooks/
│   ├── bronze_ingestion.py
│   ├── silver_transformation.py
│   └── gold_kpi.py
│
├── resources/
│   └── netflix_job.yml
│
├── dashboard/
│   └── dashboard_ss.png
│
├── docs/
│
├── databricks.yml
│
└── README.md
```

---

## ⚙️ Technologies Used

- 🟣 Databricks
- 🟣 Apache Spark (PySpark)
- 🟣 Delta Lake
- 🟣 Databricks Jobs
- 🟣 YAML Configuration
- 🟣 Git & GitHub
- 🟣 SQL
- 🟣 Python

---

## 📊 Business KPIs Generated

The Gold Layer produces analytics-ready datasets and KPIs such as:

### User Metrics

- Daily Active Users (DAU)
- Monthly Active Users (MAU)
- User Watch Frequency
- User Retention Trends

### Content Metrics

- Most Watched Shows
- Most Watched Genres
- Average Watch Duration
- Total Watch Time

### Platform Metrics

- Device Usage Distribution
- Peak Streaming Hours
- Streaming Activity Trends

### Advanced KPIs

- Churn Indicators
- Returning User Percentage
- Watch Time Growth Rate

---

## 🔄 ETL Pipeline

### 🥉 Bronze Layer

Raw data ingestion from CSV files.

Tasks:

- Read Netflix watch logs
- Preserve source data
- Store in Delta format
- Create Bronze table

Example:

```python
df = spark.read.csv(
    "/data/netflix_watch_logs.csv",
    header=True,
    inferSchema=True
)
```

---

### 🥈 Silver Layer

Data cleansing and transformation.

Tasks:

- Remove duplicates
- Handle null values
- Standardize timestamps
- Create derived columns
- Improve data quality

Example Transformations:

- Watch Duration Buckets
- Viewing Day
- Viewing Month
- User Activity Flags

---

### 🥇 Gold Layer

Business-level aggregations.

Tasks:

- Generate KPIs
- Create dashboard datasets
- Build analytics tables

Example:

```sql
SELECT
    show_name,
    SUM(watch_duration) AS total_watch_time
FROM netflix_silver
GROUP BY show_name;
```

---

## 🛠️ Databricks Job Orchestration

Pipeline execution is automated using Databricks Jobs.

Execution Flow:

```text
Bronze Ingestion
        │
        ▼
Silver Transformation
        │
        ▼
Gold KPI Generation
```

Example Job Configuration:

```yaml
resources:
  jobs:
    netflix_pipeline:
      name: netflix_pipeline

      tasks:
        - task_key: bronze

        - task_key: silver
          depends_on:
            - task_key: bronze

        - task_key: gold
          depends_on:
            - task_key: silver
```

---

## 📈 Dashboard

The dashboard visualizes streaming KPIs and trends generated from the Gold layer.

### Dashboard Preview

![Dashboard](dashboard/dashboard_ss.png)

Key Visualizations:

- Watch Time Trends
- Top Shows
- Genre Distribution
- Device Usage Analysis
- Daily Active Users
- Streaming Peak Hours

---

## 🚀 Running the Project

### Clone Repository

```bash
git clone https://github.com/your-username/netflix-streaming-analytics.git
cd netflix-streaming-analytics
```

### Deploy Bundle

```bash
databricks bundle validate
databricks bundle deploy
```

### Run Pipeline

```bash
databricks bundle run netflix_pipeline
```

---

## 📌 Future Enhancements

- Real-time Streaming using Structured Streaming
- Kafka Integration
- dbt Transformations
- CI/CD with GitHub Actions
- Data Quality Validation
- Alerting & Monitoring
- Predictive Viewer Analytics using Machine Learning

---

## 🎯 Learning Outcomes

This project demonstrates:

- Medallion Architecture
- Data Lakehouse Concepts
- ETL Pipeline Design
- Databricks Workflows
- Delta Lake
- Data Modeling
- Dashboard Development
- Job Orchestration
- Production Data Engineering Practices

---

## 👨‍💻 Author

**Harsh Vardhan**

MCA Student (2024–2026)  
Harcourt Butler Technical University (HBTU), Kanpur

### Connect With Me

📧 Email: hv56845@gmail.com

---

## ⭐ Support

If you found this project useful:

⭐ Star the repository

🍴 Fork the repository

📢 Share it with others

---

> Built to showcase real-world Data Engineering concepts using Databricks, Spark, and the Medallion Architecture.