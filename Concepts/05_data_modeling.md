## 5. Data Modeling (Structure & Storage)

Data modeling involves defining the structure, storage, and relationships of an application's data. All modeling decisions should be grounded in three factors: **Data Volume**, **Access Patterns** (derived from APIs), and **Consistency Requirements**.

### Core Database Considerations
* **Relational Databases (e.g., *Postgres*):** The recommended default for most interview scenarios. They use tables, primary keys, and foreign keys to ensure data integrity and support complex queries.
* **Document Databases (e.g., *MongoDB*):** Useful for schema flexibility, but often unnecessary in the time-constrained scope of a standard interview.
* **Key-Value Stores (e.g., *Redis*):** Ideal for caching hot data (like user feeds) rather than serving as the primary source of truth.
* **Wide Column Databases:** Best for massive write volumes (e.g., IoT, time-series data).
* **Graph Databases:** Avoided in most interviews; even *Facebook* models its social graph using *MySQL*.

### The Data Modeling Framework
1. **Define Entities & Keys:** Identify core nouns. Use **Primary Keys** for unique identification and **Foreign Keys** to enforce relationships (referential integrity).
2. **Normalization vs. Denormalization:** Always start with a **normalized** model to prevent data anomalies. Only **denormalize** (duplicate data) when a specific read-performance bottleneck cannot be solved by indexing.
3. **Indexing:** Create indexes based on your defined API endpoints. If an API requires fetching data by a specific field, ensure that field is indexed.
4. **Sharding:** Necessary when data exceeds the capacity of a single node. Choose a **partition key** that keeps related data together (e.g., sharding comments by the associated `post_id`) to prevent expensive cross-shard joins.

### Interview Strategy Summary
* Choose a **relational database** unless you have a specific, justifiable reason not to.
* Focus on **explicit foreign keys** rather than memorizing relationship terminology (one-to-many, etc.).
* Derive your indexing strategy **directly from your API requirements**.
* Only introduce complexity like **denormalization** or **sharding** as late-stage optimizations to address specific non-functional requirements.
