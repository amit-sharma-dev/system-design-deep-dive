# Netflix System Design

## Table of Contents
1. [Requirements](#requirements)
2. [High-Level Architecture](#high-level-architecture)
3. [Deep Dive Components](#deep-dive-components)
4. [Video Upload Flow](#video-upload-flow)
5. [Video Streaming Flow](#video-streaming-flow)
6. [Content Delivery Network (CDN)](#content-delivery-network-cdn)
7. [Database Design](#database-design)
8. [Recommendation System](#recommendation-system)
9. [Tech Stack](#tech-stack)
10. [Scaling to Billions of Requests](#scaling-to-billions-of-requests)
11. [Key Trade-offs](#key-trade-offs)

---

## Requirements

### Functional
- Upload and encode videos
- Stream videos with adaptive bitrate
- User profile & authentication
- Search videos
- Recommendation engine
- Watch history & resume playback
- Ratings & reviews

### Non-Functional
- High availability (99.99% uptime)
- Low latency streaming (< 2s startup)
- Scalable to billions of users
- Durable storage (no data loss)
- Adaptive streaming across devices

---

## High-Level Architecture

```mermaid
graph TB
    subgraph Clients
        A[Web Browser]
        B[Mobile App]
        C[Smart TV]
    end

    CDN[Content Delivery Network]

    subgraph "Netflix Backend"
        LB[Load Balancer]
        API[API Gateway]
        
        subgraph "Microservices"
            US[User Service]
            VS[Video Service]
            RS[Recommendation Service]
            SS[Search Service]
            PS[Payment Service]
        end
        
        subgraph "Data Stores"
            DB[(User DB<br/>PostgreSQL)]
            CS[(Cassandra<br/>Viewing History)]
            ES[(Elasticsearch<br/>Search Index)]
            MS[(MySQL<br/>Metadata)]
        end
        
        subgraph "Storage"
            OS[Object Store<br/>S3/Blob]
            TE[Transcoding<br/>Engine]
        end
    end

    A --> CDN
    B --> CDN
    C --> CDN
    CDN --> LB
    LB --> API
    API --> US
    API --> VS
    API --> RS
    API --> SS
    API --> PS
    
    US --> DB
    VS --> CS
    VS --> OS
    VS --> TE
    RS --> CS
    SS --> ES
    TE --> OS
```

---

## Deep Dive Components

### 1. Client-Side: Adaptive Bitrate Streaming (ABR)

```mermaid
graph LR
    A[Client Requests<br/>Video] --> B[Manifest File<br/>.mpd / .m3u8]
    B --> C{Check Network<br/>Bandwidth}
    C -->|High BW| D[1080p]
    C -->|Medium BW| E[720p]
    C -->|Low BW| F[480p]
    C -->|Very Low BW| G[360p]
    
    D --> H[Playback]
    E --> H
    F --> H
    G --> H
    
    H --> I{Monitor BW<br/>Continuously}
    I --> C
```

- Client downloads a manifest file listing available qualities
- Video is split into **chunks** (~2-10 seconds each)
- Player switches quality dynamically based on bandwidth

### 2. Video Upload & Transcoding Pipeline

```mermaid
flowchart TD
    A[Upload Video] --> B[Generate Unique ID]
    B --> C[Object Store<br/>Raw Video]
    C --> D{Transcoding<br/>Queue}
    D --> E[Worker: Transcode to<br/>360p/480p/720p/1080p/4K]
    D --> F[Worker: Generate<br/>Thumbnails]
    D --> G[Worker: Generate<br/>Subtitles]
    E --> H[Store Encoded<br/>Chunks in Object Store]
    F --> I[Store Thumbnails]
    G --> J[Store Subtitles]
    H --> K[Update Metadata DB<br/>Mark processing=complete]
    I --> K
    J --> K
    K --> L[CDN Pre-fetch<br/>Popular regions]
```

### 3. Content Delivery Network (CDN) Strategy

Netflix operates its own CDN called **Open Connect**.

```mermaid
graph TB
    subgraph "Netflix Open Connect CDN"
        OC1[OC Appliance<br/>ISP A - US East]
        OC2[OC Appliance<br/>ISP B - US West]
        OC3[OC Appliance<br/>ISP C - Europe]
        OC4[OC Appliance<br/>ISP D - Asia]
    end

    subgraph "Origin Infrastructure"
        OS[(Object Store)]
        RM[Regional<br/>Manager]
    end

    subgraph "Clients"
        C1[User - NYC]
        C2[User - LA]
        C3[User - London]
        C4[User - Tokyo]
    end

    OS -->|Pre-populate| OC1
    OS -->|Pre-populate| OC2
    OS -->|Pre-populate| OC3
    OS -->|Pre-populate| OC4

    RM -->|DNS Resolution<br/>Nearest OC| C1
    RM -->|DNS Resolution<br/>Nearest OC| C2
    RM -->|DNS Resolution<br/>Nearest OC| C3
    RM -->|DNS Resolution<br/>Nearest OC| C4

    C1 -->|Stream| OC1
    C2 -->|Stream| OC2
    C3 -->|Stream| OC3
    C4 -->|Stream| OC4
```

- **Open Connect Appliances** deployed inside ISP networks
- DNS routes users to nearest OC appliance
- Content pre-populated during off-peak hours
- Reduces ISP backbone traffic & improves latency

---

## Database Design

### Entity Relationships

```mermaid
erDiagram
    User ||--o{ Profile : has
    User ||--o{ WatchHistory : has
    User ||--o{ Rating : gives
    Profile ||--o{ WatchHistory : has
    
    Video ||--o{ VideoMetadata : has
    Video ||--o{ VideoChunk : has
    Video ||--o{ Rating : receives
    Video ||--o{ Genre : belongs_to
    
    Genre ||--o{ Video : contains
    
    Video ||--o{ Subtitle : has
    Video ||--o{ Thumbnail : has
    
    VideoQuality ||--o{ VideoChunk : defines

    User {
        uuid user_id PK
        string email
        string password_hash
        timestamp created_at
        string plan_type
    }

    Profile {
        uuid profile_id PK
        uuid user_id FK
        string name
        enum maturity_level
    }

    Video {
        uuid video_id PK
        string title
        string description
        int duration_seconds
        date release_year
        float avg_rating
    }

    VideoMetadata {
        uuid metadata_id PK
        uuid video_id FK
        string director
        string cast
        string synopsis
    }

    VideoChunk {
        uuid chunk_id PK
        uuid video_id FK
        uuid quality_id FK
        int sequence_number
        string storage_url
        int byte_size
    }

    WatchHistory {
        uuid history_id PK
        uuid profile_id FK
        uuid video_id FK
        int last_position_seconds
        timestamp watched_at
        boolean completed
    }

    Rating {
        uuid rating_id PK
        uuid user_id FK
        uuid video_id FK
        int score
        timestamp created_at
    }
```

### Key Data Stores

| Store | Data | Why |
|-------|------|-----|
| **PostgreSQL** | User accounts, profiles, payments | ACID compliance needed |
| **Cassandra** | Watch history, viewing activity | High write throughput, time-series |
| **Elasticsearch** | Search index for videos | Full-text search, fuzzy matching |
| **MySQL** | Video metadata | Well-structured, relational |
| **S3/Object Store** | Raw & encoded videos | Cheap, durable blob storage |
| **Redis** | Session cache, real-time views | In-memory, low latency |

---

## Recommendation System

```mermaid
graph TD
    subgraph "Data Collection"
        A[Watch History] --> D[Feature Store]
        B[Ratings] --> D
        C[Search Queries] --> D
    end

    subgraph "Recommendation Engine"
        D --> E[Collaborative Filtering]
        D --> F[Content-Based Filtering]
        D --> G[Deep Learning Model]
        
        E --> H[Merge & Rank]
        F --> H
        G --> H
    end

    subgraph "Output"
        H --> I[Top N Recommendations]
        I --> J[Personalized Homepage<br/>Rows: Trending, Continue Watching,<br/>Because You Watched X...]
    end

    subgraph "A/B Testing"
        J --> K[Track Impressions<br/>& Click-through]
        K --> L[Train & Deploy<br/>New Model Variants]
        L --> D
    end
```

### Recommendation Algorithms Used
1. **Collaborative Filtering** — "Users who watched X also watched Y"
2. **Content-Based Filtering** — Similar genres, actors, directors
3. **Deep Neural Networks** — Factorization machines, attention models
4. **Contextual Bandits** — Explore-exploit for new content

---

## Key APIs

### Video Streaming
```
GET /v1/videos/{video_id}/manifest
→ Returns .mpd manifest with available qualities & chunk URLs

GET /v1/videos/{video_id}/chunks/{quality}/{sequence}
→ Returns video chunk data (served via CDN)
```

### User Management
```
POST /v1/auth/login          → Authenticate user
GET  /v1/users/{id}/history → Fetch watch history
POST /v1/users/{id}/history → Update watch position
```

### Search
```
GET /v1/search?q={query}&genre={genre}&year={year}
→ Returns matching videos with relevance scores
```

---

## Video Upload Flow (Detailed)

```mermaid
sequenceDiagram
    participant U as User
    participant API as API Gateway
    participant US as Upload Service
    participant OS as Object Store
    participant Q as Queue (SQS/Kafka)
    participant TE as Transcode Worker
    participant DB as Metadata DB
    participant CDN as Open Connect

    U->>API: POST /upload (video file)
    API->>US: Forward upload
    US->>OS: Store raw video
    US->>DB: Create video record (processing)
    US->>U: Return video_id (202 Accepted)
    
    US->>Q: Publish transcode job
    
    TE->>Q: Poll for new jobs
    TE->>OS: Download raw video
    TE->>TE: Transcode to 360p/480p/720p/1080p/4K
    TE->>OS: Upload encoded chunks
    TE->>DB: Update status (completed)
    TE->>CDN: Notify pre-population
    TE->>Q: Job complete
    
    U->>API: GET /videos/{id}/status
    API->>DB: Check status
    DB->>API: Status=completed
    API->>U: Video ready
```

---

## Streaming Flow (Detailed)

```mermaid
sequenceDiagram
    participant C as Client
    participant DNS as DNS
    participant RM as Regional Manager
    participant OC as Open Connect Appliance
    participant API as API Gateway
    
    C->>DNS: Resolve video.netflix.com
    DNS->>RM: Route to Regional Manager
    RM->>DNS: Return closest OC IP
    DNS->>C: OC IP address
    
    C->>OC: GET /manifest/{video_id}.mpd
    OC->>API: Validate token
    API->>OC: Token valid
    
    OC->>C: Return manifest file
    Note over C: Parse manifest - available qualities & chunk URLs
    
    C->>OC: GET chunk-001-720p.ts
    OC->>C: Chunk data
    
    C->>C: Decode & play chunk
    C->>C: Measure bandwidth
    alt Bandwidth high
        C->>OC: GET chunk-002-1080p.ts
    else Bandwidth low
        C->>OC: GET chunk-002-480p.ts
    end
    OC->>C: Next chunk
    
    Note over C: Player continues requesting<br/>chunks & adapting quality
```

---

## Cache Strategy

| Cache Layer | What | Why |
|------------|------|-----|
| **Browser Cache** | Manifest files, thumbnails | Reduce network calls |
| **CDN Edge** | Video chunks | Serve from nearest location |
| **Redis** | Session data, user profiles | Fast read for auth |
| **Regional Manager** | CDN routing info | Quick DNS resolution |

---

## Tech Stack

Netflix runs a polyglot architecture. Here's the full breakdown of what powers each layer:

### Backend Services

| Technology | Usage | Why |
|-----------|-------|-----|
| **Java (Spring Boot)** | Core backend microservices | Mature ecosystem, well-understood by Netflix's large engineering org |
| **Node.js (Express)** | Lightweight API gateways, BFF (Backend For Frontend) | Non-blocking I/O, fast prototyping |
| **Python** | Recommendation ML models, data science | Rich ML ecosystem (PyTorch, TensorFlow, Scikit-learn) |
| **Go** | Performance-critical services, networking layer | High throughput, low GC overhead |
| **GraphQL (Apollo)** | BFF layer — aggregates multiple microservices | Client specifies exact data needed, reduces over-fetching |

### Data & Storage

| Technology | Usage | Why |
|-----------|-------|-----|
| **Cassandra** | Viewing history, user activity | High write throughput, linear scalability, no single point of failure |
| **MySQL** | Video metadata, billing | Strong consistency, well-known relational model |
| **PostgreSQL** | User accounts, payment records | ACID compliance, JSON support for flexible schemas |
| **Elasticsearch** | Full-text search over titles & descriptions | Distributed search, fuzzy matching, ranking |
| **Apache Spark** | Batch processing for recommendations, analytics | In-memory processing at scale |
| **Flink / Kafka Streams** | Real-time streaming analytics | Process events with sub-second latency |
| **S3-compatible Object Store** | Raw and encoded video storage | Infinite scale, cheap per-GB, durable |

### Streaming & Encoding

| Technology | Usage | Why |
|-----------|-------|-----|
| **FFmpeg** | Video transcoding | Industry-standard, customizable codec pipelines |
| **VP9 / AV1** | Video codecs for encoding | Better compression ratio (40-50% savings over H.264) |
| **DASH (MPEG-DASH)** | Adaptive streaming protocol | Industry standard for ABR, supports multiple codecs |
| **HLS (Apple HLS)** | Adaptive streaming for iOS/Safari | Required for Apple ecosystem compatibility |
| **Microsoft Smooth Streaming** | Legacy adaptive streaming | Historical support for Silverlight (phased out) |

### Messaging & Orchestration

| Technology | Usage | Why |
|-----------|-------|-----|
| **Apache Kafka** | Event bus for all async communication | Durable, replayable, high-throughput message broker |
| **Apache ZooKeeper** | Service discovery, distributed coordination | Reliable leader election, cluster state management |
| **Eureka** | Service registry (Netflix OSS) | Java-native, integrates with Spring Boot |
| **Ribbon** | Client-side load balancing (Netflix OSS) | Reduces latency, avoids reverse proxy bottleneck |
| **Hystrix** | Circuit breaker (Netflix OSS) | Prevents cascading failures, graceful degradation |
| **Zuul** | API Gateway / Edge Proxy (Netflix OSS) | Routing, rate limiting, auth at edge |
| **Conductor** | Workflow orchestration (Netflix OSS) | Manages multi-step video processing pipelines |

### Infrastructure & DevOps

| Technology | Usage | Why |
|-----------|-------|-----|
| **AWS (EC2, S3, DynamoDB, etc.)** | Primary cloud provider | Global regions, elastic compute, managed services |
| **Spinnaker** | Continuous delivery platform (Netflix OSS) | Multi-cloud deployments, canary analysis |
| **Chaos Monkey / Simian Army** | Resilience testing (Netflix OSS) | Proactively finds failure modes in production |
| **Atlas** | Time-series monitoring (Netflix OSS) | 1-minute resolution metrics across all services |
| **Vector** | On-host monitoring agent (Netflix OSS) | Collects system & application metrics |
| **Docker + Titus** | Container orchestration (Netflix OSS) | Runs containers at scale on EC2; Titus is Netflix's own platform |
| **Prana** | Sidecar for non-JVM services (Netflix OSS) | Service discovery, health checks for polyglot services |

### Recommendation & ML Pipeline

| Technology | Usage | Why |
|-----------|-------|-----|
| **PyTorch** | Deep learning models | Dynamic computation graphs, research-friendly |
| **Scikit-learn** | Classical ML (SVD, matrix factorization) | Fast prototyping, interpretable models |
| **TensorFlow** | Some production models | Google ecosystem, TPU support |
| **Metaflow** | ML lifecycle management (Netflix OSS) | End-to-end ML workflow, data versioning |
| **XGBoost / LightGBM** | Gradient-boosted trees for CTR prediction | State-of-the-art for tabular data |

### Frontend & Clients

| Technology | Usage | Why |
|-----------|-------|-----|
| **React** | Web UI | Component model, large ecosystem |
| **React Native** | Mobile apps (partial) | Code sharing between iOS & Android |
| **Swift / Kotlin** | Native mobile apps (primary) | Platform-native performance |
| **CK (Custom UI Engine)** | TV device UI | Lightweight, embedded-friendly, OpenGL-based |

> **Key insight:** Netflix open-sourced many of its key tools (the **Netflix OSS stack**). Tools like Hystrix, Zuul, Eureka, and Chaos Monkey became industry standards adopted by thousands of companies.

---

## Scaling to Billions of Requests

Netflix handles **~15% of global internet traffic** with over **250 million subscribers**. Here's how they achieve this scale:

### 1. Stateless Microservices + Horizontal Scaling

```mermaid
graph LR
    subgraph "Stateless Services"
        US1[User Service<br/>Instance 1]
        US2[User Service<br/>Instance 2]
        US3[User Service<br/>Instance N]
    end

    subgraph "Auto-Scaling Group"
        AS[AWS Auto Scaling<br/>+ Spinnaker]
    end

    subgraph "State pushed to..."
        C[(Cassandra)]
        R[(Redis)]
    end

    US1 --> AS
    US2 --> AS
    US3 --> AS
    
    AS -->|Scale up| US3
    AS -->|Scale down| US1
    
    US1 --> C
    US1 --> R
    US2 --> C
    US2 --> R
    US3 --> C
    US3 --> R
```

- Every service is **stateless** — any instance can serve any request
- Auto-scaling groups add/remove instances based on CPU, latency, and queue depth
- State is pushed to Cassandra, Redis, or S3 — never on the instance

### 2. Open Connect CDN — Traffic Offload at ISP Level

```mermaid
graph TB
    subgraph "Without Open Connect"
        RQ1[Request<br/>1 user] -->|Travels ISP backbone| IN[Internet<br/>Transit]
        IN -->|Costly bandwidth| AWS[AWS Origin]
    end

    subgraph "With Open Connect"
        RQ2[Request<br/>1 user] -->|Local ISP| OC[OC Appliance<br/>in ISP data center]
        OC -->|95% cache hit| RQ2
        OC -->|5% miss| AWS
    end

    subgraph "Impact"
        STATS[Bandwidth cost: -99%<br/>Latency: 200ms → 20ms<br/>Origin load: -95%]
    end
```

- **12,000+ appliances** deployed in ISPs worldwide
- Each appliance holds **100s of TBs** of SSDs
- Content pre-populated during off-peak using **peer-to-peer transfer** between appliances
- Only **5% of requests** ever reach the AWS origin

### 3. Asynchronous & Event-Driven Architecture

```mermaid
sequenceDiagram
    participant C as Client
    participant GW as API Gateway (Zuul)
    participant K as Kafka
    participant S1 as Service A
    participant S2 as Service B
    participant S3 as Service C
    participant DB as Data Store

    C->>GW: Request
    GW->>C: Accept (202)
    GW->>K: Publish event
    
    Note over K: Kafka buffers millions<br/>of events per second
    
    S1->>K: Consume
    S2->>K: Consume  
    S3->>K: Consume
    
    S1->>DB: Process async
    S2->>DB: Process async
    S3->>DB: Process async
```

- **90%+ of operations are asynchronous** — client gets an immediate 202 Accepted
- Kafka handles **peak throughput of 10M+ events/sec**
- Circuit breakers (Hystrix) prevent one slow service from blocking the whole system

### 4. Chaos Engineering — Built for Failure

```mermaid
graph LR
    subgraph "Chaos Monkey"
        CM[Chaos Monkey<br/>Kills random instances<br/>in production]
    end

    subgraph "Failure Modes Tested"
        F1[EC2 instance dies]
        F2[AZ goes down]
        F3[Database replica lags]
        F4[DNS fails]
        F5[Cassandra node down]
    end

    subgraph "System Response"
        R1[Auto-scale new instance]
        R2[Failover to other AZ]
        R3[Read from replica]
        R4[Fallback DNS]
        R5[Consistency repair]
    end

    CM --> F1
    CM --> F2
    CM --> F3
    F1 --> R1
    F2 --> R2
    F3 --> R3
    F4 --> R4
    F5 --> R5
```

- Chaos Monkey terminates production instances **every day during business hours**
- Teams are **required** to build fault-tolerant services
- Failure drills are part of the deployment pipeline — canary fails → rollback automatically

### 5. Multi-Layer Caching Strategy

```mermaid
graph TD
    subgraph "Client Side"
        BC[Browser Cache<br/>TTL: 24h<br/>: manifest, images]
        LC[Local Storage<br/>TTL: 7 days<br/>: UI config, artwork]
    end

    subgraph "CDN (Open Connect)"
        OC[Open Connect SSD Cache<br/>: video chunks<br/>: thumbnails<br/>Hit rate: 95%]
    end

    subgraph "Regional Cache"
        RC[Redis Cluster<br/>~10 TB per region<br/>: metadata, user sessions<br/>Hit rate: 85%]
    end

    subgraph "Application Cache"
        AC["EVCache (Memcached)<br/>~100s TBs globally<br/>: recommendations, search<br/>Hit rate: 70%"]
    end

    subgraph "Origin"
        OR[(Cassandra / MySQL / S3)]
    end

    BC -->|miss| OC
    OC -->|miss| RC
    RC -->|miss| AC
    AC -->|miss| OR
```

- **EVCache** — Netflix's Memcached wrapper: cross-region replication, auto-discovery
- Cache-aside pattern with write-through for metadata
- For video, **entire content is pre-loaded** onto OC appliances (not cache-aside)

### 6. Parallel Processing & Workflow Orchestration

```mermaid
graph TD
    subgraph "Video Upload Event"
        A[New video uploaded] --> B[Conductor Workflow<br/>Orchestrator]
    end

    subgraph "Parallel Steps"
        B -->|Parallel fork| C1[Transcode 360p]
        B -->|Parallel fork| C2[Transcode 720p]
        B -->|Parallel fork| C3[Transcode 1080p]
        B -->|Parallel fork| C4[Transcode 4K]
        B -->|Parallel fork| D1[Generate thumbnails]
        B -->|Parallel fork| D2[Generate subtitles]
        B -->|Parallel fork| D3[Generate audio tracks]
    end

    subgraph "Fan-in"
        C1 --> E[Quality checks]
        C2 --> E
        C3 --> E
        C4 --> E
        D1 --> E
        D2 --> E
        D3 --> E
    end

    subgraph "Complete"
        E --> F[Update metadata DB]
        F --> G[Notify CDN pre-load]
        G --> H[Video ready for streaming]
    end
```

- **Conductor** manages multi-step workflows with retry, timeout, and compensation logic
- Transcoding of a single video spawns **100+ parallel tasks** (quality × audio × subtitle × thumbnails)
- Failed steps retry with exponential backoff; after N failures, alerts the ops team

### 7. Global Traffic Routing

```mermaid
sequenceDiagram
    participant C as Client
    participant DNS as DNS (Route53)
    participant RM as Regional Manager
    participant OC as Open Connect Appliance
    participant AWS as AWS Origin
    participant ML as ML Routing Model

    C->>DNS: Resolve netflix.com
    DNS->>C: Route to nearest Regional Manager
    
    C->>RM: Request manifest
    RM->>ML: Query routing model
    ML->>RM: Best OC + AWS region
    
    RM->>C: Return manifest with<br/>OC appliance URL
    
    C->>OC: Request chunk
    alt OC has content
        OC->>C: Return chunk (20ms)
    else OC miss
        OC->>AWS: Fetch from origin
        AWS->>OC: Return chunk
        OC->>C: Return chunk (200ms)
    end
    
    Note over RM: ML model considers:<br/>- ISP capacity<br/>- OC load<br/>- Regional latency<br/>- Time of day
```

- DNS-based routing to nearest **Regional Manager** (stateful service per region)
- Regional Manager runs an ML model to pick the optimal OC + AWS region for each user
- Factors: ISP capacity, OC load, latency history, time of day

### 8. Graceful Degradation

| Failure Scenario | Degradation Strategy |
|-----------------|---------------------|
| **Cassandra down** | Show cached homepage; recommendations fallback to popularity-based |
| **Recommendation service down** | Show trending/popular instead of personalized |
| **Search service down** | Hide search bar; show browse-only |
| **One OC appliance fails** | DNS re-routes to next closest OC |
| **AWS AZ fails** | Multi-AZ deployment; Spinnaker auto-deploys to healthy AZ |
| **Transcoding queue backlog** | Prioritize popular content; delay niche content |

### Numbers at Scale

| Metric | Value |
|--------|-------|
| Global subscribers | 250M+ |
| Peak streaming traffic | ~15% of global internet bandwidth |
| Open Connect appliances | 12,000+ |
| Video chunks served per day | **100s of billions** |
| API requests per second (peak) | **~5M requests/sec** |
| Events processed per second | **~10M events/sec** (Kafka) |
| Data written per day | **~1 PB+** (viewing events only) |
| Microservices in production | **~1,000+** |
| Deployments per day | **~4,000+** |
| Regions | **20+ AWS regions** |

> **Bottom line:** Netflix achieves its scale through aggressive caching (CDN offloads 95%+ of traffic), stateless architecture (infinite horizontal scaling), async processing (Kafka buffers the load), and designing for failure (Chaos Monkey ensures every component handles outages gracefully).

---

## Key Trade-offs

| Decision | Trade-off |
|----------|-----------|
| **Own CDN (Open Connect)** vs Third-party CDN | Higher ops cost but better control & ISP cost savings |
| **Chunked encoding** vs Progressive download | Slightly more complexity but enables ABR |
| **Eventual consistency** for watch history | Better performance, slight delay in across-device sync |
| **Pre-encode popular content** | Storage cost vs faster delivery |
| **Microservices** vs Monolith | Operational complexity but independent scaling |

---

## Interesting Facts

- Netflix accounts for ~15% of global internet traffic
- Open Connect serves **95%+** of traffic directly from ISPs
- Each video is encoded into **1200+ variants** (quality × audio × subtitle)
- Netflix uses **Chaos Engineering** (Chaos Monkey) to test resilience
- Recommendation engine saves the company **$1B+ annually** in churn reduction

---

## References
- [Netflix Tech Blog](https://netflixtechblog.com/)
- [Netflix Open Source](https://netflix.github.io/)
- Open Connect Appliances: https://openconnect.netflix.com/
- [Netflix Media Pipeline](https://netflixtechblog.com/the-netflix-media-pipeline-9dcc0e33e81e)
- [Chaos Engineering](https://principlesofchaos.org/)
