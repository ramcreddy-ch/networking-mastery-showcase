# DNS Mastery: From Basics to Production Debugging

> "It's always DNS" - Every DevOps Engineer

## Table of Contents

1. [How DNS Works (Complete Flow)](#how-dns-works-complete-flow)
2. [Record Types Deep Dive](#record-types-deep-dive)
3. [DNS in Kubernetes (CoreDNS)](#dns-in-kubernetes-coredns)
4. [TTL Strategy & Cache Poisoning](#ttl-strategy--cache-poisoning)
5. [DNSSEC & Security](#dnssec--security)
6. [Advanced Debugging](#advanced-debugging)

---

## How DNS Works (Complete Flow)

### The Recursive Journey

```mermaid
sequenceDiagram
    participant Client
    participant Resolver
    participant Root
    participant TLD
    participant Auth
    
    Client->>Resolver: What is example.com?
    Resolver->>Root: Where is .com?
    Root-->>Resolver: Ask TLD server 192.5.6.30
    Resolver->>TLD: Where is example.com?
    TLD-->>Resolver: Ask ns1.example.com (93.184.216.34)
    Resolver->>Auth: What is example.com?
    Auth-->>Resolver: 93.184.216.34
    Resolver-->>Client: 93.184.216.34 (cached for TTL)
```

### The 13 Root Servers

| Letter | Operator | Locations (Anycast) |
|--------|----------|---------------------|
| A | Verisign | 500+ worldwide |
| B | USC-ISI | 7 locations |
| ... | ... | ... |
| M | WIDE Project | 10 locations |

**Fun Fact**: There aren't actually 13 physical servers—there are hundreds using anycast routing.

### Query Types

- **Recursive**: Client asks resolver, resolver does all the work
- **Iterative**: Client asks server, server says "ask this other server instead"

```bash
# Recursive query (default for dig)
dig example.com

# Iterative query (trace the path)
dig +trace example.com
```

---

## Record Types Deep Dive

### A & AAAA (Address Records)

```bash
# IPv4
example.com.  300  IN  A  93.184.216.34

# IPv6
example.com.  300  IN  AAAA  2606:2800:220:1:248:1893:25c8:1946
```

### CNAME (Canonical Name)

**Alias** for another name.

```bash
www.example.com.  300  IN  CNAME  example.com.
```

**⚠️ Restrictions**:

- Cannot exist at root (`@`)
- Cannot coexist with other records

```bash
# ❌ BAD
example.com.  IN  CNAME  otherdomain.com
example.com.  IN  MX     mail.example.com

# ✅ GOOD
www.example.com.  IN  CNAME  otherdomain.com
```

### ALIAS / ANAME (Cloudflare/AWS)

Like CNAME but works at root and flattens to A record.

```bash
# Route 53 Alias (not standard DNS)
example.com.  IN  ALIAS  d111111abcdef8.cloudfront.net
```

### MX (Mail Exchange)

```bash
example.com.  300  IN  MX  10 mail1.example.com.
example.com.  300  IN  MX  20 mail2.example.com.
#                      ^^ Priority (lower = higher priority)
```

### TXT (Text)

Arbitrary text. Used for:

- SPF (email anti-spam)
- DKIM (email signing)
- Domain verification (Google, Let's Encrypt)

```bash
example.com.  IN  TXT  "v=spf1 include:_spf.google.com ~all"
example.com.  IN  TXT  "google-site-verification=..."
```

### NS (Name Server)

Delegates subdomain to different DNS servers.

```bash
example.com.       IN  NS  ns1.example.com.
subdomain.example. IN  NS  ns1.cloudflare.com.
```

### SRV (Service)

Specifies hostname and port for services.

```bash
_service._proto.name.  TTL  class  SRV  priority weight port target

# Example: Minecraft server
_minecraft._tcp.example.com.  86400  IN  SRV  0 5 25565 mc.example.com.
```

### CAA (Certification Authority Authorization)

Controls which CAs can issue SSL certificates.

```bash
example.com.  IN  CAA  0 issue "letsencrypt.org"
example.com.  IN  CAA  0 issuewild ";"  # Disallow wildcard certs
```

---

## DNS in Kubernetes (CoreDNS)

### Service Discovery Format

```
<service>.<namespace>.svc.<cluster-domain>

# Example:
my-api.default.svc.cluster.local
```

### Pod DNS

```
<pod-ip-with-dashes>.<namespace>.pod.<cluster-domain>

# Pod IP: 10.244.1.5
10-244-1-5.default.pod.cluster.local
```

### CoreDNS ConfigMap

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: coredns
  namespace: kube-system
data:
  Corefile: |
    .:53 {
        errors
        health
        kubernetes cluster.local in-addr.arpa ip6.arpa {
           pods insecure
           fallthrough in-addr.arpa ip6.arpa
        }
        forward . /etc/resolv.conf  # Upstream DNS
        cache 30
        loop
        reload
        loadbalance
    }
```

### Debugging Pod DNS

```bash
# Check DNS config
kubectl exec -it my-pod -- cat /etc/resolv.conf

# Expected:
# nameserver 10.96.0.10  # ClusterIP of kube-dns service
# search default.svc.cluster.local svc.cluster.local cluster.local
# options ndots:5

# Test name resolution
kubectl exec -it my-pod -- nslookup kubernetes.default

# Should resolve to Kubernetes API service
```

### Common Issues

#### 1. CoreDNS Pods Not Running

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns

# If CrashLoopBackOff, check logs:
kubectl logs -n kube-system -l k8s-app=kube-dns
```

#### 2. Pod Can't Resolve External Domains

```bash
# Test:
kubectl exec my-pod -- nslookup google.com

# If fails, check CoreDNS forward:
kubectl edit cm coredns -n kube-system

# Ensure "forward . /etc/resolv.conf" or "forward . 8.8.8.8"
```

#### 3. Slow DNS Resolution

```bash
# Increase cache time
kubectl edit cm coredns -n kube-system

# Change:
cache 30  →  cache 300
```

---

## TTL Strategy & Cache Poisoning

### Time To Live (TTL)

How long a record is cached before re-querying.

```bash
example.com.  3600  IN  A  93.184.216.34
#             ^^^^ TTL in seconds (1 hour)
```

**Trade-offs**:

| TTL | Pros | Cons |
|-----|------|------|
| **Short (60s)** | Fast failover, easy rollback | High DNS query load, costs |
| **Long (86400s)** | Low query load, resilient | Slow propagation, stuck on bad IPs |

### DNS Caching Hierarchy

```
Browser Cache (Chrome: 60s default)
  ↓
OS Cache (systemd-resolved, dnsmasq)
  ↓
Resolver Cache (ISP, 8.8.8.8)
  ↓
Authoritative Server (your DNS provider)
```

### Cache Poisoning Attack

**Attack**: Hacker sends fake DNS response before real one arrives.

```
1. Client asks: "What is bank.com?"
2. Attacker intercepts, responds first: "1.2.3.4" (malicious)
3. Client caches wrong IP for TTL duration
```

**Defense**: **DNSSEC**

---

## DNSSEC & Security

### What is DNSSEC?

Cryptographically signs DNS records to prevent tampering.

```bash
# Check if domain uses DNSSEC
dig example.com +dnssec

# Look for RRSIG (signature) records
```

### How It Works

```mermaid
graph LR
    A[Client] -->|Query example.com| B[Resolver]
    B -->|Get A record + signature| C[example.com NS]
    B -->|Verify signature| D[.com TLD DNSKEY]
    D -->|Verify| E[Root DNSKEY]
```

### Enable DNSS EC (Example: Cloudflare)

```bash
# 1. Generate keys
dnssec-keygen -a RSASHA256 -b 2048 -n ZONE example.com

# 2. Add DS record to parent (.com registry)
# 3. Enable in Cloudflare dashboard

# 4. Verify
dig @8.8.8.8 example.com +dnssec +multiline
```

### DNS over HTTPS (DoH) & DNS over TLS (DoT)

**Problem**: DNS queries are plaintext → ISP can snoop.

**Solution**: Encrypt DNS queries.

```bash
# Use Cloudflare DoH
curl -H 'accept: application/dns-json' 'https://1.1.1.1/dns-query?name=example.com&type=A'

# Configure systemd-resolved for DoT
[Resolve]
DNS=1.1.1.1#cloudflare-dns.com
DNSOverTLS=yes
```

---

## Advanced Debugging

### Using dig (The DNS Swiss Army Knife)

```bash
# Basic query
dig example.com

# Query specific record type
dig example.com MX
dig example.com AAAA

# Query specific nameserver
dig @8.8.8.8 example.com

# Short output
dig +short example.com

# Trace full resolution path
dig +trace example.com

# Reverse DNS lookup
dig -x 8.8.8.8

# Check TTL
dig example.com | grep -i ttl

# Query all records
dig example.com ANY
```

### Using nslookup (Legacy but Common)

```bash
# Basic query
nslookup example.com

# Query specific server
nslookup example.com 8.8.8.8

# Check MX
nslookup -type=MX example.com

# Reverse lookup
nslookup 93.184.216.34
```

### Using host (Simple)

```bash
# A record
host example.com

# MX record
host -t MX example.com

# All records
host -a example.com
```

### DNS Performance Testing

```bash
# Measure query time
dig example.com | grep "Query time"

# Benchmark multiple queries
for i in {1..100}; do dig +stats example.com | grep "Query time"; done | awk '{sum+=$4; count++} END {print "Average: " sum/count " ms"}'

# Test different resolvers
for ns in 8.8.8.8 1.1.1.1 208.67.222.222; do
  echo "Resolver: $ns"
  dig @$ns example.com | grep "Query time"
done
```

### DNS Propagation Check

```bash
# Check globally
dig @a.root-servers.net example.com
dig @8.8.8.8 example.com
dig @1.1.1.1 example.com

# Online tools:
# https://www.whatsmydns.net/
# https://dnschecker.org/
```

### Common Failure Scenarios

#### SERVFAIL

```bash
dig example.com

# ;; Got answer:
# ;; ->>HEADER<<- opcode: QUERY, status: SERVFAIL

# Causes:
# - DNSSEC validation failed
# - Upstream server down
# - Misconfigured NS records
```

#### NXDOMAIN

```bash
# ;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN

# Domain doesn't exist
```

#### Timeout

```bash
# ;; connection timed out; no servers could be reached

# Causes:
# - Firewall blocking UDP/53 or TCP/53
# - DNS server unreachable
```

---

## Real-World Scenarios

### 1. Migration with Zero Downtime

```bash
# Day 0: Set TTL low (300s = 5 min)
example.com.  300  IN  A  1.2.3.4   # Old server

# Day 1: Update to new server
example.com.  300  IN  A  5.6.7.8   # New server

# Wait 5 minutes for caches to expire

# Day 2: Verify old server has no traffic
# Day 3: Increase TTL back to 3600s
```

### 2. Split-Horizon DNS

**Use Case**: Internal users resolve to private IP, external users to public IP.

**Implementation**:

- **Internal DNS** (Bind, PowerDNS): `app.example.com → 10.0.1.5`
- **External DNS** (Cloudflare): `app.example.com → 203.0.113.10`

### 3. GeoDNS (Route 53, Cloudflare)

Route users to nearest server based on geography.

```bash
# US users: us.example.com
# EU users: eu.example.com
# Global:   example.com (geolocation-based)
```

---

## Security Checklist

- ✅ Enable **DNSSEC** on domains
- ✅ Use **DoH/DoT** for clients
- ✅ Set **CAA records** to restrict certificate issuance
- ✅ Monitor for **DNS hijacking** (compare with expected IPs)
- ✅ Use **split-horizon** to hide internal infrastructure
- ✅ Rate-limit queries to prevent **DNS amplification DDoS**

---

## Summary

You've mastered:

- ✅ Complete DNS resolution flow (recursive + iterative)
- ✅ All major record types (A, CNAME, MX, TXT, SRV, CAA)
- ✅ Kubernetes CoreDNS internals and debugging
- ✅ TTL strategy and cache poisoning defense
- ✅ DNSSEC, DoH, and DoT for security
- ✅ Advanced troubleshooting with dig, nslookup, host

**Next**: [Back to Fundamentals](./README.md) | [IP Addressing](./ip-addressing.md)
