## 10. CAP Theorem (Distributed Systems Trade-offs)

The **CAP Theorem** is a fundamental concept in distributed systems, stating that a system can only guarantee two out of three properties: **Consistency**, **Availability**, and **Partition Tolerance**. In modern distributed systems, **Partition Tolerance is a non-negotiable requirement**.

### Core Definitions
* **Consistency:** All users see the same data at the same time.
* **Availability:** Every request receives a response, even if it might not be the most up-to-date data.
* **Partition Tolerance:** The system continues to operate despite network failures between nodes.

### The Trade-off: Consistency vs. Availability
In the event of a network partition (a failure connecting two server nodes), you must choose:

1. **Prioritizing Consistency (CP):** If data synchronization fails due to a network break, the system returns an error rather than showing stale information. 
   * *Use Cases:* **Ticket booking** (preventing double bookings), **Inventory systems** (preventing overselling), and **Financial systems** (maintaining accurate ledgers).
2. **Prioritizing Availability (AP):** If the network fails, the system continues to serve data, even if it is slightly out of date (stale).
   * *Use Cases:* **Social media posts**, **business reviews (Yelp)**, and **Netflix** content metadata.

### Design Implications
* **If choosing Consistency:** You may need to use single-instance databases (like *PostgreSQL*), implement distributed transactions, or accept higher latency while waiting for data propagation.
* **If choosing Availability:** You can scale out using multiple read replicas. Technologies like *DynamoDB* (without strong consistency modes) or *Cassandra* are often preferred.

### Advanced Nuances
* **Hybrid Approach:** A system doesn't have to be entirely CP or AP. You can apply different strategies to different parts of the architecture (e.g., *Ticketmaster* uses consistency for booking but availability for viewing events).
* **Consistency Levels:**
    * **Strong Consistency:** All reads reflect the latest write.
    * **Causal Consistency:** Ensures related events appear in the correct order (e.g., comments under a post).
    * **Read Your Own Writes:** Guarantees that a user sees their own updates immediately, even if others do not.
    * **Eventual Consistency:** The system will eventually level out to a consistent state.
