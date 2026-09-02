# System Design: Bitly / URL Shortener (Hello Interview)

**Video Link:** [Beginner System Design Interview: Design Bitly](https://youtu.be/iUU4O1sWtJA)

This document provides a structured deep-dive into designing Bitly (or any URL shortener), a classic beginner-friendly system design interview question that tests your ability to handle read-heavy, high-throughput systems.

## Func Req
The system must support the following core functional requirements:
*   **Shorten:** Users can input a long URL and receive a compact, shortened URL.
*   **Redirect:** When a user clicks the shortened URL, they are instantly redirected to the original long URL.
*   *(Out of Scope / Advanced: Custom aliases, link expiration, and click analytics).*

## Non Func Req
*   **High Availability:** The system must always be up. If it goes down, millions of links across the web will break.
*   **Low Latency:** Redirects must be extremely fast (< 100ms) to ensure a seamless user experience.
*   **Scalability (Read-Heavy):** The system will have a massive read-to-write ratio (often estimated at 100:1). It must handle huge volumes of read traffic efficiently.
*   **Durability:** Shortened URLs should theoretically last forever unless explicitly deleted or expired.

## Core Entities
The data model is extremely simple. We primarily need a Key-Value store mapping the short code to the original URL.

**URL_Mapping**
- `short_code` (PK, string, e.g., 'a3F2b1')
- `long_url` (string)
- `created_at` (timestamp)
- `user_id` (FK, nullable, for logged-in users)

## API Design
*   `POST /api/v1/urls`
    *   *Body:* `long_url`
    *   *Returns:* `short_url` (e.g., `https://bit.ly/a3F2b1`)
*   `GET /{short_code}`
    *   *Returns:* HTTP Redirect (301 or 302) with `Location: {long_url}` header.

## High Level Design

```mermaid
flowchart TD
    Client[Client Browser] -->|GET /short_code| LB[Load Balancer]
    Client -->|POST /urls| LB
    
    LB --> API[API Servers]
    
    API -->|1. Generate ID| IDGen[ID Generator / Counter]
    API -->|2. Check/Set Cache| Cache[(Redis Cache)]
    API -->|3. Read/Write| DB[(Database<br>PostgreSQL)]
```

1.  **Write Path (Shorten):** The API server receives a long URL. It requests a unique numerical ID from the ID Generator, encodes that ID into a Base62 string (the `short_code`), and saves the mapping (`short_code` -> `long_url`) in the database.
2.  **Read Path (Redirect):** The user accesses the short URL. The API server checks the Redis Cache for the `short_code`. 
    *   **Cache Hit:** Immediately return the redirect response.
    *   **Cache Miss:** Query the Database, update the Cache, and return the redirect response.

## Deep Dive

### 1. Generating the Short Code (Base62 Encoding)
To make URLs short, we use Base62 encoding (`a-z`, `A-Z`, `0-9`). 
*   Why 62? It consists of only URL-safe alphanumeric characters.
*   Length: A 7-character Base62 string gives us $62^7 \approx 3.5 \text{ trillion}$ unique combinations, which is more than enough for many years of operation.
*   We take a unique numerical ID (e.g., `1255`) and convert it to Base62.

### 2. Ensuring Uniqueness (The ID Generator)
If we generate random strings, we risk collisions (two long URLs getting the same short code). To guarantee uniqueness, we need a distributed counter.
*   **Redis INCR:** A simple way to get a globally unique incrementing integer.
*   **Dedicated Ticket Server:** A centralized SQL database with a single table containing an auto-incrementing ID.
*   **Twitter Snowflake:** For massive scale, generating unique 64-bit IDs across distributed nodes.

### 3. Database Selection (SQL vs. NoSQL)
You might immediately think of NoSQL for high scale, but in the video, **PostgreSQL (SQL)** is explicitly chosen. Why?
*   **Storage is Small:** Even with millions of URLs, the total data footprint (e.g., ~5GB) is incredibly small and easily fits on a single SQL instance.
*   **Reads are Offloaded:** Because the system is read-heavy, Redis handles the vast majority of traffic. The primary database is "chilling" and only handles writes (which are relatively low) and cache misses.
*   **B-Tree Indexing:** SQL databases inherently use B-Tree indexing on primary keys (the `short_code`), making the few reads that do hit the DB extremely fast ($O(\log N)$).
*   **Scaling:** If it eventually needs to scale, you can easily add read replicas or shard the PostgreSQL DB by the `short_code`.

### 4. Caching & Redirects (301 vs. 302)
Because the system is extremely read-heavy, **Redis** is crucial for caching the most frequently accessed URLs.
*   **HTTP 301 (Permanent Redirect):** The browser caches the redirect locally. The next time the user clicks the link, the browser routes them automatically without hitting our servers. This vastly reduces server load, but makes it impossible to track accurate click analytics.
*   **HTTP 302 (Temporary Redirect):** The browser does *not* cache the redirect. Every click hits our server. This increases server load but is necessary if the system needs to record accurate analytics.
