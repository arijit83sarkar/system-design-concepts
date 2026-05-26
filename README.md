# System Design — 21 Core Concepts

> A complete reference for understanding and discussing large-scale system design. Each topic covers the core concept, how it works, trade-offs, and interview tips.

---

## Table of Contents

| # | Topic | Category |
|---|-------|----------|
| 01 | [Load Balancer](#01-load-balancer) | Scalability / Infrastructure |
| 02 | [Caching](#02-caching) | Performance / Latency |
| 03 | [Database Sharding](#03-database-sharding) | Scalability / Database |
| 04 | [Replication](#04-replication) | Availability / Consistency |
| 05 | [CAP Theorem](#05-cap-theorem) | Theory / Fundamentals |
| 06 | [Message Queue](#06-message-queue) | Async / Decoupling |
| 07 | [Rate Limiting](#07-rate-limiting) | Security / Protection |
| 08 | [CDN](#08-cdn-content-delivery-network) | Performance / Network |
| 09 | [Microservices](#09-microservices) | Architecture / Scalability |
| 10 | [API Gateway](#10-api-gateway) | Architecture / Security |
| 11 | [Horizontal Scaling](#11-horizontal-scaling) | Scalability / Fundamentals |
| 12 | [Vertical Scaling](#12-vertical-scaling) | Scalability / Fundamentals |
| 13 | [Consistency](#13-consistency) | Theory / CAP |
| 14 | [Availability](#14-availability) | Reliability / CAP |
| 15 | [Partitioning](#15-partitioning) | Database / Scalability |
| 16 | [Event-Driven Architecture](#16-event-driven-architecture) | Architecture / Async |
| 17 | [WebSockets](#17-websockets) | Real-time / Protocol |
| 18 | [Database Indexing](#18-database-indexing) | Database / Performance |
| 19 | [Fault Tolerance](#19-fault-tolerance) | Reliability / Resilience |
| 20 | [Distributed Locking](#20-distributed-locking) | Concurrency / Distributed |
| 21 | [Auto Scaling](#21-auto-scaling) | Scalability / Cloud |

---

## 01. Load Balancer

**Distribute traffic across multiple servers**

A load balancer sits between clients and your backend servers. Its job: distribute incoming requests across multiple servers so no single machine gets overwhelmed.

> **Analogy:** Multiple checkout counters at a supermarket. The load balancer is the person who directs you to the shortest queue.

### How It Works

Load balancers use algorithms to decide which server handles each request:

| Algorithm | Description | Best For |
|-----------|-------------|----------|
| **Round Robin** | Requests distributed in order: server 1, 2, 3, repeat | Servers with similar capacity |
| **Least Connections** | Routes to server with fewest active connections | Variable request lengths |
| **IP Hashing** | Same client IP always goes to same server | Session-based apps |
| **Weighted** | Powerful servers get more requests | Heterogeneous fleets |

LBs operate at **Layer 4** (transport — TCP/UDP) or **Layer 7** (application — HTTP). L7 LBs can route based on URL, headers, cookies.

### Health Checks

Load balancers continuously ping servers. If a server fails to respond, it's removed from the pool. When it recovers, it's added back.

- **Active checks:** LB pings the server
- **Passive checks:** LB monitors traffic responses for errors

### Types

- **Hardware LB:** Dedicated appliances (F5, Citrix). Expensive but extremely fast.
- **Software LB:** Nginx, HAProxy, Envoy. Flexible and widely used.
- **Cloud LB:** AWS ELB/ALB, GCP Load Balancing. Fully managed.
- **DNS LB:** Multiple A records for a domain. Simple but no health checking.

### 💬 Interview Tips

- **Always mention stickiness (session affinity)** — when the same user needs to go to the same server (e.g., shopping cart stored in memory).
- **Mention the LB as a single point of failure** — solve it with active-passive or active-active LB pairs.
- **Layer 4 vs Layer 7 distinction** will impress. L7 enables A/B testing, canary releases, and URL-based routing.

---

## 02. Caching

**Store frequently accessed data for faster retrieval**

Caching stores copies of data in fast storage (usually memory) so future requests are served faster. Instead of hitting the database for every request, you serve from cache — often 100–1000x faster.

> **Core insight:** Most applications have a small "hot" dataset that accounts for most reads. Cache that, and your database load drops dramatically.

### Cache Patterns

| Pattern | Description |
|---------|-------------|
| **Cache-Aside** | App checks cache first. On miss, loads from DB and writes to cache. Most common. |
| **Write-Through** | Every write goes to cache AND DB simultaneously. Always consistent, but slower writes. |
| **Write-Behind** | Write to cache immediately; async write to DB. Fast writes, but risk of data loss. |
| **Read-Through** | Cache handles DB reads automatically. App only talks to cache. |

### Eviction Policies

- **LRU (Least Recently Used):** Evict the item not accessed for the longest time. Most common.
- **LFU (Least Frequently Used):** Evict the item accessed least often.
- **TTL (Time-To-Live):** Items expire after a set duration. Simple and predictable.
- **FIFO:** First in, first out. Rarely used in practice.

### Cache Problems

| Problem | Description | Fix |
|---------|-------------|-----|
| **Cache Stampede** | Cache expires, thousands of requests simultaneously hit the DB | Mutex locking or probabilistic early expiration |
| **Cache Invalidation** | Keeping cache in sync with DB changes | Event-driven invalidation or short TTLs |
| **Cold Start** | Fresh cache after restart — all requests miss | Warm up cache before routing traffic |

### 💬 Interview Tips

- **Name Redis and Memcached** as the go-to distributed cache solutions. Redis also supports data structures, pub/sub, and persistence.
- **Discuss CDN as a cache** — caching at the network edge for static assets.
- **Hit rate matters** — a 95% cache hit rate reduces DB load by 20x.

---

## 03. Database Sharding

**Horizontally partition data across multiple databases**

Sharding splits a large database table across multiple database servers. Each server holds a **shard** — a subset of the data. Together, all shards form the complete dataset.

> **Analogy:** A phone book split by last name — A–D on server 1, E–M on server 2, N–Z on server 3.

### Sharding Strategies

| Strategy | Description | Pros | Cons |
|----------|-------------|------|------|
| **Range-Based** | Users 1–1M on shard 1, 1M–2M on shard 2 | Simple | Hot spots if recent data accessed more |
| **Hash-Based** | `shard = hash(user_id) % N` | Even distribution | Resharding is painful |
| **Directory-Based** | Lookup table maps keys to shards | Flexible | Directory becomes bottleneck |
| **Geo-Based** | US users on US servers, EU on EU | Compliance, latency | Uneven distribution |

### Problems With Sharding

- **Cross-shard joins:** A JOIN across shards requires fetching from multiple servers and combining in the app layer.
- **Rebalancing:** When you add a shard, data must be redistributed. Consistent hashing minimizes this.
- **Hot shards:** Some shards get more traffic (e.g., celebrity users). Use virtual nodes to rebalance.
- **Distributed transactions:** Transactions spanning multiple shards are complex and slow.

### Consistent Hashing

Servers and keys are placed on a ring. Each key is assigned to the nearest server clockwise. When you add/remove a server, only 1/N keys need to be remapped.

**Used by:** Cassandra, DynamoDB, Amazon S3, and most distributed caches.

### 💬 Interview Tips

- **Choose the shard key wisely.** A bad shard key causes hot spots. A good shard key distributes load evenly and keeps related data together.
- **Mention consistent hashing** when discussing how to add new shards.
- **Sharding is a last resort** — exhaust vertical scaling, read replicas, and caching first.

---

## 04. Replication

**Copy data across multiple nodes for availability and performance**

Replication maintains copies of data on multiple servers for two purposes: **availability** (if the primary fails, a replica takes over) and **read scaling** (distribute read queries across replicas).

> **Primary-Replica model:** Writes go to primary. Primary replicates to replicas. Reads can go to any replica.

### Replication Types

| Type | Description | Trade-off |
|------|-------------|-----------|
| **Synchronous** | Write confirmed only after all replicas acknowledge | Strong consistency, slower writes |
| **Asynchronous** | Write confirmed after primary writes. Replicas catch up later | Fast, but replicas can lag |
| **Semi-Synchronous** | At least one replica must acknowledge | Balance of safety and speed |
| **Multi-Primary** | Multiple writable nodes | High availability, complex conflict resolution |

### Replication Lag

With async replication, replicas may be slightly behind the primary. A user writes a post, then immediately reads it — they might read from a lagging replica and not see their own post.

**Fix:** Read-your-own-writes consistency — route reads for a user to the primary immediately after they write.

### Failover

- **Manual failover:** An operator promotes a replica. Safe but slow.
- **Automatic failover:** Tools like Redis Sentinel or Patroni (PostgreSQL) detect failure and promote automatically.
- **Split-brain risk:** Two nodes both believe they are primary. Fix with quorum-based election.

### 💬 Interview Tips

- **Distinguish replication from backup.** Replication is live and real-time. Backups are point-in-time snapshots.
- **Replication ≠ sharding.** Replication copies the same data. Sharding splits data. They are often used together.
- **Leader election** in distributed systems (Raft or Paxos) is the formal solution for choosing the primary.

---

## 05. CAP Theorem

**The fundamental trade-off in distributed systems**

CAP Theorem states that a distributed system can guarantee at most **2 of 3** properties simultaneously:

| Property | Description |
|----------|-------------|
| **C — Consistency** | Every read receives the most recent write or an error. All nodes see the same data simultaneously. |
| **A — Availability** | Every request gets a response (not necessarily the latest data). System never refuses a request. |
| **P — Partition Tolerance** | System continues operating when network partitions occur (nodes can't communicate with each other). |

> **Key insight:** Network partitions are inevitable in distributed systems. P is non-negotiable. The real choice is between **C and A** during a partition.

### CP vs AP Systems

| Type | Behaviour | Examples |
|------|-----------|---------|
| **CP** | During a partition, reject requests rather than serve stale data | ZooKeeper, HBase, etcd |
| **AP** | During a partition, serve possibly stale data | Cassandra, CouchDB, DNS |

### PACELC Extension

CAP only addresses partitions. **PACELC** extends this: even when there's no partition, you must choose between **Latency (L)** and **Consistency (C)**.

- **DynamoDB:** PA/EL — available during partition, low latency over consistency normally
- **Google Spanner:** PC/EC — consistent during partition, consistent over latency normally

### Real-World Examples

- **Banking (CP):** Money transfer must be consistent. Return error rather than show wrong balance.
- **Social Media Like Count (AP):** OK to show 1000 vs 1001 likes. Availability matters more.
- **DNS (AP):** May return stale IP mappings during partitions. That's acceptable.

### 💬 Interview Tips

- **Don't say "we can pick two of three."** Say: *"P is always required in distributed systems, so the real trade-off is C vs A during a network partition."*
- **Tie it to your design:** *"For a payment system I'd choose CP — I'd rather return an error than process an inconsistent transaction."*

---

## 06. Message Queue

**Decouple services with async communication**

A message queue is a buffer that holds messages between a **producer** (sender) and **consumer** (receiver). The producer sends a message and moves on immediately — it doesn't wait for the consumer to process it.

> **Key property: Decoupling.** Producer and consumer don't need to be running at the same time, or know about each other's internals.

### Core Concepts

- **Queue:** Stores messages in order. Each message is consumed by one consumer (point-to-point).
- **Topic/Exchange:** Broadcast pattern — one message goes to multiple consumers (pub/sub).
- **ACK (Acknowledgment):** Consumer confirms it processed the message. If no ACK, message is re-delivered.
- **Dead Letter Queue:** Messages that repeatedly fail are moved here for inspection.

**Popular tools:** Kafka, RabbitMQ, Amazon SQS, Google Pub/Sub, Redis Streams.

### Why Use It

| Benefit | Description |
|---------|-------------|
| **Load Leveling** | Absorb traffic spikes. If 10,000 orders arrive at once, queue them. Backend processes at a steady rate. |
| **Decoupling** | Email service goes down? Orders still process. Email catches up when it recovers. |
| **Retry Logic** | Failed processing automatically retried without losing the message. |
| **Fan-out** | One event (order placed) triggers multiple systems: billing, inventory, notification, analytics. |

### Kafka vs Traditional Queues

- **Traditional queues (RabbitMQ, SQS):** Messages deleted after consumption. Push-based. Good for task queues.
- **Kafka:** Messages retained in a log for configurable time. Pull-based. Multiple consumer groups can replay the same messages. Excellent for event streaming and audit logs.

### 💬 Interview Tips

- **Mention idempotency:** Messages might be delivered more than once (at-least-once delivery). Consumers must handle duplicate messages safely.
- **At-most-once vs at-least-once vs exactly-once.** Exactly-once is hard and expensive. Most systems use at-least-once + idempotent consumers.
- **Back pressure:** When the queue grows faster than consumers process it. Add more consumer instances to scale.

---

## 07. Rate Limiting

**Control request flow to protect services**

Rate limiting controls how many requests a client can make to your API in a given time window. It protects your service from abuse, DDoS attacks, and runaway clients.

> **Example:** Twitter's API allows 300 requests per 15 minutes per user. Beyond that, you get a `429 Too Many Requests` response.

### Algorithms

| Algorithm | Description | Best For |
|-----------|-------------|----------|
| **Token Bucket** | Tokens added at a fixed rate. Each request consumes a token. Allows short bursts. | Most use cases |
| **Leaky Bucket** | Requests processed at a constant rate. Smooth output. | Smoothing traffic |
| **Fixed Window** | Count requests in a fixed time window. Simple but has edge cases at window boundaries. | Simple setups |
| **Sliding Window** | Rolling window of the last N seconds. More accurate, eliminates boundary spikes. | Precision limiting |

### Where to Implement

- **API Gateway:** Best place — centralized, before requests hit your services.
- **Application layer:** In code, using Redis for distributed state.
- **CDN/Edge:** Cloudflare rate limiting stops traffic before it reaches your datacenter.

**Redis + Lua scripts** are the standard approach for distributed rate limiting. Atomic operations prevent race conditions.

### Rate Limit Dimensions

You can rate limit on: per user/API key, per IP address, per endpoint, per tenant, or global system-wide limits.

### 💬 Interview Tips

- **Token Bucket is usually the right answer.** It allows healthy bursts while enforcing average rate.
- **Distributed challenge:** Multiple API servers need a centralized Redis store to share counts across all servers.
- **Return proper headers:** `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` — inform clients how to back off gracefully.

---

## 08. CDN (Content Delivery Network)

**Deliver content from servers close to users**

A CDN is a global network of servers ("Points of Presence" or PoPs) distributed geographically. When a user requests content, it's served from the nearest PoP — not your origin server.

> **Without CDN:** User in Mumbai requests image from US server → 200ms.  
> **With CDN:** Served from Mumbai PoP → 10ms.

### How It Works

First request: CDN fetches from origin, caches at PoP. Subsequent requests: served from cache.

| Type | Description | Best For |
|------|-------------|----------|
| **Push CDN** | You upload content to CDN proactively | Large files that rarely change (videos, software) |
| **Pull CDN** | CDN fetches from origin on first miss | Dynamic sites, simpler to manage |

**Popular CDNs:** Cloudflare, AWS CloudFront, Fastly, Akamai, Google Cloud CDN.

### What CDNs Serve

- Images, videos, audio files
- JavaScript, CSS, HTML files
- Software downloads and game patches
- API responses (with careful cache-control headers)
- Streaming media (with adaptive bitrate)

Modern CDNs also offer DDoS protection, WAF, SSL termination, and edge computing.

### Cache Invalidation

When you update content, old versions may be cached across hundreds of PoPs:

- **Cache-busting URLs:** `app.v2.3.js` — new URL = new cache entry
- **Short TTL:** Cache expires quickly, but higher origin load
- **CDN API purge:** Explicitly invalidate specific URLs via API call on deploy

### 💬 Interview Tips

- **CDN is the first layer of optimization** for read-heavy, static-heavy systems. Bring it up early when designing systems like YouTube, Twitter, or Instagram.
- **CDN provides DDoS mitigation** — a CDN with 100Tbps capacity can absorb most attacks before they reach your servers.
- **Edge computing:** Modern CDNs run code at the edge (Cloudflare Workers, Lambda@Edge). Mention for personalization without origin round-trips.

---

## 09. Microservices

**Decompose applications into independent deployable services**

Microservices architecture structures an application as a collection of small, independently deployable services. Each service owns its data, runs in its own process, and communicates via APIs.

### Benefits

| Benefit | Description |
|---------|-------------|
| **Independent Deploy** | Change the payment service without redeploying the entire app |
| **Independent Scale** | Scale only the bottleneck service |
| **Tech Freedom** | Use Python for ML, Go for high-throughput, Node for real-time |
| **Fault Isolation** | A bug in recommendation service shouldn't crash checkout |

### Challenges

- **Distributed transactions:** An order spanning Payment + Inventory + Notification is hard. Use the **Saga pattern**.
- **Network latency:** In-process calls become network calls. Add timeouts, retries, circuit breakers.
- **Operational complexity:** 100 microservices need service discovery, tracing, and monitoring for each.
- **Data consistency:** Each service has its own DB. Eventual consistency everywhere.

### Communication Patterns

| Pattern | Description |
|---------|-------------|
| **Sync (REST/gRPC)** | Direct call. Simple but creates coupling. Use for queries needing immediate response. |
| **Async (Events)** | Emit events via Kafka/SQS. Services react independently. Better decoupling. |

**Circuit Breaker pattern:** If Service B keeps failing, stop calling it and return a fallback. Prevents cascade failures. Tools: Hystrix, Resilience4j.

### 💬 Interview Tips

- **Don't start with microservices.** Start with a monolith, identify bottlenecks, extract services. Premature decomposition is a real anti-pattern.
- **Service mesh** (Istio, Linkerd) manages service-to-service communication, TLS, retries, and observability.
- **The Saga pattern** solves distributed transactions. Each service performs its action and publishes an event. If something fails, compensating transactions roll back.

---

## 10. API Gateway

**Single entry point for all client requests**

An API Gateway is a server that acts as the single entry point into your system. All client requests hit the gateway first. It routes them to the appropriate microservice, handles cross-cutting concerns, and returns the response.

### What It Does

- **Request routing:** `/api/users` → User Service; `/api/orders` → Order Service
- **Authentication & Authorization:** Verify JWT tokens before forwarding requests
- **Rate Limiting:** Centralized rate limiting for all services
- **SSL Termination:** Handle HTTPS at the gateway, use HTTP internally
- **Load Balancing:** Distribute traffic to multiple instances of a service
- **Request/Response Transformation:** Aggregate multiple service calls into one response

### Backend for Frontend (BFF)

A pattern where you create different API gateways for different clients:

- **Mobile BFF:** Optimized for mobile (smaller payloads, fewer round trips)
- **Web BFF:** Richer responses for desktop
- **Third-party BFF:** Public API with different rate limits and auth

> **BFF is Netflix's approach** — each surface area (TV, mobile, web) gets a dedicated gateway optimized for it.

### Watch Out

- **Single Point of Failure:** If the gateway goes down, everything goes down. Run multiple instances behind a load balancer.
- **Bottleneck:** All traffic flows through one place. It must be stateless and horizontally scalable.

**Popular tools:** Kong, AWS API Gateway, NGINX, Traefik, Envoy.

### 💬 Interview Tips

- **Mention the API Gateway naturally** when designing microservice systems. It's expected in any modern architecture.
- **Distinguish Gateway from Load Balancer:** LB distributes traffic to multiple instances of the *same* service. Gateway routes to *different* services and handles application-level concerns.

---

## 11. Horizontal Scaling

**Add more machines to handle increased load**

Horizontal scaling (scaling out) means adding more machines to your pool of resources. Instead of making one machine more powerful, you add more machines and distribute the work across them.

> **Example:** Instead of one 32-core server, run 8 × 4-core servers. Same compute, but distributed and resilient.

### Advantages

- **Virtually unlimited scale:** Add machines as needed. No hard ceiling.
- **High availability:** If one machine fails, others continue serving traffic.
- **Cost-effective:** Commodity servers are cheap. Add/remove as traffic varies.
- **Fault tolerance:** No single point of failure in a well-designed horizontal system.

### Challenges

- **Stateless required:** Servers must not hold user session state locally. Use shared cache (Redis) or sticky sessions.
- **Complexity:** Distributed systems are inherently more complex.
- **Data layer:** It's easy to scale stateless app servers. Scaling the database horizontally (sharding) is hard.

### What Needs to Change

To horizontally scale, ensure:

- Sessions stored in Redis, not server memory
- Files stored in S3/object storage, not local disk
- Configuration loaded from environment variables or config service
- A load balancer in front distributing traffic

### 💬 Interview Tips

- **Horizontal scaling is the standard approach** for large-scale web services. Always default to it for web/app tier design.
- **The database is the bottleneck** — app servers scale horizontally with ease, but the DB is where you need read replicas, sharding, or caching to scale.

---

## 12. Vertical Scaling

**Make a single machine more powerful**

Vertical scaling (scaling up) means upgrading a single server's resources: more CPU, RAM, faster storage, better network.

> **Example:** Upgrade from a 4-core/16GB server to a 32-core/256GB server. Your single machine can now handle ~8x more load.

### When It's Right

- **Databases:** SQL databases with complex transactions often benefit more from vertical scaling.
- **Early stage:** Simpler to manage. No distributed complexity. Start here.
- **Legacy apps:** Applications not designed for distribution are easier to scale vertically.
- **Memory-intensive workloads:** In-memory databases, large ML models.

### Limitations

| Limitation | Description |
|-----------|-------------|
| **Hard ceiling** | There's a maximum RAM/CPU you can put in one machine |
| **Single point of failure** | If it goes down, everything goes down |
| **Downtime for upgrades** | Usually need to reboot to apply hardware upgrades |
| **Cost** | High-end servers are disproportionately expensive. 10× resources can cost 50× the price |

### Vertical vs Horizontal in Practice

- Vertically scale your database to a large instance for performance
- Horizontally scale your stateless app tier for availability
- Add read replicas (horizontal) for read-heavy DB workloads

### 💬 Interview Tips

- **Don't dismiss vertical scaling.** It's simpler, has no distributed system overhead, and is often the right first move.
- **Classic progression:** Single server → Vertical scale → Add caching → Add read replicas → Sharding → Horizontal scaling everywhere.

---

## 13. Consistency

**Ensuring all nodes see the same data**

Consistency in distributed systems means all nodes return the same data when queried for the same key. After a write completes, every read across all nodes should return the updated value.

> ⚠️ **Don't confuse with ACID consistency** — ACID consistency means the DB stays in a valid state (constraints satisfied). Distributed consistency is about data agreement across nodes.

### Consistency Models

| Model | Description | Example |
|-------|-------------|---------|
| **Strong Consistency** | After a write, all reads immediately reflect it | ZooKeeper |
| **Linearizability** | Operations appear instantaneous and in real-time order. The gold standard. | Google Spanner |
| **Sequential Consistency** | All operations happen in same order across nodes, but not necessarily real-time | — |
| **Eventual Consistency** | Nodes will eventually agree. Stale reads possible in the meantime. | Cassandra, DNS |
| **Causal Consistency** | Causally related operations are seen in order. Unrelated ops can be reordered. | MongoDB |

### Tunable Consistency

Many systems allow you to choose your consistency level per-query:

**Cassandra's tunable consistency:** `QUORUM` reads/writes give strong consistency. `ONE` gives eventual consistency but maximum performance.

**Formula:** If `R + W > N` (replicas), reads will always see the most recent write.  
*(R = read quorum, W = write quorum, N = total replicas)*

### 💬 Interview Tips

- **Strong consistency costs latency.** Every read must check all replicas agreed.
- **Design for the minimum consistency you need:**
  - Social media likes? → Eventual
  - Bank balance? → Strong
  - Inventory checkout? → Strong (to prevent overselling)

---

## 14. Availability

**System remains operational despite failures**

Availability is the percentage of time a system is operational and able to serve requests. Measured in "nines":

| Level | Availability | Downtime/Year |
|-------|-------------|---------------|
| 2 nines | 99% | ~87 hours |
| 3 nines | 99.9% | ~8.7 hours |
| 4 nines | 99.99% | ~52 minutes |
| 5 nines | 99.999% | ~5 minutes |

### How to Achieve It

- **Redundancy:** No single point of failure. Every component has a backup.
- **Health checks + auto-recovery:** Auto-restart failed instances.
- **Geographic distribution:** Multi-region deployment. One region fails, traffic shifts.
- **Circuit breakers:** Prevent cascade failures from bringing down healthy services.
- **Graceful degradation:** If recommendations are down, show empty section — not a 500 error.

### Availability in Series vs Parallel

- **Series** (both required): `A × B = 0.99 × 0.99 = 98.01%` — availability **decreases**
- **Parallel** (either sufficient): `1 - (1-A)(1-B) = 1 - 0.01×0.01 = 99.99%` — availability **increases dramatically**

> **Design principle:** Put critical components in parallel (redundancy). Minimize serial dependencies.

### SLA vs SLO vs SLI

| Term | Definition | Example |
|------|-----------|---------|
| **SLI** (Indicator) | The actual measurement | "99.95% of requests succeeded last month" |
| **SLO** (Objective) | Internal target | "We aim for 99.9% availability" |
| **SLA** (Agreement) | Contract with customers | "We guarantee 99.9% or give credits" |

### 💬 Interview Tips

- **Calculate requirements early:** "The system needs 99.99% availability — that's 52 min/year downtime. That means multi-region deployment and automated failover."
- **Error budget:** If your SLO is 99.9%, your error budget is 0.1% = 8.7 hours/year. Teams use error budgets to balance reliability vs feature velocity.

---

## 15. Partitioning

**Divide data for performance and scalability**

Partitioning divides a large dataset into smaller chunks. Unlike sharding (which splits across different servers), partitioning can occur on a single server too.

- **Horizontal Partitioning = Sharding:** Split rows across multiple tables/servers.
- **Vertical Partitioning:** Split columns across tables. Move rarely used columns to a separate table.

### Partitioning Schemes

| Scheme | Description | Best For |
|--------|-------------|----------|
| **Range** | Orders from Jan 2024 in one partition, Feb 2024 in another | Time-series data |
| **List** | US orders in one partition, EU orders in another | Regional data |
| **Hash** | `hash(order_id) % N` | Even distribution |
| **Composite** | Combine strategies (range by year, hash within year) | Complex workloads |

### Benefits

- **Query performance:** Queries only scan relevant partitions (partition pruning)
- **Maintenance:** Archive/delete old partitions in seconds instead of slow DELETE queries
- **Parallel processing:** Multiple partitions can be queried simultaneously
- **Index size:** Smaller partitions have smaller, faster indexes

### ⚠️ Partition Skew

If you partition users by name and 30% of users are named "Smith," the S partition is overloaded. Choose partition keys with high cardinality and even distribution.

### 💬 Interview Tips

- **Use partitioning for time-series data** (logs, events, metrics). Partition by time period makes archiving trivial — just drop old partitions.
- **PostgreSQL table partitioning** is transparent to the application — same table name, the DB routes to the right partition.

---

## 16. Event-Driven Architecture

**Services communicate through events, not direct calls**

In EDA, services produce events when something happens. Other services subscribe to these events and react. No service directly calls another — they communicate through an event stream or message broker.

> **Example:** "Order Placed" event is emitted. Payment Service charges the card. Inventory Service reserves stock. Email Service sends confirmation. All independently, in parallel.

### Core Components

- **Event Producer:** Service that detects a state change and publishes an event
- **Event Broker:** Kafka, RabbitMQ, SNS/SQS — stores and delivers events
- **Event Consumer:** Service that subscribes to events and reacts
- **Event Schema:** The structure/contract of an event (usually JSON or Avro)

### Benefits

| Benefit | Description |
|---------|-------------|
| **Loose Coupling** | Order Service doesn't know about Email Service. New services subscribe without touching Order Service. |
| **Scalability** | Consumers can scale independently based on event volume |
| **Resilience** | If Email Service is down, events queue up and process when it recovers |
| **Audit Trail** | Event log is a complete history of everything that happened |

### Challenges

- **Eventual consistency:** System eventually reaches a consistent state, not immediately
- **Hard to debug:** Tracing a request across async events requires distributed tracing
- **Event ordering:** Ensuring events are processed in order (Kafka partitions solve this)
- **Schema evolution:** Changing event schemas without breaking consumers

### 💬 Interview Tips

- **Event Sourcing vs EDA:** EDA is a communication pattern. Event Sourcing is storing application state as a sequence of events (not current state). They're related but different.
- **CQRS** (Command Query Responsibility Segregation) pairs naturally with EDA — writes emit events, reads use materialized views built from events.

---

## 17. WebSockets

**Full-duplex, real-time communication over a persistent connection**

WebSocket is a protocol that provides a persistent, full-duplex communication channel over a single TCP connection. Unlike HTTP (request-response), WebSockets allow the server to push data to the client at any time.

> **HTTP:** Client asks, server answers. Client must ask again to get new data.  
> **WebSocket:** Connection stays open. Either side can send data at any time.

### How It Works

1. Client sends HTTP Upgrade request with `Connection: Upgrade` header
2. Server responds with `101 Switching Protocols`
3. Connection is now a persistent WebSocket — both sides can send frames freely
4. Connection closes with a close frame or TCP disconnect

### Use Cases

- Live chat applications (WhatsApp Web, Slack)
- Real-time collaborative editing (Google Docs)
- Live sports scores and stock tickers
- Multiplayer games
- Live notifications and alerts
- IoT device monitoring dashboards

### Scaling WebSockets

WebSockets are stateful — a client is connected to a specific server. This makes horizontal scaling harder.

**Problem:** User A on Server 1 wants to message User B on Server 2. They're not on the same server.

**Solution:** Pub/Sub via Redis. Server 1 publishes to Redis channel. Server 2 subscribes and forwards to User B. This is how Socket.io scales.

### 💬 Interview Tips

- **Long polling vs WebSockets:** Long polling waits for data. WebSockets are genuinely bidirectional. Use WebSockets for real-time; use long polling as fallback for clients behind restrictive firewalls.
- **SSE (Server-Sent Events)** is a lighter alternative for server-to-client only streaming (live feeds, notifications).

---

## 18. Database Indexing

**Data structures that accelerate query performance**

A database index is a data structure that allows the database to find rows quickly without scanning the entire table. Without an index, every query is a full table scan — O(n). With an index, lookups can be O(log n) or O(1).

> **Analogy:** The index at the back of a textbook. Without it, you read every page to find "photosynthesis." With it, you jump directly to page 243.

### Index Types

| Type | Description | Best For |
|------|-------------|----------|
| **B-Tree** | Balanced tree structure. Default index type. | Range queries, equality, ORDER BY |
| **Hash** | O(1) exact lookups. Useless for range queries. | Exact equality only |
| **Full-Text** | Tokenizes words for text search | Search engines, Elasticsearch |
| **Composite** | Index on multiple columns. Column order matters! | Multi-column queries |
| **Partial** | Index only rows matching a condition. Smaller, faster. | Filtered queries |
| **Covering** | Index includes all columns the query needs. Zero table access. | Read-heavy hot paths |

### The Write Cost

> ⚠️ **Indexes aren't free.** Every INSERT, UPDATE, DELETE must also update all indexes on that table. A table with 10 indexes is 10x slower to write to. Only index columns you actually query frequently.

**Guidelines:** Index foreign keys. Index columns in WHERE/JOIN/ORDER BY clauses. Use `EXPLAIN`/`EXPLAIN ANALYZE` to verify.

### Composite Index — Left Prefix Rule

Index on `(A, B, C)` helps queries filtering on:
- ✅ `A`
- ✅ `A, B`
- ✅ `A, B, C`
- ❌ `B` only
- ❌ `C` only

### 💬 Interview Tips

- **Always mention EXPLAIN** — identify slow queries with `EXPLAIN ANALYZE`, look for "Seq Scan" instead of "Index Scan," then add the appropriate index.
- **Cardinality matters:** Indexing a boolean column (2 unique values) is often worthless. High cardinality columns (user_id, email) benefit most from indexing.

---

## 19. Fault Tolerance

**System continues operating despite component failures**

Fault tolerance is the ability of a system to continue operating correctly even when one or more components fail. Instead of crashing, the system detects the failure and continues serving users — perhaps in a degraded but functional state.

### Techniques

| Technique | Description |
|-----------|-------------|
| **Redundancy** | Run multiple instances of everything. No single point of failure. |
| **Circuit Breaker** | If downstream service fails repeatedly, stop calling it and use a fallback. |
| **Retry with Backoff** | Transient failures can be retried. Exponential backoff prevents thundering herd. |
| **Timeouts** | Never wait forever. Set timeouts on all network calls. |
| **Bulkhead** | Isolate components — one failing component can't exhaust resources of others. |
| **Graceful Degradation** | If recommendations fail, show empty section. If search is down, show cached results. |

### Circuit Breaker Pattern

States:
1. **Closed** → Normal operation, requests pass through
2. **Open** → Failure threshold exceeded, requests fail fast with fallback
3. **Half-Open** → Test requests allowed to check if service recovered

> **Why it matters:** Without circuit breakers, one slow service holds connections open and exhausts your thread pool — bringing down your entire service even though **you** are healthy.

### Chaos Engineering

Netflix's approach: proactively inject failures in production (Chaos Monkey) to test fault tolerance. If your system can handle random server kills, you know it's truly fault tolerant.

### 💬 Interview Tips

- **Mention the circuit breaker pattern by name.** It shows you know production-grade resilience patterns, not just basic retries.
- **Idempotency for retries:** You can only safely retry if the operation is idempotent. POST /payment must be idempotent (use idempotency keys) to safely retry on failure.

---

## 20. Distributed Locking

**Coordinate exclusive access across distributed nodes**

In a distributed system, multiple servers may try to perform the same operation simultaneously. A distributed lock ensures only one node executes a critical section at a time — even across multiple servers.

> **Example:** Two app servers simultaneously try to send a user's daily digest email. Without a lock, the user gets two emails.

### Implementation Approaches

| Approach | Description |
|----------|-------------|
| **Redis (Redlock)** | `SET key value NX EX 30` — atomically set key only if it doesn't exist, with 30s expiry. Most popular. |
| **Database row lock** | `SELECT ... FOR UPDATE` acquires a DB-level row lock. Simple but adds DB load. |
| **ZooKeeper/etcd** | Distributed coordination services with built-in lock primitives. More complex but very reliable. |

### The Hard Problems

- **Lock expiry:** What if the lock holder crashes and never releases? Set a TTL — the lock auto-expires.
- **Fencing tokens:** A crashed process might "wake up" after its lock expired and continue writing. Use monotonically increasing tokens — reject writes with old tokens.
- **Redlock controversy:** Martin Kleppmann argued that Redlock is unsafe due to timing assumptions. For truly critical locks, use ZooKeeper or etcd with consensus protocols.

### When to Use

- Preventing duplicate processing of a task
- Leader election (who is the current primary?)
- Rate limiting with exact counts
- Inventory deduction in flash sales
- Scheduled job execution (only one instance should run)

### 💬 Interview Tips

- **Always mention TTL** on distributed locks to handle lock holder crashes.
- **Optimistic locking as an alternative:** Use a version number instead of a lock. Read version, write with version check. If version changed, retry. Less contention for read-heavy scenarios.

---

## 21. Auto Scaling

**Automatically adjust resources based on demand**

Auto scaling automatically adjusts the number of running instances based on current demand. When traffic surges, new instances spin up. When traffic drops, excess instances terminate.

> **Key benefit:** Handle 10x traffic spikes without pre-provisioning (and paying for) 10x capacity 24/7.

### Scaling Triggers

| Type | Description |
|------|-------------|
| **Target Tracking** | Keep CPU at 60%. Auto Scaling adds/removes instances to maintain that target. Simplest. |
| **Step Scaling** | CPU > 80%: add 2 instances. CPU > 95%: add 5 instances. Proportional response. |
| **Scheduled Scaling** | Add instances at 8am, remove at midnight. For predictable traffic patterns. |
| **Predictive Scaling** | ML-based forecasting. Scale proactively before traffic arrives. |

### Requirements for Auto Scaling

- **Stateless instances:** New instances must be identical. No local state.
- **Fast startup time:** If instances take 10 minutes to start, they're useless for sudden spikes. Use pre-baked AMIs/container images.
- **Health checks:** LB must detect when new instances are ready to serve traffic.
- **Cooldown periods:** Prevent thrashing — don't scale up, immediately scale down, then scale up again.

### Cold Start Problem

New instances need time to warm up: pull container image, start JVM, warm up caches.

**Solutions:**
- Use pre-warmed instance pools (minimum instances always running)
- Implement readiness probes — LB only routes traffic when instance is truly ready

### 💬 Interview Tips

- **Scale on the right metric.** CPU scaling is common but not always right. For I/O-bound workloads, scale on queue depth or request latency instead.
- **Scale the database too.** App tier auto-scales beautifully. The DB is often the bottleneck that doesn't scale with it. Address with read replicas, connection pooling (PgBouncer), and caching.
- **Mention Kubernetes HPA** (Horizontal Pod Autoscaler) for container workloads — scales pods based on CPU, memory, or custom metrics.

---

## Quick Reference Cheat Sheet

### When to use what

| Scenario | Solution |
|----------|----------|
| Too many requests hitting one server | Load Balancer |
| DB too slow on reads | Caching (Redis) + Read Replicas |
| DB table too large, queries slow | Sharding + Indexing |
| Service goes down, everything breaks | Fault Tolerance + Circuit Breaker |
| Need real-time updates to clients | WebSockets |
| Services too tightly coupled | Message Queue / Event-Driven Architecture |
| Traffic spikes are unpredictable | Auto Scaling |
| Same static content served globally | CDN |
| Too many microservices to manage | API Gateway |
| Write one, read everywhere instantly | Strong Consistency (CP system) |
| Scale reads massively | Replication + Caching |
| Prevent two servers doing the same job | Distributed Locking |

### The System Design Toolkit

```
Client Request
     │
     ▼
[CDN] ──────────────────── Static assets served at edge
     │
     ▼
[Load Balancer] ─────────── Distribute traffic
     │
     ▼
[API Gateway] ──────────── Auth, rate limiting, routing
     │
     ▼
[Microservices] ─────────── Independent services
     │           │
     ▼           ▼
[Cache]      [Message Queue] ── Async processing
  (Redis)       (Kafka)
     │
     ▼
[Database] ──────────────── Primary + Replicas + Shards
```

---

*Last updated: 2025 | Topics: 21 | Interview-ready*
