# Docker Networking: From Bridge to Overlay

> Containers are isolated processes. Networking connects them to the world.

## Table of Contents

1. [Network Drivers Deep Dive](#network-drivers-deep-dive)
2. [Docker DNS & Service Discovery](#docker-dns--service-discovery)
3. [Overlay Networks (Swarm)](#overlay-networks-swarm)
4. [Network Namespaces](#network-namespaces)
5. [Container-to-Container Communication](#container-to-container-communication)
6. [Docker Compose Networking](#docker-compose-networking)
7. [Performance & Troubleshooting](#performance--troubleshooting)

---

## Network Drivers Deep Dive

### 1. Bridge (Default)

Creates a private network on the host. Containers get IPs from this subnet.

```bash
# Default bridge network
docker network ls
# NETWORK ID     NAME      DRIVER    SCOPE
# abc123...      bridge    bridge    local

# Inspect default bridge
docker network inspect bridge

# Containers on default bridge: 172.17.0.0/16
# Gateway: 172.17.0.1
```

**Limitations of Default Bridge**:

- No automatic DNS resolution (must use --link or IP)
- Shared by all containers
- Less isolated

**User-Defined Bridge** (Recommended):

```bash
# Create custom bridge
docker network create my-network

# Run containers
docker run -d --name web --network my-network nginx
docker run -d --name api --network my-network python:3.9

# DNS works!
docker exec web ping api  # ✅ Works by name
```

**How It Works**:

```mermaid
graph LR
    Container1[Container web<br/>172.18.0.2] --> Bridge[docker0<br/>172.18.0.1]
    Container2[Container api<br/>172.18.0.3] --> Bridge
    Bridge --> Host[Host eth0<br/>192.168.1.10]
    Host --> Internet
```

**Behind the Scenes**:

```bash
# View bridge interfaces
ip link show | grep docker

# docker0 is the default bridge
# br-xyz is user-defined bridge

# View iptables NAT rules
iptables -t nat -L -n | grep docker

# Docker adds MASQUERADE rule for outbound traffic
```

### 2. Host Network

Container shares host's network namespace. **No isolation**.

```bash
# Run nginx on host's port 80 directly
docker run --network host nginx

# Container sees ALL host interfaces
docker exec -it container ip addr

# ⚠️ Port conflicts!
# Can't run two containers on same port
```

**Use Cases**:

- Maximum performance (no NAT overhead)
- Network monitoring tools (need access to all interfaces)
- Legacy apps hardcoded to specific ports

### 3. None Network

No network at all. Completely isolated.

```bash
docker run --network none alpine

# Only loopback interface
docker exec container ip addr
# 1: lo: <LOOPBACK,UP,LOWER_UP>
```

**Use Case**: Security-sensitive workloads that don't need network.

### 4. Macvlan

Container gets a **real MAC address** on your physical network.

```bash
# Create macvlan network
docker network create -d macvlan \
  --subnet=192.168.1.0/24 \
  --gateway=192.168.1.1 \
  -o parent=eth0 \
  macvlan-net

# Run container
docker run -d --network macvlan-net \
  --ip 192.168.1.100 \
  nginx

# Container appears as physical device on LAN!
# Router sees it at 192.168.1.100
```

**Use Case**: Legacy apps that need to be "on the LAN" directly.

**Limitation**: Host can't communicate with macvlan containers directly (kernel restriction).

### 5. Overlay Network

Spans **multiple Docker hosts**. Uses VXLAN encapsulation.

```bash
# Initialize Swarm (required for overlay)
docker swarm init

# Create overlay network
docker network create -d overlay my-overlay

# Deploy service across multiple nodes
docker service create --name web \
  --network my-overlay \
  --replicas 3 \
  nginx

# Containers on different hosts can communicate!
```

**How It Works**:

```
Host A: Container (10.0.1.2)
   ↓ VXLAN (UDP 4789)
   ↓ Encapsulated in UDP packet
   ↓ Routed over physical network
   ↓
Host B: Container (10.0.1.3)

# Containers see flat network, physical routing is abstracted
```

---

## Docker DNS & Service Discovery

### Embedded DNS Server

Docker runs DNS at `127.0.0.11` inside containers.

```bash
# Inside container
cat /etc/resolv.conf
# nameserver 127.0.0.11
# options ndots:0

# Queries go to Docker's embedded DNS
# Docker resolves container names → IPs
```

### Resolution Order

1. **Container name** → IP (if on same user-defined network)
2. **Service name** → Round-robin to replicas (Swarm mode)
3. **External DNS** → Forwarded to host's DNS

```bash
# Example
docker run -d --name db --network my-net postgres
docker run -d --name api --network my-net python

# From api container:
ping db  # Resolves to db's IP automatically
```

### DNS Round Robin (Swarm Services)

```bash
# Deploy service with 3 replicas
docker service create --name api \
  --network my-overlay \
  --replicas 3 \
  python:3.9 python -m http.server 8000

# Query DNS
docker exec container nslookup api
# Returns 3 IPs (one per replica)

# Docker load balances (round-robin)
curl http://api:8000  # Hits different replica each time
```

---

## Overlay Networks (Swarm)

### Architecture

```mermaid
graph TB
    subgraph "Host A"
        C1[Container 1<br/>10.0.1.2]
        VXLAN_A[VXLAN vtep]
    end
    
    subgraph "Host B"
        C2[Container 2<br/>10.0.1.3]
        VXLAN_B[VXLAN vtep]
    end
    
    C1 -.->|Overlay Network| VXLAN_A
    VXLAN_A -->|UDP 4789| Internet
    Internet -->|UDP 4789| VXLAN_B
    VXLAN_B -.-> C2
```

### Encryption

```bash
# Create encrypted overlay
docker network create -d overlay \
  --opt encrypted \
  secure-network

# All traffic encrypted with IPsec
```

### Network Scopes

- **Swarm**: Available across all nodes
- **Local**: Only on one host

```bash
docker network ls
# NETWORK ID     NAME              DRIVER    SCOPE
# abc123...      my-overlay        overlay   swarm
# def456...      bridge            bridge    local
```

---

## Network Namespaces

Docker uses Linux **network namespaces** for isolation.

### What Is a Network Namespace?

Isolated network stack:

- Separate interfaces
- Separate routing tables
- Separate iptables rules

```bash
# List network namespaces
ip netns list

# Docker creates one per container (named by container ID)
# Format: /var/run/docker/netns/abc123...
```

### Manual Network Namespace Demo

```bash
# Create namespace
ip netns add demo

# List interfaces (empty)
ip netns exec demo ip link

# Add veth pair (virtual ethernet)
ip link add veth0 type veth peer name veth1

# Move veth1 to namespace
ip link set veth1 netns demo

# Assign IPs
ip addr add 10.0.0.1/24 dev veth0
ip netns exec demo ip addr add 10.0.0.2/24 dev veth1

# Bring up
ip link set veth0 up
ip netns exec demo ip link set veth1 up

# Test
ping 10.0.0.2  # ✅ Works!

# Cleanup
ip netns del demo
```

---

## Container-to-Container Communication

### Same Host, Same Network

```bash
docker network create app-net
docker run -d --name db --network app-net postgres
docker run -d --name api --network app-net python

# Inside api container:
psql -h db -U postgres  # DNS resolves "db" → IP
```

**Packet Flow**:

```
api container (172.18.0.3)
   ↓ (via docker0 bridge)
db container (172.18.0.2)
```

### Same Host, Different Networks

```bash
docker network create frontend
docker network create backend

docker run -d --name web --network frontend nginx
docker run -d --name db --network backend postgres

# web CANNOT reach db (isolated)

# Solution: Connect container to both networks
docker network connect backend web

# Now web can reach both networks
```

### Different Hosts (Overlay)

```bash
# Requires Swarm mode
docker service create --name api --network my-overlay --replicas 2 api-image

# Scheduler places replicas on different nodes
# They can still communicate via overlay network
```

---

## Docker Compose Networking

By default, Compose creates **one network per project**.

### Example

```yaml
version: '3.8'

services:
  web:
    image: nginx
    ports:
      - "80:80"
    networks:
      - frontend

  api:
    image: python:3.9
    networks:
      - frontend
      - backend

  db:
    image: postgres
    networks:
      - backend
    environment:
      POSTGRES_PASSWORD: secret

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
```

**Result**:

- `web` can reach `api` (both on frontend)
- `api` can reach `db` (both on backend)
- `web` **cannot** reach `db` (different networks)

```bash
# Bring up
docker-compose up -d

# View networks
docker network ls | grep myproject
# myproject_frontend
# myproject_backend

# Test connectivity
docker-compose exec web ping api  # ✅ Works
docker-compose exec web ping db   # ❌ Timeout
```

### Custom Network Configuration

```yaml
networks:
  custom:
    driver: bridge
    ipam:
      config:
        - subnet: 172.25.0.0/16
          gateway: 172.25.0.1
```

---

## Performance & Troubleshooting

### Performance Comparison

| Driver | Throughput | Latency | Use Case |
|--------|------------|---------|----------|
| **Host** | 10 Gbps | < 1µs | Maximum performance |
| **Bridge** | 8 Gbps | 10µs | Standard |
| **Overlay** | 5 Gbps | 100µs | Multi-host |
| **Macvlan** | 9 Gbps | 5µs | Legacy apps |

### Benchmark

```bash
# Run iperf3 server
docker run -d --name server --network host networkstatic/iperf3 -s

# Run iperf3 client
docker run --rm --network host networkstatic/iperf3 -c localhost

# Compare: host vs bridge vs overlay
```

### Common Issues

#### 1. Container Can't Reach Internet

```bash
# Check DNS
docker exec container ping 8.8.8.8  # If works, not network issue
docker exec container ping google.com  # If fails, DNS issue

# Fix DNS
docker run --dns 8.8.8.8 ...

# Or in daemon.json
{
  "dns": ["8.8.8.8", "1.1.1.1"]
}
```

#### 2. Containers Can't Communicate

```bash
# Check if on same network
docker inspect container1 | grep NetworkID
docker inspect container2 | grep NetworkID

# Different networks? Connect them
docker network connect my-network container2

# Test connectivity
docker exec container1 ping container2
```

#### 3. Port Already in Use

```bash
# Error: Bind for 0.0.0.0:80 failed: port is already allocated

# Find what's using it
netstat -tulpn | grep :80
# or
lsof -i :80

# Kill process or use different port
docker run -p 8080:80 nginx
```

#### 4. Overlay Network Not Working

```bash
# Check Swarm status
docker info | grep Swarm
# Swarm: active

# If inactive:
docker swarm init

# Check firewall (UDP 4789 for VXLAN)
netstat -tulnp | grep 4789
```

### Debugging Tools

```bash
# Install tools in container
docker exec -it container bash
apt-get update && apt-get install -y \
  iputils-ping \
  dnsutils \
  net-tools \
  curl \
  tcpdump

# Check interfaces
ip link

# Check routes
ip route

# Capture traffic
tcpdump -i eth0 -w /tmp/capture.pcap

# Copy out
docker cp container:/tmp/capture.pcap .
```

### Network Inspection

```bash
# View all networks
docker network ls

# Inspect network
docker network inspect my-network

# See which containers are connected
docker network inspect my-network | grep -A 20 "Containers"

# Remove unused networks
docker network prune
```

---

## Security Best Practices

### 1. Isolate Sensitive Services

```yaml
# Bad: All on one network
services:
  web:
    networks: [default]
  api:
    networks: [default]
  db:
    networks: [default]

# Good: Segmented
services:
  web:
    networks: [frontend]
  api:
    networks: [frontend, backend]
  db:
    networks: [backend]  # web can't access directly
```

### 2. Use User-Defined Networks

```bash
# ❌ Default bridge (no DNS, less secure)
docker run -d nginx

# ✅ User-defined (DNS, isolated)
docker network create app-net
docker run -d --network app-net nginx
```

### 3. Limit Published Ports

```bash
# ❌ Exposes to all interfaces
docker run -p 3306:3306 mysql

# ✅ Bind to localhost only
docker run -p 127.0.0.1:3306:3306 mysql
```

### 4. Enable Encryption (Overlay)

```bash
docker network create -d overlay --opt encrypted secure-net
```

---

## Advanced: Custom CNI Plugins

Docker supports **CNI** (Container Network Interface) plugins.

```bash
# Example: Use Calico for advanced NetworkPolicies
docker network create \
  --driver=calico \
  --ipam-driver=calico-ipam \
  calico-net
```

---

## Summary

You've mastered:

- ✅ All Docker network drivers (bridge, host, overlay, macvlan)
- ✅ DNS and service discovery
- ✅ Overlay networks with VXLAN
- ✅ Network namespaces and isolation
- ✅ Container communication patterns
- ✅ Docker Compose networking
- ✅ Performance tuning and troubleshooting

**Next**: [Kubernetes Networking](../04-kubernetes-networking/README.md) | [Back to Main](../README.md)
