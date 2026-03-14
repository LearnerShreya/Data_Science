# Google Cloud

## Content Structure

Google Cloud Platform (GCP)
│
├── Introduction to Cloud & GCP
│   ├── What is cloud computing (IaaS, PaaS, SaaS)
│   ├── GCP global infrastructure → Regions, Zones, Edge locations
│   ├── Projects, Billing Accounts & IAM hierarchy
│   ├── Google Cloud Console, gcloud CLI, Cloud Shell
│   └── Pricing, quotas & cost optimization basics
│
├── Identity, Access & Security
│   ├── IAM → Principals, Roles, Policies
│   ├── Service Accounts & Impersonation
│   ├── VPC Service Controls (data boundary protection)
│   ├── Cloud KMS (encryption keys)
│   ├── Secret Manager
│   └── Organization Policy Service
│
├── Compute Services
│   ├── Compute Engine (VMs) → instance types, machine families, disks
│   ├── Autoscaling & Load Balancing (External/Internal LBs)
│   ├── Google Kubernetes Engine (GKE)
│   ├── Cloud Run (Serverless containers)
│   ├── App Engine (Platform for web apps)
│   └── Batch & HPC workloads
│
├── Storage Services
│   ├── Cloud Storage (buckets, storage classes, lifecycle)
│   ├── Multipart upload & signed URLs
│   ├── Filestore (managed file system)
│   ├── Persistent Disks (block storage)
│   ├── Local SSDs
│   └── Backup & disaster recovery patterns
│
├── Databases
│   ├── Cloud SQL (MySQL, PostgreSQL, SQL Server)
│   ├── Cloud Spanner (globally distributed SQL)
│   ├── Firestore (NoSQL — document database)
│   ├── Bigtable (NoSQL — wide-column)
│   ├── Memorystore (Redis/Memcached)
│   ├── AlloyDB (PostgreSQL-compatible distributed DB)
│   └── Database migration service (DMS)
│
├── Networking & Connectivity
│   ├── VPC → Subnets (global VPC), routing, Private access
│   ├── Firewall rules & hierarchical firewall policies
│   ├── Shared VPC & VPC Peering
│   ├── Cloud Router, Cloud NAT
│   ├── Cloud VPN & Interconnect
│   ├── Load balancing → HTTP(S), TCP/UDP, Internal LB
│   └── DNS using Cloud DNS
│
├── Data Engineering & Analytics (Strength of GCP)
│   ├── BigQuery (Serverless Data Warehouse)
│   ├── Dataflow (ETL/stream + batch using Apache Beam)
│   ├── Dataproc (Managed Hadoop/Spark/Kafka)
│   ├── Pub/Sub (Messaging & event streaming)
│   ├── Dataprep / Dataplex (data governance & quality)
│   ├── Data Catalog & lineage
│   └── Analytics Hub (data sharing)
│
├── AI & Machine Learning
│   ├── Vertex AI → End-to-end ML platform
│   ├── AutoML (Tables, Vision, Text)
│   ├── Feature Store
│   ├── Training Jobs & Managed notebooks
│   ├── Model Deployment to endpoints
│   ├── Responsible AI dashboards
│   ├── Generative AI → PaLM, Gemini, Imagen
│   ├── Vector Search
│   └── Pretrained APIs → Vision, NLP, Translation, Speech
│
├── Application Development & Integration
│   ├── Cloud Functions (Serverless functions)
│   ├── EventArc (event routing)
│   ├── API Gateway / Apigee API Management
│   ├── Workflows (orchestration)
│   ├── Cloud Tasks (async task queue)
│   └── Firebase (backend for web/mobile apps)
│
├── DevOps, CICD & IaC
│   ├── Cloud Build (CI/CD pipelines)
│   ├── Artifact Registry (Docker/image repo)
│   ├── Cloud Deploy (progressive delivery)
│   ├── GKE-native CI/CD patterns
│   ├── Infrastructure as Code → Terraform, Deployment Manager
│   └── Anthos (multi-cloud & hybrid DevOps)
│
├── Monitoring & Observability
│   ├── Cloud Logging
│   ├── Cloud Monitoring (metrics, uptime checks, dashboards)
│   ├── Error Reporting & Debugger
│   ├── Profiler & Trace
│   ├── Event Threat Detection
│   └── Cost management & billing alerts
│
├── Hybrid & Enterprise Tools
│   ├── Anthos (Kubernetes multi-cloud)
│   ├── Google Distributed Cloud (on-prem/edge)
│   ├── Migrate for Compute Engine / VMware
│   ├── Security Command Center
│   └── Zero Trust (BeyondCorp Enterprise)
│
├── Serverless & Event-Driven Architectures
│   ├── Pub/Sub + Cloud Functions
│   ├── Cloud Run + EventArc
│   ├── Firestore + Functions backend
│   ├── GCS-triggered ETL workflows
│   └── Serverless microservices with Cloud Run
│
└── Real-World Reference Architectures
    ├── Scalable SaaS app (Cloud Run + Cloud SQL + Cloud Storage)
    ├── Enterprise Data Lake (GCS + Dataflow + BigQuery)
    ├── Real-time analytics (Pub/Sub + Dataflow + Bigtable)
    ├── End-to-end ML ops (Vertex AI + Data Lake + CI/CD)
    ├── GenAI application (Vertex + Gemini API + Vector DB)
    ├── IoT platform (IoT Core alternative using Pub/Sub)
    └── Global e-commerce multi-region architecture
