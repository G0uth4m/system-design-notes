## 3. Caching (Performance & Latency)

Caching is temporary storage that keeps frequently used data in a faster layer (typically memory) to avoid repeated, slow disk access from a database. In system design interviews, always justify adding a cache by identifying specific bottlenecks (e.g., read-heavy workloads, expensive queries, strict latency requirements) and clearly define your cache keys.

### Where to Cache
* **External Caching:** The default choice. Dedicated services like *Redis* or *Memcached* shared by multiple application servers.
* **In-process Caching:** Caching within the app server's memory for ultra-low latency, but state remains inconsistent across multiple servers.
* **CDNs (Content Delivery Networks):** Geographically distributed servers that cache static media/assets closer to users to reduce network latency.
* **Client-side Caching:** Storing data directly on the user's browser or device; useful for offline or client-heavy workloads.

### Cache Architectures
* **Cache-Aside:** The recommended default. The app checks the cache; on a miss, it fetches from the database and updates the cache.
* **Write-Through:** The app writes to the cache and database synchronously.
* **Write-Behind (Write-Back):** The app writes to the cache, which then asynchronously updates the database.
* **Read-Through:** Similar to cache-aside, but the cache itself manages the database lookup.

### Eviction Policies
* **LRU (Least Recently Used):** Evicts items that haven't been used in the longest time.
* **LFU (Least Frequently Used):** Evicts items based on their historical access frequency.
* **TTL (Time to Live):** Removes items after a set duration. This is essential for preventing stale data.

### Common Issues & Mitigations
* **Cache Stampede (Thundering Herd):** Occurs when a popular key expires and multiple requests hit the database simultaneously. 
    * *Mitigations:* Request Coalescing or Cache Warming.
* **Cache Consistency:** Stale data sitting in the cache after a database update. 
    * *Mitigations:* Invalidate on Write or use short TTLs.
* **Hotkeys:** A single key receiving massive traffic, overwhelming a specific cache node. 
    * *Mitigations:* Replicate hotkeys across nodes or use a local fallback cache.
