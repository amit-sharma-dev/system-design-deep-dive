# Google Maps System Design

## Table of Contents
1. [Requirements](#requirements)
2. [High-Level Architecture](#high-level-architecture)
3. [Location Data Pipeline](#location-data-pipeline)
4. [Navigation & Routing](#navigation--routing)
5. [Real-time Traffic](#real-time-traffic)
6. [Places & Search](#places--search)
7. [Database Design](#database-design)
8. [Key Algorithms](#key-algorithms)
9. [Tech Stack](#tech-stack)
10. [Scaling to Billions of Requests](#scaling-to-billions-of-requests)
11. [Key Trade-offs](#key-trade-offs)

---

## Requirements

### Functional
- Display maps with zoom/pan
- Turn-by-turn navigation
- Real-time traffic updates
- Search for places (POI)
- Geocoding (address ↔ lat/lng)
- Directions (driving, walking, transit)
- Street View
- ETA predictions

### Non-Functional
- **Global scale** — billions of daily requests
- **Low latency** — < 200ms for map tiles
- **High availability** — 99.99%
- **Fresh data** — traffic within 1-2 minutes
- **Storage** — petabytes of map data

---

## High-Level Architecture

```mermaid
graph TB
    subgraph "Clients"
        WEB[Web App]
        MOB[Mobile App]
        API[API for Developers]
    end

    subgraph "Load Balancing & API"
        LB[Global Load Balancer]
        GW[API Gateway]
    end

    subgraph "Core Services"
        MS[Map Service<br/>Tile Serving]
        NS[Navigation Service<br/>Routing]
        TS[Traffic Service]
        PS[Places Service]
        GS[Geocoding Service]
        SS[Street View Service]
    end

    subgraph "Data Stores"
        TILE[(Tile Cache<br/>Bigtable / Colossus)]
        ROAD[(Road Network<br/>Spatial DB)]
        TRAF[(Traffic Data<br/>In-Memory Store)]
        POI[(Places Index<br/>Spanner / Elasticsearch)]
        GEO[(Geocoding Index<br/>S2 Cell Index)]
        SV[(Street View<br/>Object Store)]
    end

    subgraph "Data Collection"
        SV_IMG[Street View Cars]
        PARTNER[Third-party Data<br/>& Satellite]
        USER[User GPS Pings]
        GOV[Government<br/>& OpenStreetMap]
    end

    WEB --> LB
    MOB --> LB
    API --> LB
    LB --> GW
    GW --> MS
    GW --> NS
    GW --> TS
    GW --> PS
    GW --> GS
    GW --> SS

    MS --> TILE
    NS --> ROAD
    NS --> TS
    TS --> TRAF
    PS --> POI
    GS --> GEO
    SS --> SV

    SV_IMG --> MS
    PARTNER --> MS
    USER --> TS
    GOV --> ROAD
```

---

## Deep Dive Components

### 1. Map Tiling System

```mermaid
graph TD
    subgraph "Rendering"
        A[User Views Map<br/>at Zoom Level Z] --> B[Calculate Tile<br/>Coordinates X, Y]
        B --> C{Check Local<br/>Cache}
        C -->|Miss| D{Check CDN}
        D -->|Miss| E[Map Tile Server]
    end

    subgraph "Tile Server"
        E --> F[Fetch from<br/>Tile Storage]
        F --> G[Render Vector<br/>or Raster Tile]
        G --> H[Return Tile<br/>to CDN]
    end

    subgraph "Caching"
        C -->|Hit| I[Render Tile]
        D -->|Hit| I
        H --> D
        I --> J[Display Map]
    end
```

#### Tiling Details

```
Zoom Level: 0 → 1 tile (whole world)
Zoom Level: 1 → 4 tiles
Zoom Level: 2 → 16 tiles
Zoom Level: Z → 4^Z tiles

At Zoom 20: ~1 trillion tiles (pre-computed for popular areas)
```

- **Vector Tiles** — Compact, styleable on client (roads, buildings, labels)
- **Raster Tiles** — PNG images (used for satellite/terrain)
- Tiles are **pre-rendered** and cached aggressively

### 2. Navigation & Routing Engine

```mermaid
graph LR
    subgraph "User Request"
        A[Origin & Destination] --> B{Find Route}
    end

    subgraph "Graph Construction"
        C[Road Network<br/>Nodes = Intersections<br/>Edges = Road Segments]
        D[Edge Weights:<br/>Distance, Speed,<br/>Traffic, Elevation]
    end

    subgraph "Pathfinding"
        B --> E[Bidirectional<br/>Dijkstra]
        B --> F[Contraction<br/>Hierarchies<br/>Pre-computed]
        B --> G[A* with<br/>Landmarks]
    end

    subgraph "Post-processing"
        E --> H[Rank Top K Routes]
        F --> H
        G --> H
        H --> I[Snap to Road<br/>- Align with known paths]
        I --> J[Generate Turn-by-Turn<br/>Instructions]
        J --> K[Return Route to Client]
    end
```

#### Pathfinding Optimizations

| Technique | Description | Improvement |
|-----------|-------------|-------------|
| **Bidirectional Dijkstra** | Search from both ends | 2x speedup |
| **Contraction Hierarchies** | Pre-compute shortcuts for important roads | 1000x speedup |
| **A* + Landmarks** | Heuristic using triangle inequality | ~10x speedup |
| **Highway Hierarchies** | Prioritize major roads first | ~100x speedup |

### 3. Real-Time Traffic System

```mermaid
graph TB
    subgraph "Data Sources"
        A[GPS Pings from<br/>Android Users]
        B[Third-party Fleet<br/>Data (Uber, FedEx)]
        C[Road Sensors]
        D[Historical Patterns]
    end

    subgraph "Processing Pipeline"
        A --> E[Kafka Ingestion<br/>> 1B pings/day]
        B --> E
        C --> E
        D --> F[Historical Traffic<br/>Models]
        
        E --> G[Stream Processor<br/>- Group by road segment<br/>- Compute avg speed]
        G --> H[Traffic Merger<br/>- Combine real-time + historical<br/>- Smooth anomalies]
        F --> H
    end

    subgraph "Storage & Distribution"
        H --> I{Traffic DB<br/>In-memory<br/>Geo-indexed}
        I --> J[Traffic Tile Server<br/>- Overlay colors on map<br/>- Green/Yellow/Red]
        I --> K[ETA Service<br/>- Query real-time speed<br/>for route]
    end
```

### 4. Places (POI) Search

```mermaid
graph TB
    subgraph "Query Processing"
        A[User Search: "Cafes near Times Square"] --> B[Query Parsing<br/>- Extract intent & location]
        B --> C[Geocoding<br/>- Times Square → lat/lng]
        C --> D[Spatial Query<br/>- Find cafes within radius]
    end

    subgraph "Index"
        D --> E[Places Index<br/>(Elasticsearch)]
        E --> F[Filter & Rank<br/>- Relevance (name match)<br/>- Distance<br/>- Rating / Popularity<br/>- Sponsored]
    end

    subgraph "Response"
        F --> G[Top N Results<br/>with distance & metadata]
        G --> H[Display on Map<br/>with markers]
    end
```

---

## Database Design

### Key Spatial Data Structures

```mermaid
graph TD
    subgraph "S2 Geometry (by Google)"
        A[Earth] --> B[S2 Cell Hierarchy<br/>- Subdivide sphere into cells<br/>- 31 levels of precision]
        B --> C[Level 1: ~10^7 km²]
        B --> D[Level 15: ~1 km²]
        B --> E[Level 30: ~1 cm²]
        
        C --> F[Cell ID = 64-bit integer]
        D --> F
        E --> F
        
        F --> G[Index any lat/lng<br/>as a sortable integer]
        G --> H[Efficient range queries<br/>- Find nearby points]
    end

    subgraph "Usage"
        H --> I[Geocoding]
        H --> J[Place search]
        H --> K[Map tiling]
        H --> L[Traffic aggregation]
    end
```

### Data Stores

| Store | Data | Technology |
|-------|------|------------|
| **Colossus / GFS** | Map tile images, Street View | Petabyte-scale file system |
| **Bigtable** | Tile metadata, satellite imagery | Wide-column, high throughput |
| **Spanner** | Place metadata, user data | Global SQL, strong consistency |
| **Elasticsearch** | Places search index | Full-text search, geo-queries |
| **In-memory (Bigtable/Memcache)** | Real-time traffic data | Sub-millisecond access |
| **Object Store** | Street View panoramas | Blob storage |

---

## Key APIs

### Map Tiles
```
GET /maps/vt?x={tile_x}&y={tile_y}&z={zoom}&style={vector|raster}
→ Returns map tile image or vector data
```

### Directions
```
GET /maps/api/directions/json?origin={lat,lng}&destination={lat,lng}
      &alternatives=true&departure_time=now
→ Returns route polylines, steps, duration, distance
```

### Places
```
GET /maps/api/place/nearbysearch/json?location={lat,lng}
      &radius=500&type=restaurant&keyword=sushi
→ Returns nearby places with names, ratings, and coordinates
```

### Geocoding
```
GET /maps/api/geocode/json?address=1600+Amphitheatre+Parkway
→ Returns lat/lng coordinates
```

### Reverse Geocoding
```
GET /maps/api/geocode/json?latlng=37.422,-122.084
→ Returns formatted address
```

### Traffic
```
GET /maps/api/traffic/json?polyline={encoded_polyline}
→ Returns traffic conditions along route segments
```

---

## Real-time Traffic Update Flow

```mermaid
sequenceDiagram
    participant U as User Phone
    participant K as Kafka
    participant SP as Stream Processor
    participant TDB as Traffic DB
    participant TS as Traffic Service
    participant NS as Navigation Service
    participant R as Route Requester

    U->>K: Send GPS ping (lat, lng, speed, timestamp)
    K->>SP: Batch pings per road segment
    
    SP->>SP: Compute avg speed for segment
    SP->>TDB: Update segment speed
    
    R->>NS: Request route
    NS->>TS: Query traffic data
    TS->>TDB: Fetch segment speeds
    TDB->>TS: Return speed data
    TS->>NS: Return segment speeds
    NS->>NS: Calculate ETA using real-time speeds
    NS->>R: Return route with ETA
    
    Note over U: Anonymous & aggregated<br/>No individual tracking
```

---

## Navigation Request Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant NS as Navigation Service
    participant TR as Traffic Service
    participant RN as Road Network
    participant GEO as Geocoding

    C->>C: User enters "Times Square, NYC"
    C->>GEO: Geocode address
    GEO->>C: Return lat/lng

    C->>C: User enters "Statue of Liberty"
    C->>GEO: Geocode destination
    GEO->>C: Return lat/lng

    C->>NS: Route Request (origin, dest, mode=driving)
    NS->>RN: Load road graph for region
    NS->>TR: Fetch current traffic
    TR->>NS: Return traffic speeds
    NS->>NS: Run A* with traffic weights
    NS->>NS: Find top 3 routes
    NS->>C: Return routes with ETAs

    C->>C: User selects route
    C->>NS: Start navigation
    Note over C,NS: Continuous loop:
    C->>NS: Update GPS position every 1-2s
    NS->>C: Next instruction
    NS->>C: Reroute if off-path
```

---

## Street View System

```mermaid
graph LR
    subgraph "Capture"
        A[Street View Car<br/>- 8 cameras (360°)<br/>- LiDAR<br/>- GPS/IMU]
        A --> B[Raw Imagery<br/>& Point Cloud]
    end

    subgraph "Processing"
        B --> C[Stitch panoramic<br/>images]
        C --> D[Blur faces<br/>& license plates]
        D --> E[Estimate depth<br/>from LiDAR]
        E --> F[Create 3D mesh<br/>for smooth transitions]
    end

    subgraph "Storage"
        F --> G[Encode as<br/>equirectangular tiles]
        G --> H[(Object Store)]
    end

    subgraph "Delivery"
        H --> I[Street View<br/>Tile Server]
        I --> J[CDN]
        J --> K[Client renders<br/>360° panorama]
    end
```

---

## Caching Strategy

| Cache Layer | Content | TTL | Size Estimate |
|------------|---------|-----|---------------|
| **Browser Cache** | Map tiles, UI assets | 24h | ~50 MB |
| **CDN Edge** | Raster/vector tiles | 1-7 days | ~100 TB |
| **Memcache** | Traffic data | 1-2 min | ~500 GB |
| **Regional Cache** | Popular routes | 5 min | ~1 TB |
| **Local Tile DB** (Mobile) | Recent tiles | 30 days | ~500 MB |

---

---

## Tech Stack

Google Maps runs on Google's internal infrastructure (which powers all of Google's products). Here's the breakdown:

### Core Infrastructure

| Technology | Usage | Why |
|-----------|-------|-----|
| **Borg / Omega** | Cluster management (predecessor to Kubernetes) | Schedules containers across Google's global fleet |
| **Colossus / GFS** | Distributed file system | Petabyte-scale storage for map tiles, imagery |
| **Spanner** | Globally-distributed SQL database | Strong consistency across continents for places, user data |
| **Bigtable** | Wide-column NoSQL database | High-throughput for tile metadata, satellite imagery indices |
| **Dremel / BigQuery** | Interactive ad-hoc queries on map data | Analyze petabytes of geospatial data |
| **MillWheel / Dataflow** | Stream processing engine | Real-time traffic aggregation |
| **Protocol Buffers** | Data serialization | Compact, typed, backwards-compatible |

### Mapping & Geospatial Technologies

| Technology | Usage | Why |
|-----------|-------|-----|
| **S2 Geometry Library** | Spatial indexing of earth's surface | Cell-based indexing enables efficient geo-queries |
| **Vector Tiles (protobuf)** | Efficient tile format | ~70% smaller than raster, client-side styling |
| **Cartographer** | SLAM (Simultaneous Localization and Mapping) | Street View car localization, indoor mapping |
| **Google Earth Engine** | Satellite imagery processing | Petabyte-scale geospatial analysis |
| **Tango / ARCore** | Augmented reality positioning | Indoor navigation, Live View |

### Navigation & Routing

| Technology | Usage | Why |
|-----------|-------|-----|
| **Contraction Hierarchies** | Pre-computed road shortcuts | 1000x routing speedup with pre-computation |
| **A* + ALT (Landmarks)** | Heuristic pathfinding | Triangle inequality for admissible heuristic |
| **Custom C++ Graph Engine** | In-memory road network traversal | Sub-millisecond routing queries |
| **TensorFlow** | ETA prediction models | ML-based travel time estimation |
| **Neural Networks** | Traffic pattern prediction | Learns from historical + real-time data |

### Traffic & Real-time Data

| Technology | Usage | Why |
|-----------|-------|-----|
| **Kafka** | Ingestion pipeline for GPS pings | High-throughput, durable event streaming |
| **Cloud Pub/Sub** | Internal publish-subscribe | Reliable async messaging |
| **In-memory Geo-Index** | Live traffic speed for road segments | Sub-millisecond read latency |
| **TensorFlow / RNNs** | Traffic prediction | Sequence models learn daily/weekly patterns |

### Machine Learning Infrastructure

| Technology | Usage | Why |
|-----------|-------|-----|
| **TensorFlow** | Core ML framework | Google's primary ML framework |
| **Tensor Processing Units (TPUs)** | Custom ASICs for ML training | 10x+ speedup over GPUs for Google workloads |
| **Street View OCR (Tesseract)** | Extract street names from imagery | Read street signs from car photos |
| **Image Segmentation** | Detect roads, buildings, water from satellite | Automate map updates |
| **Natural Language Processing** | Understand place search queries | "Cafes near Times Square" → structured query |

### Frontend & Client SDKs

| Technology | Usage | Why |
|-----------|-------|-----|
| **WebGL / Three.js** | 3D map rendering in browser | Smooth globe rotation, building extrusion |
| **Skia** | 2D vector rendering | Cross-platform rendering for map tiles |
| **OpenGL ES** | Mobile map rendering | GPU-accelerated map display |
| **JavaScript Maps API** | Web integration for developers | Embed maps in third-party sites |
| **Android SDK / iOS SDK** | Native mobile map integration | Platform-native UX |

### Data Acquisition

| Technology | Usage | Why |
|-----------|-------|-----|
| **Street View Cars** | Proprietary camera rigs | 360° imagery, LiDAR, GPS |
| **Satellites (Landsat, Sentinel)** | Aerial imagery | Regular global coverage |
| **Government Datasets** | Census data, road networks, zoning | USGS, Ordnance Survey, OpenStreetMap |
| **User GPS Pings** | Anonymous speed data | Real-time traffic accuracy |
| **Crowdsourcing (Local Guides)** | Business hours, photos, reviews | Community-contributed data |
| **Third-party Partners** | Fleet tracking, delivery routes | Uber, FedEx, government transit data |

---

## Scaling to Billions of Requests

Google Maps processes **1B+ direction requests daily**, serves **petabytes of tile data**, and handles **~10B API calls/day** from developers. Here's how:

### 1. Pre-computation & Tiered Storage

```mermaid
graph LR
    subgraph "Pre-computation"
        A[Raw Map Data] --> B[Tile Render Farm<br/>10,000s of machines]
        B --> C[Vector Tiles<br/>Pre-computed at 20 zoom levels]
        B --> D[Raster Tiles<br/>For satellite/terrain]
        B --> E[Contraction Hierarchies<br/>Road shortcuts]
    end

    subgraph "Tiered Storage"
        C --> F[Hot Tier<br/>Colossus / SSD<br/>Popular cities]
        D --> F
        C --> G[Cold Tier<br/>Bigtable / HDD<br/>Rural areas]
        D --> G
        E --> H[RAM<br/>Loaded on routing servers]
    end

    subgraph "Delivery"
        F --> I[CDN Edge Cache]
        G --> J[Regional Cache]
        H --> K[Routing Engine]
    end
```

- Tiles are **rendered once** (not per-request) — huge CPU cost but per-request cost is ~zero
- Contraction Hierarchies are pre-computed **offline** for the entire global road network
- Popular areas kept on SSD; rural areas on slower HDD/Bigtable

### 2. Multi-Layer Cascade Cache

```mermaid
graph TD
    subgraph "Layer 1: Client"
        L1a[Browser Cache<br/>Cache-Control: max-age=604800<br/>Hit: 30%]
        L1b[Mobile Tile DB<br/>SQLite on device<br/>Hit: 40%]
    end

    subgraph "Layer 2: CDN"
        L2[Google Global Cache<br/>1000s of edge nodes<br/>Hit: 80% of remaining]
    end

    subgraph "Layer 3: Regional"
        L3[Regional Memcache<br/>~10TB per region<br/>Hit: 90% of remaining]
    end

    subgraph "Layer 4: Global"
        L4[Bigtable / Colossus<br/>Origin store]
    end

    L1a -->|miss| L2
    L1b -->|miss| L2
    L2 -->|miss| L3
    L3 -->|miss| L4

    Note[Overall effective hit rate: >99.9%<br/>Only 0.1% of requests hit origin]
```

- **Google Global Cache (GGC)** — Google's own CDN, deployed in 1000s of ISPs worldwide
- Mobile apps store tiles locally in SQLite — enables offline maps
- Result: **99.9%+ of tile requests never hit origin servers**

### 3. Sharded Routing Architecture

```mermaid
graph TB
    subgraph "Global Road Network"
        RN[10B+ nodes & edges]
    end

    subgraph "Sharding by Region"
        S1[Shard: North America<br/>RAM: 500GB]
        S2[Shard: Europe<br/>RAM: 400GB]
        S3[Shard: Asia<br/>RAM: 600GB]
        S4[Shard: Rest of World<br/>RAM: 200GB]
    end

    subgraph "Routing Servers"
        RS1[Routing Server<br/>Pool 1]
        RS2[Routing Server<br/>Pool 2]
        RSN[Routing Server<br/>Pool N]
    end

    subgraph "Request Router"
        RR[Request Router<br/>- Parse origin/dest<br/>- Route to correct shard]
    end

    RN --> S1
    RN --> S2
    RN --> S3
    RN --> S4
    
    S1 <--> RS1
    S2 <--> RS1
    S3 <--> RS2
    S4 <--> RS2
    
    User[User Request] --> RR
    RR --> RS1
    RR --> RS2
```

- Road network is **sharded by geographic region** — each shard fits in RAM
- Cross-shard routes (e.g., NYC → London) use **border node stitching**
- Contraction Hierarchies reduce 10B-node graph to **~50M "important" nodes**

### 4. Asynchronous, Streaming, and Degraded Modes

```mermaid
sequenceDiagram
    participant C as Client
    participant LB as Global LB
    participant R as Router
    participant RS as Routing Server
    participant T as Traffic Service
    participant CACHE as Memcache

    C->>LB: Directions request (NYC → LA)
    LB->>R: Route to routing server
    
    R->>CACHE: Query cached route?
    alt Cache HIT
        CACHE->>R: Return cached route
        R->>C: Return (20ms)
    else Cache MISS
        R->>RS: Compute route
        
        par Compute Route
            RS->>RS: Load CH graph
            RS->>RS: Bidirectional A* search
        and Fetch Traffic
            RS->>T: Fetch real-time speeds
            T->>RS: Return segment speeds
        end
        
        RS->>RS: Combine route + traffic → ETA
        RS->>CACHE: Store result
        RS->>R: Return route (200ms)
        R->>C: Return route + alternatives
    end
    
    Note over C: Route returned as<br/>encoded polyline + turn-by-turn steps
```

- Routing queries are **CPU-bound** (graph traversal), not I/O-bound
- Most routes are **cached** (same origin→destination pair → same result)
- If traffic service is slow → route using **historical averages** only
- If routing server is overloaded → return **less optimal route** quickly (any route < no route)

### 5. Traffic Pipeline — Stream Processing at Scale

```mermaid
graph LR
    subgraph "Input: 1B+ GPS pings/day"
        A[Android Users] -->|Encrypted, anonymous| B[Kafka<br/>1000+ partitions]
        C[Fleet Partners] --> B
        D[Road Sensors] --> B
    end

    subgraph "Stream Processing (MillWheel/Dataflow)"
        B --> E[Geo-hash aggregator<br/>Group pings by road segment]
        E --> F[Sliding window: 5 min<br/>Compute median speed]
        F --> G[Anomaly Detector<br/>Reject outlier readings]
    end

    subgraph "Merge & Store"
        G --> H[Traffic Merger<br/>Blend real-time + historical]
        I[Historical Model<br/>(ML per segment)] --> H
        H --> J[In-Memory Traffic Index<br/>(S2 cell → speed)]
    end

    subgraph "Query"
        K[Routing Request] --> L{Traffic Lookup}
        L --> J
    end
```

- Handles **1B+ GPS pings/day** from Android users alone
- Anonymized via: delete raw pings after aggregation, differential privacy, no user tracking
- ML models predict traffic **15-90 minutes ahead** using historical patterns
- Pipeline latency: ping → traffic shown on map in **< 2 minutes**

### 6. Places Search — Tiered Index

```mermaid
graph TD
    subgraph "Places Index (100M+ POIs)"
        A[Global Places] --> B[Tier 1: Hot<br/>Top cities, frequently searched<br/>RAM: 500GB]
        A --> C[Tier 2: Warm<br/>Medium cities<br/>SSD: 5TB]
        A --> D[Tier 3: Cold<br/>Rural, rarely searched<br/>HDD/Bigtable: 50TB]
    end

    subgraph "Query Routing"
        E[Search: "Pizza"] --> F{Geo-Locate}
        F --> G[Determine tier based on location]
        G --> H[Search within tier]
        H --> I[Combine & rank results]
        I --> J[Return top 20]
    end

    subgraph "Index Types"
        K[Text Index<br/>Elasticsearch]
        L[Spatial Index<br/>S2-based]
        M[Popularity Index<br/>Based on check-ins]
    end

    A --> K
    A --> L
    A --> M
```

- Places are **tiered by popularity** — NYC has millions of POIs all in RAM
- **Two-phase**: first filter by S2 cell range, then rank by text + popularity
- Elasticsearch handles fuzzy matching, misspellings ("staerbucks" → "Starbucks")

### 7. Google Global Cache (GGC) Infrastructure

```mermaid
graph TB
    subgraph "Google Global Cache"
        GGC1[GGC Node<br/>ISP - NYC<br/>100TB SSD]
        GGC2[GGC Node<br/>ISP - London<br/>100TB SSD]
        GGC3[GGC Node<br/>ISP - Tokyo<br/>100TB SSD]
        GGC4[GGC Node<br/>ISP - Sydney<br/>100TB SSD]
    end

    subgraph "Origin"
        DC1[Google Data Center<br/>US-East]
        DC2[Google Data Center<br/>Europe]
        DC3[Google Data Center<br/>Asia]
    end

    subgraph "Pre-fill Pipeline"
        PF[Content Manager<br/>- Predict popular tiles<br/>- Pre-fill during off-peak]
    end

    PF -->|Pre-populate| GGC1
    PF -->|Pre-populate| GGC2
    PF -->|Pre-populate| GGC3
    PF -->|Pre-populate| GGC4
    
    GGC1 -->|Miss| DC1
    GGC2 -->|Miss| DC2
    GGC3 -->|Miss| DC3
    GGC4 -->|Miss| DC3

    User1[User] -->|DNS routes| GGC1
    User2[User] -->|DNS routes| GGC2
```

- **1000s of cache nodes** deployed inside ISP data centers worldwide
- Off-peak pre-filling ensures popular tiles are local
- DNS-based routing sends users to nearest cache node
- Cache hit rate: **90-99%** depending on tile type

### 8. Graceful Degradation

| Failure Scenario | Degradation Strategy |
|-----------------|---------------------|
| **Traffic service down** | Use historical averages only |
| **Routing server overloaded** | Degrade to simpler pathfinding algorithm |
| **Places search down** | Show basic map; hide search bar |
| **Satellite tiles unavailable** | Fall back to vector tiles (roads only) |
| **Street View unavailable** | Show static Street View thumbnail |
| **Regional data center down** | DNS failover to next closest region |
| **CDN node failing** | Route to next nearest CDN node |

### Numbers at Scale

| Metric | Value |
|--------|-------|
| Daily direction requests | **1B+** |
| Daily API calls (Maps Platform) | **~10B** |
| Map tiles served per day | **~100B+** |
| GPS pings processed per day | **~1B+** |
| Street View images captured | **~220B+** (from 10M+ miles) |
| Places (POIs) indexed | **100M+** |
| Countries with driving directions | **200+** |
| Road graph edges | **10B+** |
| Google Global Cache nodes | **1,000s** |
| Data stored (maps imagery) | **Petabytes+** |
| Street View car cameras | **15 cameras per rig** |
| Satellite imagery update frequency | **Monthly** (urban); **Yearly** (rural) |

> **Bottom line:** Google Maps achieves global scale through massive pre-computation (render once, serve forever), aggressive caching across 4 layers (99.9%+ offload), sharded routing graph (fits in RAM), and stream processing for real-time traffic. The key insight: map data is **read-heavy and rarely changes**, making aggressive pre-computation and caching extremely effective.

---

## Key Trade-offs

| Decision | Trade-off |
|----------|-----------|
| **Vector tiles** vs Raster tiles | Vector: client-side styling, smaller size; Raster: simpler client |
| **Contraction Hierarchies** vs live Dijkstra | Pre-computation cost vs routing speed |
| **Anonymous GPS** vs licensed data | Privacy concerns vs data accuracy |
| **S2 cells** vs Geohash | Complexity vs precision uniformity |
| **Fresh traffic** vs cache hit rate | 1-min TTL means high DB load |
| **Satellite imagery** freshness | Monthly updates → may be outdated |

---

## Interesting Facts

- Google Maps processes **1 billion+** direction requests daily
- Entire road network stored as a **weighted graph with 10B+ edges**
- Street View cars have driven **10M+ miles** globally
- Traffic prediction uses **ML models** trained on historical patterns
- Offline maps use **vector tiles** compressed to ~1-2% of raster size

---

## References
- [S2 Geometry Library](http://s2geometry.io/)
- [Google Maps Platform Docs](https://developers.google.com/maps)
