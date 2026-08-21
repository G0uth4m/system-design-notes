## 7. Object Storage (Large Files & Blobs)

Object storage is designed specifically for **large files** (blobs)—such as videos, photos, and music—rather than small, transactional records. Unlike traditional relational databases (OLTP) that struggle with large files due to page overhead, replication lag, and backup bloat, object storage is optimized for static data.

### How It Works
* **Metadata Service:** When a client requests a file, they first query a metadata service to locate which storage node holds the file.
* **Flat Namespaces:** Avoids complex folder trees, allowing for direct file lookups.
* **Immutable Rights:** Files cannot be modified in place; they are overwritten or versioned, which removes the need for database locks.
* **Redundancy:** Data is replicated or erasure-coded across nodes, racks, and data centers to achieve extreme durability (e.g., 11 nines).

### Interview Tips
* **Separate Concerns:** Always store **metadata** (e.g., user post details) in a traditional database and the **actual file** in object storage. Use the database to store the URL or path to the object.
* **Use Pre-signed URLs:** To save bandwidth and improve performance, use pre-signed URLs. This allows the client to upload/download data **directly** from the object store, bypassing your application server.
* **Multi-part Uploads:** For large files, break them into smaller chunks (e.g., 5MB pieces for S3). The client uploads these chunks, and the storage service stitches them together upon completion.

### Popular Providers
* *Amazon S3* (the industry standard for interviews)
* *Google Cloud Storage*
* *Azure Blob Storage*
