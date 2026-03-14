# Distributed Systems Concepts

## Content Structure

Distributed Systems Concepts
│
├── Introduction
│   ├── What is a distributed system
│   ├── Distributed systems vs centralized systems
│   ├── Why distributed systems exist (scalability, fault tolerance)
│   ├── Taxonomy → client-server, peer-to-peer, edge, cloud-native
│   └── Real-world platforms using distributed systems (Google, Netflix, Amazon)
│
├── Core Principles
│   ├── Concurrency & parallelism
│   ├── Coordination & synchronization
│   ├── State management (shared state vs replicated state)
│   ├── Autonomy of nodes
│   ├── High availability vs consistency
│   └── Distributed value transfer (message-based collaboration)
│
├── Time, Clocks & Ordering
│   ├── Absence of global clock
│   ├── Lamport clocks
│   ├── Vector clocks
│   ├── Total order vs partial order
│   ├── Happens-Before relationship
│   └── Clock skew / drift & synchronization challenges
│
├── Communication Foundations
│   ├── Remote Procedure Call (RPC) fundamentals
│   ├── REST, gRPC, WebSockets messaging
│   ├── Asynchronous messaging via queues & streams
│   ├── Message delivery semantics → at-least-once / at-most-once / exactly-once
│   ├── Backpressure & flow control
│   └── Gossip protocols
│
├── Consistency & Replication
│   ├── Strong consistency vs eventual consistency
│   ├── Read-your-writes / Causal / Monotonic consistency models
│   ├── Synchronous vs asynchronous replication
│   ├── Quorums (R/W quorums & trade-offs)
│   ├── Multi-leader vs leader-follower vs leaderless replication
│   └── Conflict resolution techniques (CRDTs, vector clocks, last-write-wins)
│
├── CAP & PACELC Theorems
│   ├── CAP → Consistency / Availability / Partition-tolerance trade-off
│   ├── PACELC → Latency/Consistency decisions under normal + partition cases
│   └── Choosing system design based on constraints
│
├── Fault Tolerance & Reliability
│   ├── Failure models → crash, omission, Byzantine
│   ├── Retry strategies & exponential backoff
│   ├── Failover & leader election
│   ├── Replication & checkpointing
│   ├── Self-healing systems
│   └── Failure detectors & heartbeats
│
├── Consensus Algorithms
│   ├── Why consensus is hard in distributed systems
│   ├── Two-Phase Commit (2PC) & Three-Phase Commit (3PC)
│   ├── Raft consensus algorithm
│   ├── Paxos algorithm
│   ├── ZAB (ZooKeeper Atomic Broadcast)
│   └── Practical implementations → Zookeeper, etcd, Consul
│
├── Distributed Transactions
│   ├── ACID vs BASE
│   ├── 2PC vs Optimistic concurrency vs MVCC
│   ├── Sagas (choreography & orchestration)
│   ├── Idempotency & retry-safe design
│   └── Distributed locks
│
├── Scalability & Partitioning
│   ├── Horizontal vs Vertical scaling
│   ├── Stateless vs stateful services
│   ├── Sharding & data partitioning
│   ├── Consistent hashing
│   ├── Load balancing (client-side, proxy, global LB)
│   └── Geo-distributed deployments
│
├── Distributed Coordination
│   ├── Leader election
│   ├── Distributed locks
│   ├── Barriers & semaphores
│   ├── Service discovery
│   └── Coordination systems → Zookeeper / etcd / Consul
│
├── Monitoring & Observability
│   ├── Distributed tracing (TraceID / SpanID)
│   ├── Structured logging & log aggregation
│   ├── Metrics → latency, throughput, saturation, error rate
│   ├── RED / USE methods
│   ├── SLA / SLO / SLI
│   └── Chaos engineering
│
├── Security in Distributed Systems
│   ├── Identity & trust across nodes
│   ├── mTLS / token authentication
│   ├── Secure inter-service communication
│   ├── Policy enforcement & Zero Trust
│   └── Data confidentiality & auditing
│
├── Distributed Systems in Cloud
│   ├── Kubernetes control plane
│   ├── Serverless distributed computing
│   ├── Data lake & data warehouse architectures
│   ├── Distributed ML pipelines
│   ├── Edge computing vs cloud computing
│   └── Multi-cloud / hybrid distributed system
│
└── Real-World Distributed Systems Examples
    ├── Distributed caching (Redis / Hazelcast / Memcached)
    ├── Distributed databases (Cassandra, DynamoDB, Spanner, CockroachDB)
    ├── Distributed queues/streams (Kafka, Pulsar, Kinesis)
    ├── Distributed file storage (HDFS, Ceph, S3, ADLS, GCS)
    ├── Content delivery networks (CDN)
    ├── Blockchain peer-to-peer systems
    └── Real-time communication platforms (WhatsApp / Teams)
