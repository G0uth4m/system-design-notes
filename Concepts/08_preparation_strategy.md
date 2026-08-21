## 8. Preparation Strategy & Framework

To succeed in system design interviews, focus on pattern recognition rather than rote memorization. Approach problems methodically and practice mapping core components to specific system requirements.

### The Framework for Success
Follow this structured approach during an interview:
1. **Requirements:** Define both functional (what the system does) and non-functional (system qualities like latency or scalability) goals.
2. **Core Entities:** Identify the key data objects that will map to your database tables.
3. **API Design:** Define the endpoints needed to interact with the system.
4. **High-Level Design:** Create a simple visual layout of boxes and arrows to meet functional needs.
5. **Deep Dives:** Enhance the design to address your non-functional requirements.

### Essential Fundamentals
Ensure you have a solid grasp of these six core areas:
* **Storage:** Understand relational, document, and key-value databases, along with ACID/BASE properties.
* **Scalability:** Master vertical vs. horizontal scaling, partitioning, sharding, and consistent hashing.
* **Networking:** Focus on the application layer (API design, real-time communication) and the transport layer (TCP/UDP).
* **Performance:** Know common latency numbers and how to identify bottlenecks.
* **Fault Tolerance:** Incorporate redundancy into your design to handle inevitable failures.
* **CAP Theorem:** Decide whether your system prioritizes **Consistency** or **Availability**.

### Core Components
Familiarize yourself with these building blocks:
* **Databases:** Use relational (e.g., *PostgreSQL*) for structured data and NoSQL (e.g., *DynamoDB*) or *Redis* for fast, specific lookups.
* **Message Queues:** Use tools like *Kafka* to decouple services and handle traffic spikes asynchronously.
* **Load Balancers:** Act as traffic controllers to distribute requests across servers.
* **Blob Storage:** Store unstructured data like media files (e.g., *S3*) separately from your primary database.
* **CDN:** Cache static content globally to reduce latency for international users.

### Practice Strategy
Don't just watch; practice. Work through these 10 common problems in order:
1. **URL Shortener** (Hashing/Databases)
2. **Dropbox** (File Storage)
3. **Ticketmaster** (Concurrency)
4. **News Feed** (Content Delivery)
5. **WhatsApp** (Real-time Messaging)
6. **LeetCode** (Code Execution)
7. **Uber** (Geospatial Indexing)
8. **Web Crawler** (Distributed Systems)
9. **Ad Click Aggregator** (High-throughput)
10. **Post Search** (Indexing/Ranking)

**Pro-tip:** Start by attempting these on a whiteboard without help, identify your "known unknowns," then research the solutions to find your "unknown unknowns".
