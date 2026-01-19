# Managed K8s Networking: EKS vs AKS vs GKE

When you buy K8s from a cloud provider, the network is the most opinionated part.

## 1. Amazon EKS (Elastic Kubernetes Service)

- **Plugin**: AWS VPC CNI (default).
- **Behavior**: Pods get real VPC IPs.
- **Pros**: High throughput. Pods are first-class VPC citizens (can be seen by RDS directly).
- **Cons**: IP Exhaustion. A pod consumes 1 IP. If your subnet is small (`/24`), you run out of IPs fast.
- **Fix**: Use "Custom Networking" (secondary CIDRs) or "Prefix Delegation" to assign IPs to nodes in blocks.

## 2. Azure AKS (Azure Kubernetes Service)

- **Plugin 1: Azure CNI** (Advanced)
  - Pods get real VNet IPs. Similar to AWS.
  - No NAT required to reach on-prem.
  - *Risk*: IP exhaustion.
- **Plugin 2: Kubenet** (Basic)
  - Pods get internal overlay IPs.
  - NAT is used for outbound traffic.
  - Saves VNet IPs, but slightly simpler + slower.

## 3. Google GKE (Google Kubernetes Engine)

- **VPC-Native (Alias IPs)**: The modern standard.
  - Secondary ranges on subnets are used for Pods.
  - Separation of generic host traffic and pod traffic network-wise.
- **Global LBs**: GKE Ingress can provision a Global Anycast IP, routing users to the nearest cluster worldwide.
