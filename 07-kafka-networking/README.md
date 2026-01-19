# Kafka Networking: Listeners, Security, and Multi-Region

> 90% of Kafka problems are networking. Master advertised listeners.

## Table of Contents

1. [The Advertised Listeners Problem](#the-advertised-listeners-problem)
2. [Listener Configuration Examples](#listener-configuration-examples)
3. [Security Protocols (SASL, SSL)](#security-protocols-sasl-ssl)
4. [Multi-Region Replication](#multi-region-replication)
5. [Rack Awareness & Broker Placement](#rack-awareness--broker-placement)
6. [Network Bandwidth Optimization](#network-bandwidth-optimization)
7. [Connection Pooling & Tuning](#connection-pooling--tuning)

---

## The Advertised Listeners Problem

### The Issue

**Kafka clients don't just connect to bootstrap.servers**. The flow is:

1. Client connects to `bootstrap.servers` (e.g., `broker:9092`)
2. Broker responds: "I am Broker 1. Connect to me at `10.0.1.5:9092`"
3. Client **disconnects** and tries `10.0.1.5:9092`
4. 💥 **Crisis**: If client is external, `10.0.1.5` is unreachable!

```mermaid
sequenceDiagram
    Client->>Broker: Connect to bootstrap.servers
    Broker-->>Client: I'm at 10.0.1.5:9092 (internal IP)
    Client->>10.0.1.5: Try to connect
    10.0.1.5--xClient: Timeout (unreachable)
```

### The Solution

Configure **advertised.listeners** correctly.

**Listeners**: What interfaces the broker binds to (internal view)  
**Advertised Listeners**: What the broker tells clients to connect to (external view)

---

## Listener Configuration Examples

### Internal Only

```properties
# server.properties
listeners=PLAINTEXT://0.0.0.0:9092
advertised.listeners=PLAINTEXT://broker1.internal:9092

# Clients connect via: broker1.internal:9092
```

### Internal + External

```properties
# Two listeners: Internal and External
listeners=INTERNAL://0.0.0.0:9092,EXTERNAL://0.0.0.0:9093

advertised.listeners=INTERNAL://broker1.internal:9092,EXTERNAL://kafka.example.com:9093

# Map listeners to security protocols
listener.security.protocol.map=INTERNAL:PLAINTEXT,EXTERNAL:SSL

# Inter-broker communication uses INTERNAL
inter.broker.listener.name=INTERNAL
```

**Result**:

- Internal clients (same VPC): Use `broker1.internal:9092`
- External clients (internet): Use `kafka.example.com:9093` (SSL)

### Kubernetes Example

```yaml
apiVersion: v1
kind: Service
metadata:
  name: kafka-0
spec:
  type: LoadBalancer
  selector:
    app: kafka
    statefulset.kubernetes.io/pod-name: kafka-0
  ports:
  - name: external
    port: 9094
    targetPort: 9094
```

```properties
# Broker 0 config
advertised.listeners=INTERNAL://kafka-0.kafka-headless:9092,EXTERNAL://lb-kafka-0.example.com:9094
```

---

## Security Protocols (SASL, SSL)

### SSL/TLS Encryption

```properties
# Broker config
listeners=SSL://0.0.0.0:9093
advertised.listeners=SSL://broker1.example.com:9093

# SSL settings
ssl.keystore.location=/var/private/ssl/kafka.keystore.jks
ssl.keystore.password=changeit
ssl.key.password=changeit
ssl.truststore.location=/var/private/ssl/kafka.truststore.jks
ssl.truststore.password=changeit

# Client authentication (mTLS)
ssl.client.auth=required
```

**Client Config**:

```properties
security.protocol=SSL
ssl.truststore.location=/path/to/client.truststore.jks
ssl.truststore.password=changeit

# If mTLS:
ssl.keystore.location=/path/to/client.keystore.jks
ssl.keystore.password=changeit
```

### SASL (Authentication)

**SASL/PLAIN** (username/password):

```properties
# Broker
listeners=SASL_SSL://0.0.0.0:9093
security.inter.broker.protocol=SASL_SSL
sasl.mechanism.inter.broker.protocol=PLAIN
sasl.enabled.mechanisms=PLAIN

# JAAS config
listener.name.sasl_ssl.plain.sasl.jaas.config=org.apache.kafka.common.security.plain.PlainLoginModule required \
  username="admin" \
  password="admin-secret" \
  user_admin="admin-secret" \
  user_alice="alice-secret";
```

**Client**:

```properties
security.protocol=SASL_SSL
sasl.mechanism=PLAIN
sasl.jaas.config=org.apache.kafka.common.security.plain.PlainLoginModule required \
  username="alice" \
  password="alice-secret";
```

**SASL/SCRAM** (salted challenge-response):

```bash
# Create user
kafka-configs.sh --bootstrap-server localhost:9092 \
  --alter --add-config 'SCRAM-SHA-256=[password=alice-secret]' \
  --entity-type users --entity-name alice
```

```properties
# Broker
sasl.enabled.mechanisms=SCRAM-SHA-256
```

---

## Multi-Region Replication

### MirrorMaker 2 (MM2)

Replicate topics across clusters (e.g., US → EU).

```properties
# mm2.properties
clusters = us, eu

us.bootstrap.servers = us-kafka:9092
eu.bootstrap.servers = eu-kafka:9092

# Replication flows
us->eu.enabled = true
us->eu.topics = orders.*, payments.*

# Compression to save bandwidth
us->eu.producer.compression.type = lz4

# Offset translation
sync.topic.acls.enabled = true
emit.checkpoints.enabled = true
```

```bash
# Start MirrorMaker 2
connect-mirror-maker.sh mm2.properties
```

**Result**: `orders` topic in US appears as `us.orders` in EU.

### Active-Active (Bidirectional)

```properties
# Both directions
us->eu.enabled = true
eu->us.enabled = true

# Avoid infinite loops
us->eu.topics.blacklist = eu\..*
eu->us.topics.blacklist = us\..*
```

### Latency Considerations

```
US → EU:
- Network latency: ~100ms
- Replication lag: 200-500ms typical
- Use async replication (default)
```

**Optimization**:

```properties
# Larger batches for cross-region
us->eu.producer.batch.size = 65536
us->eu.producer.linger.ms = 100
```

---

## Rack Awareness & Broker Placement

### Rack Configuration

```properties
# Broker 1 (AZ us-east-1a)
broker.rack=us-east-1a

# Broker 2 (AZ us-east-1b)
broker.rack=us-east-1b

# Broker 3 (AZ us-east-1c)
broker.rack=us-east-1c
```

**Topic Creation**:

```bash
kafka-topics.sh --create --topic orders \
  --partitions 6 \
  --replication-factor 3 \
  --config min.insync.replicas=2
```

**Result**: Replicas spread across AZs automatically.

```
Partition 0: Leader=Broker1(AZ-a), Replicas=[Broker1(AZ-a), Broker2(AZ-b), Broker3(AZ-c)]
Partition 1: Leader=Broker2(AZ-b), Replicas=[Broker2(AZ-b), Broker3(AZ-c), Broker1(AZ-a)]
...
```

**Benefit**: If AZ-a fails, partitions with leaders in AZ-a fail over to AZ-b or AZ-c.

---

## Network Bandwidth Optimization

### Compression

```properties
# Producer
compression.type=lz4  # Fast, good ratio

# Broker (don't re-compress)
compression.type=producer
```

**Compression Comparison**:

```
None:  100 MB
gzip:   30 MB (slow CPU)
lz4:    40 MB (fast CPU) ← Recommended
snappy: 45 MB (balanced)
zstd:   35 MB (best ratio)
```

### Batching

```properties
# Producer
batch.size=65536       # 64 KB
linger.ms=10           # Wait 10ms to batch

# Consumer
fetch.min.bytes=1048576  # Fetch at least 1 MB
fetch.max.wait.ms=500    # Or wait max 500ms
```

### Network Throttling

Limit broker bandwidth to protect cluster.

```bash
# Limit replication bandwidth to 50 MB/s
kafka-configs.sh --bootstrap-server localhost:9092 \
  --alter --add-config 'leader.replication.throttled.rate=52428800' \
  --entity-type brokers --entity-name 1

kafka-configs.sh --bootstrap-server localhost:9092 \
  --alter --add-config 'follower.replication. throttled.rate=52428800' \
  --entity-type brokers --entity-name 2
```

---

## Connection Pooling & Tuning

### Producer Tuning

```properties
# Connection pooling
connections.max.idle.ms=540000  # 9 minutes

# Reduce metadata refresh (less chatty)
metadata.max.age.ms=300000  # 5 minutes

# Connection limits
max.in.flight.requests.per.connection=5

# Socket buffer sizes (match network MTU)
send.buffer.bytes=131072  # 128 KB
receive.buffer.bytes=65536  # 64 KB
```

### Consumer Tuning

```properties
# Heartbeat tuning
session.timeout.ms=30000
heartbeat.interval.ms=3000

# Reduce metadata requests
metadata.max.age.ms=300000

# Socket buffers
receive.buffer.bytes=65536
```

### Broker Tuning

```properties
# Connection limits
num.network.threads=8
num.io.threads=8

# Socket settings
socket.send.buffer.bytes=102400
socket.receive.buffer.bytes=102400
socket.request.max.bytes=104857600  # 100 MB

# Connection management
connections.max.idle.ms=600000  # 10 minutes
```

---

## Troubleshooting

### Client Can't Connect

```bash
# Test connectivity
telnet broker:9092

# If timeout:
# - Firewall blocking?
# - Security group missing rule?
# - Advertised listener wrong?

# Check advertised listeners
kafka-broker-api-versions.sh --bootstrap-server broker:9092

# Common fix: Update advertised.listeners
advertised.listeners=PLAINTEXT://PUBLIC_IP:9092
```

### UnknownHostException

```
# Error: Can't resolve broker hostname

# Cause: advertised.listeners uses hostname client can't resolve

# Fix: Use IP or resolvable DNS
advertised.listeners=PLAINTEXT://52.1.2.3:9092
```

### High Latency

```bash
# Check network latency
ping broker-ip

# Check broker metrics
kafka-run-class.sh kafka.tools.JmxTool \
  --object-name kafka.network:type=RequestMetrics,name=TotalTimeMs,request=Produce \
  --attributes Mean

# Optimize:
# - Enable compression
# - Increase batch.size
# - Tune linger.ms
```

---

## Summary

You've mastered:

- ✅ Advertised listeners configuration (the #1 Kafka networking issue)
- ✅ Multi-listener setups (internal + external)
- ✅ Security protocols (SSL, SASL/PLAIN, SASL/SCRAM)
- ✅ Multi-region replication with MirrorMaker 2
- ✅ Rack awareness for high availability
- ✅ Network bandwidth optimization (compression, batching)
- ✅ Connection pooling and tuning

**Next**: [AI/HPC Networking](../08-ai-networking/README.md) | [Back to Main](../README.md)
