# Low-Level Design (LLD) & High-Level Design (HLD)

## Content Structure

System Design: High-Level & Low-Level Design
│
├── Introduction
│   ├── What is System Design & why it matters
│   ├── HLD vs LLD → scope, deliverables, audience
│   ├── Functional vs Non-functional requirements
│   ├── Architecture styles → Monolithic, Microservices, Event-Driven, Serverless
│   └── SDLC relationship (design before code)
│
├── High-Level Design (HLD)
│   ├── Requirement gathering
│   │   ├── Business requirements
│   │   ├── Functional requirements (FR)
│   │   ├── Non-functional requirements (NFR) → scalability, latency, availability
│   ├── Defining system boundaries
│   ├── System architecture diagram
│   ├── Module decomposition
│   ├── API specification (REST/GraphQL)
│   ├── Database (schema or NoSQL collection design overview)
│   ├── Data flow & control flow
│   ├── Consistency vs availability decisions
│   ├── Infrastructure decisions (compute, storage, network)
│   └── HLD deliverables (diagrams, capacity estimates, SLAs)
│
├── Low-Level Design (LLD)
│   ├── Class design & interfaces
│   ├── Object modelling (UML Class Diagrams)
│   ├── Method-level design & signatures
│   ├── Data structure decisions
│   ├── Design patterns usage (Factory, Singleton, Strategy, Observer, etc.)
│   ├── Sequence diagrams
│   ├── State diagrams
│   ├── Database table-level design (PK/FK, indexing, constraints)
│   ├── Exception & failure handling
│   └── LLD deliverables (class diagrams + pseudo code)
│
├── Core Concepts for HLD
│   ├── Load balancing
│   ├── Caching layers (client, CDN, database cache)
│   ├── Database selection → SQL vs NoSQL
│   ├── Sharding & partitioning
│   ├── Replication (master–slave, multi-region)
│   ├── Message queues & streaming (Kafka, SQS, Pub/Sub)
│   ├── API Gateway & Service mesh
│   ├── Distributed transactions & eventual consistency
│   └── CAP theorem / PACELC
│
├── Core Concepts for LLD
│   ├── SOLID principles
│   ├── DRY / KISS / YAGNI
│   ├── Composition vs inheritance
│   ├── Entity-Relationship modelling
│   ├── Threading & concurrency safety
│   ├── Rate limiting & back-pressure handling in services
│   ├── Clean code & modular architecture
│   └── Logging, error propagation & retries
│
├── Design Patterns Mapping
│   ├── Creational → Singleton, Factory, Builder, Prototype
│   ├── Structural → Adapter, Facade, Bridge, Decorator, Composite
│   ├── Behavioral → Strategy, Observer, State, Command, Iterator
│   ├── Architectural → CQRS, Event-Sourcing, Hexagonal, MVC/MVP/MVVM
│   └── Anti-patterns & when not to use patterns
│
├── Database Design in HLD/LLD
│   ├── Conceptual, Logical & Physical models
│   ├── Normalization vs Denormalization
│   ├── Indexing rules
│   ├── Transaction isolation levels
│   ├── ORM vs raw query models
│   └── Data retention & archival strategies
│
├── API Design in HLD/LLD
│   ├── REST principles (resources, verbs, status codes)
│   ├── GraphQL fundamentals
│   ├── gRPC for internal microservices
│   ├── Pagination, filtering, versioning
│   ├── AuthN/AuthZ (OAuth2, JWT, sessions)
│   └── Idempotency & rate limiting
│
├── Performance, Reliability & Scalability
│   ├── Horizontal vs vertical scaling
│   ├── Performance profiling before scaling
│   ├── Autoscaling triggers
│   ├── Fault tolerance & graceful degradation
│   ├── Circuit breaker & retry patterns
│   ├── SLA / SLO / SLI planning
│   └── Observability (metrics, logs, traces)
│
└── Real-World End-to-End Examples
    ├── URL Shortener (TinyURL)
    ├── Instagram / TikTok design
    ├── WhatsApp / Messenger chat system
    ├── YouTube / Netflix video streaming
    ├── Uber / Ola ride-sharing system
    ├── Amazon / Flipkart e-commerce system
    ├── Zomato / Swiggy food-delivery system
    ├── Payment Gateway
    └── Machine Learning pipeline system design (feature store → training → online inference)
