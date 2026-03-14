# PostgreSQL

## Content Structure

PostgreSQL
│
├── Introduction
│   ├── What is PostgreSQL and why it is powerful
│   ├── PostgreSQL vs MySQL vs SQL Server vs Oracle
│   ├── Installation & psql basics
│   ├── PostgreSQL workflow → client, server, database
│   └── PostgreSQL ecosystem (pgAdmin, Extensions, PostGIS)
│
├── Database Basics
│   ├── Database, Schema, Table, Row, Column
│   ├── Datatypes → numeric, string, boolean, date/time, UUID, JSON/JSONB, arrays
│   ├── NULL handling
│   ├── DEFAULT values
│   └── Comments on tables & columns
│
├── SQL Commands
│   ├── DDL → CREATE, DROP, ALTER, TRUNCATE, RENAME
│   ├── DML → INSERT, UPDATE, DELETE
│   ├── DQL → SELECT
│   ├── DCL → GRANT, REVOKE
│   └── TCL → COMMIT, ROLLBACK, SAVEPOINT
│
├── SELECT Query Deep Dive
│   ├── WHERE clause
│   ├── ORDER BY
│   ├── DISTINCT
│   ├── LIMIT & OFFSET
│   ├── BETWEEN, IN, LIKE
│   ├── ANY, ALL, EXISTS
│   ├── CASE & conditional expressions
│   └── Window Functions preview
│
├── Joins
│   ├── INNER JOIN
│   ├── LEFT / RIGHT OUTER JOIN
│   ├── FULL OUTER JOIN
│   ├── CROSS JOIN
│   ├── NATURAL JOIN
│   └── Self JOIN
│
├── Aggregations & Grouping
│   ├── GROUP BY
│   ├── HAVING
│   ├── COUNT, SUM, AVG, MAX, MIN
│   ├── GROUPING SETS
│   ├── CUBE
│   └── ROLLUP
│
├── Set Operators
│   ├── UNION
│   ├── UNION ALL
│   ├── INTERSECT
│   └── EXCEPT
│
├── Constraints & Data Integrity
│   ├── PRIMARY KEY
│   ├── FOREIGN KEY
│   ├── UNIQUE
│   ├── NOT NULL
│   ├── CHECK
│   ├── DEFAULT
│   ├── ON DELETE / ON UPDATE rules
│   └── DEFERRABLE constraints
│
├── Functions & Operators
│   ├── String functions
│   ├── Date & time functions
│   ├── Numeric & math functions
│   ├── JSON / JSONB functions
│   ├── Array functions
│   └── Type casting / conversion
│
├── Views
│   ├── Simple View
│   ├── Updatable View
│   ├── WITH CHECK OPTION
│   └── Materialized View
│
├── Indexing & Performance
│   ├── B-Tree Index
│   ├── Hash Index
│   ├── GIN / GiST / BRIN indexes
│   ├── Partial Index
│   ├── Expression Index
│   ├── Multi-column Index
│   ├── Index only scan
│   ├── EXPLAIN / ANALYZE
│   └── Vacuum / AutoVacuum / Reindexing
│
├── Subqueries & CTE
│   ├── Scalar subqueries
│   ├── Multi-row subqueries
│   ├── Correlated subqueries
│   ├── CTE (WITH)
│   ├── Recursive CTE
│   └── CTE vs Subquery performance
│
├── Transactions & Concurrency
│   ├── COMMIT, ROLLBACK, SAVEPOINT
│   ├── ACID properties
│   ├── MVCC (Multi-Version Concurrency Control)
│   ├── Locking → Row-level & Table-level locks
│   ├── Isolation levels → Read Uncommitted, Read Committed, Repeatable Read, Serializable
│   └── Deadlocks & conflict resolution
│
├── Stored Programs
│   ├── Stored Procedures
│   ├── Functions (PL/pgSQL)
│   ├── Triggers
│   ├── Events / Job scheduling (pg_cron)
│   └── Error handling with RAISE
│
├── JSON & Unstructured Data
│   ├── JSON vs JSONB
│   ├── Indexing JSON
│   ├── Querying JSON fields
│   └── Hybrid relational + document modelling
│
├── Advanced Features
│   ├── Partitioning (Range, List, Hash)
│   ├── Tablespaces
│   ├── Foreign Data Wrapper (FDW)
│   ├── Temporal / Time-travel tables
│   ├── Lateral Joins
│   ├── Generated columns
│   └── Logical Replication & Streaming Replication (overview)
│
├── Security
│   ├── Roles & Privileges
│   ├── Authentication methods
│   ├── Row Level Security (RLS)
│   ├── Encryption (data-at-rest & in-transit)
│   └── Audit logging
│
├── Backup & Restore
│   ├── pg_dump / pg_restore
│   ├── Physical backups
│   ├── Point-in-time recovery
│   └── WAL archiving
│
├── Deployment & Cloud
│   ├── Docker + PostgreSQL
│   ├── PgAdmin management
│   ├── Scaling PostgreSQL (vertical & horizontal)
│   ├── Managed PostgreSQL → AWS RDS, Azure, GCP
│   └── Performance tuning in production
│
└── Real-World Use Cases
    ├── OLTP systems
    ├── Analytical DB with Materialized Views
    ├── Time-series DB with partitioning
    ├── Geospatial DB using PostGIS
    ├── Financial transactions system
    ├── Logging & events storage
    └── Enterprise business applications
