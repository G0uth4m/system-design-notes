## 9. Consistent Hashing (Data Distribution)

Consistent Hashing is a technique used in system design to distribute data efficiently across a cluster of servers.

### The Problem: Modulo Hashing
* **Initial approach:** When scaling, a common method is `hash(id) % N`, where N is the number of servers.
* **The flaw:** Adding or removing a server changes N, which forces almost all data to be rehashed and redistributed. This causes massive, disruptive spikes in database activity that can crash systems.

### The Solution: Consistent Hashing
* **The Hash Ring:** Imagine a logical ring (typically 0 to 2^32 - 1) where both servers and data keys are placed based on their hash values.
* **Data Placement:** To find where a key is stored, you hash the key and move **clockwise** around the ring until you hit the first server node.
* **Benefits:** When you add or remove a server, only a small portion of the keys (those between the new/removed node and its predecessor) need to be redistributed. This minimizes system impact.

### Optimization: Virtual Nodes
* **The Issue:** Removing a physical node might cause an uneven distribution of data, where one server inherits all the load of the removed node.
* **The Fix:** Assign each physical server to **multiple points** on the ring (Virtual Nodes). This ensures that if a server fails, its load is distributed across many other nodes rather than just one.

### Application in Interviews
* Use this when discussing the design of distributed systems like **caches** (e.g., *Redis*), **databases** (e.g., *Cassandra*), or **CDNs**.
