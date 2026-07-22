# Designing Data-Intensive Applications (2nd Edition)

## Chapter 1: Trade-Offs in Data Systems Architecture

> *"There are no solutions; there are only trade-offs. But you try to get the best trade-off you can get, and that's all you can hope for."*
> — Thomas Sowell

---

### Table of Contents

1. [Introduction](#1-introduction)
2. [What is a Data-Intensive Application?](#2-what-is-a-data-intensive-application)
3. [Terminology: Frontends and Backends](#3-terminology-frontends-and-backends)
4. [Operational Versus Analytical Systems](#4-operational-versus-analytical-systems)
5. [Characterizing Transaction Processing and Analytics](#5-characterizing-transaction-processing-and-analytics)
    - 5.1 OLTP vs OLAP
    - 5.2 Hybrid Transactional/Analytical Processing (HTAP)
6. [Data Warehousing](#6-data-warehousing)
    - 6.1 ETL and ELT
7. [From Data Warehouse to Data Lake](#7-from-data-warehouse-to-data-lake)
    - 7.1 Beyond the Data Lake
8. [Systems of Record and Derived Data](#8-systems-of-record-and-derived-data)
9. [Cloud Versus Self-Hosting](#9-cloud-versus-self-hosting)
    - 9.1 Pros and Cons of Cloud Services
    - 9.2 Cloud Native System Architecture
    - 9.3 Separation of Storage and Compute
    - 9.4 Operations in the Cloud Era
10. [Distributed Versus Single-Node Systems](#10-distributed-versus-single-node-systems)
    - 10.1 Microservices and Serverless
    - 10.2 Cloud Computing Versus Supercomputing
11. [Data Systems, Law, and Society](#11-data-systems-law-and-society)
12. [Summary](#12-summary)
13. [References](#13-references)

---

### 1. Introduction

```mermaid
flowchart TB
    subgraph Users["Users"]
        WEB[Web Browser]
        MOBILE[Mobile App]
        IOT[IoT Devices]
    end

    subgraph Serving["Serving Layer"]
        LB[Load Balancer]
        API[API Gateway]
        SVC1[Microservice]
        SVC2[Microservice]
    end

    subgraph DataInfra["Data Infrastructure"]
        DB[(OLTP Database<br/>PostgreSQL / MySQL)]
        CACHE["Cache<br/>Redis"]
        SEARCH["Search Engine<br/>Elasticsearch"]
        QUEUE["Message Broker<br/>Kafka"]
    end

    subgraph Analytics["Analytical Layer"]
        DW[(Data Warehouse<br/>Snowflake / BigQuery)]
        DL[(Data Lake<br/>S3 / ADLS)]
        STREAM["Stream Processor<br/>Flink / Spark Streaming"]
        BATCH["Batch Processor<br/>Spark / dbt"]
    end

    subgraph BI["Consumption"]
        DASH[BI Dashboards<br/>Tableau / Looker]
        ML[ML Models<br/>Recommendations / Fraud]
        REP[Reports]
    end

    Users --> LB --> API
    API --> SVC1
    API --> SVC2
    SVC1 --> DB
    SVC1 --> CACHE
    SVC2 --> SEARCH
    SVC1 --> QUEUE
    SVC2 --> QUEUE

    QUEUE --> STREAM
    DB --> BATCH
    STREAM --> DW
    BATCH --> DW
    DB --> DL
    BATCH --> DL

    DW --> DASH
    DW --> ML
    DL --> ML
    DL --> REP
```

Modern applications are no longer powered by a single monolithic database. As data volumes grow and requirements diversify, it has become standard practice to combine multiple specialized systems—each designed for a distinct purpose—into a cohesive architecture. Databases, caches, search engines, message brokers, stream processors, data warehouses, and data lakes are now common building blocks in the modern data stack.

This chapter explores the key trade-offs that architects and engineers face when designing data systems. The central thesis is that no single technology is universally optimal; every architectural decision involves balancing competing concerns. Understanding these trade-offs is essential for selecting the right tool for a given workload and for designing systems that are reliable, scalable, and maintainable.

---

### 2. What is a Data-Intensive Application?

An application is classified as **data-intensive** when its primary challenge is managing data effectively—storing, processing, querying, and transmitting it at scale—rather than performing complex computations. In compute-intensive systems, the bottleneck is CPU cycles and parallelization of arithmetic. In data-intensive systems, the bottlenecks are typically:

- Large-scale storage and retrieval
- Low-latency reads and writes under high concurrency
- Scalability under growing data volume and request rates
- Reliability and fault tolerance in the presence of failures
- Consistency guarantees across distributed components
- High availability for user-facing services

Common examples include ecommerce platforms (Amazon), social networks (Facebook/Meta), content streaming services (Netflix), and ride-sharing platforms (Uber). These applications serve millions of users concurrently while managing petabytes of data across globally distributed infrastructure.

```mermaid
flowchart TB
    subgraph Users["User-Facing Applications"]
        A[Web Browser]
        M[Mobile App]
    end

    subgraph Backend["Backend Services (Stateless)"]
        B[API Gateway]
        C[Application Server]
    end

    subgraph Storage["Data Infrastructure"]
        D[(Database)]
        E{Cache}
        F[Search Index]
    end

    A --> B
    M --> B
    B --> C
    C --> D
    C --> E
    C --> F
```

---

### 3. Terminology: Frontends and Backends

For web and mobile applications, the **frontend** refers to client-side code running in a browser or on a device, responsible for rendering user interfaces and handling local interactions. The **backend** is the server-side code that processes requests from frontends, enforces business logic, and interacts with data infrastructure.

Backend services are typically stateless with respect to HTTP request handling—once a request is processed, the service retains no memory of it. Any state that must persist across requests is stored in server-side data infrastructure: databases, caches, or message queues. The backend manages data on behalf of *all* users simultaneously, which is where the most demanding data infrastructure challenges arise.

---

### 4. Operational Versus Analytical Systems

Organizations contain multiple groups of people who interact with data in fundamentally different ways:

- **Backend engineers** build services that handle user-facing read and write operations. These services form the operational backbone of the application.
- **Business analysts** generate reports and dashboards to support management decision-making—a practice known as business intelligence (BI).
- **Data scientists** seek novel insights through statistical analysis and machine learning, often building user-facing features such as recommendations, search ranking, and fraud detection.

Both analysts and data scientists perform **analytics**: they examine data generated by operational systems, generally without modifying the original data (except for corrections). This fundamental difference in usage patterns has driven a split between two categories of systems:

| Aspect | Operational Systems | Analytical Systems |
|--------|-------------------|-------------------|
| **Purpose** | Serve external users; create and modify data | Enable internal analysis and decision support |
| **Access pattern** | Read and write individual records | Read-only scans over large datasets |
| **Latency requirement** | Low (milliseconds to seconds) | Can tolerate seconds to minutes |
| **Data freshness** | Current, real-time state | Historical snapshots |

As these systems have matured, two specialized roles have emerged: **data engineers**, who build and maintain the infrastructure connecting operational and analytical systems, and **analytics engineers**, who model and transform data for consumption by analysts and data scientists.

---

### 5. Characterizing Transaction Processing and Analytics

The term **transaction** originated in early business data processing, where a database write corresponded to a commercial transaction (e.g., a sale or payment). Over time, the term generalized to refer to any logical group of reads and writes. The access pattern of operational systems—looking up a small number of records by a key, then inserting, updating, or deleting them—became known as **online transaction processing (OLTP)**.

Analytics, by contrast, involves scanning vast numbers of records and computing aggregate statistics (counts, sums, averages). This pattern is called **online analytical processing (OLAP)**.

#### 5.1 OLTP vs OLAP

| Property | OLTP (Operational) | OLAP (Analytical) |
|----------|-------------------|-------------------|
| Main read pattern | Point queries: fetch individual records by key | Aggregate over large numbers of records |
| Main write pattern | Create, update, delete individual records | Bulk import (ETL) or event stream |
| Human user | End user of web/mobile application | Internal analyst for decision support |
| Machine use | Authorization checks | Fraud/abuse pattern detection |
| Query type | Fixed, predefined by application | Arbitrary, ad-hoc exploration |
| Query volume | Lots of small queries | Few queries; each is complex |
| Data represented | Latest state (current point in time) | History of events over time |
| Dataset size | Gigabytes to terabytes | Terabytes to petabytes |

```mermaid
flowchart LR
    subgraph Users["End Users"]
        U1[Customer]
        U2[Employee]
    end

    subgraph OLTP["Operational System (OLTP)"]
        O[(PostgreSQL / MySQL)]
        O1[(Point Queries)]
    end

    subgraph OLAP["Analytical System (OLAP)"]
        A[(Snowflake / BigQuery)]
        A1[(Aggregate Queries)]
    end

    subgraph Pipeline["ETL / ELT Pipeline"]
        E[Extract]
        T[Transform]
        L[Load]
        E --> T --> L
    end

    Users -->|"Read/Write<br/>individual records"| OLTP
    OLTP -->|"Bulk copy"| Pipeline --> OLAP
    OLAP -->|"Reports & Dashboards"| BI[Business Analysts / Data Scientists]
```

In OLTP systems, users are generally not allowed to run arbitrary SQL queries, since those could expose unauthorized data or impose expensive query loads that degrade performance for other users. OLTP queries are typically baked into application code. OLAP systems, by contrast, give analysts the freedom to write arbitrary queries, often through visualization tools such as Tableau, Looker, or Microsoft Power BI.

A separate category, **real-time analytics** or **product analytics**, includes systems such as Apache Pinot, Apache Druid, and ClickHouse. These ingest data in real time and optimize for low-latency query responses, unlike traditional OLAP systems that favor high-throughput batch ingestion.

#### 5.2 Hybrid Transactional/Analytical Processing (HTAP)

Some database systems aim to unify OLTP and OLAP within a single engine, a paradigm known as **hybrid transactional/analytical processing (HTAP)**. However, many HTAP systems internally consist of a transactional engine coupled with a separate analytical engine, hidden behind a common interface. HTAP is most useful when the same application needs both low-latency point queries and large-scale analytical scans—fraud detection is a canonical example.

HTAP does not eliminate the need for data warehouses. Enterprises typically have hundreds of operational databases (following the microservices pattern) and a single data warehouse that allows analysts to combine data across those systems in a single query. HTAP addresses a different, more specialized use case.

---

### 6. Data Warehousing

In the late 1980s and early 1990s, organizations began separating analytical workloads from operational databases by introducing a dedicated system called a **data warehouse**. This separation was motivated by several factors:

- **Data silos**: Relevant data is often spread across dozens or hundreds of independent operational systems, making cross-system queries difficult.
- **Schema mismatch**: OLTP-optimized schemas (normalized for write performance) are poorly suited for analytical queries.
- **Performance isolation**: Analytical queries can be expensive; running them on operational databases degrades user-facing performance.
- **Security and compliance**: Operational systems may reside on restricted networks; analysts should not have direct access.

A data warehouse is a read-only analytical database that contains a copy of data extracted from operational systems. It is optimized for the types of queries common in analytics.

#### 6.1 ETL and ELT

![ETL into Data Warehouse](flow.png)

Data is moved from operational systems into the data warehouse through **extract–transform–load (ETL)**:

1. **Extract**: Data is pulled from source systems (operational databases, SaaS APIs).
2. **Transform**: Data is cleaned, normalized, and reshaped into an analysis-friendly schema.
3. **Load**: The transformed data is written into the data warehouse.

In the **ELT** variant, the order of the final two steps is reversed: data is loaded in its raw form, and transformation happens inside the warehouse. ELT is common in modern cloud data warehouses (Snowflake, BigQuery, Redshift) that can scale compute resources on demand for transformation workloads.

```mermaid
flowchart LR
    subgraph Sources["Source Systems"]
        S1[(OLTP DB<br/>PostgreSQL)]
        S2[(OLTP DB<br/>MySQL)]
        S3[("SaaS API<br/>Salesforce)")]
    end

    subgraph ETL_Flow["ETL"]
        direction TB
        E1[Extract] --> T1[Transform<br/><i>clean, normalize, reshape</i>] --> L1[Load]
    end

    subgraph ELT_Flow["ELT"]
        direction TB
        E2[Extract] --> L2[Load] --> T2[Transform<br/><i>in-warehouse</i>]
    end

    subgraph Target["Analytical Storage"]
        DW[(Data Warehouse<br/>Snowflake / BigQuery)]
        DL[(Data Lake<br/>S3 / ADLS)]
    end

    Sources --> ETL_Flow
    Sources --> ELT_Flow
    ETL_Flow --> DW
    ELT_Flow --> DW
    ETL_Flow --> DL
    ELT_Flow --> DL
```

Common ETL orchestration tools include Apache Airflow, Informatica, and SSIS. For SaaS data sources, specialized connector services such as Fivetran, Singer, and Airbyte handle extraction.

---

### 7. From Data Warehouse to Data Lake

Data warehouses typically use a relational model queried via SQL, which works well for business analysts but is less suited to data science workloads such as:

- **Feature engineering**: Transforming database rows into numerical feature vectors for machine learning models, often requiring custom code that is difficult to express in SQL.
- **NLP and computer vision**: Extracting structured information from text, images, or video using specialized libraries.

To accommodate these needs, organizations have adopted the **data lake**: a centralized repository that holds data in its original, raw format. Unlike data warehouses, data lakes impose no predefined schema or file format. They can store anything—Avro or Parquet files, JSON, CSV, images, video, sensor readings, logs, or sparse matrices—often using commoditized object storage such as Amazon S3, Azure Blob Storage, or Google Cloud Storage.

The **sushi principle**—"raw data is better"—captures the philosophy that keeping data in its原始 form allows each consumer to transform it according to their needs, rather than imposing a single schema upfront.

#### 7.1 Beyond the Data Lake

As analytical practices mature, organizations increasingly focus on governance, privacy, and compliance (driven by regulations such as GDPR and CCPA). Data is no longer confined to files and relational tables; it increasingly flows as **streams of events** (see Chapter 12), enabling analytical systems to respond to changes within seconds rather than hours.

**Reverse ETL** describes the practice of feeding outputs from analytical systems back into operational systems. For example, a machine learning model trained on data in the warehouse may be deployed to production to serve real-time recommendations via a specialized tool such as TFX, Kubeflow, or MLflow.

The **DataOps** movement emphasizes automation, monitoring, and collaboration in data pipeline management, analogous to the DevOps philosophy for software delivery.

---

### 8. Systems of Record and Derived Data

```mermaid
flowchart TB
    subgraph SoR["System of Record (Source of Truth)"]
        DB1[(Customer DB)]
        DB2[(Orders DB)]
        DB3[(Payments DB)]
    end

    subgraph Derived["Derived Data Systems"]
        CACHE[("Redis Cache<br/><i>fast read access</i>")]
        SEARCH[("Elasticsearch Index<br/><i>full-text search</i>")]
        DW[("Data Warehouse<br/><i>business analytics</i>")]
        ML[("ML Feature Store<br/><i>model training</i>")]
        MV[("Materialized View<br/><i>pre-computed query</i>")]
    end

    subgraph Consumers[""]
        APP[Application<br/>Code]
        ANALYSTS[Analysts /<br/>Data Scientists]
    end

    SoR -->|"ETL / CDC"| DW
    SoR -->|"write-through"| CACHE
    SoR -->|"CDC / indexing"| SEARCH
    SoR -->|"feature pipeline"| ML
    SoR -->|"refresh"| MV

    CACHE --> APP
    SEARCH --> APP
    MV --> APP
    DW --> ANALYSTS
    ML --> ANALYSTS

    style SoR fill:#e1f5fe,stroke:#0288d1
    style Derived fill:#fff3e0,stroke:#f57c00
```

This book introduces an important conceptual distinction that clarifies data flow through an architecture:

**System of record** (also called *source of truth*): The authoritative version of data. When new data enters the system—as user input, for example—it is written here first. Each fact is represented exactly once, typically in a normalized form. If a discrepancy arises between the system of record and any other system, the system of record is by definition correct.

**Derived data system**: Data in a derived system is produced by taking existing data from another system and transforming or processing it. If derived data is lost, it can be re-created from the original source. Examples include caches, materialized views, indexes, denormalized values, transformed representations, and trained machine learning models.

Analytical systems are typically derived data systems, since they consume data created elsewhere. Operational systems often contain a mixture: the primary database is a system of record, while indexes and caches are derived.

The distinction between system of record and derived data is not inherent in any particular tool; it depends on how the tool is used. A database is just a database—whether it serves as a system of record or a derived system is an architectural choice. Being explicit about data lineage and derivation brings clarity to otherwise confusing system architectures.

When one system derives data from another, there must be a process for updating the derived data when the original changes. Many databases were designed under the assumption that a single database would be sufficient, making cross-system data propagation unnecessarily difficult. This challenge motivates the data pipeline patterns discussed in Chapter 11.

---

### 9. Cloud Versus Self-Hosting

One of the most consequential decisions in system architecture is whether to run software in-house or to outsource it. This is ultimately a business question: core competencies and competitive advantages should be built in-house, while routine, non-differentiating functions are best left to vendors.

The spectrum spans from fully bespoke software running on self-managed hardware (on-premises) to fully managed cloud services accessed only via API or web interface (SaaS). Between these extremes lies self-hosted off-the-shelf software (open source or commercial) running on rented infrastructure—a virtual machine in the cloud (IaaS) or a dedicated server in a colocation facility.

#### 9.1 Pros and Cons of Cloud Services

**Arguments for cloud services:**

- Faster time-to-market: no need to provision hardware or learn to operate the software.
- Elastic scaling: resources can be scaled up or down in response to demand.
- Variable load handling: analytical systems with spiky resource usage benefit from pay-per-use models.
- Operational expertise: the provider, specializing in running the service for many customers, may offer better reliability and performance.

**Arguments against cloud services:**

- **Lack of control**: You cannot add missing features, diagnose performance issues at the OS level, or influence the product roadmap.
- **Vendor lock-in**: Proprietary APIs raise switching costs; if the service becomes expensive, unreliable, or is discontinued, migration is painful.
- **Dependency and geopolitical risk**: Sanctions or political conflict can lead to service denial.
- **Compliance complexity**: Storing data with a third-party provider complicates privacy and security compliance.
- **Cost at scale**: For predictable workloads, self-hosting on dedicated hardware is often cheaper.

The choice depends heavily on organizational skills, workload predictability, and the criticality of customization. For latency-sensitive applications such as high-frequency trading, full hardware control remains essential.

#### 9.2 Cloud Native System Architecture

Cloud native systems are designed from the ground up to take advantage of cloud services. Rather than running conventional software on virtual machines (IaaS), they build upon lower-level cloud primitives to create higher-level services.

For example, **object storage** services (Amazon S3, Azure Blob Storage, Cloudflare R2) provide a simple API for storing and retrieving large files. They automatically distribute data across physical machines, tolerating disk and machine failures transparently. Higher-level services such as Snowflake are, in turn, built on top of object storage.

| Category | Self-hosted | Cloud Native |
|----------|-------------|--------------|
| Operational/OLTP | MySQL, PostgreSQL, MongoDB | AWS Aurora, Azure SQL Hyperscale, Cloud Spanner |
| Analytical/OLAP | Teradata, ClickHouse, Spark | Snowflake, BigQuery, Azure Synapse |

The general principle: higher-level abstractions are more opinionated and targeted at specific use cases. If your needs align with the design assumptions of a higher-level service, adoption is straightforward. If not, composing lower-level primitives is the only path.

#### 9.3 Separation of Storage and Compute

```mermaid
flowchart TB
    subgraph Traditional["Traditional Architecture"]
        direction TB
        S1[Server] --- CPU1[CPU]
        S1 --- MEM1[Memory]
        S1 --- DISK1[Local Disk<br/>RAID]
    end

    subgraph CloudNative["Cloud Native Architecture"]
        direction LR
        subgraph Storage["Storage Layer"]
            OBJ[("Object Store<br/>S3 / Blob Storage")]
        end
        subgraph Compute["Compute Layer (Elastic)"]
            C1[Compute Cluster]
            C2[Compute Cluster]
            C3[Compute Cluster]
        end
        Storage <-->|"Network<br/>(every I/O is a network call)"| Compute
    end

    Traditional -->|"Evolution"| CloudNative
```

Traditional systems architecture colocated storage and computation on the same machine. In cloud native systems, these responsibilities are **disaggregated**:

- **Storage layer**: A dedicated service (e.g., S3) handles durable, long-term data persistence. Data is replicated across machines and datacenters, tolerating individual failures transparently.
- **Compute layer**: Stateless compute clusters are provisioned elastically to process data. They treat local disks as ephemeral caches rather than durable storage.

This separation enables independent scaling: storage can grow without adding compute, and compute can be scaled up or down based on query load. It also improves resource utilization and failure recovery. The trade-off is that every I/O operation becomes a network call, introducing latency that must be managed through careful design (e.g., caching frequently accessed data locally).

Cloud native systems are typically **multitenant**: data and computation from multiple customers share the same physical hardware. Multitenancy improves hardware utilization and simplifies management but requires careful isolation to prevent one customer's workload from affecting another's performance or security.

#### 9.4 Operations in the Cloud Era

The role of operations has evolved significantly. Traditional database administrators (DBAs) and system administrators focused on individual machines: capacity planning, provisioning, patching, and hardware maintenance. The DevOps and SRE movements shifted the emphasis toward:

- Automation and repeatable processes over manual intervention
- Ephemeral infrastructure (short-lived VMs and containers) over long-running servers
- Frequent application updates and deployment
- Learning from incidents through postmortems
- Preserving organizational knowledge through documentation and runbooks

In the cloud era, operations teams at infrastructure providers specialize in delivering reliable services at scale, while the customers of those services focus on higher-level concerns: choosing appropriate services, integrating them, monitoring costs, and migrating between providers when needs change. Capacity planning becomes financial planning; performance optimization becomes cost optimization.

---

### 10. Distributed Versus Single-Node Systems

```mermaid
flowchart TD
    START{Can your workload<br/>fit on one machine?}
    START -->|"Yes"| SINGLE[Use a Single-Node System<br/><i>simpler, cheaper, faster</i>]
    START -->|"No"| DISTRIBUTED[Use a Distributed System]

    DISTRIBUTED --> REASONS{Why distribute?}

    REASONS -->|Fault tolerance| FT[Replication across nodes<br/><i>Chapter 6</i>]
    REASONS -->|Data volume exceeds<br/>one machine| SCALE[Partitioning / Sharding<br/><i>Chapter 6</i>]
    REASONS -->|Global user base| GEO[Geo-distributed servers<br/>for low latency]
    REASONS -->|Multiple services| MS[Microservices / SOA]
    REASONS -->|Elastic scaling| ELASTIC[Cloud elastic compute]

    FT --> CHALLENGES
    SCALE --> CHALLENGES
    GEO --> CHALLENGES
    MS --> CHALLENGES
    ELASTIC --> CHALLENGES

    CHALLENGES[Faces Distributed System Challenges]
    CHALLENGES --> C1[Network failures & timeouts]
    CHALLENGES --> C2[Latency overhead between nodes]
    CHALLENGES --> C3[Data consistency across services]
    CHALLENGES --> C4[Observability & debugging complexity]

    SINGLE --> NODB[(DuckDB / SQLite / KùzuDB)]
```

A **distributed system** involves multiple machines communicating over a network, each running one or more **nodes**. There are many reasons to adopt a distributed architecture:

| Motivation | Description |
|------------|-------------|
| **Inherent distribution** | Multi-user, multi-device applications are unavoidably distributed. |
| **Service composition** | Cloud native services and microservices require network communication. |
| **Fault tolerance** | Redundancy across machines/datacenters enables continued operation through failures. |
| **Scalability** | Data volumes or compute demands may exceed single-machine capacity. |
| **Latency** | Geographically distributed servers can serve users with lower latency. |
| **Elasticity** | Cloud resources can be scaled up/down with demand. |
| **Specialized hardware** | Different workloads can use optimized hardware (GPUs for ML, many disks for storage). |
| **Legal compliance** | Data residency laws may require data to be stored and processed within specific jurisdictions. |
| **Sustainability** | Compute can be scheduled in regions with available renewable energy. |

However, distributed systems introduce significant challenges:

- **Network failures**: Any request may time out; the sender cannot distinguish between a crashed receiver and a slow one. Retries may not be safe.
- **Latency overhead**: Cross-process calls are orders of magnitude slower than in-process function calls.
- **Consistency**: When each service has its own database, maintaining data consistency across services becomes the application's problem. Distributed transactions are possible but rarely used in microservices contexts.
- **Observability**: Diagnosing performance issues or failures in a distributed system requires sophisticated tracing and monitoring tools (e.g., OpenTelemetry, Zipkin, Jaeger).

Given these challenges, a single-node solution should not be dismissed prematurely. CPUs, memory, and disks continue to grow in capacity and reliability. Single-node databases such as DuckDB, SQLite, and KùzuDB handle surprisingly large workloads, and for many applications they are simpler, cheaper, and faster than distributed alternatives.

#### 10.1 Microservices and Serverless

```mermaid
flowchart TB
    subgraph Monolith["Monolithic Architecture"]
        MONO_APP[Single Application]
        MONO_DB[(Single Database)]
        MONO_APP --- MONO_DB
    end

    subgraph Microservices["Microservices Architecture"]
        direction TB
        SVC_A[User Service]
        SVC_B[Order Service]
        SVC_C[Payment Service]
        SVC_D[Inventory Service]

        DB_A[(User DB)]
        DB_B[(Order DB)]
        DB_C[(Payment DB)]
        DB_D[(Inventory DB)]

        SVC_A --- DB_A
        SVC_B --- DB_B
        SVC_C --- DB_C
        SVC_D --- DB_D

        SVC_A <--> SVC_B
        SVC_B <--> SVC_C
        SVC_B <--> SVC_D
    end

    Monolith -->|"Decomposition"| Microservices
```

**Microservices architecture** decomposes a complex application into multiple interacting services, each with a well-defined purpose and an API. Each service is maintained by a separate team and has its own database (database-per-service pattern). This decomposition enables independent deployment, allows each service to use the most appropriate hardware and software, and reduces cross-team coordination.

Microservices are primarily an organizational pattern: they solve a *people problem* (allowing teams to make progress independently). In a small organization with few teams, the operational overhead of microservices—deployment infrastructure, service discovery, monitoring, API evolution, integration testing—often outweighs the benefits.

**Serverless** (function as a service, or FaaS) further abstracts infrastructure management: the cloud provider automatically allocates and frees compute resources based on incoming requests. Billing is based on execution time rather than provisioned capacity. Serverless simplifies deployment and scaling but imposes constraints: time limits on function execution, potential cold-start latency, and limited runtime environments.

#### 10.2 Cloud Computing Versus Supercomputing

High-performance computing (HPC) or supercomputing differs from cloud computing in several important ways:

| Aspect | Cloud Computing | Supercomputing |
|--------|----------------|----------------|
| **Primary use** | Online services, business data, user-facing systems | Scientific computation (weather, climate, molecular dynamics) |
| **Failure handling** | Continue serving through failures; graceful degradation | Stop cluster, repair node, restart from checkpoint |
| **Network** | IP/Ethernet (Clos topologies); moderate trust between tenants | Specialized interconnects (mesh/torus); RDMA; high trust |
| **Security** | Strong isolation (VMs, encryption, authentication) for untrusted tenants | Shared memory; assumed trust among users |
| **Geography** | Multi-region distribution | Single-site (all nodes co-located) |

Large-scale analytical systems sometimes share characteristics with supercomputing, but this book focuses on systems that require continuous availability.

---

### 11. Data Systems, Law, and Society

Data systems engineers carry a responsibility not only to their organizations but also to society. Since the introduction of the GDPR in 2018 (and similar regulations such as the CCPA, and the EU AI Act), legal requirements have become a first-class concern in data system design.

**Key regulatory principles:**

- **Right to erasure** ("right to be forgotten"): Individuals may request deletion of their personal data. This challenges architectures built on immutable constructs such as append-only logs and immutable derived datasets (e.g., ML training data).
- **Data minimization**: Personal data may be collected only for a specified, explicit purpose; it must not be retained longer than necessary. This runs counter to the "big data" philosophy of storing everything speculatively.
- **Purpose limitation**: Data collected for one purpose may not later be used for another without additional consent.

Beyond compliance, ethical considerations are paramount. Automated systems increasingly make consequential decisions about individuals: loan approvals, insurance coverage, job interviews, and criminal suspicion. Social media platforms influence political discourse and election outcomes. Engineers who build these systems share responsibility for understanding and mitigating potential harms.

Data storage decisions should account for more than just infrastructure costs. The total cost includes liability and reputational risk from data breaches, legal penalties for non-compliance, and—critically—the safety risks to users when data could reveal criminalized behaviors (e.g., location data revealing visits to an abortion clinic in jurisdictions where abortion is restricted).

The principle of **data minimization** (or *Datensparsamkeit*) suggests that some data is simply not worth storing. This perspective, grounded in both ethics and regulation, forces engineers to weigh the speculative value of data against the very real risks of holding it.

---

### 12. Summary

Chapter 1 establishes a framework for reasoning about trade-offs in data systems architecture:

1. **Operational vs. analytical systems** serve fundamentally different purposes and should be separated architecturally. OLTP handles low-latency point queries for user-facing applications; OLAP handles large-scale aggregations for internal analysis. Data warehouses and data lakes provide the analytical substrate, fed by ETL/ELT pipelines.

2. **Systems of record vs. derived data** clarifies data lineage: the system of record is the authoritative source; derived data is produced through transformation and can always be regenerated. Explicitly tracking these relationships brings clarity to complex architectures.

3. **Cloud vs. self-hosting** is a build-versus-buy decision with far-reaching implications for cost, control, scalability, and operational burden. Cloud native architectures disaggregate storage and compute, enabling elastic scaling and multitenancy at the cost of increased architectural complexity.

4. **Distributed vs. single-node systems** involves a fundamental trade-off between scalability/resilience and simplicity. Distributed systems introduce network failures, consistency challenges, and observability problems—complexities that should not be accepted unnecessarily.

5. **Law and ethics** increasingly constrain data system design. Privacy regulations, data minimization, and the societal impact of algorithmic decision-making must be treated as first-class architectural concerns, not afterthoughts.

The central theme is that there is no universally optimal system. Every choice involves trade-offs, and the engineer's task is to understand those trade-offs well enough to select the right combination for the specific workload, organizational context, and regulatory environment.

---

### 13. Real-World Case Study: Building ShopFast — An E-Commerce Platform

This case study applies every concept from Chapter 1 to a fictional but realistic e-commerce startup called **ShopFast**. We walk through the architectural decisions at each stage of growth.

#### Phase 1: MVP — Single Monolith

ShopFast launches with a single PostgreSQL database powering everything:

```mermaid
flowchart LR
    USER[User] --> WEB[ShopFast Web App]
    WEB --> PG[(PostgreSQL)]
    PG -->|products| PRODUCTS[Product Catalog]
    PG -->|orders| ORDERS[Order Management]
    PG -->|users| USERS[User Accounts]
    PG -->|search| SEARCH[Basic LIKE Search]
```

**Trade-offs applied:**
- **Single-node system** (Section 10): One PostgreSQL instance handles all workloads — simple, cheap, fast for small scale.
- **No OLTP/OLAP separation** (Section 4-5): The same database handles user transactions AND reporting queries. This works at low volume but violates the principle of performance isolation.

#### Phase 2: Growth — Separating Operational and Analytical Workloads

As orders grow, the monthly reporting query `SELECT SUM(amount) FROM orders GROUP BY product` starts slowing down the checkout page. ShopFast introduces a data warehouse:

```mermaid
flowchart LR
    subgraph Operational["Operational System (OLTP)"]
        PG[(PostgreSQL)]
        REDIS[(Redis Cache - product page)]
        ELASTIC[("Elasticsearch - full-text search")]
    end

    subgraph Pipeline["ETL Pipeline - pg_dump to Airflow"]
        E[Extract]
        T[Transform - denormalize, aggregate]
        L[Load]
        E --> T --> L
    end

    subgraph Analytical["Analytical System (OLAP)"]
        DW[(ClickHouse - Data Warehouse)]
        DASH[Metabase - Dashboards]
    end

    PG --> REDIS
    PG --> ELASTIC
    PG --> Pipeline
    Pipeline --> DW
    DW --> DASH
```

**Trade-offs applied:**
- **OLTP/OLAP separation** (Section 5): PostgreSQL (OLTP) serves users; ClickHouse (OLAP) serves analysts. Performance isolation achieved.
- **ETL pipeline** (Section 6.1): Nightly batch ETL moves data. The transform denormalizes orders into a star schema optimized for aggregation queries.
- **Systems of record vs derived data** (Section 8):
  - Systems of record: PostgreSQL (users, orders, products)
  - Derived systems: Redis cache (product page views), Elasticsearch index (search), ClickHouse warehouse (analytics)

#### Phase 3: Scale — Distribution and Cloud Native

ShopFast hits 1M daily active users. The monolith becomes a bottleneck. The team adopts microservices and moves to the cloud:

```mermaid
flowchart TB
    subgraph AWS_Cloud["AWS Cloud"]
        subgraph Microservices["Microservices (Kubernetes)"]
            USR[User Service - Node.js]
            ORD[Order Service - Go]
            PROD[Product Service - Node.js]
            PAY[Payment Service - Go]
        end

        subgraph Storage["Data Layer"]
            AURORA[(Aurora PostgreSQL - user DB)]
            DYNAMODB[(DynamoDB - order DB)]
            RDS_PG[(RDS PostgreSQL - product DB)]
            ELASTICACHE[(ElastiCache Redis - session)]
        end

        subgraph Analytics["Analytics"]
            S3[(S3 Data Lake - raw events)]
            SPARK[EMR Spark - ETL jobs]
            REDSHIFT[(Redshift - Data Warehouse)]
            QUICKSIGHT[QuickSight - BI]
        end

        subgraph Streaming["Streaming"]
            KINESIS[Kinesis - clickstream]
        end

        USR --> AURORA
        ORD --> DYNAMODB
        PROD --> RDS_PG
        PROD --> ELASTICACHE
        USER --> KINESIS
        AURORA -->|CDC| KINESIS
        DYNAMODB -->|CDC| KINESIS
        KINESIS --> SPARK
        S3 --> SPARK
        SPARK --> REDSHIFT
        REDSHIFT --> QUICKSIGHT
    end
```

**Trade-offs applied:**
- **Cloud vs self-hosting** (Section 9): ShopFast chooses AWS managed services (Aurora, DynamoDB, Redshift) over self-hosting to reduce operational overhead. The trade-off: vendor lock-in and higher cost at scale.
- **Separation of compute and storage** (Section 9.3): EMR Spark clusters read from S3 and spin down after jobs complete. Compute scales independently of storage.
- **Distributed system challenges** (Section 10):
  - Network failures: Order service calling payment service may time out. ShopFast implements retry with idempotency keys.
  - Consistency: User service and order service have separate databases. If a user is deleted, their order history becomes orphaned. The team accepts eventual consistency and uses a saga pattern for cross-service transactions.
  - Observability: The team adopts OpenTelemetry tracing across all services to diagnose latency issues.

#### Phase 4: Maturity — Data Products and Compliance

ShopFast now has 50 microservices, 200+ engineers, and operates in 3 countries (US, EU, Japan). New challenges emerge:

```mermaid
flowchart LR
    subgraph Operational["Operational Systems"]
        SVC1[Service A]
        SVC2[Service B]
        SVC3[Service C]
        SVC4[Service D]
    end

    subgraph Lake["Data Lake (S3)"]
        RAW[Raw Zone - JSON / Avro]
        CURATED[Curated Zone - Parquet]
        AGG[Aggregated Zone]
    end

    subgraph Products["Derived Data Products"]
        PROFILE["360 Customer Profile - (system of record join)"]
        REC["Recommendation Engine - (ML model)"]
        FRAUD["Fraud Detection - (real-time scoring)"]
        COMPLY["GDPR Compliance Export - (right to erasure)"]
    end

    Operational -->|CDC via Kafka| Lake
    Lake -->|dbt transformations| CURATED
    CURATED -->|Spark jobs| AGG
    AGG --> REC
    AGG --> FRAUD
    Lake --> PROFILE
    Lake --> COMPLY

    COMPLY -->|Delete user data on all derived systems| REC
    COMPLY -->|Delete user data| FRAUD
```

**Trade-offs applied:**
- **Reverse ETL** (Section 7.1): The recommendation engine (trained on the warehouse) is deployed back into production via an API, serving "customers who bought X also bought Y" on the product page.
- **Law and society** (Section 11):
  - GDPR compliance: ShopFast must support right to erasure. When a user requests deletion, the system must remove data from PostgreSQL (system of record), S3 (data lake), Redshift (data warehouse), and the ML feature store. This is difficult because the ML model was trained on historical data that included the deleted user — retraining is required.
  - Data minimization: The team decides to stop storing raw clickstream logs after 90 days, accepting that some long-term trend analysis will no longer be possible.
- **Data lake architecture** (Section 7): Raw data lands in S3 in Avro format. dbt transforms it into curated Parquet tables. This multi-hop approach gives each data consumer flexibility while maintaining a single source of truth.

#### Key Lessons from ShopFast

| Chapter Concept | How ShopFast Applied It |
|----------------|------------------------|
| OLTP vs OLAP separation | PostgreSQL to ClickHouse warehouse prevents reporting queries from impacting users |
| ETL/ELT | Nightly dbt transforms; CDC via Kafka for real-time |
| Systems of record vs derived | PostgreSQL is SoR; Redis/Elastic/Redshift are derived |
| Cloud vs self-hosting | AWS managed services chosen for speed; accepting lock-in risk |
| Separation of compute/storage | Spark on EMR reads from S3; compute is ephemeral |
| Distributed system challenges | Saga patterns for cross-service consistency; OpenTelemetry for observability |
| Microservices | 50 services, each with its own database |
| Data lake | S3 with raw/curated/aggregated zones |
| Reverse ETL | ML recommendations fed back into production |
| Law & ethics | GDPR right to erasure complicates immutable data lake; data minimization limits log retention |

---
