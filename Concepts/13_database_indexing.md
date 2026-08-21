## 13. Database Indexing (Retrieval Optimization)

Database indexing is critical for efficiently retrieving data without performing expensive full table scans.

### Why Indexing Matters
Databases store information in 8KB **pages** on disk. Without an index, the system must scan every page to find a specific record, which is slow (potentially seconds). An **index** acts as a map stored on disk, allowing the database to jump directly to the correct page in memory.

### Common Indexing Structures
* **B-Trees:** The industry standard. They organize data in a sorted tree structure, allowing for efficient exact matches and range queries (e.g., selecting all users over a certain age).
* **Hash Indexes:** Use hash functions to map a key directly to a data page. While offering $O(1)$ lookup time, they are rarely used in production databases because they lack support for range queries and sorting.

### Specialized Indexes for Interviews
When B-Trees aren't sufficient, you should consider these options:
* **Geospatial Indexing:** Necessary for 2D location data (e.g., latitude/longitude). Common methods include:
    * **Geohashing:** Converts 2D coordinates into a 1D string, allowing use of standard B-Trees.
    * **Quad Trees:** Recursively splits space into four quadrants based on data density.
    * **R-Trees:** A more dynamic, clustered approach used by production systems like *PostGIS*.
* **Inverted Indexes:** Essential for **full-text search** (e.g., searching for a specific word within documents). They map individual tokens to the document IDs where they appear.

### Decision Flowchart
If you need to optimize a system, follow this logic:
1. **Is the data volume large?** If no, a full table scan is acceptable.
2. **What type of data are you querying?**
   * **Text?** Use an *Inverted Index*.
   * **Location?** Use a *Geospatial Index*.
   * **Exact match in memory?** Consider a *Hash Index*.
   * **Everything else?** Use a *B-Tree*.
