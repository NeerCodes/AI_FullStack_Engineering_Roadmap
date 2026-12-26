# Database Types Guide: Models, Trade-Offs, Architectures & Interview Prep

Choosing a database comes down to two core questions:
1. **What your data looks like** (tabular, nested/unstructured, connected, chronological, or semantic vectors).
2. **How you want to query it** (exact transactional reads, high-throughput feeds, multi-hop traversals, time rollups, or nearest-neighbor similarity).

The five database types below cover roughly 80% of what appears in real-world systems—especially modern AI applications.

---

## Quick Snapshot

| Database Type | Data Shape | Primary Strength | Main Trade-Off | Typical Use Cases |
| :--- | :--- | :--- | :--- | :--- |
| **SQL (Relational)** | Tables, rows, columns (strict schema) | Strong transactional guarantees (ACID) | Harder to scale horizontally at massive volume | User profiles, billing, orders, balances |
| **NoSQL** | Documents, key-value, wide columns | Flexible schema & horizontal scale | Weaker cross-entity joins/transactions | Feeds, chat histories, catalogs, logs |
| **Graph DB** | Nodes & typed edges | Fast multi-hop relationship queries | Specialized mental model & ops footprint | Recommendations, social graphs, fraud rings |
| **Time-Series DB** | Timestamped append-only records | High-ingest writes & time-window rollups | Tuned for chronological access, not CRUD | Metrics, telemetry, latency, analytics |
| **Vector DB** | High-dimensional embeddings | Semantic & nearest-neighbor search | Approximate recall vs. exactness trade-off | RAG, semantic search, media discovery |

---

## 1. SQL (Relational Databases)

* **How it works:** Stores data in tables (rows and columns) under a strict schema, queried with SQL, with strong transactional guarantees (all-or-nothing updates).
* **Trade-off:** Harder to scale horizontally when data volume becomes massive.
* **AI app role:** User data, billing, and metadata.
* **Primary example & why it fits:** **Social follow state**—following someone must update both your *following* list and their *followers* list together; either both succeed or neither does.
* **Another example:** **Banking transfers / UPI checkout**—debiting ₹500 from Sender A and crediting ₹500 to Receiver B must be atomic so money is neither duplicated nor lost.

## 2. NoSQL (Non-Relational Databases)

* **How it works:** Built for data that does not fit neatly into tables and needs to scale across hundreds of servers from day one, using flexible documents, key-value pairs, or wide columns.
* **AI app role:** Large-scale content, chat histories, blogs, and unstructured data pipelines.
* **Primary example & why it fits:** **Social activity feed**—millions of posts, comments, and likes must render a personalized feed in under a second.
* **Another example:** **E-commerce product catalogs or chat message stores**—different items carry different attributes (shoe sizes vs. laptop RAM), and chat logs require high-volume writes and fast lookups.

## 3. Graph Database

* **How it works:** Treats relationships as first-class citizens, storing entities as **nodes** and connections as **edges** so multi-hop traversals can run in a single query.
* **AI app role:** Recommendation systems, knowledge graphs, and reasoning over relationships.
* **Primary example & why it fits:** **“People You May Know” suggestions**—finding friends, friends-of-friends, and shared followers requires multi-hop relationship lookups.
* **Another example:** **Fraud detection rings**—linking shared phone numbers, devices, IP addresses, and bank accounts across hops to uncover coordinated payment fraud.

## 4. Time-Series Database

* **How it works:** Optimized for append-heavy, continuous writes where every entry is stamped with a timestamp for slicing by hour, day, or week.
* **AI app role:** Model monitoring, latency tracking, logs, and system metrics.
* **Primary example & why it fits:** **Creator analytics**—views, likes, and watch time on content are logged as they happen so creators can inspect hourly, daily, or weekly trends.
* **Another example:** **Server CPU/memory telemetry or smart-grid sensors**—recording millions of temperature or request-latency readings every second to trigger alerts on spikes.

## 5. Vector Database

* **How it works:** Exists primarily for AI workloads; stores **embeddings** (long numeric arrays representing meaning) and answers similarity queries (“closest match to this”) rather than exact keyword matches.
* **AI app role:** Semantic search, recommendations, and RAG (Retrieval-Augmented Generation) systems.
* **Primary example & why it fits:** **Personalized short-video discovery**—watched clips are converted into embeddings, and opening the app fetches new clips whose embeddings sit closest to your watch history.
* **Another example:** **Enterprise document Q&A (RAG)**—converting PDFs, policies, and tickets into embeddings so an assistant retrieves relevant passages by meaning even when exact phrasing differs.

---

## Key Terms Used in the Explanation

| Term | Plain-Language Meaning |
| :--- | :--- |
| **Schema** | The fixed blueprint defining tables, columns, and data types before data is inserted. |
| **Transaction** | A unit of database work with strong all-or-nothing consistency guarantees. |
| **Documents / Key-Value / Wide Columns** | NoSQL storage shapes: JSON-like records, lookup-key pairs, or sparse high-width rows. |
| **Nodes & Edges** | Graph primitives: **nodes** are entities (users, items); **edges** are typed links (follows, buys). |
| **Relationship Hops** | Steps across connected edges (for example, `You -> Friend -> Friend's Friend`). |
| **Timestamp** | Exact time marker attached to a record for chronological filtering and rollups. |
| **Embeddings** | Dense numerical vectors encoding semantic meaning so similar concepts sit near each other. |
| **Similarity Search** | Retrieving items by vector distance or closeness instead of exact string equality. |
| **RAG** | Retrieval-Augmented Generation—fetching relevant external context before an LLM answers. |

---

## Additional Database Types Worth Knowing

Beyond the core five, production architectures frequently include specialized engines:

* **Search / Full-Text Engines:** Tuned for inverted indexes, typo tolerance, fuzzy matching, facets, and relevance ranking (for example, product search bars or log exploration).
* **Spatial / Geospatial Databases:** Index points, polygons, and routes for proximity queries (for example, finding nearby riders or delivery zones).
* **Columnar / Analytical (OLAP) Warehouses:** Store data column-by-column for heavy aggregations across billions of rows (for example, quarterly revenue cohorts and BI dashboards).
* **Embedded / Local Databases:** Run in-process with the app without a separate server (for example, offline mobile storage or local CLI tools).
* **Ledger / Immutable Databases:** Emphasize cryptographic or append-only audit trails where tampering is detectable (for example, compliance and custody logs).

---

## Polyglot Persistence (Combining Them in Real Systems)

Most mature applications use **polyglot persistence**—pairing databases instead of forcing one engine to do everything:

* **System of record + cache:** SQL for orders/balances + key-value store for hot sessions or rate limits.
* **AI assistant stack:** SQL/NoSQL for user accounts and chat threads + Vector DB for semantic retrieval + Time-Series/log store for token latency and drift alerts.
* **Social graph:** Graph DB (or specialized adjacency layer) for suggestions + NoSQL for timeline fan-out + SQL for billing/moderation audits.

## Quick Selection Checklist

* Need strict balance/inventory correctness? Start with **SQL**.
* Need flexible schemas or massive write/read fan-out? Consider **NoSQL**.
* Need multi-hop connection queries? Consider a **Graph DB**.
* Need continuous chronological metrics and retention windows? Consider a **Time-Series DB**.
* Need semantic recall or nearest-neighbor matching? Add a **Vector DB**.

---

## Software Engineer Interview Questions

### SQL / Relational Databases
* **Why is horizontal scaling harder in SQL than in NoSQL?** Look for discussions on cross-node joins, distributed transactions, foreign-key integrity, and sharding keys.
* **When would you choose normalized tables over denormalization?** Look for write-consistency vs. read-latency trade-offs and reporting needs.

### NoSQL Databases
* **How do you pick a partition/shard key in a document or wide-column store?** Look for high cardinality, even write distribution, and avoiding hot partitions.
* **What happens when an application needs multi-record updates in a NoSQL system?** Look for idempotency, outbox patterns, compensating actions, or single-partition transactions where supported.

### Graph Databases
* **When does a graph database beat SQL joins?** Look for variable-depth, multi-hop traversals (e.g., 3–6+ hops) where recursive joins become expensive or hard to maintain.
* **How do you model attributes that change frequently on nodes or edges?** Look for property graphs, edge versioning, or separating audit logs into a time-series/append store.

### Time-Series Databases
* **How do retention policies, downsampling, and compression work together?** Look for raw high-resolution windows, rollups (minute/hour/day), and TTL expiration to control storage cost.
* **Why is standard B-tree indexing often suboptimal for metrics ingestion?** Look for append-only write amplification and time-partitioned chunking.

### Vector Databases
* **What is the trade-off between exact k-NN and ANN indexing (e.g., HNSW, IVF)?** Look for latency and memory savings vs. recall accuracy, plus index build/update costs.
* **How do you handle metadata filtering alongside similarity search?** Look for pre-filtering, post-filtering, and hybrid/filtered HNSW strategies to avoid empty or skewed results.

### System Design / Polyglot Persistence
* **Design the storage layer for an AI RAG assistant with user auth and usage billing.** Look for SQL (users, entitlements, invoices), Vector DB (chunk embeddings + tenant metadata), object storage (raw docs), and time-series/logs (latency, token spend, evals).
* **How do you keep a SQL source of truth in sync with a Vector DB or search index?** Look for CDC (Change Data Capture), transactional outbox/event queues, retryable async workers, and eventual-consistency handling.
