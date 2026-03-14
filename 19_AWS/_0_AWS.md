# AWS

## Content Structure

Amazon Web Services (AWS)
│
├── Introduction to Cloud & AWS
│   ├── What is cloud computing (IaaS, PaaS, SaaS)
│   ├── Public vs Private vs Hybrid cloud
│   ├── Regions & Availability Zones
│   ├── Shared Responsibility Model
│   ├── Global Infrastructure concepts (Edge, Local Zones)
│   └── AWS Free Tier limits overview
│
├── Identity, Access & Security
│   ├── IAM → Users, Groups, Roles, Policies
│   ├── MFA & Identity Federation (SSO, Cognito overview)
│   ├── KMS (Key Management Service)
│   ├── Secret Manager vs Parameter Store
│   ├── VPC Security Groups & NACLs
│   ├── AWS Organizations & SCPs
│   └── Best practices for securing accounts
│
├── Compute Services
│   ├── EC2 → Instances, AMIs, EBS, Snapshots
│   ├── EC2 Autoscaling Groups & Load Balancers (ALB, NLB)
│   ├── Lambda (Serverless)
│   ├── ECS / EKS (Containers & Kubernetes)
│   ├── Lightsail (simplified cloud hosting)
│   └── Batch computing
│
├── Storage Services
│   ├── S3 → Buckets, storage classes, lifecycle, security
│   ├── Glacier → archival storage & retrieval tiers
│   ├── EBS → block storage
│   ├── EFS → scalable file storage
│   ├── FSx → high-performance storage
│   └── AWS Storage Gateway → hybrid cloud
│
├── Databases
│   ├── RDS → MySQL, PostgreSQL, MariaDB, Oracle, SQL Server
│   ├── Aurora → high-performance distributed DB
│   ├── DynamoDB (NoSQL)
│   ├── ElastiCache (Redis / Memcached)
│   ├── Redshift (Data Warehouse)
│   ├── DocumentDB
│   └── Timestream & Neptune (specialized DBs)
│
├── Networking & Connectivity
│   ├── VPC → Subnets, Route Tables, Gateways
│   ├── Public vs Private Subnets
│   ├── NAT Gateway, Bastion Host
│   ├── VPC Peering & Transit Gateway
│   ├── Direct Connect & VPN
│   ├── Elastic IP, ENI, IPv6
│   └── DNS using Route 53
│
├── Analytics & Data Engineering
│   ├── Glue (ETL)
│   ├── Athena (SQL on S3)
│   ├── EMR (Spark/Hadoop clusters)
│   ├── Redshift (Data Warehouse)
│   ├── Kinesis (Streaming)
│   ├── QuickSight (BI dashboards)
│   └── Data Lake architecture on AWS
│
├── Machine Learning & AI
│   ├── SageMaker end-to-end ML workflow
│   ├── Training & inference endpoints
│   ├── AutoML
│   ├── Feature Store
│   ├── Rekognition & Textract
│   ├── Comprehend & Translate
│   ├── Polly (Text-to-speech)
│   └── Bedrock (Generative AI)
│
├── Application Integration
│   ├── SQS (Message Queue)
│   ├── SNS (Notifications)
│   ├── EventBridge
│   ├── Step Functions (Workflows)
│   ├── API Gateway
│   └── AppSync (GraphQL)
│
├── DevOps & CI/CD
│   ├── CodeCommit (Git repo)
│   ├── CodeBuild (build automation)
│   ├── CodeDeploy (deployment)
│   ├── CodePipeline (CI/CD orchestration)
│   ├── Container CI/CD integrations
│   └── Monitoring CI/CD pipelines
│
├── Monitoring & Observability
│   ├── CloudWatch → logs, metrics, alarms, dashboards
│   ├── CloudTrail → governance & auditing
│   ├── X-Ray → distributed tracing
│   ├── Billing monitoring & budgets
│   └── Cost optimization & cost explorer
│
├── Deployment & Infrastructure Automation
│   ├── CloudFormation (IaC)
│   ├── CDK (Cloud Development Kit)
│   ├── Terraform on AWS
│   ├── AMI pipelines
│   └── Blue/Green & Canary deployments
│
├── Hybrid & Enterprise Tools
│   ├── Outposts
│   ├── Snowball / Snowflake / Snowmobile
│   ├── Control Tower
│   ├── Trusted Advisor
│   └── Service Catalog
│
├── Serverless Architectures
│   ├── Lambda + API Gateway backend
│   ├── Event-driven S3 / EventBridge workloads
│   ├── Serverless authentication (Cognito)
│   ├── Step Functions orchestrations
│   └── Serverless full-stack apps (Amplify)
│
├── Security & Compliance
│   ├── Encryption in transit & at rest
│   ├── VPC isolation best practices
│   ├── IAM least privilege design
│   ├── Firewall Manager & Shield (DDoS)
│   ├── WAF & rate limiting
│   ├── Regulatory compliance (HIPAA, GDPR, PCI)
│   └── Managing multi-account governance
│
└── Real-World Architectures & Use Cases
    ├── Scalable 3-tier web app (ALB + ASG + RDS)
    ├── Enterprise Data Lake (S3 + Glue + Athena + Redshift)
    ├── Real-time streaming analytics (Kinesis + Lambda)
    ├── IoT data ingestion (IoT Core + S3 + DynamoDB)
    ├── ML production pipeline (SageMaker end-to-end)
    ├── Microservices with service mesh (EKS + App Mesh)
    └── Low-cost serverless SaaS backend (Lambda + DynamoDB)
