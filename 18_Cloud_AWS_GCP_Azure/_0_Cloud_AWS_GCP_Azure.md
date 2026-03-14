# Cloud Storage (S3, GCS, Azure Blob)

## Content Structure

Cloud (AWS + GCP + Azure)
│
├── 1. Cloud Computing Foundation
│   ├── What is cloud computing → IaaS, PaaS, SaaS
│   ├── Public vs Private vs Hybrid vs Multi-cloud
│   ├── Regions, Zones & Global Infrastructure
│   ├── Shared Responsibility Model (common to all clouds)
│   ├── Cloud Pricing & Billing fundamentals
│   └── Core Cloud Concepts → elasticity, scalability, high availability
│
├── 2. Identity, Access & Security
│   ├── IAM (Users, Roles, Policies) – AWS / AAD (Azure) / IAM (GCP)
│   ├── Multi-Factor Authentication
│   ├── Secrets & keys management → AWS KMS / Azure Key Vault / GCP KMS
│   ├── VPC security controls → SG/NSG, Firewalls, Policies
│   ├── Zero Trust & Identity Federation
│   └── Cloud compliance → GDPR, HIPAA, PCI, SOC
│
├── 3. Compute Services
│   ├── Virtual Machines → EC2 / Compute Engine / Azure VM
│   ├── Autoscaling groups & Load Balancers
│   ├── Containers → ECS/EKS / GKE / AKS
│   ├── Serverless → Lambda / Cloud Functions / Azure Functions
│   ├── PaaS hosting → Elastic Beanstalk / App Engine / App Service
│   └── HPC / GPU & ML workloads
│
├── 4. Storage
│   ├── Object Storage → S3 / GCS / Azure Blob
│   ├── Block Storage → EBS / PD / Managed Disks
│   ├── Distributed Files → EFS / Filestore / Azure Files
│   ├── Archive tiers → Glacier / Archive / Coldline
│   ├── Life-cycle rules & tiering
│   └── Storage cost optimization
│
├── 5. Databases
│   ├── Relational → RDS / Cloud SQL / Azure SQL
│   │   ├── PostgreSQL, MySQL, SQL Server etc.
│   ├── Distributed SQL → Aurora / AlloyDB / Managed Instance
│   ├── NoSQL → DynamoDB / Firestore / Cosmos DB
│   ├── In-memory → ElastiCache / Memorystore / Azure Cache
│   ├── Data Warehouse → Redshift / BigQuery / Synapse
│   └── Choosing the right database for workload
│
├── 6. Networking & Connectivity
│   ├── VPC / VNet / Virtual Private Cloud
│   ├── Subnets & Routing
│   ├── NAT, Private Endpoints
│   ├── VPN & Direct Connect / ExpressRoute / Interconnect
│   ├── DNS → Route 53 / Cloud DNS / Azure DNS
│   └── Global Load Balancing & CDN → CloudFront / Cloud CDN / Front Door
│
├── 7. DevOps & CI/CD in Cloud
│   ├── CI/CD systems → CodePipeline / Cloud Build / Azure DevOps
│   ├── Artifact & Container Registries
│   ├── Deployment strategies → Blue-Green, Canary, Rolling
│   ├── Infrastructure as Code
│   │   ├── Terraform (multi-cloud standard)
│   │   ├── CloudFormation / Bicep / Deployment Manager
│   ├── Monitoring → CloudWatch / Cloud Monitoring / Azure Monitor
│   └── Logging → CloudTrail / Activity Log / Audit Logs
│
├── 8. Data Engineering & Analytics
│   ├── ETL & Orchestration → Glue / Dataflow / ADF
│   ├── Big Data → EMR / Dataproc / HDInsight
│   ├── Streaming → Kinesis / Pub/Sub / Event Hubs
│   ├── Data Lake & Data Lakehouse architectures
│   ├── SQL on Object Storage → Athena / BigQuery / Synapse
│   └── BI → QuickSight / Looker / Power BI
│
├── 9. Machine Learning & AI in Cloud
│   ├── Managed ML → SageMaker / Vertex AI / Azure ML
│   ├── Training pipelines & model registry
│   ├── Inference endpoints & autoscaling
│   ├── GPU compute
│   ├── Feature Store & MLOps
│   ├── Pre-trained APIs
│   └── Generative AI → Bedrock / Gemini / Azure OpenAI
│
├── 10. Serverless & Event-Driven Architecture
│   ├── API Gateway services
│   ├── Event routing → EventBridge / EventArc / Event Grid
│   ├── Queueing → SQS / Pub/Sub / Service Bus
│   ├── Webhooks & triggers from Object Storage
│   └── Fully serverless app architecture patterns
│
├── 11. Observability & Reliability
│   ├── Metrics → latency, error rate, throughput
│   ├── Distributed tracing & logs
│   ├── Error & crash monitoring
│   ├── SLO / SLA / SLI planning
│   ├── Chaos engineering & fault injection
│   └── Incident management procedures
│
├── 12. Cost Optimization & FinOps
│   ├── Rightsizing compute
│   ├── Spot & reserved instances
│   ├── Storage lifecycle & archive strategy
│   ├── Egress optimization via CDN
│   ├── Autoscaling tuning
│   └── Forecasting, budgeting & anomaly detection
│
└── 13. Real-World Architectures
    ├── Distributed web app (API + DB + LB + CDN)
    ├── Scalable microservices on Kubernetes
    ├── Enterprise Data Lake (S3/GCS/Blob + ETL + Warehouse)
    ├── Real-time streaming analytics architecture
    ├── End-to-end MLOps pipelines
    ├── Serverless SaaS backend
    ├── Multi-region active-active architecture
    └── Multi-cloud & hybrid deployments
