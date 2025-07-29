The real-world application of data science involves a continuous cycle. Changes proposed by data scientists influence the business or its processes. These requirements lead to changes in the software layer, through coding new rules, new software, or modifications to existing software. This **new or modified software produces work output** and, importantly, **emits data** about its operation. This data is collected in various formats and then forms the basis for further analysis, leading to more changes and the cycle repeats.

![Data science and ML engineering lifecycle](../assets/data-engineering-for-ml_img1.png)

## Data Scientist vs. Machine Learning Engineer

- **Data scientist typically focuses on the top part** of the cycle: **data analysis leading to model prediction or inferencing**.
- **Machine learning engineer** is responsible for **coding these changes**, ensuring the **model is in production** at scale, embedding the model within the software, and handling tasks like **drift detection and monitoring for bias** once data is collected.

Vast majority of modern data is produced by software, not manually. Therefore, grounding oneself in the world of software is necessary, for especially those in MLOps. Understanding where data comes from, how it’s structured, and how it evolves over time is essential for building robust ML systems.

## **Sources of Data**

Where does this data come from? Software typically writes data into one of four main source types:

- **DB Backend:** Data sourced from traditional databases like PostgreSQL, MySQL, Oracle, Or newer NoSQL databases such as MongoDB or Elastic Search.
- **API Endpoints:** Applications exposing data via an API, allowing data collecting agents to request the latest data. An example is a stock exchange providing real-time stock price data via API calls.
- **Message or Data Streams:** Data that flows continuously, accessible to multiple consumers. This is common for high-velocity applications like backends for online booking systems or e-commerce engines.
- **Batch Files:** Classical file formats like spreadsheets or CSV files.

There is a fifth type: manual data collection, Usually in the form of batch files. This differs from software-generated batch files. Manual data collections typically require processing before being integrated into other data sources like databases or streams. Most academic datasets are manually curated, masking the complexities of real-world data sourcing. In production, automated, machine-generated data is preferred for consistency and scalability.

## **Data Formats**

### **Structured Data**

- **CSV (Comma-Separated Values):** A flat file format with broad adoption. Contrary to common belief, the delimiter is not always a comma. The RFC 4180 specification supports configurable delimiters, escape characters, and quoted fields. While simple, CSVs **lack support for nested data** and rich metadata.
- **JSON & XML: These are hierarchical formats capable of representing complex data structures. They embed metadata within the data and are often used for APIs and configurations.**

### **Unstructured Data**

- Includes free-form text, images, audio, and video. Examples range from product reviews to satellite imagery.

## **Machine Generated vs. Manually Generated Data**

- **Machine-Generated Data:** Comes with consistent structure and naming conventions, governed by application logic. For instance, fields like `account_number` or `days_past_due` are consistently labeled, and changes to schema are deliberate and traceable. This enables automation, versioning, and monitoring.
- **Manually-Generated Data:** Humans prioritize meaning over strict syntax. Different individuals manually generating similar data might use different naming conventions (e.g., `DPD` vs. `days past due`), extra spaces, or acronyms. To a human, the meaning is clear based on context; however, to a machine, these syntactic variations make the data look different.

End-to-end automation is far more feasible with machine-generated data. Manual inputs require rigorous cleaning and semantic reconciliation, making them a bottleneck in automated MLOps pipelines.

## **Data Modeling**

In software-driven environments, data typically falls into two categories:

1. **Fact or Event Data**

Captures real-world events (e.g., a train’s departure time). These are **immutable. O**nce an event is logged, it is not updated. If a mistake occurs, the fix involves appending a **new correcting event**, not editing the old one. Multiple facts with timestamps allow systems to reconstruct timelines and changes over time.

1. **Dimension / Reference Data**

Provides **context** to fact data. (e.g., "Train ID 101 is an Express service"). This data **changes** over time through CRUD (Create, Read, Update, Delete) operations. Handling changes in dimension tables requires careful versioning. Two common but problematic approaches are:

- **In-place updates:** Modifying the existing row directly. This **loses track of the older version** of the data.
- **Appending new rows:** Adding a new row with the updated information while keeping the old row. This results in having both versions, but it's **unclear which version was applicable when**.

A best practice for tracking dimension changes is **Slowly Changing Dimension (SCD) Type 2**:

- Each change **creates a new row** (no in-place updates).

- Validity periods

   are tracked via:

  - **`effective_start_date`** (when the record became active).
  - **`effective_end_date`** (when it was superseded).

- A special end date (e.g., **`9999-12-31`**) marks the **current active version**.

![Slowly Changing Dimension](../assets/data-engineering-for-ml_img2.png)

## Data Transformation

While modern databases support both relational and non-relational data, machine learning pipelines often require data to be converted into a relational, tabular format for modeling and feature engineering.

Two common operations for this conversion are:

- Shredding: Extracts specific elements from nested structures (e.g., JSON, XML) into a columnar schema.
- Flattening: Converts entire nested data structures into a single table, preserving the hierarchy in a denormalized form.

This conversion, while making data suitable for model building and feature engineering, can potentially lead to loss of some information. Shredding or flattening modify the structure and potentially the semantics of the original data, data versioning becomes essential.

It is crucial to track the source version alongside the specific transformation operation (shredding or flattening) used to create the prepared data for ML. Different prepared datasets resulting from various operations or source versions should be tracked as distinct versions. For instance, prepared datasets might be labeled A1, A2, and so on, leading up to a version A5 used live in production for ML model building.

A significant challenge arises when the source data changes. If a new version of the source data arrives and a previously available field is removed, it impacts the downstream ML pipeline. Whether the ML pipeline changes depends on whether the current version of the model uses that specific field. **Tracking this dependency** between the data versions and the model/pipeline is a vital part of data management.

## **Data Extraction Methods**

Data can be obtained from source software in several ways:

- APIs

  : Widely used in modern applications, they expose data as services—either:

  - **Technical APIs**: Syntactically rigid, version-sensitive.
  - **Functional APIs**: Semantically oriented but may obscure structural changes.

- Source software might pushing data to your systems by calling your APIs or a message bus is rare because mostly software systems were built before considering downstream ML use cases and aren't designed to actively push data.

- The "do nothing" category, where software simply stores data in its database without special provisions for extraction, is extremely common, especially for older applications. Access might even be restricted to SQL queries.

In such cases, building **custom extraction pipelines** is necessary. These pipelines must:

- Capture the **schema and data at the time of extraction**.
- Handle **in-place updates** that overwrite old data.

Extracting data from databases periodically using queries in the "do nothing" scenario can be problematic if the source software uses **in-place updates**, as older versions of data might be lost between reads.

**Change Data Capture (CDC)** addresses this by:

- Capturing changes as a stream of inserts, updates, and deletes.
- Adding **timing metadata**, effectively turning a mutable table into an **append-only event log**.

CDC is foundational to **event-sourced architectures** and critical for building ML pipelines that depend on historical data consistency.

## **Data Storage Options**

Once data is extracted, it needs to be stored persistently. Data storage options can be broadly classified into:

1. **Online Transaction Processing (OLTP)**: Designed for operating on smaller datasets at **very high velocity**, supporting business processes. Examples include relational databases (RDBMS) and NoSQL databases. While primarily for operational systems, some modern ML applications use OLTP databases for MLOps or real-time inference.
2. **Online Analytical Processing (OLAP)**: Designed for analyzing **large, historical data**, suitable for tasks like ML model training, feature building, and data preparation. Most ML applications rely on OLAP storage for these activities.

**OLAP storage Spectrum:**

- **Data Lake**: Central repositories for raw or lightly processed source data. Often the starting point for ML workflows, populated via **ETL pipelines**.
- **Data Warehouse**: Centralized, cleaned, and reconciled stores (e.g., Snowflake, BigQuery). Serve as the **single source of truth**.
- **Data Marts**: Purpose-specific subsets of a data warehouse, typically for a team or department.
- **Lakehouses**: Hybrid architectures combining the flexibility of lakes with the consistency of warehouses.

**Modern ML Storage Spectrum:**

Beyond traditional OLAP, modern ML, particularly with architectures like deep neural networks and LLMs, utilizes specialized storage:

- **Feature Stores**: Centralized storage for engineered features, facilitating reuse across models.
- **Vector Databases**: Purpose-built for storing and retrieving high-dimensional vector embeddings (e.g., for similarity search, RAG).
- **Log Stores**: Central databases for logging detailed information about executions, results, and experiments, used for **observability, tracing, and troubleshooting** for both software and ML models. Elastic Search is a well-known example.
- Specialized Stores:
  - **Model Stores / Artifact Stores**: A registry of published models, tracking versions, live status, publisher, artifacts like weight etc..
  - **Data Lineage Store**: Used by specialized teams to **trace the end-to-end journey of data** across various team activities in large organizations.
  - **Rag Stores**: Dedicated stores optimized for RAG retrieval patterns in modern agentic workflows.
  - **Synthetic Data Stores**: Stores synthetic data generated to look and feel like real data while preserving privacy and retaining underlying real-world data properties, allowing ML training without data leakage.