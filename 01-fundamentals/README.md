# Networking Fundamentals: The Complete Foundation

> Master the invisible infrastructure that powers every application, from your laptop to global cloud deployments.

## Table of Contents

1. [OSI Model Deep Dive](#osi-model-deep-dive)
2. [TCP vs UDP Internals](#tcp-vs-udp-internals)
3. [Routing & Packet Forwarding](#routing--packet-forwarding)
4. [NAT (Network Address Translation)](#nat-network-address-translation)
5. [Packet Capture & Analysis](#packet-capture--analysis)
6. [Network Performance Metrics](#network-performance-metrics)
7. [ARP & Layer 2 Attacks](#arp--layer-2-attacks)
8. [MTU & MSS Tuning](#mtu--mss-tuning)

---

## OSI Model Deep Dive

The OSI model isn't just theory—it's your debugging framework.

### Complete 7-Layer Breakdown

```mermaid
graph TD
    A[Layer 7: Application] -->|HTTP, DNS, SSH| B[Layer 6: Presentation]
    B -->|Encryption, Compression| C[Layer 5: Session]
    C -->|Session Management| D[Layer 4: Transport]
    D -->|TCP/UDP Segments| E[Layer 3: Network]
    E -->|IP Packets| F[Layer 2: Data Link]
    F -->|Ethernet Frames| G[Layer 1: Physical]
```

| Layer | Name | Protocol Example | DevOps Context | Debug Tools | Failure Symptoms |
|-------|------|------------------|----------------|-------------|------------------|
| 7 | Application | HTTP, gRPC, Kafka, DNS | API 503, Slow queries | `curl`, `dig`, Postman | "Service Unavailable" |
| 6 | Presentation | SSL/TLS, JSON, Protobuf | Certificate errors | `openssl s_client` | "SSL Handshake Failed" |
| 5 | Session | NetBIOS, RPC | Session timeout | - | "Session Expired" |
| 4 | Transport | TCP, UDP, QUIC | Port closed, retries | `netstat`, `ss`, `lsof` | "Connection Refused" |
| 3 | Network | IP, ICMP, BGP | Routing loops | `ping`, `traceroute`, `mtr` | "No Route to Host" |
| 2 | Data Link | Ethernet, ARP, VLAN | MAC conflicts, switch issues | `arp -a`, `tcpdump` | Packet loss |
| 1 | Physical | Fiber, Cat6, WiFi | Cable unplugged | Cable tester | "Network Unreachable" |

### Real-World Debugging Example

**Problem**: Application can't reach database.

```bash
# Layer 1: Is the cable plugged in?
ip link show eth0   # State: UP?

# Layer 2: Can we resolve MAC address?
arp -n 10.0.1.5
ping -c 1 10.0.1.5

# Layer 3: Can we route to the host?
traceroute 10.0.1.5
ip route get 10.0.1.5

# Layer 4: Is the port listening?
nc -zv 10.0.1.5 5432
nmap -p 5432 10.0.1.5

# Layer 7: Can we authenticate?
psql -h 10.0.1.5 -U admin -d mydb
```

---

## TCP vs UDP Internals

### TCP: The Reliable Protocol

**Three-Way Handshake**:

```
Client          Server
  |--- SYN ----->|
  |<-- SYN-ACK --|
  |--- ACK ----->|
  [Connection Established]
```

**Key Features**:

- **Flow Control**: Window size prevents sender from overwhelming receiver
- **Congestion Control**: Slow start, congestion avoidance (TCP Cubic, BBR)
- **Retransmission**: Automatic retry on packet loss

**TCP States**:

```bash
# View TCP connections and their states
ss -tan

# States you'll see:
# LISTEN       - Server waiting for connections
# SYN-SENT     - Client sent SYN, waiting for SYN-ACK
# ESTABLISHED  - Connection active
# FIN-WAIT-1   - Connection closing
# TIME-WAIT    - Waiting to ensure remote received FIN
# CLOSE-WAIT   - Remote closed, local app hasn't closed yet
```

**TIME_WAIT Problem**:

```bash
# Too many connections in TIME_WAIT can exhaust ports
ss -tan | grep TIME-WAIT | wc -l

# Solution: Tune kernel parameters
sysctl -w net.ipv4.tcp_tw_reuse=1
sysctl -w net.ipv4.tcp_fin_timeout=30
```

### UDP: Fast but Unreliable

**No Handshake**:

```
Client          Server
  |--- DATA ---->|
  [No ACK, Fire and Forget]
```

**Use Cases**:

- **DNS** (53): Small queries, can retry
- **DHCP** (67/68): Bootstrap protocol
- **SNMP** (161): Monitoring, loss acceptable
- **Streaming**: RTP/RTSP (VoIP, Video)
- **Gaming**: Low latency > reliability

### QUIC & HTTP/3

Built on UDP to bypass TCP limitations:

- **0-RTT Handshake**: Faster than TCP
- **Per-Stream Flow Control**: No head-of-line blocking
- **Built-in Encryption**: TLS 1.3 mandatory

```bash
# Check if site supports HTTP/3
curl --http3 -I https://www.google.com
```

---

## Routing & Packet Forwarding

### Routing Table Basics

```bash
# View routing table
ip route show

# Example output:
# default via 192.168.1.1 dev eth0         # Default gateway
# 10.0.0.0/16 dev docker0 proto kernel     # Docker network
# 192.168.1.0/24 dev eth0 proto kernel     # Local subnet
```

### Static vs Dynamic Routing

**Static Route Example**:

```bash
# Add route to 10.20.0.0/16 via gateway 192.168.1.254
ip route add 10.20.0.0/16 via 192.168.1.254

# Make it persistent (Ubuntu)
cat >> /etc/netplan/01-netcfg.yaml <<EOF
routes:
  - to: 10.20.0.0/16
    via: 192.168.1.254
EOF
```

**Dynamic Routing Protocols**:

- **BGP** (Border Gateway Protocol): Internet backbone, multi-AS
- **OSPF** (Open Shortest Path First): Enterprise, fast convergence
- **EIGRP** (Cisco proprietary): Legacy enterprise

### Packet Forwarding Decision Tree

```mermaid
graph TD
    A[Packet Arrives] --> B{Destination IP}
    B -->|Local| C[Deliver to App]
    B -->|Remote| D{Route Exists?}
    D -->|Yes| E[Forward to Next Hop]
    D -->|No| F[Send to Default Gateway]
    F --> G{Default Route?}
    G -->|Yes| E
    G -->|No| H[Drop Packet, ICMP Error]
```

---

## NAT (Network Address Translation)

### Why NAT Exists

- **IPv4 Exhaustion**: Only ~4.3 billion addresses
- **Security**: Hide internal network structure

### Types of NAT

#### 1. SNAT (Source NAT) / PAT (Port Address Translation)

Outbound traffic from private to public.

```bash
# iptables rule for SNAT
iptables -t nat -A POSTROUTING -s 10.0.0.0/24 -o eth0 -j MASQUERADE

# Traffic flow:
# Internal: 10.0.0.5:45678 -> Google:443
# External: 203.0.113.5:12345 -> Google:443 (NAT translates)
```

#### 2. DNAT (Destination NAT)

Inbound traffic to internal server (Port Forwarding).

```bash
# Forward external :80 to internal web server
iptables -t nat -A PREROUTING -p tcp --dport 80 -j DNAT --to-destination 10.0.0.10:80

# Traffic flow:
# External: Client -> 203.0.113.5:80
# Internal: Client -> 10.0.0.10:80 (NAT translates)
```

#### 3. Full NAT (Load Balancer Style)

Both source and destination are translated.

### NAT Traversal Problems

**Issue**: Client behind NAT A can't connect to server behind NAT B.

**Solutions**:

- **STUN** (Session Traversal Utilities for NAT): Discover public IP
- **TURN** (Traversal Using Relays): Relay server
- **ICE** (Interactive Connectivity Establishment): Tries STUN, falls back to TURN

```bash
# Test NAT type with STUN
stunclient stun.l.google.com:19302
```

---

## Packet Capture & Analysis

### tcpdump: The Swiss Army Knife

```bash
# Capture all traffic on eth0
tcpdump -i eth0

# Capture only HTTP traffic
tcpdump -i eth0 'tcp port 80'

# Capture and save to file
tcpdump -i eth0 -w capture.pcap

# Read from file
tcpdump -r capture.pcap

# Advanced: Capture DNS queries only
tcpdump -i eth0 'udp port 53 and udp[10:2] = 0x0001'

# Capture specific host
tcpdump -i eth0 host 10.0.1.5

# Exclude SSH noise
tcpdump -i eth0 'not port 22'
```

### Wireshark Filters

```
# HTTP POST requests
http.request.method == "POST"

# TCP retransmissions (performance issue!)
tcp.analysis.retransmission

# TLS handshake failures
ssl.handshake_type == 1 && ssl.alert_message

# DNS queries for specific domain
dns.qry.name contains "example.com"
```

### Real Scenario: Debugging Slow API

```bash
# 1. Capture traffic during slow period
tcpdump -i eth0 'host api.example.com' -w slow.pcap

# 2. Open in Wireshark, check:
# - TCP Window Size (flow control)
# - Retransmissions (packet loss)
# - Time between request and response (server slow?)

# 3. Use tshark for CLI analysis
tshark -r slow.pcap -T fields -e frame.time_relative -e ip.src -e ip.dst -e tcp.analysis.ack_rtt
```

---

## Network Performance Metrics

### Key Metrics

| Metric | Definition | Good Value | Measurement |
|--------|------------|------------|-------------|
| **Latency** | Time for packet to travel | <50ms (same region) | `ping` |
| **Jitter** | Variance in latency | <10ms | `mtr` |
| **Bandwidth** | Maximum throughput | Depends on link | `iperf3` |
| **Packet Loss** | % of packets dropped | <0.1% | `mtr`, `ping` |
| **Throughput** | Actual data transferred | Close to bandwidth | `iperf3` |

### Testing Tools

```bash
# Latency and packet loss
ping -c 100 google.com

# Advanced: mtr (combines ping + traceroute)
mtr --report google.com

# Bandwidth test (requires iperf3 server)
# Server:
iperf3 -s

# Client:
iperf3 -c server-ip

# UDP test with packet loss measurement
iperf3 -c server-ip -u -b 100M
```

### Identifying Bottlenecks

```bash
# Check interface statistics
ip -s link show eth0

# TX/RX errors, drops, overruns indicate issues

# Check network buffers
ss -tm

# Monitor network usage
nload
iftop
```

---

## ARP & Layer 2 Attacks

### ARP (Address Resolution Protocol)

Maps IP -> MAC on local network.

```bash
# View ARP cache
arp -n

# Example:
# 192.168.1.1  00:11:22:33:44:55  router
# 192.168.1.10 aa:bb:cc:dd:ee:ff  server
```

### ARP Spoofing Attack

**Attack**: Hacker sends fake ARP replies claiming to be the gateway.

```bash
# Attacker sends:
# "Hey everyone, 192.168.1.1 (gateway) is at MY_MAC_ADDRESS"

# Victims update ARP cache:
# 192.168.1.1  ATTACKER_MAC  <-- Wrong!

# Now all traffic goes through attacker (MITM)
```

**Defense**:

```bash
# Static ARP entries (manual, doesn't scale)
arp -s 192.168.1.1 00:11:22:33:44:55

# Dynamic ARP Inspection (Switch feature)
# Validates ARP packets against DHCP snooping table
```

---

## MTU & MSS Tuning

### Definitions

- **MTU** (Maximum Transmission Unit): Max packet size on link (default: 1500 bytes for Ethernet)
- **MSS** (Maximum Segment Size): Max TCP payload (MTU - IP header - TCP header = 1460 bytes)

### Path MTU Discovery

```bash
# Test if large packets can reach host
ping -M do -s 1472 google.com  # 1472 + 28 = 1500

# If it fails, reduce:
ping -M do -s 1400 google.com

# Permanent fix: Adjust MTU
ip link set dev eth0 mtu 1400
```

### Jumbo Frames

- **MTU**: 9000 bytes
- **Use Case**: High-throughput private networks (storage, HPC)
- **Requirements**: All devices in path must support

```bash
# Enable jumbo frames
ip link set dev eth0 mtu 9000
```

### PMTUD Black Hole

**Problem**: Firewall drops ICMP "Fragmentation Needed" messages.

**Symptom**: Small packets work, large packets (HTTPS, SCP) hang.

**Fix**:

```bash
# Clamp MSS at router/firewall
iptables -A FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu
```

---

## Troubleshooting Cheat Sheet

```bash
# Network is slow
mtr --report server-ip          # Find hop with packet loss
iperf3 -c server-ip              # Test bandwidth

# Can't connect to service
ping server-ip                   # Layer 3 reachable?
nc -zv server-ip port            # Layer 4 port open?
telnet server-ip port            # Alternative

# DNS not working
dig example.com                  # Query DNS
cat /etc/resolv.conf             # Check DNS servers
nslookup example.com 8.8.8.8     # Try Google DNS

# Intermittent connection drops
tcpdump -i eth0 'tcp[tcpflags] & tcp-rst != 0'  # Capture RST packets

# Verify routing
ip route get 8.8.8.8             # Check route to Google DNS
traceroute -n 8.8.8.8            # See path
```

---

## Summary

You've learned:

- ✅ OSI model and systematic debugging
- ✅ TCP handshakes, states, and tuning
- ✅ Routing tables and packet forwarding
- ✅ NAT types (SNAT, DNAT, PAT)
- ✅ Packet capture with tcpdump/Wireshark
- ✅ Performance metrics and bottleneck identification
- ✅ ARP protocol and Layer 2 attacks
- ✅ MTU/MSS tuning for optimal performance

**Next**: [IP Addressing Deep Dive](./ip-addressing.md) | [DNS Mastery](./dns-deep-dive.md)
