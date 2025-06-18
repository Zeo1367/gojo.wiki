### Scalability: 
Horizontal partitioning, sharding

### Availability: 
Multi-zone replica, no SPOF, fallback services

### Consistency: 
Eventual (read-heavy) or Strong (banking etc.)

### Caching : 
LRU + TTL + Geo-distributed edge cache

### Load Balancing: 
Round robin, health-check aware

### Asynchronous Processing: 
Background workers for post-processing

### Data Modeling: 
K/V vs Wide Columns vs Document vs Relational

### Fault Tolerance: 
Retry policies, backoff, circuit breaker

### Security: 
Token auth, rate limiting, per-user quota, URL access control

### Consistent Hashing: 
Used in distributed cache/load distribution

### MapReduce: 
Applied for large-scale data processing in batch mode

### Peer-to-Peer Networking: 
Suitable for decentralized sharing (e.g., BitTorrent)

### Event Sourcing: 
Capturing changes as event logs for audit/replay

### CQRS (Command Query Responsibility Segregation): 
Separation of write vs read flows for scale

### Bloom Filters: 
Used for fast probabilistic membership checks (e.g., cache warm-ups)

### Idempotency: 
Required for retries (especially in payment, scheduling systems)

### Leader Election: 
For choosing a primary node in consensus (e.g., using Raft/Zookeeper)

### Backpressure: 
Applied in streaming systems to protect slow consumers

### Bulkhead Pattern: 
Isolate failure-prone parts to avoid a full system crash

