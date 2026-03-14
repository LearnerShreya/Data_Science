# Azure

## Content Structure

Microsoft Azure
│
├── Introduction to Cloud & Azure
│   ├── What is cloud computing (IaaS, PaaS, SaaS)
│   ├── Public vs Private vs Hybrid cloud
│   ├── Azure global infrastructure → Regions, Zones, Paired Regions
│   ├── Resource Groups, Subscriptions, Management Groups
│   ├── Azure Portal, CLI, PowerShell, ARM Templates
│   └── Azure Pricing & Cost Management
│
├── Identity, Access & Security
│   ├── Azure Active Directory (AAD)
│   ├── Users, Groups & Enterprise Apps
│   ├── RBAC (Role-Based Access Control)
│   ├── Conditional Access & MFA
│   ├── Managed Identities
│   ├── Key Vault (secrets, certificates, keys)
│   └── Defender for Cloud
│
├── Compute Services
│   ├── Virtual Machines (VMs)
│   ├── VM Scale Sets & Load Balancers
│   ├── Azure App Service (Web Apps)
│   ├── Azure Functions (Serverless)
│   ├── Azure Container Instances (ACI)
│   ├── Azure Kubernetes Service (AKS)
│   └── Dedicated hosts, Spot & reserved instances
│
├── Storage Services
│   ├── Azure Blob Storage (Hot, Cool, Archive tiers)
│   ├── Containers, Access Tiers, SAS Tokens
│   ├── Azure Files (SMB/NFS)
│   ├── Table & Queue Storage
│   ├── Disk Storage (Premium SSD, Ultra Disk)
│   └── Storage security + lifecycle + replication
│
├── Databases
│   ├── Azure SQL Database (PaaS)
│   ├── SQL Managed Instance
│   ├── PostgreSQL & MySQL Flexible Server
│   ├── Cosmos DB (NoSQL — multiple APIs)
│   ├── Azure Cache for Redis
│   └── Azure Synapse Analytics (Data Warehouse)
│
├── Networking & Connectivity
│   ├── VNet, Subnets, Route Tables
│   ├── Public vs Private Endpoints
│   ├── Network Security Groups (NSG)
│   ├── VPN Gateway & ExpressRoute
│   ├── Application Gateway & WAF
│   ├── Traffic Manager & Front Door
│   └── DNS Zones
│
├── Data & Analytics (Data Engineering on Azure)
│   ├── Data Lake Storage Gen2
│   ├── Azure Data Factory (ETL/ELT)
│   ├── Azure Synapse (SQL + Spark + Pipelines)
│   ├── HDInsight (Hadoop/Spark/Kafka clusters)
│   ├── Azure Databricks
│   ├── Event Hubs, Stream Analytics
│   └── Analysis Services & Power BI integration
│
├── AI & Machine Learning
│   ├── Azure Machine Learning Studio
│   ├── Training jobs, Pipelines, Compute clusters
│   ├── Deployment & MLOps endpoints
│   ├── Responsible AI & Model Interpretability
│   ├── Cognitive Services (Vision, Speech, Language)
│   └── Azure OpenAI Service (LLMs & GPT APIs)
│
├── Application Development & Integration
│   ├── Azure API Management
│   ├── Event Grid (Pub/Sub)
│   ├── Service Bus (Messaging)
│   ├── Logic Apps (Workflow automation)
│   ├── Web PubSub (realtime apps)
│   └── Durable Functions (stateful serverless)
│
├── DevOps & CI/CD
│   ├── Azure DevOps Pipelines (build & release)
│   ├── Azure Repos (Git)
│   ├── Artifacts & Test Plans
│   ├── GitHub Actions + Azure
│   ├── Deployment slots & blue-green deployments
│   └── IaC with ARM Templates & Bicep
│
├── Monitoring, Governance & FinOps
│   ├── Azure Monitor → Metrics, Logs, Alerts
│   ├── Log Analytics Workspace & Kusto (KQL)
│   ├── Application Insights
│   ├── Cost Management + Budgets
│   ├── Azure Advisor optimization
│   └── Policy & Blueprints (governance at scale)
│
├── Hybrid, Multi-Cloud & Enterprise Solutions
│   ├── Azure Arc (Hybrid & multi-cloud management)
│   ├── Azure Stack / Edge
│   ├── AD Connect & AAD B2B/B2C federation
│   ├── Backup & Site Recovery
│   ├── Private Link and VNet integration with SaaS
│   └── Zero Trust Architecture on Azure
│
├── Serverless & Event-Driven Architectures
│   ├── Azure Functions + Event Grid + Service Bus
│   ├── Microservices with DAPR
│   ├── Event sourcing + CQRS patterns on Azure
│   ├── Durable orchestrations
│   └── End-to-end serverless SaaS apps
│
└── Real-World Reference Architectures
    ├── Scalable web app (App Service + SQL + Front Door)
    ├── Enterprise Data Lake (ADLS + ADF + Databricks + Synapse)
    ├── Big data streaming (Event Hubs + Stream Analytics)
    ├── ML pipeline (AML + Data Lake + Kubernetes inference)
    ├── IoT solution (IoT Hub + Cosmos DB + Functions)
    ├── Microservices on AKS + API Management
    └── Secure multi-region failover architecture
