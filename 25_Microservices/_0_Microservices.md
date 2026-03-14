# Microservices

## Content Structure

Microservices Architecture
│
├── Introduction
│   ├── What are microservices and why they emerged
│   ├── Monolithic vs Microservices vs SOA
│   ├── When microservices are the right choice & when not
│   ├── Core characteristics → loose coupling, autonomy, scalability
│   └── Conway’s Law & distributed systems thinking
│
├── Microservices Design Fundamentals
│   ├── Service boundaries & domain decomposition
│   ├── Bounded Context (Domain-Driven Design — DDD)
│   ├── API-first design & contracts
│   ├── Stateless vs stateful services
│   ├── Idempotency in service operations
│   └── Backward compatibility of APIs
│
├── Domain-Driven Design (DDD) Foundation
│   ├── Core domains, subdomains, domain modeling
│   ├── Aggregates, Entities, Value Objects
│   ├── Repositories, Factories, Domain Services
│   ├── Event Storming
│   └── Strategic DDD for microservices boundaries
│
├── Communication Patterns
│   ├── Synchronous communication → REST / gRPC
│   ├── Asynchronous messaging → Event-based communication
│   ├── Message brokers → Kafka, RabbitMQ, SQS, Pub/Sub
│   ├── Event Sourcing & CQRS intro
│   ├── Saga pattern (orchestration/choreography)
│   ├── API Gateway design
│   └── Service discovery & registry
│
├── Data & Storage
│   ├── Database per service principle
│   ├── SQL vs NoSQL per microservice
│   ├── Distributed transactions → 2PC vs Sagas
│   ├── Eventual consistency
│   ├── Change Data Capture (CDC)
│   ├── Polyglot persistence
│   ├── Schema versioning & backward compatible changes
│   └── Data replication & synchronization
│
├── Security in Microservices
│   ├── Authentication & Authorization
│   ├── OAuth2 & OpenID Connect
│   ├── API Gateway-based security (JWT, session tokens)
│   ├── Zero Trust & mutual TLS (mTLS)
│   ├── Secret management solutions
│   ├── Rate limiting & throttling
│   └── OWASP Top 10 security considerations
│
├── Deployment & DevOps for Microservices
│   ├── CI/CD pipelines per microservice
│   ├── Containerization with Docker
│   ├── Kubernetes for orchestration
│   ├── Service Mesh → Istio / Linkerd
│   ├── Observability stack → Prometheus, Grafana, Jaeger, ELK
│   ├── Canary / Blue-Green / A/B deployments
│   └── Infrastructure as Code → Terraform, Helm
│
├── Scalability, Reliability & Performance
│   ├── Horizontal vs vertical scaling
│   ├── Autoscaling policies
│   ├── Circuit Breaker pattern (resilience)
│   ├── Retry with exponential backoff
│   ├── Bulkhead & timeout strategies
│   ├── Load balancing → client-side / server-side / gateway
│   ├── Distributed cache (Redis / Hazelcast)
│   └── Event-driven scaling with queues / streams
│
├── Logging, Monitoring & Observability
│   ├── Centralized logging
│   ├── Correlation ID / Trace ID per request
│   ├── Distributed tracing
│   ├── Metrics & service health endpoints
│   ├── Dashboards for latency, throughput, error rate (RED & USE)
│   └── Alerting & reliability SLOs
│
├── Anti-Patterns & Common Microservices Failures
│   ├── Distributed monolith
│   ├── Chatty communication
│   ├── Shared database across services
│   ├── Oversized microservices
│   ├── Too many services too early
│   └── Fear-based deployments vs automation
│
└── Real-World Microservices Architectures
    ├── E-commerce (catalog + payments + cart + recommendation)
    ├── Food Delivery (restaurant + rider + order + tracking)
    ├── Social Media (feed + messaging + auth + search)
    ├── FinTech wallet/payment system
    ├── Video streaming platform
    ├── Logistics & parcel tracking systems
    ├── SaaS multi-tenant microservices
    └── ML/Data microservices (feature store + inference + analytics)
