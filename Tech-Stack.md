⚙️ Tech Stack & Justification

### Language: 
Java (Spring Boot) → Strong type system, better perf, enterprise scale

### Alt: 
Python (faster dev, but slower perf), Go (concurrent by design)

### NoSQL:
Cassandra → great for wide-column + writes

### SQL: 
PostgreSQL → when strong relations/joins are needed

### Cache: 
Redis → In-memory + TTL, pub-sub support

### Blob Store: 
AWS S3 or MinIO → For large files, chunked storage

### Queue: 
Kafka (for high throughput), RabbitMQ (for simplicity)

### API Framework: 
Spring Boot → Ecosystem maturity, built-in patterns

### Infra: 
Docker, Kubernetes for scaling