# MongoDB

## Content Structure

MongoDB (NoSQL Database)
│
├── Introduction
│   ├── What is NoSQL database
│   ├── Types of NoSQL → Document, Key-Value, Wide Column, Graph
│   ├── Why MongoDB? (Use cases & advantages)
│   ├── MongoDB vs MySQL / PostgreSQL
│   ├── BSON vs JSON
│   └── Installation → MongoDB Server, MongoDB Atlas, Compass, Shell
│
├── Basics of MongoDB
│   ├── Cluster → Database → Collection → Document → Field
│   ├── Datatypes → string, number, bool, arrays, embedded docs, date, ObjectId
│   ├── Collections vs Tables
│   ├── Schema-less design
│   └── Import / Export Data → bsondump, mongoimport, mongoexport
│
├── CRUD Operations
│   ├── Create → insertOne, insertMany
│   ├── Read → find, findOne
│   ├── Update → updateOne, updateMany, replaceOne
│   ├── Delete → deleteOne, deleteMany
│   ├── Upsert
│   └── Projection → include/exclude fields
│
├── Query Operators
│   ├── Comparison → $eq, $ne, $gt, $gte, $lt, $lte
│   ├── Logical → $and, $or, $not, $nor
│   ├── Membership → $in, $nin
│   ├── Pattern → $regex
│   ├── Existence → $exists
│   ├── Array operators → $size, $all, $elemMatch
│   └── Type Operator → $type
│
├── Indexing & Performance
│   ├── createIndex, dropIndex
│   ├── Single-field index
│   ├── Compound index
│   ├── Multikey index (arrays)
│   ├── TTL index (auto-expire)
│   ├── Text index & Search
│   ├── Unique index
│   ├── Partial index
│   ├── Background index builds
│   ├── Collation rules (sorting, case-sensitivity)
│   └── Query Performance → explain()
│
├── Aggregation Framework
│   ├── Aggregation pipeline
│   ├── Pipeline stages → match, group, project, unwind, sort, limit, lookup, facet
│   ├── Accumulators → sum, count, avg, min, max, push, addToSet
│   ├── Array transformations → map, filter, reduce
│   └── Multi-level & nested aggregations
│
├── Data Modeling Concepts
│   ├── Embedded vs Referenced documents
│   ├── Normalization vs Denormalization in NoSQL
│   ├── When to embed vs link collections
│   ├── Schema Design Patterns
│   │   ├── Extended reference pattern
│   │   ├── Subset pattern
│   │   ├── Bucketing
│   │   └── Attribute pattern
│   ├── Polymorphic schema
│   └── Document versioning
│
├── Relationships & Joins
│   ├── Manual referencing
│   ├── DBRef
│   ├── $lookup (joins across collections)
│   ├── Nested arrays & flattening
│   └── Limitation of joins in NoSQL
│
├── Transactions & Concurrency
│   ├── ACID transactions in MongoDB
│   ├── Multi-document transactions
│   ├── Write concerns & read concerns
│   ├── Atomic operations
│   └── Session-based transactions
│
├── Sharding & Replication (Scalability)
│   ├── Replica sets (high availability)
│   ├── Read/write preference in replica sets
│   ├── Sharding architecture → shards, config servers, routers
│   ├── Shard keys & balanced distribution
│   ├── Horizontal scaling concept
│   └── Failover & auto election
│
├── Security & Governance
│   ├── Users & roles
│   ├── Authentication & Authorization
│   ├── Encryption at rest & in transit
│   ├── Network security (IP allow list)
│   ├── Auditing
│   └── Backup & restore
│
├── Tools & Ecosystem
│   ├── MongoDB Compass (GUI)
│   ├── Aggregation Pipeline Builder
│   ├── MongoDB Atlas (managed cloud DB)
│   ├── Mongo Shell vs mongosh
│   └── MongoDB Charts
│
├── Integrations (Development & Data Science)
│   ├── Python → PyMongo, Motor (Async)
│   ├── JavaScript → Node.js + Mongoose
│   ├── Spark Connector for Big Data
│   ├── ETL via Kafka + Mongo
│   ├── Export to Pandas & DataFrames
│   └── MongoDB + REST APIs
│
├── Monitoring & Performance Tuning
│   ├── Slow query logs
│   ├── Profiler
│   ├── Index & query tuning
│   ├── Memory & cache usage
│   └── Disk I/O & cluster monitoring
│
└── Real-World Use Cases
    ├── Scalable logging and event storage
    ├── E-commerce product catalogs
    ├── User profile management system
    ├── Content / CMS systems
    ├── IoT sensor data & telemetry
    ├── Gaming leaderboards & real-time analytics
    └── Hybrid structured + semi-structured business apps
