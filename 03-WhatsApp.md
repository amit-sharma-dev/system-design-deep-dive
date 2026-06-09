# WhatsApp System Design

## Table of Contents
1. [Requirements](#requirements)
2. [High-Level Architecture](#high-level-architecture)
3. [Messaging Flow](#messaging-flow)
4. [WebSocket Connection Management](#websocket-connection-management)
5. [End-to-End Encryption](#end-to-end-encryption)
6. [Group Chat Architecture](#group-chat-architecture)
7. [Media Upload & Delivery](#media-upload--delivery)
8. [Database Design](#database-design)
9. [Presence & Status](#presence--status)
10. [Tech Stack](#tech-stack)
11. [Scaling to Billions of Requests](#scaling-to-billions-of-requests)
12. [Key Trade-offs](#key-trade-offs)

---

## Requirements

### Functional
- One-on-one text messaging
- Group chats (up to 1024 members)
- Media sharing (images, video, audio, documents)
- Voice & video calls
- End-to-end encryption
- Read receipts, typing indicators
- Online presence
- Message sync across devices
- Broadcast lists

### Non-Functional
- **High availability** — 99.999% uptime
- **Low latency** — < 100ms message delivery
- **Global scale** — 2B+ users
- **Reliability** — no message loss, exactly-once delivery
- **Security** — E2E encryption by default
- **Offline support** — store & forward

---

## High-Level Architecture

```mermaid
graph TB
    subgraph "Clients"
        A[WhatsApp iOS]
        B[WhatsApp Android]
        C[WhatsApp Web/Desktop]
    end

    subgraph "Edge Layer"
        ELB[Edge Load Balancer]
        WSS[WebSocket Server<br/>Cluster]
    end

    subgraph "Application Services"
        MSG[Message Service]
        GRP[Group Service]
        MED[Media Service]
        PRES[Presence Service]
        CALL[Call Service]
        AUTH[Auth Service]
    end

    subgraph "Message Bus"
        KAFKA[Kafka<br/>Message Queue]
    end

    subgraph "Storage"
        HDB[(HBase / Cassandra<br/>Message Store)]
        MDB[(MySQL / Spanner<br/>User & Group Metadata)]
        MED_STORE[(Object Store<br/>S3 / Blob)]
        REDIS[(Redis<br/>Sessions & Presence)]
    end

    A --> WSS
    B --> WSS
    C --> WSS
    WSS --> ELB
    ELB --> MSG
    ELB --> GRP
    ELB --> MED
    ELB --> PRES
    ELB --> CALL
    ELB --> AUTH

    MSG --> KAFKA
    MSG --> HDB
    GRP --> KAFKA
    GRP --> MDB
    MED --> MED_STORE
    PRES --> REDIS
    CALL --> KAFKA
    AUTH --> MDB
    AUTH --> REDIS
```

---

## Deep Dive Components

### 1. Messaging Flow

```mermaid
sequenceDiagram
    participant SA as Sender App
    participant WS as WebSocket Server
    participant MS as Message Service
    participant K as Kafka
    participant MQ as Message Queue<br/>(Per recipient)
    participant WS2 as WebSocket Server
    participant RA as Recipient App

    Note over SA,RA: End-to-end encrypted payload
    
    SA->>WS: Send message (encrypted)
    WS->>MS: Validate & persist
    MS->>K: Publish to sender's topic
    
    K->>MS: Consume message
    
    MS->>MQ: Route to<br/>recipient's queue
    
    MQ->>WS2: Push to recipient's<br/>WebSocket connection
    WS2->>RA: Deliver encrypted message
    
    RA->>RA: Decrypt locally
    
    RA->>WS2: Send ACK
    WS2->>MS: Mark as delivered
    MS->>MQ: Remove from queue
    
    Note over SA: When recipient reads:
    RA->>WS2: Send read receipt
    WS2->>WS: Forward to sender
    WS->>SA: Show double-check ✓✓
```

### 2. WebSocket Connection Management

```mermaid
graph TB
    subgraph "User A (India)"
        A1[Phone<br/>Connection ID: C1]
        A2[Web/Desktop<br/>Connection ID: C2]
    end

    subgraph "Edge Region - Asia"
        WS1[WebSocket Server<br/>WS-01]
        CONN_TABLE[(Connection Table<br/>Redis)]
    end

    subgraph "Edge Region - US"
        WS2[WebSocket Server<br/>WS-02]
    end

    A1 -->|Persistent TCP| WS1
    A2 -->|Persistent TCP| WS1

    WS1 --> CONN_TABLE
    CONN_TABLE -->|C1 → WS-01, C2 → WS-01| WS1

    subgraph "User B (USA)"
        B1[Phone<br/>Connection ID: C3]
    end

    B1 -->|Persistent TCP| WS2
    WS2 --> CONN_TABLE
    CONN_TABLE -->|C3 → WS-02| WS2
```

#### Multi-Device Architecture

```mermaid
graph LR
    subgraph "Primary Device"
        PD[Phone<br/>- Generates identity keys<br/>- Authority for devices]
    end

    subgraph "Linked Devices"
        WD[Web/Desktop]
        TB[Tablet]
        NB[Another phone?]
    end

    PD <-->|Signal Protocol<br/>Encrypted sync| WD
    PD <-->|Signal Protocol| TB
    PD <-->|Signal Protocol| NB

    PD -.->|Backend relays messages| WD
```

### 3. End-to-End Encryption

```mermaid
graph TD
    subgraph "Key Exchange (Signal Protocol)"
        A[User A] -->|1. Publish Identity Key +<br/>Signed Pre-Key +<br/>One-Time Pre-Keys| B[Key Server]
        C[User B] -->|2. Fetch A's keys| B
        C -->|3. Generate<br/>Ephemeral Key| C
        C -->|4. Compute Shared Secret<br/>X3DH Key Agreement| C
        C -->|5. Send first message +<br/>ephemeral key| A
        A -->|6. Compute same<br/>shared secret| A
    end

    subgraph "Session Established"
        D[Both users now have<br/>a Double Ratchet session]
        D --> E[Each message uses<br/>new symmetric keys]
        E --> F[Forward secrecy:<br/>compromising one key<br/>doesn't expose past msgs]
        E --> G[Future secrecy:<br/>compromised keys<br/>don't expose future msgs]
    end
```

#### Encryption Layers

```
Message on Phone:   "Hello!" (plaintext)
↓
E2E Encrypted:      Signal Protocol (AES-256-GCM + HMAC-SHA256)
                    Only sender & recipient can decrypt
                    Server sees only ciphertext
↓
TLS Encrypted:      Transport Layer Security (HTTPS/WSS)
                    Protects in transit between client & server
```

### 4. Group Chat Architecture

```mermaid
graph TB
    subgraph "Group: Family (4 members)"
        A[Alice]
        B[Bob]
        C[Charlie]
        D[Diana]
    end

    subgraph "E2E Approaches"
        subgraph "Old: Client-side Fan-out"
            OA[Alice encrypts<br/>message 3 times<br/>once per member]
            OA -->|Encrypted for Bob| B
            OA -->|Encrypted for Charlie| C
            OA -->|Encrypted for Diana| D
            Note[O(n) encryption cost<br/>Not scalable beyond ~50]
        end

        subgraph "New: Sender Key"
            NA[Alice sends one<br/>encrypted message<br/>using group's Sender Key]
            NA -->|Same ciphertext| B
            NA -->|Same ciphertext| C
            NA -->|Same ciphertext| D
            Note[O(1) encryption cost<br/>Used for large groups]
        end
    end
```

#### Group Message Delivery

```mermaid
sequenceDiagram
    participant SA as Sender
    participant WS as WebSocket
    participant GS as Group Service
    participant MQ as Member Queues
    participant WS2 as Recipient WS
    participant RA as Recipients

    SA->>WS: Group message (Sender Key encrypted)
    WS->>GS: Lookup group members
    GS->>GS: Fetch member list from DB
    
    GS->>MQ: Fan-out message to<br/>each member's queue
    
    par Deliver to Bob
        MQ->>WS2: Push to Bob's connection
        WS2->>RA: Deliver
    and Deliver to Charlie
        MQ->>WS2: Push to Charlie's connection
        WS2->>RA: Deliver
    and Deliver to Diana
        MQ->>WS2: Push to Diana's connection
        WS2->>RA: Deliver
    end
```

### 5. Media Upload & Delivery

```mermaid
graph TB
    subgraph "Upload"
        A[User A selects<br/>photo/video] --> B[Compress &<br/>Thumbnail on Device]
        B --> C[Encrypt with<br/>temporary key]
        C --> D[Upload to<br/>Media Server]
    end

    subgraph "Media Server"
        D --> E[Store in Object Store]
        E --> F[Return Blob ID<br/>& Encryption Key]
    end

    subgraph "Notification"
        F --> G[Send message to recipient]
        G --> H[Message = Blob ID +<br/>Encrypted Key + Thumbnail]
    end

    subgraph "Download"
        H --> I[Recipient receives<br/>message with blob ID]
        I --> J[Download from<br/>Object Store]
        J --> K[Decrypt with<br/>provided key]
        K --> L[Render media]
    end
```

### 6. Voice/Video Call Architecture

```mermaid
graph LR
    subgraph "Call Setup"
        A[Caller] --> B[Call Service<br/>- Relay ICE candidates<br/>- NAT traversal]
        B --> C[Recipient]
    end

    subgraph "Media Path"
        subgraph "Peer-to-Peer (preferred)"
            A <-->|SRTP<br/>Audio/Video| C
        end

        subgraph "Relay (when P2P fails)"
            A --> TURN[STUN/TURN<br/>Server]
            TURN --> C
        end
    end

    A -->|Encrypted<br/>media| A
    C -->|Encrypted<br/>media| C
```

---

## Database Design

### Message Storage (HBase / Cassandra)

```mermaid
erDiagram
    Message {
        uuid message_id PK
        uuid conversation_id
        uuid sender_id
        bigint timestamp
        blob encrypted_payload
        enum message_type "text|image|video|audio|doc"
        enum status "sent|delivered|read"
    }

    Conversation {
        uuid conversation_id PK
        enum type "one-to-one|group"
        timestamp last_message_at
        text group_name
    }

    ConversationMember {
        uuid conversation_id FK
        uuid user_id FK
        timestamp last_read_at
        boolean is_admin
    }

    User {
        uuid user_id PK
        string phone_number
        string display_name
        blob identity_key
        timestamp created_at
    }

    UserDevice {
        uuid device_id PK
        uuid user_id FK
        string device_type
        blob signed_pre_key
        blob[] one_time_pre_keys
    }

    MessageQueue {
        uuid message_queue_id PK
        uuid recipient_id
        uuid message_id
        blob encrypted_payload
        timestamp queued_at
        enum status "pending|delivered|expired"
    }

    User ||--o{ UserDevice : has
    User ||--o{ ConversationMember : part_of
    Conversation ||--o{ ConversationMember : has
    Conversation ||--o{ Message : contains
    User ||--o{ MessageQueue : receives
```

### Key Data Stores

| Store | Data | Tech | Why |
|-------|------|------|-----|
| **HBase / Cassandra** | Message archive | Wide-column DB | High write throughput, time-ordered |
| **MySQL / Spanner** | User accounts, groups | Relational DB | ACID for registration, strong consistency |
| **Redis** | Sessions, presence, typing | In-memory | Sub-ms latency, pub/sub |
| **Object Store** | Media files | S3/Blob | Cheap, durable, CDN-backed |
| **Kafka** | Message pipeline | Message broker | Durable, replayable, ordering |

---

## Presence & Status Updates

```mermaid
sequenceDiagram
    participant UA as User A
    participant WS as WebSocket
    participant PRES as Presence Service
    participant REDIS as Redis Pub/Sub
    participant WS2 as WebSocket
    participant UB as User B

    UA->>WS: Connect (online)
    WS->>PRES: User A online
    PRES->>REDIS: Publish "A online"<br/>to B's channel
    REDIS->>WS2: Push to B
    WS2->>UB: A is online

    UA->>WS: Disconnect (close tab)
    WS->>PRES: User A offline
    PRES->>REDIS: Publish "A offline"
    REDIS->>WS2: Push to B
    WS2->>UB: A is offline

    UA->>WS: Typing indicator
    WS->>PRES: User A typing
    PRES->>REDIS: Publish typing
    REDIS->>WS2: Push to B
    WS2->>UB: A is typing...

    Note over PRES: Short TTL (~5s) for typing<br/>Auto-expire if no update
```

---

## Message Flow (Detailed End-to-End)

```mermaid
sequenceDiagram
    participant S as Sender
    participant SW as Sender's WS
    participant RV as Receiver's WS
    participant MS as Message Service
    participant MQ as Message Queue
    participant DB as Database
    participant R as Receiver

    Note over S,R: Step 1: Message Creation
    S->>S: Compose "Hello!"
    S->>S: Encrypt with Signal Protocol
    S->>SW: Send (encrypted payload, recipient_id)
    
    Note over SW,RV: Step 2: Server Processing
    SW->>MS: Receive message
    MS->>DB: Store message (status=sent)
    MS->>MQ: Queue for recipient
    MS->>SW: Ack to sender
    SW->>S: Show single check ✓

    Note over SW,RV: Step 3: Delivery
    MQ->>RV: Push to recipient
    RV->>R: Deliver encrypted message
    R->>R: Decrypt with Signal Protocol
    R->>R: Show "Hello!"
    R->>RV: Send delivery receipt
    RV->>MS: Update status (delivered)
    MS->>SW: Forward delivery receipt
    SW->>S: Show double check ✓✓

    Note over SW,RV: Step 4: Read Receipt (optional)
    R->>R: Open conversation
    R->>RV: Send read receipt
    RV->>MS: Update status (read)
    MS->>SW: Forward read receipt
    SW->>S: Show blue double check ✓✓
```

---

## Offline Message Handling

```mermaid
graph TD
    A[Message for<br/>Offline User] --> B{Is user<br/>connected?}
    B -->|No| C[Store in Message Queue<br/>HBase / Cassandra]
    C --> D[Set TTL: 30 days]
    D --> E{User comes<br/>online?}
    E -->|No| F[Delete after TTL]
    E -->|Yes| G[Fetch queued messages<br/>via push notification]
    G --> H[Deliver to user]
    H --> I[Remove from queue]
    
    B -->|Yes| J[Deliver immediately<br/>via WebSocket]
```

---

## Push Notification Flow

```mermaid
sequenceDiagram
    participant S as Sender
    participant WS as WhatsApp Server
    participant FCM as FCM/APNS
    participant R as Recipient

    Note over S,R: When recipient is offline
    
    S->>WS: Send message
    WS->>WS: Store in queue
    
    Note over WS,FCM: Backend knows recipient's push tokens
    WS->>FCM: Send notification<br/>{ sender_name: "Alice",<br/>  message_preview: "Hello!" }
    
    FCM->>R: Push notification
    
    Note over R: User taps notification
    
    R->>WS: Connect WebSocket
    WS->>R: Deliver pending messages
    
    Note over WS: Can retry push with<br/>exponential backoff
```

---

## Key APIs

### Messaging
```
// Send message (via WebSocket)
{
  "type": "message.send",
  "payload": {
    "conversation_id": "abc123",
    "encrypted_payload": "<base64 encrypted blob>",
    "message_type": "text"
  }
}

// Message delivered ACK
{
  "type": "message.delivered",
  "payload": {
    "message_id": "msg_456"
  }
}
```

### Media
```
POST /v1/media/upload
→ Returns blob_id

GET /v1/media/download/{blob_id}
→ Returns encrypted blob
```

### Group Management
```
POST /v1/groups/create
PUT  /v1/groups/{id}/members/add
PUT  /v1/groups/{id}/members/remove
DELETE /v1/groups/{id}
```

---

## Caching Strategy

| Layer | What | Why |
|-------|------|-----|
| **Client DB (SQLite)** | Recent messages | Instant load, offline access |
| **Redis** | Sessions, presence, typing | Sub-ms reads/writes |
| **CDN** | Media files (images, video) | Fast download, reduced server load |
| **Connection Table** | WebSocket routing | O(1) lookup of which server holds a connection |

---

---

## Tech Stack

WhatsApp runs one of the most efficient server infrastructures in the world — handling **2B+ users** with a relatively small engineering team.

### Backend

| Technology | Usage | Why |
|-----------|-------|-----|
| **Erlang (BEAM VM)** | Core messaging server | Concurrency model handles **2M+ connections per node**; hot code swapping |
| **FreeBSD** | Operating system on servers | Superior network stack, jails for isolation, ZFS for reliability |
| **C / C++** | Performance-critical path (SSL, crypto) | When Erlang isn't fast enough for crypto operations |
| **Java** | Auxiliary services, Android client | Companion services, Android OS |
| **PHP** | Web client (WhatsApp Web) | Legacy reasons, being replaced |
| **Ejabberd (customized)** | XMPP-based messaging (original) | WhatsApp started as a modified Ejabberd; later heavily rewritten |

### Data & Storage

| Technology | Usage | Why |
|-----------|-------|-----|
| **Custom Erlang DB** (in-memory) | Active sessions, route tables | Sub-millisecond lookups, no disk I/O for hot path |
| **HBase** | Message archive storage | Scales horizontally, high write throughput |
| **MySQL** | User accounts, registration | ACID for critical account operations |
| **Redis** | Presence, typing indicators, rate limiting | In-memory, pub/sub for real-time events |
| **ZooKeeper** | Service discovery, leader election | Cluster coordination, configuration management |
| **Object Store (custom blob)** | Media files (images, videos, voice) | Custom-built object storage optimized for WhatsApp's access patterns |

### Real-time Infrastructure

| Technology | Usage | Why |
|-----------|-------|-----|
| **Custom WebSocket Server (Erlang)** | Persistent TCP connections | Built on Erlang's gen_tcp for 2M+ concurrent connections per box |
| **Ejabberd (forked)** | XMPP routing (legacy) | Core routing logic (heavily modified) |
| **Custom Protocol Buffer** | Binary wire protocol | More compact than XML/XMPP, typed, versioned |
| **WebRTC (via Erlang)** | Voice/video call signaling | NAT traversal, ICE candidates relay |

### Encryption & Security

| Technology | Usage | Why |
|-----------|-------|-----|
| **Signal Protocol** | End-to-end encryption | X3DH key agreement + Double Ratchet algorithm |
| **Curve25519** | Elliptic curve key exchange | Fast, secure, 255-bit key |
| **AES-256-GCM** | Message payload encryption | Authenticated encryption (confidentiality + integrity) |
| **HMAC-SHA256** | Message authentication | Keyed hash for tamper detection |
| **TLS 1.3** | Transport layer encryption | Protects metadata in transit |

### Push Notifications

| Technology | Usage | Why |
|-----------|-------|-----|
| **FCM (Firebase Cloud Messaging)** | Android push notifications | Delivered via Google Play Services persistent connection |
| **APNs (Apple Push Notification)** | iOS push notifications | Apple's native push infrastructure |
| **Custom Push Gateways** | FCM/APNs relay from WhatsApp servers | WhatsApp backend sends push via FCM/APNS APIs |

### Infrastructure

| Technology | Usage | Why |
|-----------|-------|-----|
| **FreeBSD Jails** | Lightweight process isolation | Lighter than VMs, stronger than Linux containers (at the time) |
| **ZFS** | File system & volume management | Snapshots, compression, data integrity |
| **YATE** | Telephony engine (for WhatsApp Call) | Open-source telephony integration |
| **Custom Monitoring** | In-house metrics, alerting | Built for Erlang/BEAM-specific metrics |
| **Custom Hardware** | Servers optimized for WhatsApp | High-RAM, high-concurrency tuned |

### Key Engineering Choices

| Choice | Why |
|--------|-----|
| **Erlang over C++/Java** | Concurrency model fits messaging perfectly; hot code deploys without downtime |
| **FreeBSD over Linux** | Better networking stack for 2M concurrent TCP connections |
| **No ORM / SQL abstraction** | Raw MySQL queries for performance |
| **Custom protocols over HTTP** | HTTP is too verbose for persistent connections at this scale |
| **No message throttling** | Most messaging apps throttle; WhatsApp's architecture allows unlimited messaging |

---

## Scaling to Billions of Requests

WhatsApp handles **65B+ messages/day** (~750K/sec at peak) for **2B+ users** with an engineering team of ~50 (at the time of acquisition). Here's how:

### 1. Erlang's Actor Model — 2M Connections Per Box

```mermaid
graph TD
    subgraph "Single Erlang Node"
        subgraph "BEAM VM (1 process = 2-3 KB)"
            P1[Process: User 1<br/>WebSocket Connection]
            P2[Process: User 2<br/>WebSocket Connection]
            P3[Process: User 3<br/>WebSocket Connection]
            PN[Process: User N<br/>WebSocket Connection<br/>up to 2M per node]
        end
        
        subgraph "Scheduler (1 per CPU core)"
            S1[Scheduler 1<br/>~10K processes]
            S2[Scheduler 2<br/>~10K processes]
            S3[Scheduler 3<br/>~10K processes]
            S4[Scheduler N<br/>~10K processes]
        end
        
        E[Erlang VM<br/>Manages distribution<br/>Hot code swapping]
    end

    P1 --> S1
    P2 --> S1
    P3 --> S2
    PN --> S4
    
    E -->|O(1) message passing| E
    
    Note[Each connection = 1 Erlang process<br/>Process creation: ~2-3 KB RAM<br/>Message passing: no shared state<br/>Preemptive scheduler: no process can block the system]
```

- **1 Erlang process per user connection** — O(1) cost per connection
- Process creation is ~2-3 KB RAM (vs ~1 MB for OS thread)
- **No shared state** — processes communicate via message passing (no mutex/lock contention)
- **Hot code swapping** — update server code without dropping any connections (critical at 2B users)

### 2. Connection Pool Architecture

```mermaid
graph TB
    subgraph "WhatsApp Server Cluster"
        subgraph "Connection Server Pool"
            CS1[Connection Server<br/>100K users]
            CS2[Connection Server<br/>100K users]
            CS3[Connection Server<br/>100K users]
            CSN[Connection Server...]
        end
        
        subgraph "Route Table (In-Memory)"
            RT[phone_number → server_id<br/>O(1) hash lookup]
        end
        
        subgraph "Application Server Pool"
            AS1[App Server<br/>Handles message logic]
            AS2[App Server]
            AS3[App Server]
        end
    end

    User1[User +1-212-555-0100] -->|WebSocket| CS1
    User2[User +91-98765-43210] -->|WebSocket| CS2
    User3[User +44-20-7946-0958] -->|WebSocket| CS3
    
    CS1 <--> RT
    CS2 <--> RT
    CS3 <--> RT
    
    CS1 -->|Message for User2| RT
    RT -->|User2 → CS2| CS1
    CS1 -->|Forward| CS2
    CS2 --> User2
    
    AS1 --> RT
    AS2 --> RT
```

- **Connection servers** — handle persistent TCP/WebSocket, don't do business logic
- **App servers** — stateless, handle message processing, group management
- **Route table** — in-memory HA map (phone_number → connection_server)
- Separating connection from application logic allows independent scaling

### 3. Message Pipeline — Zero Message Loss

```mermaid
sequenceDiagram
    participant S as Sender
    participant CS1 as Connection Server
    participant AS as App Server
    participant K as Kafka
    participant CS2 as Connection Server
    participant R as Recipient
    
    S->>CS1: Encrypted message
    CS1->>AS: Forward (parse routing)
    AS->>K: Persist to Kafka
    AS->>K: Publish to recipient's topic
    
    Note over AS: Only AFTER Kafka ACK,
    Note over AS: send ACK to sender
    
    AS->>CS1: ACK message
    CS1->>S: Delivery check ✓
    
    K->>CS2: Consume (push to recipient)
    
    alt Recipient online
        CS2->>R: Deliver via WebSocket
        R->>CS2: Delivery receipt
        CS2->>K: Mark consumed
    else Recipient offline
        K->>K: Retain in Kafka
        Note over K: Wait for reconnection
        CS2->>R: Deliver on reconnect
    end
    
    Note over S,R: Message not ACKed to sender<br/>until Kafka confirms persistence
```

- **Write to Kafka before acknowledging sender** — guarantees no message loss
- Kafka acts as a **durable commit log** — even if all app servers crash, messages survive
- Recipient queues are **Kafka partitions** — ordered, replayable

### 4. Efficient Media Delivery — Store Once, Serve Many

```mermaid
graph LR
    subgraph "Upload"
        A[Sender] -->|Encrypt on device| B[Upload to<br/>Media Store]
        B --> C[Return blob_id<br/>+ encryption key]
    end

    subgraph "Delivery"
        C --> D[Send message via<br/>WebSocket (blob_id only)]
        D --> E[Recipient downloads<br/>from nearest media server]
    end

    subgraph "Optimizations"
        F[Transcoding:<br/>Server re-encodes to smaller sizes]
        G[Deduplication:<br/>Same image sent to multiple chats = stored once]
        H[CDN Caching:<br/>Popular media served from edge]
    end

    B --> F
    B --> G
    B --> H
```

- Media files uploaded once → **blob ID** sent in message (tiny, fast)
- Same image shared in 5 chats = **stored once** (content-addressable storage)
- Transcoding on the fly: server decrypts → re-encodes smaller → re-encrypts for each recipient
- CDN-backed for popular media (viral images/videos)

### 5. Hot Code Swapping — Zero Downtime

```mermaid
sequenceDiagram
    participant BEAM as BEAM VM
    participant CS as Connection Server
    
    Note over BEAM: Running old code v1.0
    Note over CS: Serving 1M connections
    
    Note over BEAM: Deploy v1.1
    BEAM->>BEAM: Load new module version
    Note over BEAM: OLD and NEW code coexist
    
    CS->>BEAM: Next message for User 1
    BEAM->>BEAM: Route to new code v1.1
    
    Note over BEAM: Process 1 → running v1.1
    Note over BEAM: Process 2 → still running v1.0 (mid-transaction)
    
    BEAM->>BEAM: Grace period (configurable)
    
    CS->>BEAM: User 2 completes transaction
    BEAM->>BEAM: Process 2 migrates to v1.1
    
    Note over BEAM: All processes on v1.1 now
    Note over BEAM: No connections dropped<br/>No messages lost
```

- **Erlang's biggest superpower** — update code without restarting the VM
- Old and new code coexist during the transition
- Each process switches to new code when it evaluates its next tail-recursive call
- WhatsApp deploys multiple times per day with **zero downtime**

### 6. Minimalist Architecture — Do Less Per Message

```mermaid
graph LR
    subgraph "Typical Chat App Flow"
        A1[Receive Message] --> B1[Parse JSON/XML]
        B1 --> C1[Auth Check]
        C1 --> D1[Decrypt Server-Side]
        D1 --> E1[Store in DB]
        E1 --> F1[Fan-out to Recipients]
        F1 --> G1[Re-encrypt Server-Side]
        G1 --> H1[Send to Recipients]
    end

    subgraph "WhatsApp Flow"
        A2[Receive Binary<br/>Protobuf Frame] --> B2[Route to Recipient<br/>via Erlang Process]
        B2 --> C2[Persist to HBase<br/>Async]
        C2 --> D2[Forward Binary<br/>as-is via WebSocket]
    end

    Note["WhatsApp never decrypts the<br/>message — server just routes<br/>ciphertext from sender to receiver"]
```

- WhatsApp's flow is dramatically simpler:
  - ✅ **E2E encrypted** — server never decrypts (no re-encryption needed)
  - ✅ **Binary protocol** — no JSON/XML parsing overhead
  - ✅ **Async persistence** — message forwarded immediately, stored in background
  - ✅ **No fan-out for 1:1** — direct process-to-process message passing
- This simplicity is why WhatsApp handles **~750K msgs/sec** with far fewer servers than competitors

### 7. Connection Persistence & Retransmission

| Technique | How it works |
|-----------|-------------|
| **Keepalive pings** | Every 30s to detect dead connections; 3 missed = disconnect |
| **Exponential backoff** | On disconnect → retry at 1s, 2s, 4s, 8s... up to 5 min |
| **Message replay** | Unacknowledged messages retransmitted on reconnect |
| **Queue per offline user** | Kafka partitions retain messages up to 30 days |
| **Push notifications** | If no active connection, FCM/APNS triggers reconnection |

### 8. Graceful Degradation

| Failure Scenario | Degradation Strategy |
|-----------------|---------------------|
| **HBase write fails** | Queue in Kafka; retry later; never lose the message |
| **MySQL primary down** | Read from replicas; writes queued until failover |
| **Kafka broker down** | ISR (in-sync replicas) take over; produce to remaining brokers |
| **Connection server crash** | Users reconnect to another server; route table updated |
| **Media store unavailable** | Send message without media; retry upload later |
| **Redis (presence) down** | Show "last seen recently" instead of exact status |
| **App server overload** | Spawn more Erlang processes on existing hardware (no new VMs needed) |

### Numbers at Scale

| Metric | Value |
|--------|-------|
| Total users | **2B+** |
| Messages per day | **65B+** |
| Messages per second (peak) | **~750K** |
| Concurrent connections per server | **2M+** |
| Engineering team size (at acquisition) | **~50 engineers** |
| Servers (at acquisition, 2014) | **~550** (entire infrastructure) |
| Message loss rate | **~0%** (exactly-once delivery) |
| Deployment frequency | **Multiple times per day** (zero downtime) |
| Media uploaded per day | **~500M+ images, ~100M+ videos** |
| Voice/video calls per day | **~100M+** |
| Supported languages | **60+** |
| Countries with active users | **180+** |

> **Bottom line:** WhatsApp's scale comes from **Erlang's concurrency model** (2M connections per server, no shared state, hot code swapping), a **hyper-efficient protocol** (binary protobuf, never decrypt on server), and **relentless simplicity** (the server is a fast message router, not a heavy application server). The result: ~550 servers for 2B+ users — a density unmatched by any other messaging platform.

---

## Key Trade-offs

| Decision | Trade-off |
|----------|-----------|
| **WebSocket** vs HTTP Long Polling | Persistent connection cost vs lower latency |
| **Client fan-out** vs Server fan-out for groups | Client: O(n) encryption; Server: O(n) network I/O |
| **Sender Key** vs Per-member encryption | Forward secrecy vs performance for large groups |
| **Store & Forward** vs Realtime-only | Storage cost vs no offline delivery |
| **Server-side queue** vs Client retry | Reliability guarantee vs server storage |
| **No cloud backup of messages** (E2E) | Security vs convenience of message restore |

---

## Interesting Facts

- WhatsApp handles **65B+ messages/day** (~750K/sec at peak)
- Server infrastructure: **Erlang on FreeBSD** — handles 2M+ concurrent connections per server
- **No message throttling** — opposite of most chat apps
- Messages are **deleted from servers after delivery** (not stored long-term)
- Adding E2E encryption required **redesigning the entire media pipeline**

---

## References
- [WhatsApp Blog: End-to-End Encryption](https://blog.whatsapp.com/end-to-end-encryption)
- [Signal Protocol Documentation](https://signal.org/docs/)
- [Erlang at WhatsApp](https://www.infoq.com/articles/whatsapp-erlang/)
