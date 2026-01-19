# Networking Mastery Showcase 🌐

> The A-Z Networking Bible for DevOps, Cloud, Kafka, and AI Engineers.

This repository demystifies the invisible plumbing that powers modern infrastructure. From the basics of TCP/IP to the extreme speeds of InfiniBand for AI clusters.

## 📚 Module Index

### 1. [Fundamentals](./01-fundamentals/README.md)

Start here. The things you think you know, but probably don't.

- **[IP Addressing & Subnetting](./01-fundamentals/ip-addressing.md)**: CIDR, Public vs Private, Avoiding overlaps.
- **[DNS Deep Dive](./01-fundamentals/dns-deep-dive.md)**: A, CNAME, Recursive lookups, and why it's always DNS.
- **[OSI & Protocols](./01-fundamentals/README.md)**: TCP vs UDP, QUIC, and debugging.

### 2. [Security & Access](./02-security-access/README.md) (Implicit)

- **[Firewalls & WAF](./02-security-access/firewalls.md)**: Stateful vs Stateless, Network Policies.
- **[VPN Tunneling](./02-security-access/vpn-tunneling.md)**: Site-to-Site, OpenVPN, WireGuard.
- **[CDNs](./02-security-access/cdn-caching.md)**: Edge caching, invalidation, and geo-blocking.

### 3. [Docker Networking](./03-docker-networking/README.md)

- Bridge, Host, Overlay, and Macvlan drivers explained.
- **[Lab](./03-docker-networking/lab/docker-compose.yml)**: Hands-on Docker Compose network isolation.

### 4. [Kubernetes Networking](./04-kubernetes-networking/README.md)

- CNI plugins (Calico vs Cilium).
- Services (ClusterIP, NodePort, LB) and Ingress.
- The "Flat Network" model.

### 5. [Cloud Networking](./05-cloud-networking/README.md)

- **AWS**: VPC, Subnets, Gateways.
- **Azure**: VNet, Global Peering.
- **GCP**: Global VPCs.

### 6. [Managed K8s (EKS/AKS/GKE)](./06-managed-k8s-networking/README.md)

- CNI nuances: AWS VPC CNI vs Azure CNI vs Kubenet vs GKE VPC-native.
- Dealing with IP exhaustion.

### 7. [Kafka Networking](./07-kafka-networking/README.md)

- The definitive guide to `ADVERTISED_LISTENERS`.
- Cross-cluster mirroring.

### 8. [AI & HPC Networking](./08-ai-networking/README.md)

- RDMA, InfiniBand, and RoCE.
- Moving terabytes of gradients with GPU-Direct.

---
*Created by Ramchandra Chintala*
