## 4. Database Sharding (Data Scaling)

Sharding is the process of splitting a large dataset across multiple database instances to scale storage and throughput when a single database reaches its limits.

### Choosing a Shard Key
A good shard key is crucial and should meet three criteria:
* **High Cardinality:** A field with many unique values for even distribution.
* **Even Distribution:** Ensures no single shard handles a disproportionate amount of load.
* **Query Alignment:** The shard key should match the most common access patterns to keep related data on one shard.

### Distribution Strategies
* **Range-Based Sharding:** Splits data by predefined ranges (e.g., 0-10M IDs). Simple, but prone to hotspots as new data (often high IDs) often trends to the latest shard.
* **Hash-Based Sharding (Industry Standard):** Uses a hash of the key modulo the number of shards ($hash(key) \mod N$). Ideally paired with **Consistent Hashing** to minimize data rebalancing when scaling shards.
* **Directory-Based Sharding:** Uses a lookup table to map keys to shards. Highly flexible but introduces a **single point of failure** and added latency.

### Common Challenges
* **Hotspots:** Often caused by "celebrity" users. Solutions include **compound shard keys** (e.g., adding a suffix) or dedicated shards for high-traffic entities.
* **Cross-Shard Queries:** Global queries (e.g., "top 10 posts") require scattering and gathering from multiple shards. Mitigation involves caching, precomputing results, or denormalizing data.
* **Consistency:** Maintaining atomic transactions across shards is difficult. Avoid cross-shard transactions if possible or utilize the **Saga pattern** (a series of smaller steps with compensating actions for failures) rather than fragile two-phase commits.

### Interview Framework
When discussing sharding in an interview:
1. **Justify the need:** Calculate if you truly exceed storage or throughput limits. Don't shard unless necessary.
2. **Propose a key:** Explain why your choice aligns with the system's access patterns.
3. **Choose a strategy:** Default to hash-based with consistent hashing.
4. **Acknowledge trade-offs:** Proactively discuss how you will handle global queries or consistency issues.
