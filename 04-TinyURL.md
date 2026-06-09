# TinyURL System Design

## Table of Contents
1. [Requirements](#requirements)
2. [High-Level Architecture](#high-level-architecture)
3. [URL Encoding Strategies](#url-encoding-strategies)
4. [Read/Write Paths](#readwrite-paths)
5. [Database Design](#database-design)
6. [Caching Strategy](#caching-strategy)
7. [Advanced Features](#advanced-features)
8. [Tech Stack](#tech-stack)
9. [Scaling to Billions of Requests](#scaling-to-billions-of-requests)
10. [Key Trade-offs](#key-trade-offs)

---

## Requirements

### Functional
- Shorten a long URL to a short alias (e.g., `https://tinyurl.com/abc123`)
- Redirect short URL to original URL (301 redirect)
- Custom alias option (e.g., `https://tinyurl.com/my-custom-link`)
- Set expiry time for URLs
- Analytics: track click counts, referrers, geolocation
- Rate limiting per user
- Delete/disable short URLs

### Non-Functional
- **High availability** — 99.99% uptime
- **Low latency** — redirect in < 50ms
- **Scalability** — handle billions of URLs
- **Collision-free** — no duplicate short codes
- **Durability** — no data loss

### Capacity Estimation

| Metric | Estimate |
|--------|----------|
| New URLs/day | 100 million |
| Redirects/day | 10 billion |
| Write QPS | ~1,160 |
| Read QPS | ~116,000 |
| Read:Write ratio | 100:1 |
| Storage (5 years) | ~11 TB |
| Cache (80% of reads) | ~120 GB |

---

## High-Level Architecture

```mermaid
graph TB
    subgraph "Clients"
        A[User/Browser]
    end

    subgraph "Edge"
        LB[Load Balancer]
    end

    subgraph "Application Layer"
        API[API Gateway]
        WS[Web Service<br/>Create & Redirect]
    end

    subgraph "Core Services"
        US[URL Service<br/>- Generate short code<br/>- Validate URLs<br/>- Handle redirects]
        AS[Analytics Service<br/>- Track clicks<br/>- Record metadata]
        CS[Custom Alias Service]
    end

    subgraph "Data Stores"
        DB[(SQL/NoSQL DB<br/>URL Mappings)]
        CACHE[(Redis Cache<br/>Hot URLs)]
        KS[(Key-Generation Service<br/>Counter/Zookeeper)]
        ANALYTICS[(Analytics DB<br/>Time-series)]
    end

    A --> LB
    LB --> API
    API --> WS
    WS --> US
    WS --> AS
    WS --> CS

    US --> DB
    US --> CACHE
    US --> KS
    CS --> DB
    AS --> ANALYTICS
```

---

## URL Encoding Strategies

### Strategy 1: Base62 Encoding

```
Input:  Counter value (e.g., 123456789)
Base62: 0-9 + a-z + A-Z = 62 characters

123456789 in Base62 = "8M0kX"

Length of code:
  62^6 = ~56 billion possible URLs
  62^7 = ~3.5 trillion possible URLs

We use 7 characters → supports 3.5 trillion URLs
```

```mermaid
graph TD
    A[Increment counter<br/>in DB/Redis] --> B[Get numeric ID: 1256437]
    B --> C[Convert to Base62]
    C --> D[Short code: 1256437 → '2a3F']
    D --> E[Store mapping in DB<br/>short_code → long_url]
    E --> F[Return tinyurl.com/2a3F]
```

### Strategy 2: MD5 + Truncation

```
Original: https://en.wikipedia.org/wiki/System_design
MD5 Hash: 5c6b3a8f1e2d4c7b9a0f3e6d2c1b8a4f
Take first 7 chars: 5c6b3a8
Check for collision → if exists, append salt and re-hash

Pro: No centralized counter needed
Con: Collision handling required at scale
```

### Strategy 3: Distributed Key Generation

```mermaid
graph TB
    subgraph "Approach 1: ZooKeeper"
        ZK[ZooKeeper<br/>Sequence Generator]
        ZK -->|Range: 1-1000| APP1[App Server 1]
        ZK -->|Range: 1001-2000| APP2[App Server 2]
        ZK -->|Range: 2001-3000| APP3[App Server 3]
        
        APP1 -->|Generate codes<br/>locally from range| APP1
        APP2 -->|Generate codes<br/>locally from range| APP2
        APP3 -->|Generate codes<br/>locally from range| APP3
    end

    subgraph "Approach 2: Snowflake-like ID"
        SNOW[ID Generator]
        SNOW -->|timestamp + server_id + sequence| ID[Unique 64-bit ID]
        ID -->|Base62 encode| CODE[Short Code]
    end

    subgraph "Approach 3: Pre-generated Pool"
        POOL[(Pool of<br/>pre-generated<br/>short codes)]
        APP1 -->|Request batch| POOL
        APP2 -->|Request batch| POOL
        APP3 -->|Request batch| POOL
    end
```

---

## Read/Write Paths

### Write Path (Creating a Short URL)

```mermaid
sequenceDiagram
    participant C as Client
    participant US as URL Service
    participant KS as Key Service
    participant DB as Database
    participant CA as Cache

    C->>US: POST /shorten<br/>{ url: "https://very.long.url/..." }
    
    US->>US: Validate URL format
    
    alt Custom alias provided
        US->>DB: Check if alias exists
        DB->>US: Not found
        US->>DB: Store mapping
        US->>C: Return tinyurl.com/my-custom
    else Auto-generate
        US->>KS: Request unique ID
        KS->>US: Return 12345678
        US->>US: Base62(12345678) = "abcDef"
        US->>DB: Store (abcDef → long_url, created_at, expiry)
        US->>CA: Cache (abcDef → long_url)
        US->>C: Return tinyurl.com/abcDef
    end
```

### Read Path (Redirect)

```mermaid
sequenceDiagram
    participant B as Browser
    participant DNS as DNS
    parenticipant LB as Load Balancer
    participant US as URL Service
    participant CA as Redis Cache
    participant DB as Database
    participant AS as Analytics Service
    participant AD as Analytics DB

    B->>DNS: Resolve tinyurl.com
    DNS->>B: Return IP
    B->>LB: GET /abcDef
    
    LB->>US: Forward request
    US->>CA: Get(abcDef)
    
    alt Cache hit
        CA->>US: Return long_url
    else Cache miss
        US->>DB: SELECT long_url WHERE short_code='abcDef'
        DB->>US: Return long_url
        US->>CA: Set(abcDef, long_url, TTL=24h)
    end
    
    US->>AS: Log click async
    AS->>AD: Record (short_code, timestamp,<br/>user_agent, referrer, ip)
    
    US->>B: 301 Redirect → long_url
    
    Note over US: 301 = permanent redirect<br/>Browser caches it → fewer requests
```

---

## Database Design

### Schema

```mermaid
erDiagram
    ShortURL ||--o{ ClickAnalytics : "has"
    ShortURL ||--o{ CustomAlias : "optionally"
    ShortURL ||--|| User : "owned by"
    
    ShortURL {
        string short_code PK
        text long_url
        timestamp created_at
        timestamp expiry_at
        uuid user_id FK
        int click_count
        boolean is_active
    }

    CustomAlias {
        string alias PK
        string short_code FK
    }

    User {
        uuid user_id PK
        string email
        timestamp created_at
        int rate_limit_tier
    }

    ClickAnalytics {
        bigint id PK
        string short_code FK
        timestamp clicked_at
        string referrer
        string user_agent
        string country
        string city
        string ip_address
        string device_type
    }
```

### Data Store Options

| Approach | Tech | Pros | Cons |
|----------|------|------|------|
| **Relational** | PostgreSQL / MySQL | ACID, joins for analytics | Vertical scaling limit |
| **NoSQL** | DynamoDB / Cassandra | Scale horizontally | Weaker consistency |
| **Hybrid** | DB for mapping, Redis for cache | Best of both | Operational complexity |

### Indexing Strategy

```
Primary Index: short_code (HASH or B-TREE)
Secondary: user_id (for user's URLs)
Secondary: created_at (for expiry cleanup)

Partitioning:
- By short_code hash → even distribution
- Hot partition problem: some URLs get more traffic
```

---

## Caching Strategy

```mermaid
graph TD
    subgraph "Multi-Layer Cache"
        A[Browser Cache<br/>301 redirect] -->|Cache for<br/>browser lifetime| B[CDN Edge<br/>Cache-Control]
        B -->|Miss| C[Redis Cluster<br/>Hot URLs]
        C -->|Miss| D[Database]
    end

    subgraph "Cache Policy"
        E[LRU Eviction<br/>Most recently used]
        F[TTL: 24 hours<br/>Popular URLs refreshed]
        G[Preload: Top 1% URLs<br/>always in cache]
    end

    C --> E
    C --> F
    C --> G
```

### Cache Size Calculation

```
Read QPS: 116,000
80% cache hit → 92,800 served from cache
Remaining 23,200 go to DB

To keep 1 day of popular URLs:
116,000 req/sec × 86400 sec = ~10B requests/day
If we cache top 100M URLs:
100M × 500 bytes (key + value) = ~50 GB

With replication factor 3:
50 GB × 3 = 150 GB Redis cluster
```

---

## Analytics System

```mermaid
graph TB
    subgraph "Click Event Capture"
        A[Redirect Request] --> B[Analytics Queue<br/>Kafka / Lambda]
    end

    subgraph "Async Processing"
        B --> C[Stream Processor<br/>- Parse IP geo<br/>- Parse user-agent<br/>- Batch writes]
        C --> D[(Analytics DB<br/>Time-series / ClickHouse)]
    end

    subgraph "Query & Visualization"
        D --> E[API: GET /analytics/{code}]
        E --> F[Aggregate Results<br/>- Total clicks<br/>- Clicks per day<br/>- Top countries<br/>- Top referrers<br/>- Device breakdown]
    end

    subgraph "Real-time Dashboard"
        D --> G[Stream to<br/>WebSocket]
        G --> H[Live counter<br/>on dashboard]
    end
```

---

## Key APIs

### Create Short URL
```
POST /api/v1/urls
Request:  { "url": "https://very.long.url/...", "custom_alias": "my-link" }
Response: { "short_url": "https://tinyurl.com/my-link", "expiry": "2025-12-31" }
```

### Redirect
```
GET /{short_code}
Response: 301 → Long URL (Location header)
```

### Analytics
```
GET /api/v1/urls/{short_code}/analytics
Response: {
  "total_clicks": 1042,
  "last_24h": 156,
  "top_countries": [
    {"country": "US", "clicks": 450},
    {"country": "IN", "clicks": 230}
  ],
  "top_referrers": [
    {"referrer": "twitter.com", "clicks": 300},
    {"referrer": "direct", "clicks": 500}
  ]
}
```

### Delete
```
DELETE /api/v1/urls/{short_code}
Response: 204 No Content
```

---

## Rate Limiting

```mermaid
graph LR
    subgraph "Per User Rate Limit"
        A[Request] --> B{Token Bucket<br/>Algorithm}
        B -->|Tokens available| C[Allow]
        B -->|No tokens| D[429 Too Many<br/>Requests]
    end

    subgraph "Per IP Rate Limit"
        E[Request] --> F{Sliding Window<br/>Counter}
        F -->|Under limit| G[Allow]
        F -->|Over limit| H[429]
    end

    subgraph "Backend"
        I[Redis stores<br/>token bucket state]
        I --> J[TTL auto-expiry<br/>reset window]
    end
```

### Rate Limit Tiers

| Tier | Create Limit | Analytics Limit |
|------|-------------|-----------------|
| Free | 100/hour | 1000/day |
| Pro  | 10,000/hour | Unlimited |
| Enterprise | Unlimited | Unlimited |

---

## Data Deletion & Expiry

```mermaid
graph TD
    A[URL Expiry Checker<br/>Scheduled Job] --> B[Crawl DB for<br/>expired URLs]
    B --> C[Mark as inactive<br/>in DB]
    C --> D[Invalidate cache<br/>entries]
    D --> E[Aggregate analytics<br/>for archival]
    E --> F[(Archive to<br/>Cold Storage)]
    F --> G[Delete from<br/>primary DB]
    G --> H[Reclaim short code?<br/>Optional]
```

---

---

## Tech Stack

TinyURL is a relatively simple application compared to Netflix or Google Maps, but at Bitly's scale (~10B redirects/month), the tech choices matter.

### Backend

| Technology | Usage | Why |
|-----------|-------|-----|
| **Go** | Core URL service, redirect handler | Blazing fast, low GC latency for redirect path |
| **Python (Django / Flask)** | Admin dashboards, analytics | Rapid development, rich data ecosystem |
| **Java (Spring Boot)** | Rate limiting, user management | Battle-tested for auth workflows |
| **Node.js (Express)** | API gateway layer | Non-blocking I/O for high concurrency |

### Data & Storage

| Technology | Usage | Why |
|-----------|-------|-----|
| **PostgreSQL** | Primary URL mappings store | ACID compliance, JSON support for flexible metadata |
| **Redis** | Hot URL cache, rate limiter state | Sub-millisecond reads; token buckets for rate limiting |
| **DynamoDB / Cassandra** | Analytics click stream | High write throughput for click events |
| **ClickHouse** | Analytics query engine | Columnar storage, sub-second aggregations |
| **Kafka** | Click event ingestion | Buffers analytics writes, enables replay |
| **ZooKeeper** | Distributed key generation coordination | Reliable sequence counter across servers |

### Caching & CDN

| Technology | Usage | Why |
|-----------|-------|-----|
| **Redis Cluster** | Hot URL cache (LRU, TTL-based) | Sub-millisecond lookups for 100M+ hot URLs |
| **Memcached** | Secondary cache for warm URLs | Simpler, lighter than Redis for read-only data |
| **Cloud CDN (Cloudflare / Fastly)** | Edge caching of redirects | Cache 301/302 responses globally |
| **Local L1 Cache (Go map)** | In-process URL cache for redirect servers | Nanosecond lookup; reduces Redis calls |

### Analytics Pipeline

| Technology | Usage | Why |
|-----------|-------|-----|
| **Kafka** | Click event ingestion buffer | Decouples redirect path from analytics write path |
| **Apache Flink / Kafka Streams** | Real-time click aggregation | Enrich clicks with geo IP, user-agent parsing |
| **ClickHouse** | Analytics data warehouse | Columnar storage, 10-100x faster than Postgres for aggregations |
| **Redis (Sorted Sets)** | Real-time leaderboards | Top URLs, top referrers, top countries — low-latency |
| **d3.js / Chart.js** | Analytics dashboards | Client-side data visualization |

### Infrastructure & DevOps

| Technology | Usage | Why |
|-----------|-------|-----|
| **AWS (EC2, ElastiCache, RDS)** | Primary cloud provider | Managed services reduce ops burden |
| **Docker + Kubernetes** | Container orchestration | Auto-scaling, rolling deployments |
| **Terraform** | Infrastructure as Code | Reproducible infrastructure |
| **Prometheus + Grafana** | Monitoring & alerting | Open-source, metrics for redirect latency |
| **HAProxy / Nginx** | Load balancing & reverse proxy | Layer 7 routing, SSL termination |

### Key Engineering Choices

| Choice | Why |
|--------|-----|
| **301 vs 302 redirect** | 301 for permanent URLs (browser caches, fewer requests); 302 for temporary campaigns |
| **Go for redirect path** | Redirects are the hottest path (116K QPS); Go handles it with microsecond latency |
| **Async analytics** | Redirect must be fast (< 50ms); analytics logged in background via Kafka |
| **Pre-generated key pool** | Remove key generation latency from write path |

---

## Scaling to Billions of Requests

TinyURL/Bitly handles **~10B redirects/month** (~3,800 req/sec sustained, spikes higher). Here's how they achieve this at low cost:

### 1. Read-Heavy Architecture — Optimize the 99%

```mermaid
graph LR
    subgraph "Traffic Distribution"
        A[100M writes/day<br/>~1,160 QPS] -->|1% of traffic| B[Write Path]
        C[10B reads/day<br/>~116,000 QPS] -->|99% of traffic| D[Read Path]
    end

    subgraph "Write Path"
        B --> B1[Generate unique ID]
        B1 --> B2[Store in DB]
        B2 --> B3[Cache in Redis]
        B3 --> B4[Return short URL]
    end

    subgraph "Read Path"
        D --> D1[Check L1 Cache<br/>In-process Go map]
        D1 -->|Miss| D2[Check L2 Cache<br/>Redis Cluster]
        D2 -->|Miss| D3[Check DB]
        D3 --> D4[Populate cache<br/>+ async analytics]
        D4 --> D5[301 Redirect]
    end

    Note[99% of traffic is reads<br/>Optimized for sub-10ms redirect]
```

- **99% of requests are redirects (reads)** — single DB lookup or cache hit
- In-process Go map as L1 cache: **nanosecond latency**
- Redis as L2 cache: **microsecond latency**
- DB hit: only **~0.1% of requests** hit the database

### 2. Multi-Layer Cascade Cache

```mermaid
graph TD
    subgraph "Layer 0: Browser"
        L0[Browser Cache<br/>301 redirect cached forever<br/>Hit rate: ~30-50%<br/>Key: short URL in browser history]
    end

    subgraph "Layer 1: CDN Edge"
        L1[CDN Edge Cache<br/>Cache-Control: public, max-age=31536000<br/>Hit rate: ~60% of uncached<br/>Key: short URL on CDN POP]
    end

    subgraph "Layer 2: L1 App Cache"
        L2[In-process Go map<br/>LRU: 10M entries<br/>Hit rate: ~90% of remaining<br/>Key: short_code → long_url]
    end

    subgraph "Layer 3: Redis Cluster"
        L3[Redis Cluster<br/>20 nodes, 100GB total<br/>TTL: 24h for recent, 7d for popular<br/>Hit rate: ~99% of remaining]
    end

    subgraph "Layer 4: Database"
        L4[PostgreSQL / DynamoDB<br/>Primary store<br/>Reads: 0.1% of total traffic]
    end

    L0 -->|miss| L1
    L1 -->|miss| L2
    L2 -->|miss| L3
    L3 -->|miss| L4

    Note[Effective hit rate: >99.9% offload<br/>Only 0.01% of requests hit DB]
```

- **301 redirects are cached by browsers** — repeat clicks don't even reach the server
- **CDN caching** — if many users share a link, CDN serves cached redirect
- **In-process cache** — Go's `sync.Map` or LRU library for hot URLs
- **Result**: Only ~1 in 10,000 requests hits the database

### 3. Eventual Consistency — Sacrifice Nothing

```mermaid
sequenceDiagram
    participant B as Browser
    participant CDN as CDN
    participant LB as Load Balancer
    participant S as URL Service
    participant CA as Cache
    participant DB as Database
    participant K as Kafka
    participant AS as Analytics Service
    
    B->>CDN: GET /abcDef
    alt CDN has cached 301
        CDN->>B: 301 → long_url (5ms)
        Note over CDN: No backend hit at all
    else
        CDN->>LB: Forward to origin
        LB->>S: GET /abcDef
        S->>CA: Get(abcDef)
        
        alt Cache hit
            CA->>S: long_url (1ms)
        else Cache miss
            S->>DB: SELECT long_url (10ms)
            DB->>S: long_url
            S->>CA: Set(abcDef, long_url)
        end
        
        S->>K: Publish click event (async)
        Note over S: Redirect happens immediately<br/>Analytics is fire-and-forget
        
        S->>B: 301 Redirect (50ms total)
    end
    
    B->>B: Follow redirect to long_url
    
    Note over K: Analytics pipeline processes async:
    K->>AS: Consume click events
    AS->>AS: Geo-IP lookup
    AS->>AS: Parse user-agent
    AS->>AS: Batch write to ClickHouse
```

- **Redirect is synchronous and fast** — just cache/DB lookup + HTTP response
- **Analytics is fully async** — published to Kafka and processed later
- **No analytics writes on the redirect path** means redirect latency is consistent regardless of load

### 4. Distributed Key Generation — No Single Point of Failure

```mermaid
graph TB
    subgraph "Key Generation Strategies"
        subgraph "A: ZooKeeper Ranges"
            ZK[ZooKeeper<br/>Counter = 10,000]
            ZK -->|Range: 10K-15K| S1[Server 1]
            ZK -->|Range: 15K-20K| S2[Server 2]
            ZK -->|Range: 20K-25K| S3[Server 3]
            
            S1 -->|Base62 encode| K1[Code: abcDef]
            S2 -->|Base62 encode| K2[Code: ghiJkl]
            S3 -->|Base62 encode| K3[Code: mnoPqr]
        end

        subgraph "B: Pre-generated Pool"
            POOL[(Pre-gen Key Pool<br/>100K codes pre-generated)]
            S4[App Server] -->|Request batch| POOL
            S5[App Server] -->|Request batch| POOL
            POOL -->|Refill| POOL
        end

        subgraph "C: Snowflake ID"
            SNOW[Snowflake<br/>timestamp + server_id + seq]
            SNOW -->|64-bit ID| BS[Base62 encode]
            BS --> K4[7-char code]
        end
    end
```

- **ZooKeeper approach** — servers claim a range of IDs, generate codes locally, and request new range when exhausted
- **Pre-generated pool** — key pool filled in advance, servers pull from pool (removes key generation from critical path)
- **Snowflake ID** — fully decentralized, no coordination needed
- Any approach ensures: **no DB write contention, no duplicate codes, sub-ms code generation**

### 5. Auto-scaling — Pay for What You Use

```mermaid
graph TD
    subgraph "Metrics-Based Auto-Scaling"
        M1[CPU > 70%]
        M2[Redis cache miss rate > 5%]
        M3[Redirect latency > 100ms p99]
        M4[Request queue depth > 1000]
    end

    subgraph "Scale Up"
        M1 --> A[AWS Auto Scaling]
        M2 --> A
        M3 --> A
        M4 --> A
        A --> B[Add redirect server<br/>instance]
        B --> C[Load balancer detects<br/>new instance]
        C --> D[Routes traffic to<br/>new instance]
    end

    subgraph "Scale Down"
        E[CPU < 20% for 10 min]
        F[Latency < 10ms p99]
        E --> G[Remove instance<br/>drain connections]
        F --> G
    end

    subgraph "Kubernetes-based"
        K8s[HPA - Horizontal Pod Autoscaler]
        K8s --> K1[Scale replicas based on<br/>CPU/memory/custom metrics]
    end
```

- Stateless redirect servers → **add/remove instances freely**
- Traffic spikes predictable around events (e.g., Super Bowl, elections)
- **Kubernetes HPA** automatically scales based on CPU and custom metrics

### 6. Graceful Degradation

| Failure Scenario | Degradation Strategy |
|-----------------|---------------------|
| **PostgreSQL primary down** | Reads from replicas; writes queued in app; failover initiated |
| **Redis cluster down** | Fall through to DB reads (slower but still works) |
| **Kafka unavailable** | Analytics events buffered in-memory, retry on reconnect |
| **Analytics DB down** | Drop analytics events (redirect works, just no tracking) |
| **Key generation service down** | Use reserved backup range or fall back to hash-based keys |
| **One AZ fails** | Multi-AZ deployment; load balancer routes to healthy AZs |

### Numbers at Scale

| Metric | TinyURL (Est.) | Bitly (Real) |
|--------|---------------|--------------|
| Redirects per month | ~10B | ~10B+ |
| Redirects per second (peak) | ~10,000 | ~12,000 |
| New URLs per day | ~100M | ~50M+ |
| Cache hit rate (all layers) | >99.9% | ~99.9% |
| Redirect latency (p50) | < 5ms | < 10ms |
| Redirect latency (p99) | < 50ms | < 100ms |
| Redis cache size | ~100 GB | ~200 GB |
| Database size (5 years) | ~11 TB | ~20 TB+ |
| Active short URLs | ~10B | ~20B+ |
| Server count (redirect) | ~20-50 | ~50-100 |

> **Bottom line:** TinyURL's scale hinges on three things: **aggressive caching** (301 at browser + CDN + in-process + Redis → 99.9%+ offload), **async analytics** (redirect never waits for tracking), and **stateless design** (instant auto-scaling). The redirect path is kept to a single cache lookup — no writes, no complex logic, no database queries for 99.9% of requests.

---

## Key Trade-offs

| Decision | Trade-off |
|----------|-----------|
| **301 vs 302 redirect** | 301 → cached by browser (fewer requests), 302 → can update destination later |
| **Base62 vs MD5** | Base62: sequential, predictable; MD5: distributed, collision risk |
| **ZooKeeper ranges vs Redis counter** | Complexity vs single point of failure |
| **Async analytics vs inline** | Latency vs eventual consistency in analytics |
| **Custom alias vs auto-generate** | Collision/hijack risk vs user flexibility |
| **Expiry cleanup vs lazy deletion** | Batch cost vs on-read check complexity |

---

## Interesting Facts

- TinyURL was one of the earliest URL shorteners (launched ~2002)
- URL shorteners became critical for Twitter's 140-character limit
- Bitly processes **~10B redirects/month**
- Short codes with offensive words are typically blocked
- Some URL shorteners offer **custom domains** (e.g., `yourbrand.link`)
- QR codes often use short URLs to reduce density

---

## References
- [TinyURL.com](https://tinyurl.com)
- [Bitly Engineering](https://engineering.bitly.com/)
