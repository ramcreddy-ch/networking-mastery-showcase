# Firewalls & Access Control: Security is Networking

Allowing "All Traffic" (`0.0.0.0/0`) is a fireable offense.

## 1. Stateful vs Stateless

- **Stateful (Security Groups)**: If you allow INBOUND traffic, the OUTBOUND response is automatically allowed.
  - *Example*: AWS Security Groups.
- **Stateless (NACLs)**: You must explicitly allow both INBOUND request and OUTBOUND response.
  - *Example*: AWS Network Access Control Lists (Subnet level).

## 2. Web Application Firewall (WAF)

Operates at Layer 7 (HTTP).

- Blocks **SQL Injection** (`' OR 1=1`).
- Blocks **XSS** (Cross-Site Scripting).
- Rate limits IP addresses (DDoS protection).
- *Providers*: AWS WAF, Cloudflare, Akamai.

## 3. Kubernetes Network Policies

By default, all pods can talk to all pods. Network Policies lock this down.
**Default Deny All Example**:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
```

(Requires a CNI like Calico or Cilium to enforce).

## 4. DMZ (Demilitarized Zone)

A sub-network that exposes external-facing services (Load Balancers, Bastion Hosts) to the untrusted internet, while keeping the rest of the network (Databases) internal and isolated.
