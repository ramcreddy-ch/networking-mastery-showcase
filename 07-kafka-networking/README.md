# Kafka Networking: Use the Force (of Advertised Listeners)

90% of Kafka problems are networking. Specifically, `ADVERTISED_LISTENERS`.

## 1. The Problem

Kafka Clients don't just connect to a URL.

1. Client connects to `bootstrap.servers` (e.g., `broker:9092`).
2. Broker says "Hello! I am Broker 1. You can reach me at `10.0.1.5:9092`".
3. Client disconnects and tries to connect to `10.0.1.5:9092`.
**Crisis**: If the client is external (outside the VPC), `10.0.1.5` is unreachable.

## 2. The Solution: Listeners vs Advertised Listeners

- **LISTENERS**: Interfaces the Broker binds to. (Internal view)
- **ADVERTISED_LISTENERS**: What the Broker tells clients to connect to. (External view)

### Example Configuration (External Access)

```properties
# Internal (for other Brokers)
listeners=INTERNAL://0.0.0.0:9092,EXTERNAL://0.0.0.0:9093
advertised.listeners=INTERNAL://broker:9092,EXTERNAL://kafka.mycompany.com:9093
listener.security.protocol.map=INTERNAL:PLAINTEXT,EXTERNAL:SSL
inter.broker.listener.name=INTERNAL
```

## 3. Cross-Cluster Mirroring (MirrorMaker 2)

Replicating data from US-EAST to EU-WEST.

- Requires high throughput and low latency.
- **Compression**: Use `lz4` or `zstd` to save bandwidth bills.
- **VPC Peering**: Essential. Don't route this over public internet unless using VPN.
