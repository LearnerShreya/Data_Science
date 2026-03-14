# Cloud Storage (S3, GCS, Azure Blob)

## Content Structure

Cloud Storage (S3, GCS, Azure Blob)
│
├── Introduction to Cloud Object Storage
│   ├── What is object storage vs file storage vs block storage
│   ├── Why cloud storage is important for Data Engineering / ML / Apps
│   ├── Bucket → Object → Folder → Version hierarchy
│   ├── Regional vs Multi-regional storage
│   └── Cloud storage pricing fundamentals
│
├── Amazon S3 (AWS)
│   ├── Buckets & naming conventions
│   ├── Storage classes → Standard, IA, Intelligent Tiering, Glacier
│   ├── Upload / Download / Multipart Upload
│   ├── Versioning & object locking
│   ├── Lifecycle rules → transition & expiration
│   ├── Encryption → SSE-S3, SSE-KMS, SSE-C
│   ├── S3 Access Control → IAM, Bucket Policies, ACLs
│   ├── Cross-region replication (CRR)
│   ├── Static website hosting on S3
│   ├── AWS CLI & boto3 SDK
│   ├── Event notifications → Lambda, SQS, SNS
│   └── Access logs & usage monitoring
│
├── Google Cloud Storage (GCS)
│   ├── Buckets & location types
│   ├── Storage classes → Standard, Nearline, Coldline, Archive
│   ├── IAM roles & permissions
│   ├── Object versioning & retention policies
│   ├── Signed URLs & pre-authenticated requests
│   ├── Lifecycle rules
│   ├── Encryption → CMEK, CSEK, Google-managed keys
│   ├── gsutil CLI & Python client libraries
│   ├── Event-driven triggers → Cloud Functions / Pub/Sub
│   └── Access logs & usage monitoring
│
├── Azure Blob Storage
│   ├── Containers → blobs
│   ├── Block, Append & Page Blobs
│   ├── Access Tiers → Hot, Cool, Archive
│   ├── Shared Access Signatures (SAS Tokens)
│   ├── Role-based access control (RBAC)
│   ├── Data lifecycle & retention policies
│   ├── Client-side & server-side encryption
│   ├── az CLI & Azure SDK
│   ├── Static website hosting
│   └── Event triggers → Event Grid / Functions / Logic Apps
│
├── Security Best Practices (All 3 Clouds)
│   ├── Public access restrictions
│   ├── IAM vs ACL vs Signed URLs vs SAS Tokens
│   ├── VPC / private access endpoints
│   ├── KMS-managed encryption keys
│   ├── Data access audit logs
│   └── Ransomware protection & versioning strategies
│
├── Performance Optimization
│   ├── Multipart upload / parallel chunk upload
│   ├── Throughput and bandwidth considerations
│   ├── Request rate & scaling per prefix
│   ├── Efficient file formats → Parquet, ORC, Avro
│   ├── Partitioning strategy in object storage
│   └── Caching with CDN (CloudFront / Cloud CDN / Azure CDN)
│
├── Big Data & Analytics Integration
│   ├── S3 + Athena / Glue / Redshift Spectrum
│   ├── GCS + BigQuery
│   ├── Azure Blob + Synapse Analytics
│   ├── ETL via Spark (EMR / Dataproc / HDInsight)
│   ├── Data Lake & Lakehouse architectures
│   └── Delta / Iceberg / Hudi formats
│
├── Event-Driven & Serverless Architectures
│   ├── S3 → Lambda
│   ├── GCS → Cloud Functions
│   ├── Blob → Azure Functions
│   ├── ETL triggers from Cloud Storage events
│   └── Streaming ingestion patterns
│
├── Backup, Archive & Disaster Recovery
│   ├── Multi-region & cross-cloud storage
│   ├── Archive retrieval time considerations
│   ├── Replication topologies
│   ├── Object lock & immutability
│   └── Recovery strategies & cost planning
│
└── Real-World Use Cases
    ├── Central Data Lake for analytics
    ├── Data ingestion layer for ETL pipelines
    ├── ML pipeline artifact storage (datasets + models)
    ├── Media storage for video / audio streaming apps
    ├── SaaS file upload systems
    ├── Backup & archival storage for enterprises
    └── Hosting static websites & SPAs
