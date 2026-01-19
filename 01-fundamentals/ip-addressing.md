# IP Addressing Mastery: From CIDR to IPv6

> Stop guessing subnet masks. Master IP planning for VPCs, Kubernetes, and multi-cloud architectures.

## Table of Contents

1. [CIDR Notation Explained](#cidr-notation-explained)
2. [Private vs Public IP Ranges](#private-vs-public-ip-ranges)
3. [Subnetting Strategies](#subnetting-strategies)
4. [IPv4 Exhaustion & Solutions](#ipv4-exhaustion--solutions)
5. [IPv6 Deep Dive](#ipv6-deep-dive)
6. [IP Planning for Cloud & Kubernetes](#ip-planning-for-cloud--kubernetes)

---

## CIDR Notation Explained

**CIDR** (Classless Inter-Domain Routing) replaced the old Class A/B/C system.

### The Formula

CIDR `/n` means the first `n` bits are the network, remaining bits are hosts.

**Total IPs**: $2^{(32-n)}$  
**Usable IPs**: $2^{(32-n)} - 2$ (subtract network + broadcast)

### Common CIDR Blocks

| CIDR | Subnet Mask | Total IPs | Usable IPs | Common Use Case |
|------|-------------|-----------|------------|-----------------|
| `/32` | 255.255.255.255 | 1 | 1 | Single host (firewall rule) |
| `/31` | 255.255.255.254 | 2 | 2 | Point-to-point links (RFC 3021) |
| `/30` | 255.255.255.252 | 4 | 2 | Point-to-point routers |
| `/29` | 255.255.255.248 | 8 | 6 | Small office |
| `/28` | 255.255.255.240 | 16 | 14 | Kubernetes pod CIDR chunk |
| `/24` | 255.255.255.0 | 256 | 254 | Standard LAN subnet |
| `/23` | 255.255.254.0 | 512 | 510 | Large office |
| `/22` | 255.255.252.0 | 1,024 | 1,022 | AWS public subnet |
| `/20` | 255.255.240.0 | 4,096 | 4,094 | AWS private subnet |
| `/16` | 255.255.0.0 | 65,536 | 65,534 | AWS VPC, GCP subnet |
| `/12` | 255.240.0.0 | 1,048,576 | 1,048,574 | Huge enterprise |
| `/8` | 255.0.0.0 | 16,777,216 | 16,777,214 | Entire Class A |
| `/0` | 0.0.0.0 | All | All | "Allow from anywhere" |

### Binary Conversion Example

**Question**: What is `192.168.1.64/26`?

1. `/26` means first 26 bits are network
2. Binary: `11111111.11111111.11111111.11000000`
3. Decimal: `255.255.255.192`
4. Network: `192.168.1.64`
5. Broadcast: `192.168.1.127`
6. Usable Range: `192.168.1.65` - `192.168.1.126` (62 hosts)

### Quick Calculation Tricks

```bash
# Use ipcalc tool
ipcalc 10.0.0.0/20

# Output:
# Network:   10.0.0.0/20
# Netmask:   255.255.240.0
# Broadcast: 10.0.15.255
# HostMin:   10.0.0.1
# HostMax:   10.0.15.254
# Hosts/Net: 4094
```

---

## Private vs Public IP Ranges

### RFC 1918 Private Ranges

These IPs are **NOT routable** on the public internet.

| Range | CIDR | Total IPs | Typical Use |
|-------|------|-----------|-------------|
| 10.0.0.0 - 10.255.255.255 | `10.0.0.0/8` | 16,777,216 | Large enterprises, AWS VPCs |
| 172.16.0.0 - 172.31.255.255 | `172.16.0.0/12` | 1,048,576 | Docker default, medium networks |
| 192.168.0.0 - 192.168.255.255 | `192.168.0.0/16` | 65,536 | Home networks, labs |

### Special Address Ranges

| Range | Purpose |
|-------|---------|
| `127.0.0.0/8` | Loopback (`localhost`) |
| `169.254.0.0/16` | Link-local (APIPA - auto-config when DHCP fails) |
| `224.0.0.0/4` | Multicast (IPTV, routing protocols) |
| `240.0.0.0/4` | Reserved (experimental) |
| `0.0.0.0/8` | Current network |
| `255.255.255.255` | Broadcast |

### AWS Reserved IPs (Per Subnet)

AWS reserves **5 IPs** in every subnet:

```
Example: 10.0.0.0/24

Reserved:
- 10.0.0.0   (Network address)
- 10.0.0.1   (VPC router)
- 10.0.0.2   (DNS server)
- 10.0.0.3   (Future use)
- 10.0.0.255 (Broadcast)

Usable: 10.0.0.4 - 10.0.0.254 (251 IPs, not 254!)
```

---

## Subnetting Strategies

### Scenario: Split `/24` into 4 Equal Subnets

**Goal**: Divide `192.168.1.0/24` into 4 subnets.

**Math**:

- Need 4 subnets → $log_2(4) = 2$ bits
- New mask: `/24 + 2 = /26`

**Result**:

```
Subnet 1: 192.168.1.0/26   (0-63)
Subnet 2: 192.168.1.64/26  (64-127)
Subnet 3: 192.168.1.128/26 (128-191)
Subnet 4: 192.168.1.192/26 (192-255)
```

### Variable Length Subnetting (VLSM)

Different subnet sizes for different needs.

**Example**:

- Network: `10.0.0.0/16`
- Needs:
  - Data center: 1000 hosts → `/22` (1022 usable)
  - Office: 200 hosts → `/24` (254 usable)
  - Point-to-point links: 2 hosts → `/30` (2 usable)

```
10.0.0.0/22   (DC - 10.0.0.0 to 10.0.3.255)
10.0.4.0/24   (Office 1)
10.0.5.0/24   (Office 2)
10.0.6.0/30   (P2P Link 1)
10.0.6.4/30   (P2P Link 2)
...
```

---

## IPv4 Exhaustion & Solutions

### The Problem

- Only 4.3 billion IPv4 addresses
- IANA exhausted in 2011
- Regional registries running out

### Solutions

#### 1. NAT (Network Address Translation)

Allow many private IPs to share one public IP.

#### 2. CIDR (Classless Routing)

Stop wasting Class A/B/C blocks.

#### 3. IPv6 Adoption

340 undecillion addresses ($3.4 \times 10^{38}$).

---

## IPv6 Deep Dive

### Address Format

**IPv6**: 128 bits (vs IPv4's 32 bits)

```
Full:  2001:0db8:85a3:0000:0000:8a2e:0370:7334
Short: 2001:db8:85a3::8a2e:370:7334

Rules:
- Remove leading zeros: 0db8 → db8
- Replace consecutive zeros with ::: (once only)
```

### Address Types

| Type | Format | Example | Purpose |
|------|--------|---------|---------|
| Unicast | Global | `2001:db8::/32` | Internet routing |
| Link-Local | `fe80::/10` | `fe80::1` | Same network, not routed |
| Unique Local | `fc00::/7` | `fd12::1` | Private (like RFC 1918) |
| Multicast | `ff00::/8` | `ff02::1` | All nodes |
| Loopback | - | `::1` | Localhost |

### IPv6 in Kubernetes

```yaml
# Dual-stack pod
apiVersion: v1
kind: Pod
metadata:
  name: dual-stack-pod
spec:
  ipFamilies:
  - IPv4
  - IPv6
  containers:
  - name: nginx
    image: nginx
```

```bash
# Check if cluster supports IPv6
kubectl get nodes -o jsonpath='{.items[*].status.addresses[?(@.type=="InternalIP")].address}'
```

---

## IP Planning for Cloud & Kubernetes

### Multi-Cloud IP Strategy

```mermaid
graph TD
    A[Corporate: 10.0.0.0/8] --> B[AWS: 10.1.0.0/16]
    A --> C[Azure: 10.2.0.0/16]
    A --> D[GCP: 10.3.0.0/16]
    A --> E[On-Prem: 10.0.0.0/16]
```

**Critical Rule**: **NO OVERLAPPING CIDRS** if you plan to peer/connect.

### AWS VPC Best Practices

```
Production VPC: 10.1.0.0/16 (65,536 IPs)
├── AZ1 Public:  10.1.0.0/20    (4,096 IPs)
├── AZ1 Private: 10.1.16.0/20   (4,096 IPs)
├── AZ2 Public:  10.1.32.0/20   (4,096 IPs)
├── AZ2 Private: 10.1.48.0/20   (4,096 IPs)
└── Reserved:    10.1.64.0/18   (16,384 IPs for future)

Dev VPC: 10.2.0.0/16
Staging VPC: 10.3.0.0/16
```

### Kubernetes IP Planning

**3 Separate CIDRs**:

1 **Node CIDR**: Where worker nodes live (VPC subnet)
2. **Pod CIDR**: IP range for pods
3. **Service CIDR**: Virtual IPs for services

```yaml
# Example kubeadm config
apiVersion: kubeadm.k8s.io/v1beta3
kind: ClusterConfiguration
networking:
  serviceSubnet: 10.96.0.0/12    # 1M service VIPs
  podSubnet: 10.244.0.0/16       # 65k pod IPs
```

**Avoid Overlaps**:

```
VPC:      10.0.0.0/16   (Nodes)
Pods:     10.244.0.0/16 (Pods - no conflict)
Services: 10.96.0.0/12  (Virtual - no conflict)
RDS:      10.1.0.0/16   ⚠️ CONFLICT with VPC!
```

### IP Exhaustion in EKS (AWS VPC CNI)

**Problem**: Each pod consumes a VPC IP.

```
Cluster: 100 nodes × 30 pods = 3,000 IPs needed
Subnet: 10.0.0.0/24 = only 251 usable IPs
Result: 💥 Out of IPs!
```

**Solutions**:

1. **Secondary CIDRs** (adds more IP space to VPC)

   ```bash
   aws ec2 associate-vpc-cidr-block --vpc-id vpc-xxx --cidr-block 100.64.0.0/10
   ```

2. **Prefix Delegation** (assign /28 chunks to nodes instead of individual IPs)

   ```bash
   # Each node gets 16 IPs at once
   kubectl set env daemonset aws-node -n kube-system ENABLE_PREFIX_DELEGATION=true
   ```

3. **Custom Networking** (use different subnet for pods)

---

## Real-World Pitfalls

### 1. VPC Peering Overlap

**Bad**:

```
VPC-A: 10.0.0.0/16
VPC-B: 10.0.0.0/16  ← Same range!
Result: Cannot peer. Routing conflict.
```

**Good**:

```
VPC-A: 10.1.0.0/16
VPC-B: 10.2.0.0/16  ← Non-overlapping
```

### 2. Too Small Subnet

**Bad**:

```
EKS Node Subnet: 10.0.1.0/28  (14 IPs)
Result: Can fit only ~2-3 nodes. No room to scale.
```

**Good**:

```
EKS Node Subnet: 10.0.0.0/20  (4,094 IPs)
```

### 3. Hard-Coded IPs

**Bad**:

```python
DB_HOST = "10.0.5.23"  # IP changes if instance replaced
```

**Good**:

```python
DB_HOST = "db.internal.example.com"  # DNS resolves correctly
```

---

## CLI Cheat Sheet

```bash
# Calculate subnet details
ipcalc 192.168.1.0/24

# Find IP address of interface
ip addr show eth0

# Check routing for specific IP
ip route get 8.8.8.8

# Scan subnet for live hosts
nmap -sn 192.168.1.0/24

# Find public IP
curl ifconfig.me
dig +short myip.opendns.com @resolver1.opendns.com

# Test if IP is reachable
ping -c 4 192.168.1.1

# IPv6 ping
ping6 ::1
```

---

## Summary

You've mastered:

- ✅ CIDR notation and quick calculations
- ✅ Private vs public IP ranges
- ✅ Subnetting strategies (fixed and VLSM)
- ✅ IPv6 addressing and dual-stack
- ✅ IP planning for multi-cloud and Kubernetes
- ✅ Common pitfalls (overlaps, exhaustion, hard-coding)

**Next**: [DNS Deep Dive](./dns-deep-dive.md) | [Back to Fundamentals](./README.md)
