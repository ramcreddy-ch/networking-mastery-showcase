# Managed Kubernetes Networking: EKS, AKS, GKE

> Cloud-managed Kubernetes has opinionated networking. Learn the nuances.

## Table of Contents

1. [EKS Networking (AWS VPC CNI)](#eks-networking-aws-vpc-cni)
2. [AKS Networking (Azure CNI vs Kubenet)](#aks-networking-azure-cni-vs-kubenet)
3. [GKE Networking (VPC-Native)](#gke-networking-vpc-native)
4. [IP Management & Exhaustion](#ip-management--exhaustion)
5. [Load Balancer Comparisons](#load-balancer-comparisons)
6. [Cross-Cluster Networking](#cross-cluster-networking)

---

## EKS Networking (AWS VPC CNI)

### Default Behavior

**Pods get real VPC IPs** from the subnet.

```
Node: 10.0.1.5
  ├─ Pod 1: 10.0.1.10 (secondary IP on ENI)
  ├─ Pod 2: 10.0.1.11
  └─ Pod 3: 10.0.1.12
```

**ENI** (Elastic Network Interface) limits per instance type:

```
t3.medium: 3 ENIs × 6 IPs = 18 pods max
m5.large:  3 ENIs × 10 IPs = 30 pods max
m5.xlarge: 4 ENIs × 15 IPs = 60 pods max
```

### IP Exhaustion Problem

```bash
# Cluster: 100 nodes × 30 pods = 3,000 IPs
# Subnet: 10.0.0.0/24 = 256 IPs (251 usable)
# Result: 💥 Out of IPs!
```

### Solutions

#### 1. Prefix Delegation (Recommended)

Assign /28 blocks to nodes instead of single IPs.

```bash
kubectl set env daemonset aws-node \
  -n kube-system \
  ENABLE_PREFIX_DELEGATION=true \
  WARM_PREFIX_TARGET=1

# Now each node gets 16 IPs at once
# m5.large: 4 ENIs × 16 IPs = 64 pods
```

#### 2. Secondary CIDRs

Add more IP space to VPC.

```bash
aws ec2 associate-vpc-cidr-block \
  --vpc-id vpc-xxx \
  --cidr-block 100.64.0.0/10  # RFC 6598 (CGN range)
```

#### 3. Custom Networking

Use different subnet for pods.

```bash
kubectl set env daemonset aws-node \
  -n kube-system \
  AWS_VPC_K8S_CNI_CUSTOM_NETWORK_CFG=true

# Create ENIConfig
apiVersion: crd.k8s.amazonaws.com/v1alpha1
kind: ENIConfig
metadata:
  name: us-east-1a
spec:
  subnet: subnet-pods-1a  # Different from node subnet
  securityGroups:
  - sg-pods
```

### Security Groups for Pods

```yaml
apiVersion: vpcresources.k8s.aws/v1beta1
kind: SecurityGroupPolicy
metadata:
  name: api-pod-sg
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: api
  securityGroups:
    groupIds:
    - sg-0123456789  # Custom SG for these pods
```

**Result**: Pods get dedicated security groups (not just node SG).

---

## AKS Networking (Azure CNI vs Kubenet)

### Azure CNI (Advanced)

Pods get real VNet IPs.

```yaml
# AKS cluster with Azure CNI
resource "azurerm_kubernetes_cluster" "main" {
  name                = "prod-aks"
  location            = "eastus"
  resource_group_name = azurerm_resource_group.main.name
  
  network_profile {
    network_plugin = "azure"  # Azure CNI
    network_policy = "calico"
    
    service_cidr   = "10.96.0.0/16"
    dns_service_ip = "10.96.0.10"
  }
  
  default_node_pool {
    vnet_subnet_id = azurerm_subnet.aks.id
  }
}
```

**IP Calculation**:

```
Max Pods per Node = 30 (default)
3 Nodes × 30 Pods = 90 IPs needed
Subnet must be at least /25 (128 IPs)
```

**Pros**:

- No NAT to on-prem
- Fast (no encapsulation)

**Cons**:

- IP exhaustion risk

### Kubenet (Basic)

Pods get internal overlay IPs.

```yaml
network_profile {
  network_plugin = "kubenet"  # Overlay network
  pod_cidr       = "10.244.0.0/16"
}
```

**IP Calculation**:

```
Nodes get VNet IPs
Pods get overlay IPs (10.244.x.x)
Result: Saves VNet IPs
```

**Pros**:

- Conserves VNet IPs

**Cons**:

- NAT required for egress
- User-defined routes (UDRs) needed

### Comparison Table

| Feature | Azure CNI | Kubenet |
|---------|-----------|---------|
| **Pod IP Source** | VNet | Overlay |
| **IP Conservation** | ❌ No | ✅ Yes |
| **On-Prem Connectivity** | ✅ Direct | ❌ NAT |
| **Network Policy** | Calico/Cilium | Calico only |
| **Performance** | Fast | Slower |

---

## GKE Networking (VPC-Native)

### VPC-Native Clusters (Recommended)

Pods get IPs from **secondary range** on subnet.

```bash
gcloud container clusters create prod-gke \
  --network=prod-vpc \
  --subnetwork=gke-subnet \
  --enable-ip-alias \
  --cluster-secondary-range-name=pods \   # Secondary range for pods
  --services-secondary-range-name=services  # Secondary range for services
```

**Subnet Configuration**:

```
Primary Range:   10.0.1.0/24   (Nodes)
Secondary (Pods): 10.100.0.0/16 (Pods)
Secondary (Svcs): 10.96.0.0/16  (Services)
```

### Alias IP Ranges

```hcl
resource "google_compute_subnetwork" "gke" {
  name          = "gke-subnet"
  ip_cidr_range = "10.0.1.0/24"  # Nodes
  region        = "us-central1"
  network       = google_compute_network.main.id
  
  secondary_ip_range {
    range_name    = "pods"
    ip_cidr_range = "10.100.0.0/16"  # 65k pod IPs
  }
  
  secondary_ip_range {
    range_name    = "services"
    ip_cidr_range = "10.96.0.0/16"  # Service VIPs
  }
}
```

### Private GKE Clusters

Nodes have only private IPs.

```bash
gcloud container clusters create private-gke \
  --enable-private-nodes \
  --enable-private-endpoint \  # Control plane private too
  --master-ipv4-cidr=172.16.0.0/28 \
  --enable-ip-alias
```

**Access**:

```bash
# From VPC (e.g., bastion host)
kubectl get nodes

# From internet (requires Cloud NAT for egress)
gcloud compute routers create nat-router \
  --network=prod-vpc \
  --region=us-central1

gcloud compute routers nats create nat-config \
  --router=nat-router \
  --region=us-central1 \
  --auto-allocate-nat-external-ips \
  --nat-all-subnet-ip-ranges
```

---

## IP Management & Exhaustion

### IP Planning Best Practices

```
Production Cluster:
├─ Nodes: Start with 10, max 100
├─ Pods per node: 30 (default)
├─ Total pods: 100 nodes × 30 = 3,000
└─ Subnet size: /20 (4,096 IPs) minimum

Formula:
Required IPs = (Nodes × Pods/Node) + Nodes + Buffer
```

### EKS IP Calculator

```python
def calculate_eks_ips(nodes, pods_per_node):
    # Each pod needs 1 IP
    pod_ips = nodes * pods_per_node
    
    # Nodes need IPs too
    node_ips = nodes
    
    # AWS reserves 5 IPs per subnet
    aws_reserved = 5
    
    # 20% buffer for scaling
    buffer = (pod_ips + node_ips) * 0.2
    
    total = pod_ips + node_ips + aws_reserved + buffer
    
    # Calculate required CIDR
    import math
    cidr_suffix = 32 - math.ceil(math.log2(total))
    
    return {
        'total_ips_needed': int(total),
        'recommended_cidr': f'/{ cidr_suffix}'
    }

# Example
calculate_eks_ips(100, 30)
# {'total_ips_needed': 3725, 'recommended_cidr': '/20'}
```

---

## Load Balancer Comparisons

### AWS Load Balancer Controller

**ALB** (Application Load Balancer):

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api-ingress
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip  # Route to pod IPs directly
spec:
  rules:
  - host: api.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 8080
```

**NLB** (Network Load Balancer):

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api-nlb
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
    service.beta.kubernetes.io/aws-load-balancer-scheme: "internet-facing"
spec:
  type: LoadBalancer
  selector:
    app: api
  ports:
  - port: 80
    targetPort: 8080
```

### Azure Load Balancer

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api-service
  annotations:
    service.beta.kubernetes.io/azure-load-balancer-internal: "false"
spec:
  type: LoadBalancer
  selector:
    app: api
  ports:
  - port: 80
    targetPort: 8080
```

### GCP Global Load Balancer

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: global-ingress
  annotations:
    kubernetes.io/ingress.global-static-ip-name: "gke-static-ip"
    networking.gke.io/managed-certificates: "api-cert"
spec:
  rules:
  - host: api.example.com
    http:
      paths:
      - path: /*
        pathType: ImplementationSpecific
        backend:
          service:
            name: api-service
            port:
              number: 8080
```

**Result**: Anycast IP routes users to nearest cluster worldwide.

---

## Cross-Cluster Networking

### Multi-Cluster Services (GKE)

```bash
# Enable multi-cluster services
gcloud container fleet multi-cluster-services enable

# Register clusters
gcloud container fleet memberships register cluster-us \
  --gke-cluster=us-central1/prod-us

gcloud container fleet memberships register cluster-eu \
  --gke-cluster=europe-west1/prod-eu
```

**ServiceExport**:

```yaml
apiVersion: net.gke.io/v1
kind: ServiceExport
metadata:
  name: api-service
  namespace: production
```

**Result**: `api-service.production.svc.clusterset.local` routes to nearest cluster.

### AWS Cloud Map (EKS)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api-service
  annotations:
    external-dns.alpha.kubernetes.io/hostname: api.internal.example.com
spec:
  type: ClusterIP
```

Integrated with **AWS Cloud Map** for service discovery across VPCs.

---

## Summary

You've mastered:

- ✅ EKS (AWS VPC CNI, prefix delegation, custom networking)
- ✅ AKS (Azure CNI vs Kubenet trade-offs)
- ✅ GKE (VPC-native clusters, private clusters, Cloud NAT)
- ✅ IP planning and exhaustion mitigation
- ✅ Load balancer types (ALB, NLB, Global LB)
- ✅ Cross-cluster networking (multi-cluster services)

**Next**: [Kafka Networking](../07-kafka-networking/README.md) | [Back to Main](../README.md)
