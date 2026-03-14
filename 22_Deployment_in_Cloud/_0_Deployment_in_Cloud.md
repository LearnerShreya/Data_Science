# Deployment in Cloud

## Content Structure

Deployment in Cloud
│
├── Introduction
│   ├── What is cloud deployment
│   ├── Traditional vs Container vs Serverless deployment
│   ├── Single-region vs Multi-region deployment
│   ├── Manual vs Automated deployment
│   └── Blue/Green vs Rolling vs Canary deployment
│
├── Application Types for Deployment
│   ├── Static Websites
│   ├── Dynamic Web Applications
│   ├── REST APIs / GraphQL APIs
│   ├── Microservices
│   ├── ML Model Serving
│   └── ETL / Event-driven & Serverless workloads
│
├── Deployment on AWS
│   ├── EC2 deployment (IaaS)
│   ├── Load balancer + Auto Scaling
│   ├── ECS / EKS for container apps
│   ├── Elastic Beanstalk (platform deployment)
│   ├── API Gateway + Lambda (serverless backend)
│   ├── S3 + CloudFront (static website)
│   ├── Lightsail (simplified deployment)
│   ├── SageMaker (ML model deployment)
│   └── AppConfig + Parameter Store for app configs
│
├── Deployment on Azure
│   ├── Azure App Service (web apps, APIs)
│   ├── Azure Functions (serverless)
│   ├── Azure Kubernetes Service (AKS)
│   ├── Container Apps (microservices)
│   ├── VM deployment (IaaS)
│   ├── Static Web Apps (frontend)
│   ├── ML Studio endpoint deployments
│   └── Azure Front Door for global delivery
│
├── Deployment on GCP
│   ├── Cloud Run (serverless containers)
│   ├── App Engine (web/API hosting)
│   ├── GKE (Kubernetes engine)
│   ├── Compute Engine (VM deployment)
│   ├── Cloud Functions (serverless)
│   ├── Cloud Storage + CDN (static hosting)
│   ├── Vertex AI model serving
│   └── Firebase hosting for full-stack apps
│
├── Containers & Kubernetes Deployment
│   ├── Docker container fundamentals
│   ├── Docker Compose & multi-container apps
│   ├── Kubernetes cluster architecture
│   ├── Deployment vs DaemonSet vs StatefulSet
│   ├── ConfigMaps & Secrets
│   ├── Service Mesh (Istio / Linkerd)
│   ├── Ingress / Gateway API
│   └── Helm for deployment templating
│
├── Serverless Deployment Patterns
│   ├── API-driven serverless (API Gateway / Functions / Cloud Run)
│   ├── Event-driven workflows
│   ├── Event routing → EventBridge / EventArc / Event Grid
│   ├── File triggers (S3 / GCS / Blob)
│   └── Cost optimization for serverless scaling
│
├── Deployment Automation & CI/CD
│   ├── CodePipeline (AWS), Azure DevOps, Cloud Build (GCP), GitHub Actions
│   ├── CI vs CD vs Continuous Delivery vs Continuous Deployment
│   ├── Artifact registry & image repositories
│   ├── Release strategies → blue/green, rolling, canary, A/B
│   ├── Secrets + environment variables management
│   └── Tests & automated rollback
│
├── Infrastructure as Code (IaC)
│   ├── Terraform
│   ├── AWS CloudFormation / CDK
│   ├── Azure ARM / Bicep
│   ├── Google Deployment Manager
│   ├── Ansible for config management
│   └── GitOps (Argo CD, Flux)
│
├── Observability After Deployment
│   ├── Monitoring → CloudWatch, Azure Monitor, Cloud Monitoring
│   ├── Logging → central log ingestion
│   ├── Tracing → X-Ray, Application Insights, Cloud Trace
│   ├── Metrics dashboard & uptime alerts
│   ├── Error tracking & autoscaling triggers
│   └── Performance benchmarking (latency, cold start)
│
├── Deployment Security
│   ├── IAM roles & scoped access
│   ├── Network segmentation & VPC isolation
│   ├── Private services & VPC endpoints
│   ├── TLS/HTTPS certificates & automatic renewal
│   ├── WAF & DDoS protection
│   └── Zero Trust & secure DevOps practices
│
├── Cost Optimization for Deployment
│   ├── Right-sizing compute
│   ├── Spot & reserved instances
│   ├── Auto-scaling efficiency
│   ├── Serverless cost considerations
│   ├── CDN caching & egress charge reduction
│   └── Storage & database lifecycle strategy
│
└── Real-World Deployment Use Cases
    ├── MERN / Django / Spring Boot app deployment workflow
    ├── Serverless SaaS backend
    ├── Microservices + Kubernetes + GitOps
    ├── ETL pipeline deployment (Airflow / Data Factory / Dataflow)
    ├── ML model deployment & batch scoring pipeline
    ├── CI/CD multi-region deployment
    └── Multi-cloud & hybrid application deployments
