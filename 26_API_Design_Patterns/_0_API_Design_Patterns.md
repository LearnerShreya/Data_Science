# API Design Patterns

## Content Structure

API Design Patterns
│
├── Introduction to API Design
│   ├── What is an API
│   ├── REST vs GraphQL vs gRPC vs SOAP vs WebSockets
│   ├── Internal APIs vs Public APIs vs Partner APIs
│   ├── Synchronous vs Asynchronous APIs
│   └── API-first approach & contract-driven development
│
├── Fundamentals of REST API Design
│   ├── Resources & URI naming conventions
│   ├── HTTP methods (GET, POST, PUT, PATCH, DELETE)
│   ├── HTTP status codes (2xx / 3xx / 4xx / 5xx)
│   ├── Request / Response structure
│   ├── Pagination, filtering, sorting, search
│   ├── Request validation & normalization
│   └── Error handling format standards
│
├── API Design Principles
│   ├── Idempotency of operations
│   ├── Backward compatibility & versioning
│   ├── API evolution without breaking consumers
│   ├── HATEOAS & discoverability
│   ├── Loose coupling & separation of concerns
│   ├── Consistent response schema
│   └── Circuit breaking & timeout strategies
│
├── Authentication & Authorization
│   ├── API Keys (basic)
│   ├── OAuth2.0 – Client Credentials, Auth Code, PKCE
│   ├── OpenID Connect
│   ├── JWT (JSON Web Tokens)
│   ├── Refresh tokens & token rotation
│   ├── Role-based and attribute-based access control
│   └── mTLS for high-security environments
│
├── Advanced REST Design Patterns
│   ├── Bulk APIs (batch operations)
│   ├── Async job-based APIs (long-running tasks)
│   ├── Soft delete vs hard delete
│   ├── Upsert semantics
│   ├── Partial updates (PATCH)
│   ├── Delta APIs
│   ├── Webhooks for event notifications
│   └── Rate limiting & quota enforcement
│
├── Event-Driven API Patterns
│   ├── Pub/Sub event-driven architecture
│   ├── Webhooks & callback events
│   ├── Event Sourcing
│   ├── Outbox pattern
│   ├── Saga (orchestration vs choreography)
│   ├── Event versioning & reprocessing
│   └── Contract testing for event schemas
│
├── API Gateways & Edge Patterns
│   ├── API Gateway responsibilities (auth, routing, throttling)
│   ├── Composition pattern (aggregator)
│   ├── Backend-for-Frontend (BFF)
│   ├── Façade pattern for legacy systems
│   ├── Service Mesh (Istio / Linkerd)
│   ├── Canary & A/B control via gateway
│   └── GraphQL as gateway on top of microservices
│
├── GraphQL API Design
│   ├── Schema-first design
│   ├── Queries, Mutations, Subscriptions
│   ├── Field resolvers
│   ├── Avoiding N+1 query problem
│   ├── Caching, pagination & batching
│   └── Federation and distributed schema stitching
│
├── gRPC API Design
│   ├── Protocol Buffers (protobuf)
│   ├── Unary, streaming & bidirectional streaming RPCs
│   ├── API contract with proto files
│   ├── Backward-compatible schema evolution
│   ├── Load balancing & service mesh integration
│   └── Security & mTLS for gRPC
│
├── API Error Handling Patterns
│   ├── Standard error envelope structure
│   ├── Business errors vs validation errors vs system errors
│   ├── Retryable vs non-retryable error classification
│   ├── Problem Details (RFC 7807)
│   ├── TraceID / CorrelationID for observability
│   └── Global error middleware
│
├── API Documentation & Developer Experience (DX)
│   ├── OpenAPI/Swagger specification
│   ├── Postman Collections
│   ├── API sandboxes & mock servers
│   ├── Auto-generated client SDKs
│   ├── Behavioral examples (request/response pairs)
│   └── Self-service onboarding experience
│
├── Security, Governance & Compliance
│   ├── Data Privacy → PII & GDPR compliance
│   ├── Threat protection (API Firewall / WAF)
│   ├── Input sanitization & safe serialization
│   ├── Token encryption & secrets rotation
│   ├── Replay-attack protection (nonce/timestamp)
│   ├── Automated audit logs
│   └── Access scopes & least privilege strategy
│
├── Observability & Monitoring
│   ├── Structured logs
│   ├── Audit trails & API analytics
│   ├── Metrics → latency, throughput, error rate
│   ├── Distributed tracing
│   ├── SLIs / SLOs / SLAs for APIs
│   └── Chaos testing for resilience
│
└── Real-World API Examples & Blueprints
    ├── Payment APIs (Stripe, Razorpay)
    ├── Social APIs (Instagram Graph API)
    ├── Map/Geo APIs (Google Maps, Mapbox)
    ├── Recommendation & search APIs
    ├── Webhooks for e-commerce workflows
    ├── Real-time streaming APIs (WebSockets)
    └── API Marketplace & monetization patterns
