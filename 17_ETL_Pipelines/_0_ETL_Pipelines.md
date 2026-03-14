# ETL Pipelines

## Content Structure

ETL Pipelines (Extract – Transform – Load)
│
├── Introduction
│   ├── What is ETL & why it matters in Data Engineering
│   ├── ETL vs ELT vs ELTL
│   ├── Batch vs Real-time ETL
│   ├── ETL architecture components
│   └── When to use ETL vs CDC vs Streaming ingestion
│
├── Data Extraction (E in ETL)
│   ├── Structured sources → SQL DBs, Data Warehouses
│   ├── Semi-structured → JSON, XML, Parquet, CSV
│   ├── Unstructured → Images, PDFs, Text, Logs
│   ├── APIs & Web Scraping
│   ├── Message brokers → Kafka, Kinesis, Pub/Sub
│   ├── Cloud sources → S3, GCS, Azure Blob
│   ├── SaaS connectors → Salesforce, Shopify, HubSpot, Snowflake etc.
│   └── Incremental Load vs Full Load
│
├── Data Transformation (T in ETL)
│   ├── Data cleaning → missing, duplicates, outliers
│   ├── Data type casting
│   ├── Dimensional modeling → Star, Snowflake
│   ├── Aggregations & rollups
│   ├── Standardization & normalization
│   ├── Business logic transformations
│   ├── SCD (Slowly Changing Dimensions)
│   │   ├── Type 0 → Retain
│   │   ├── Type 1 → Overwrite
│   │   ├── Type 2 → Version history
│   ├── Data validation & QA rules
│   └── Handling schema drift
│
├── Data Loading (L in ETL)
│   ├── Loading patterns → Append, Upsert, Replace, Merge
│   ├── Target systems → OLTP, OLAP, Data Lake, Data Warehouse
│   ├── Bulk load vs batch load vs micro-batch
│   ├── Idempotency in loading
│   ├── Partitioning & clustering during load
│   ├── CDC (Change Data Capture) methods
│   └── Loading verification & reconciliation
│
├── ETL Pipeline Orchestration
│   ├── Workflow scheduling
│   ├── Dependencies between tasks
│   ├── Retries & backoff logic
│   ├── Checkpoints & bookmarks
│   ├── Event-based vs cron-based triggers
│   ├── DAG (Directed Acyclic Graph) orchestration
│   └── Pipeline observability
│
├── ETL Tools & Frameworks
│   ├── Apache Airflow
│   ├── AWS Glue
│   ├── Google Dataflow
│   ├── Azure Data Factory
│   ├── Talend / Informatica / SSIS
│   ├── dbt (Data Build Tool — key for transformations)
│   ├── Luigi, Prefect
│   ├── Spark ETL via PySpark
│   └── Meltano / Matillion
│
├── ETL Pipelines with Python
│   ├── Pandas-based ETL
│   ├── SQLAlchemy & database connectors
│   ├── Handling large CSVs/parquet with Dask/Polars
│   ├── ETL using PySpark
│   ├── API ingestion requests
│   ├── Cron-based automation
│   └── Modular pipeline coding patterns
│
├── Cloud ETL & Modern Architectures
│   ├── ETL vs ELT for Data Lakes & Lakehouse
│   ├── Using dbt with Snowflake/BigQuery/Redshift
│   ├── ETL on serverless compute → Lambda, Cloud Functions
│   ├── Data catalogs & metadata management
│   ├── Medallion architecture (Bronze → Silver → Gold)
│   └── Modern stack → Airbyte + dbt + Airflow
│
├── Testing & Data Quality
│   ├── Unit tests for ETL & SQL
│   ├── Data validation rules
│   ├── Schema enforcement & drift detection
│   ├── Great Expectations / Soda / Deequ
│   └── Data lineage tracking
│
├── Monitoring, Logging & Alerting
│   ├── Tracking pipeline status & SLAs
│   ├── Logging ETL failures
│   ├── Error notifications & retry policies
│   ├── Metrics dashboard for ETL
│   └── Data freshness checks
│
├── Performance & Cost Optimization
│   ├── Parallel ingestion
│   ├── Partition pruning & bucketing
│   ├── Batch size tuning
│   ├── Memory optimization
│   ├── Pushdown computing
│   ├── Avoiding shuffle (Spark)
│   ├── Efficient file formats → Parquet, ORC
│   └── Cost control in cloud ETL
│
└── Real-World ETL Use Cases
    ├── Data Warehouse population (Sales, Finance, HR)
    ├── E-commerce order & customer pipelines
    ├── Streaming IoT telemetry ingestion
    ├── Marketing campaign attribution ETL
    ├── Healthcare patient & lab system ETL
    ├── Retail inventory & demand pipelines
    └── Building enterprise 360° analytics datasets
