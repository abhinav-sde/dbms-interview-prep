# Database Management (DBMS) Master

Welcome to the DBMS Interview Questions repository. This guide covers relational databases, NoSQL systems, transactions, indexing, and distributed data design used in SDE interviews.

Detailed tracks:
- [RDBMS Fundamentals](./RDBMS/README.md)
- [NoSQL Fundamentals](./NOSQL/README.md)

## Table of Contents

### 1. Database Basics
- 1.1 [What is a DBMS?](#11-what-is-a-dbms)
- 1.2 [What is the difference between DBMS and RDBMS?](#12-what-is-the-difference-between-dbms-and-rdbms)
- 1.3 [What is a schema?](#13-what-is-a-schema)
- 1.4 [What is ER modeling?](#14-what-is-er-modeling)

### 2. Relational Design
- 2.1 [What are primary keys and foreign keys?](#21-what-are-primary-keys-and-foreign-keys)
- 2.2 [What is normalization?](#22-what-is-normalization)
- 2.3 [What are 1NF, 2NF, 3NF, and BCNF?](#23-what-are-1nf-2nf-3nf-and-bcnf)
- 2.4 [When do you denormalize?](#24-when-do-you-denormalize)

### 3. Transactions & Concurrency
- 3.1 [What are ACID properties?](#31-what-are-acid-properties)
- 3.2 [What are isolation levels?](#32-what-are-isolation-levels)
- 3.3 [What is MVCC?](#33-what-is-mvcc)
- 3.4 [What is a deadlock?](#34-what-is-a-deadlock)

### 4. Indexing & Performance
- 4.1 [How do indexes work?](#41-how-do-indexes-work)
- 4.2 [What is a clustered index?](#42-what-is-a-clustered-index)
- 4.3 [What is a covering index?](#43-what-is-a-covering-index)
- 4.4 [What is SARGability?](#44-what-is-sargability)

### 5. Distributed Data & NoSQL
- 5.1 [What is the CAP theorem?](#51-what-is-the-cap-theorem)
- 5.2 [What is BASE?](#52-what-is-base)
- 5.3 [What are the main NoSQL families?](#53-what-are-the-main-nosql-families)
- 5.4 [When do you choose SQL vs NoSQL?](#54-when-do-you-choose-sql-vs-nosql)

### 6. Analytical Design
- 6.1 [What is OLTP vs OLAP?](#61-what-is-oltp-vs-olap)
- 6.2 [What is a star schema?](#62-what-is-a-star-schema)
- 6.3 [What are SCD types?](#63-what-are-scd-types)

---

## 1. Database Basics

### 1.1 What is a DBMS?
- A Database Management System stores, retrieves, secures, and manages data with a catalog, query engine, transaction log, and concurrency control.
- Core jobs: persistence, integrity, concurrent access, recovery, and efficient query execution.

### 1.2 What is the difference between DBMS and RDBMS?
- **DBMS**: general data manager. Storage may be hierarchical, network, document, or key-value.
- **RDBMS**: implements the relational model with tables, keys, SQL, constraints, and ACID transactions.

### 1.3 What is a schema?
- **Logical schema**: tables, columns, relationships, and constraints.
- **Physical schema**: indexes, partitions, file layout, and storage settings.

### 1.4 What is ER modeling?
- A conceptual model of entities, attributes, and relationships.
- Entities map to tables, attributes to columns, and identifiers to primary keys.

[Back to Top](#table-of-contents)

---

## 2. Relational Design

### 2.1 What are primary keys and foreign keys?
- **Primary key**: uniquely identifies a row and enforces entity integrity.
- **Foreign key**: references a parent key and enforces referential integrity.
- Many-to-many relationships use a junction table with two foreign keys.

### 2.2 What is normalization?
- Organizes data to reduce redundancy and avoid insert, update, and delete anomalies.
- Driven by functional dependencies: if A determines B, B should live with A.

### 2.3 What are 1NF, 2NF, 3NF, and BCNF?
- **1NF**: atomic values, no repeating groups.
- **2NF**: 1NF plus no partial dependency on a composite key.
- **3NF**: 2NF plus no transitive dependency.
- **BCNF**: every determinant is a candidate key.

### 2.4 When do you denormalize?
- Read-heavy reporting, fewer joins, and cached aggregates.
- Keep a clear source of truth and a refresh strategy so copies stay consistent.

[Back to Top](#table-of-contents)

---

## 3. Transactions & Concurrency

### 3.1 What are ACID properties?
- **Atomicity**: all-or-nothing commit, usually via WAL and rollback.
- **Consistency**: constraints and invariants hold after each transaction.
- **Isolation**: concurrent transactions do not corrupt each other's view of data.
- **Durability**: committed data survives crashes through flushed logs and checkpoints.

### 3.2 What are isolation levels?
- **Read Uncommitted**: dirty reads possible.
- **Read Committed**: no dirty reads.
- **Repeatable Read**: same row read twice returns the same value.
- **Serializable**: transactions behave as if run one after another.
- Phenomena to name in interviews: dirty read, non-repeatable read, phantom, write skew.

### 3.3 What is MVCC?
- Multi-Version Concurrency Control keeps row versions so readers do not block writers.
- Used by PostgreSQL, Oracle, and InnoDB to raise concurrency without locking every read.

### 3.4 What is a deadlock?
- Two or more transactions wait on locks held by each other.
- Engines detect cycles and abort one victim. Prevention: lock in a consistent order and keep transactions short.

[Back to Top](#table-of-contents)

---

## 4. Indexing & Performance

### 4.1 How do indexes work?
- An index is a sorted lookup structure, commonly a B+Tree, that finds rows without a full table scan.
- Tradeoff: faster reads, slower writes, extra storage.

### 4.2 What is a clustered index?
- Stores table rows in index order. One clustered index per table.
- Non-clustered indexes store key + pointer (or clustering key) and may need a lookup.

### 4.3 What is a covering index?
- Contains every column the query needs, so the engine skips the base table lookup.
- SQL Server `INCLUDE` columns are a common way to cover a query.

### 4.4 What is SARGability?
- Search ARGument-able predicates can use an index.
- `WHERE Email = 'a@b.com'` can seek. `WHERE UPPER(Email) = 'A@B.COM'` usually cannot.

[Back to Top](#table-of-contents)

---

## 5. Distributed Data & NoSQL

### 5.1 What is the CAP theorem?
- A distributed store can guarantee at most two of Consistency, Availability, and Partition tolerance during a network partition.
- Partition tolerance is required on real networks, so the practical choice is CP or AP.

### 5.2 What is BASE?
- **Basically Available, Soft state, Eventually consistent**.
- Common in AP systems that prefer uptime and reconcile later.

### 5.3 What are the main NoSQL families?
- **Key-value**: Redis, DynamoDB.
- **Document**: MongoDB.
- **Wide-column**: Cassandra, HBase.
- **Graph**: Neo4j.

### 5.4 When do you choose SQL vs NoSQL?
- **SQL**: relations, joins, strong consistency, ad-hoc queries.
- **NoSQL**: flexible schema, horizontal scale, high write throughput, specialized access patterns.
- Polyglot persistence uses each store for the workload it fits.

[Back to Top](#table-of-contents)

---

## 6. Analytical Design

### 6.1 What is OLTP vs OLAP?
- **OLTP**: current operational state, many small reads and writes, normalized tables.
- **OLAP**: historical analytics, large scans, aggregates, denormalized models.

### 6.2 What is a star schema?
- A fact table of measures joined to dimension tables of descriptive attributes.
- Snowflake schema normalizes dimensions further, which saves space and adds joins.

### 6.3 What are SCD types?
- **Type 1**: overwrite, no history.
- **Type 2**: new row with effective dates, full history.
- **Type 3**: previous-value column, limited history.

[Back to Top](#table-of-contents)

---

Personal Project by Abhinav Jha
