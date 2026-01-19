# Firewalls & Access Control: Multi-Layer Defense

> Security is not optional. Allowing `0.0.0.0/0` is a CVE waiting to happen.

## Table of Contents

1. [Firewall Types & Layers](#firewall-types--layers)
2. [Stateful vs Stateless](#stateful-vs-stateless)
3. [Cloud Firewalls (SG, NACL, NSG)](#cloud-firewalls-sg-nacl-nsg)
4. [Web Application Firewall (WAF)](#web-application-firewall-waf)
5. [iptables Deep Dive](#iptables-deep-dive)
6. [Kubernetes Network Policies](#kubernetes-network-policies)
7. [Zero Trust Architecture](#zero-trust-architecture)

---

## Firewall Types & Layers

| Type | Layer | Examples | Visibility |
|------|-------|----------|------------|
| **Packet Filter** | L3/L4 | iptables, pfSense | IP, Port, Protocol |
| **Stateful** | L3/L4 | AWS Security Groups | Connection state |
| **Application** | L7 | WAF, Proxy | HTTP headers, payloads |
| **NGFW** | All | Palo Alto, Fortinet | Deep packet inspection, IDS/IPS |

---

## Stateful vs Stateless

### Stateful Firewall (AWS Security Groups)

**Tracks connection state**. If you allow inbound, outbound response is automatic.

```
Rule: Allow inbound TCP port 80

Behavior:
Client:50000 → Server:80   ✅ Allowed (matches rule)
Server:80 → Client:50000   ✅ Allowed (connection tracked)
```

**Characteristics**:

- Connection aware
- Return traffic auto-allowed
- More expensive (stateful tracking)

### Stateless Firewall (AWS NACLs)

**No state tracking**. Must explicitly allow both directions.

```
Outbound rule required:
Allow TCP port 80 (inbound)
Allow TCP port 1024-65535 (outbound for ephemeral ports)
```

**Characteristics**:

- Subnet-level
- Numbered rules (processed in order)
- Must allow ephemeral ports

---

## Cloud Firewalls (SG, NACL, NSG)

### AWS Security Groups

Applied to **ENI** (Elastic Network Interface).

```hcl
# Terraform example
resource "aws_security_group" "web" {
  name = "web-sg"
  vpc_id = aws_vpc.main.id

  # Allow HTTPS from anywhere
  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  # Allow SSH from bastion only
  ingress {
    from_port       = 22
    to_port         = 22
    protocol        = "tcp"
    security_groups = [aws_security_group.bastion.id]
  }

  # Allow all outbound
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

### AWS Network ACLs

Applied to **subnet**.

```hcl
resource "aws_network_acl_rule" "allow_http" {
  network_acl_id = aws_network_acl.main.id
  rule_number    = 100
  protocol       = "tcp"
  rule_action    = "allow"
  cidr_block     = "0.0.0.0/0"
  from_port      = 80
  to_port        = 80
}

# Must also allow response
resource "aws_network_acl_rule" "allow_ephemeral" {
  network_acl_id = aws_network_acl.main.id
  rule_number    = 110
  egress         = true
  protocol       = "tcp"
  rule_action    = "allow"
  cidr_block     = "0.0.0.0/0"
  from_port      = 1024
  to_port        = 65535
}
```

### Azure NSG (Network Security Group)

Similar to AWS Security Groups but can be applied to both subnet and NIC.

```json
{
  "securityRules": [
    {
      "name": "AllowHTTPS",
      "priority": 100,
      "direction": "Inbound",
      "access": "Allow",
      "protocol": "Tcp",
      "sourcePortRange": "*",
      "destinationPortRange": "443",
      "sourceAddressPrefix": "*",
      "destinationAddressPrefix": "*"
    }
  ]
}
```

---

## Web Application Firewall (WAF)

Operates at **Layer 7** (HTTP).

### Common Protections

| Attack | WAF Rule | Example |
|--------|----------|---------|
| **SQL Injection** | Block `' OR 1=1` | `?id=1' OR '1'='1` |
| **XSS** | Block `<script>` | `<script>alert('XSS')</script>` |
| **Path Traversal** | Block `../` | `../../../etc/passwd` |
| **Rate Limit** | 1000 req/min | DDoS mitigation |

### AWS WAF Example

```hcl
resource "aws_wafv2_web_acl" "main" {
  name  = "rate-limit-acl"
  scope = "REGIONAL"

  default_action {
    allow {}
  }

  # Rate limiting rule
  rule {
    name     = "RateLimitRule"
    priority = 1

    statement {
      rate_based_statement {
        limit              = 2000
        aggregate_key_type = "IP"
      }
    }

    action {
      block {}
    }

    visibility_config {
      metric_name = "RateLimitRule"
    }
  }

  # Block known bad IPs
  rule {
    name     = "BlockBadActors"
    priority = 2

    statement {
      ip_set_reference_statement {
        arn = aws_wafv2_ip_set.bad_actors.arn
      }
    }

    action {
      block {}
    }
  }
}
```

---

## iptables Deep Dive

Linux firewall using **Netfilter** kernel module.

### Tables and Chains

```mermaid
graph LR
    A[Packet Arrives] --> B{PREROUTING}
    B --> C{Routing Decision}
    C -->|Local| D{INPUT}
    C -->|Forward| E{FORWARD}
    D --> F[Local Process]
    F --> G{OUTPUT}
    E --> H{POSTROUTING}
    G --> H
    H --> I[Network]
```

**Tables**:

- `filter`: Default. Accept/Drop packets
- `nat`: SNAT/DNAT
- `mangle`: Modify packet headers
- `raw`: Connection tracking bypass

### Common Commands

```bash
# List all rules
iptables -L -v -n

# List with line numbers
iptables -L --line-numbers

# Allow SSH
iptables -A INPUT -p tcp --dport 22 -j ACCEPT

# Allow established connections
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# Drop everything else
iptables -P INPUT DROP

# Delete rule by number
iptables -D INPUT 5

# Flush all rules
iptables -F

# Save rules (Ubuntu)
iptables-save > /etc/iptables/rules.v4

# Restore rules
iptables-restore < /etc/iptables/rules.v4
```

### Example: Basic Firewall

```bash
#!/bin/bash

# Flush existing rules
iptables -F

# Default policies: drop everything
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT

# Allow loopback
iptables -A INPUT -i lo -j ACCEPT

# Allow established connections
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# Allow SSH (from specific IP)
iptables -A INPUT -p tcp -s 203.0.113.0/24 --dport 22 -j ACCEPT

# Allow HTTP/HTTPS
iptables -A INPUT -p tcp --dport 80 -j ACCEPT
iptables -A INPUT -p tcp --dport 443 -j ACCEPT

# Allow ping
iptables -A INPUT -p icmp --icmp-type echo-request -j ACCEPT

# Log dropped packets
iptables -A INPUT -j LOG --log-prefix "iptables-dropped: "
iptables -A INPUT -j DROP

# Save
iptables-save > /etc/iptables/rules.v4
```

### NAT with iptables

```bash
# SNAT: Internal → External
iptables -t nat -A POSTROUTING -s 10.0.0.0/24 -o eth0 -j MASQUERADE

# DNAT: External → Internal (Port Forward)
iptables -t nat -A PREROUTING -p tcp --dport 8080 -j DNAT --to-destination 10.0.0.10:80
iptables -A FORWARD -p tcp -d 10.0.0.10 --dport 80 -j ACCEPT
```

---

## Kubernetes Network Policies

By default, **all pods can talk to all pods**. Network Policies lock this down.

### Deny All Traffic

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: production
spec:
  podSelector: {}  # Applies to all pods
  policyTypes:
  - Ingress
  - Egress
```

### Allow Frontend → API

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-api
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 8080
```

### Allow Egress to External API

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-egress-external-api
spec:
  podSelector:
    matchLabels:
      app: worker
  policyTypes:
  - Egress
  egress:
  - to:
    - podSelector: {}                    # Kubernetes DNS
      namespaceSelector:
        matchLabels:
          name: kube-system
    ports:
    - protocol: UDP
      port: 53
  - to:
    - ipBlock:
        cidr: 0.0.0.0/0
        except:
        - 169.254.169.254/32  # Block metadata service
    ports:
    - protocol: TCP
      port: 443
```

### Testing Network Policies

```bash
# Deploy test pod
kubectl run test-pod --image=busybox --rm -it -- sh

# Try to access API pod
wget -O- http://api-service:8080

# If NetworkPolicy is working, this should timeout
```

---

## Zero Trust Architecture

**Principle**: "Never trust, always verify."

### Traditional Model (Castle-and-Moat)

```
Perimeter Firewall → Inside = Trusted
Problem: Lateral movement after breach
```

### Zero Trust Model

```
Every request authenticated + authorized
Even internal traffic
```

### Implementation Components

1. **Identity-Based Access** (not network-based)
   - mTLS (mutual TLS)
   - Service mesh (Istio, Linkerd)

2. **Micro-Segmentation**
   - Kubernetes NetworkPolicies
   - Application-layer firewalls

3. **Continuous Verification**
   - Device posture check
   - Real-time threat detection

### Example: mTLS in Kubernetes (Istio)

```yaml
apiVersion: security.istio.io/v1beta1
kind:PeerAuthentication
metadata:
  name: default
  namespace: production
spec:
  mtls:
    mode: STRICT  # Require mTLS for all traffic
```

Now only pods with valid certificates can communicate.

---

## DMZ (Demilitarized Zone)

Architecture pattern to isolate public-facing services:

```mermaid
graph LR
    Internet -->|Untrusted| DMZ[DMZ Subnet]
    DMZ -->|Filtered| Internal[Internal Network]
    Internal -->|Protected| DB[(Database)]
    
    DMZ -.->|Reverse Proxy| Internal
    Internal .-x|No Direct Access| Internet
```

**Example**:

- **Public Subnet**: Load Balancers, Bastion Hosts
- **Private Subnet**: Application Servers, Databases

---

## Security Best Practices

### 1. Principle of Least Privilege

```bash
# ❌ BAD
iptables -A INPUT -j ACCEPT  # Allow everything

# ✅ GOOD
iptables -A INPUT -p tcp --dport 22 -s 203.0.113.0/24 -j ACCEPT
```

### 2. Defense in Depth

**Multiple layers**:

- Cloud firewall (Security Group)
- Host firewall (iptables)
- Application firewall (WAF)
- Network Policy (K8s)

### 3. Explicit Deny

```yaml
# Always end with deny-all
- Default deny NetworkPolicy
- iptables -P INPUT DROP
```

### 4. Logging & Monitoring

```bash
# iptables logging
iptables -A INPUT -j LOG --log-prefix "FIREWALL-DROP: "

# Check logs
tail -f /var/log/kern.log | grep FIREWALL-DROP
```

---

## Troubleshooting

```bash
# Check if firewall is blocking
# On server:
nc -l 8080

# On client:
nc -zv server-ip 8080

# If connection refused: Service not running
# If timeout: Firewall blocking

# Test AWS Security Group
aws ec2 describe-security-groups --group-ids sg-xxxxx

# Check iptables rules
iptables -L -v -n | grep 8080

# Temporarily disable firewall (DEBUG ONLY!)
iptables -P INPUT ACCEPT
iptables -F
```

---

## Summary

You've mastered:

- ✅ Stateful vs Stateless firewalls
- ✅ Cloud firewalls (Security Groups, NACLs, NSGs)
- ✅ Web Application Firewalls (WAF)
- ✅ iptables configuration and NAT
- ✅ Kubernetes Network Policies
- ✅ Zero Trust Architecture principles

**Next**: [VPN Tunneling](./vpn-tunneling.md) | [CDN Security](./cdn-caching.md)
