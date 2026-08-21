## 6. API Design (Communication & Interfaces)

In a system design interview, API design defines how your system's components communicate. This foundational step should be handled efficiently, ideally in under 5 minutes.

### External APIs: Client to Server
* **REST (Representational State Transfer):** The **default industry standard** (for most use cases).
    * Uses standard HTTP methods (*GET*, *POST*, *PUT*, *PATCH*, *DELETE*).
    * Organizes data around **resources** represented as **plural nouns** in the URL (e.g., `GET /events`).
    * **Inputs:** Use **Path Parameters** for required identifiers (`/events/123`), **Query Parameters** for optional filters (`/events?city=LA`), and the **Request Body** (JSON) for sending data.
    * **Responses:** Use standard HTTP status codes (2xx for success, 4xx for client errors, 5xx for server errors).
* **GraphQL:** Useful when clients need specific data subsets to avoid **over-fetching** or **under-fetching**. It uses a single endpoint and allows precise field-level queries. (Be prepared to discuss solving the **N+1 problem** using a *Data Loader*).

### Internal APIs: Service to Service
* **RPC (Remote Procedure Call):** Preferred for internal communication between microservices due to its efficiency.
* **gRPC:** Uses **Protocol Buffers** (a binary format) rather than human-readable text (like JSON). This makes it significantly faster and lighter than REST for backend-to-backend calls.

### Critical Interview Follow-ups
* **Pagination:** Crucial for preventing massive payloads on list endpoints. 
    * *Offset-based pagination:* Simple to implement (e.g., `page=1&limit=25`).
    * *Cursor-based pagination:* Better for high-write systems to ensure consistency and avoid skipping or duplicating items.
* **Security & Auth:** Do not put sensitive data (like `user_id`) in the request body to prevent spoofing. Instead, verify users via **JWT** or **Session Tokens** passed securely in the HTTP header.
