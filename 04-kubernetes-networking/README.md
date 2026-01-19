# Kubernetes Networking: The Production Deep Dive

> If you think Docker networking is complex, welcome to distributed systems at scale.

## Table of Contents

1. [The Kubernetes Network Model](#the-kubernetes-network-model)
2. [CNI Plugins Compared](#cni-plugins-compared)
3. [Services & Load Balancing](#services--load-balancing)
4. [Ingress Controllers](#ingress-controllers)
5. [Network Policies](#network-policies)
6. [Service Mesh (Istio/Linkerd)](#service-mesh-istiolinkerd)
7. [kube-proxy Modes](#kube-proxy-modes)
8. [Advanced Debugging](#advanced-debugging)

---

## The Kubernetes Network Model

Kubernetes mandates:

1. **All pods** can communicate with **all pods** without NAT
2. **All nodes** can communicate with **all pods** without NAT
3. **Same IP**: IP a pod sees for itself = IP others see

```mermaid
graph TB
    subgraph "Node 1"
        Pod1[Pod A<br/>10.244.1.5]
        Pod2[Pod B<br/>10.244.1.6]
    end
    
    subgraph "Node 2"
        Pod3[Pod C<br/>10.244.2.5]
        Pod4[Pod D<br/>10.244.2.6]
    end
    
    Pod1 -.->|Direct Communication| Pod3
    Pod1 -.->|No NAT| Pod4
    Pod2 -.->|Flat Network| Pod3
```

**Key Insight**: Kubernetes doesn't implement networking—it delegates to **CNI plugins**.

---

## CNI Plugins Compared

**CNI** (Container Network Interface): Standard for container networking.

| Plugin | Routing Method | NetworkPolicy | Performance | Use Case |
|--------|----------------|---------------|-------------|----------|
| **Calico** | BGP / VXLAN | ✅ Yes | Fast | Enterprise standard |
| **Cilium** | eBPF | ✅ Yes | Very Fast | Modern, observability |
| **Flannel** | VXLAN | ❌ No | Medium | Simple clusters |
| **Weave** | VXLAN | ✅ Yes | Medium | Easy setup |
| **AWS VPC CNI** | Native VPC | ❌ No | Very Fast | EKS (pods get real IPs) |

### Calico

**Architecture**: Uses **BGP** (Border Gateway Protocol) to distribute routes.

```bash
# Install Calico
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.26.0/manifests/calico.yaml

# Check installation
kubectl get pods -n kube-system | grep calico

# View routes
calicoctl node status

# Example output:
# Peer address     AS Num  Status
# 10.0.1.5         64512   up
# 10.0.1.6         64512   up
```

**How It Works**:

```
Node 1: Pod (10.244.1.5)
  ↓ Node 1 routing table: 10.244.1.0/24 → local
  ↓ BGP advertises: "I have 10.244.1.0/24"
  ↓
Node 2: Pod (10.244.2.5)
  ↓ Node 2 learns via BGP: 10.244.1.0/24 via Node 1
  ↓ Direct routing (no encapsulation needed)
```

### Cilium (eBPF-Based)

**eBPF** = Extended Berkeley Packet Filter. Runs code **in the kernel** without kernel modules.

```bash
# Install Cilium
helm repo add cilium https://helm.cilium.io/
helm install cilium cilium/cilium --namespace kube-system

# Check status
cilium status

# View connectivity
cilium connectivity test
```

**Advantages**:

- **No iptables**: Faster than kube-proxy
- **Deep observability**: See pod-to-pod traffic in real-time
- **Advanced L7 policies**: HTTP-aware

```bash
# Cilium Hubble (observability)
cilium hubble ui

# View live traffic
hubble observe --namespace default
```

### AWS VPC CNI

Pods get **real VPC IPs** (not overlay).

```yaml
# Each pod consumes an ENI secondary IP
Node: 10.0.1.5
Pod 1: 10.0.1.10  (from ENI secondary IP pool)
Pod 2: 10.0.1.11
```

**Pros**:

- High throughput (no encapsulation)
- Pods accessible from RDS, other AWS services

**Cons**:

- IP exhaustion (limited IPs per instance type)

**Solution**: **Prefix Delegation** (assign /28 blocks instead of single IPs)

```bash
kubectl set env daemonset aws-node \
  -n kube-system \
  ENABLE_PREFIX_DELEGATION=true
```

---

## Services & Load Balancing

Services provide **stable IPs** for ephemeral pods.

### ClusterIP (Internal)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-api
spec:
  type: ClusterIP
  selector:
    app: api
  ports:
  - port: 8080
    targetPort: 8080
```

**Result**:

- Service gets a virtual IP (e.g., `10.96.0.10`)
- DNS: `my-api.default.svc.cluster.local`
- kube-proxy load balances to pod IPs

```bash
# Query service
kubectl get svc my-api

# Get endpoints (actual pod IPs)
kubectl get endpoints my-api
```

### NodePort

Opens port on **every node** (30000-32767).

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-api
spec:
  type: NodePort
  selector:
    app: api
  ports:
  - port: 8080
    targetPort: 8080
    nodePort: 30080  # Optional, auto-assigned if omitted
```

**Access**:

```bash
# From outside cluster
curl http://<any-node-ip>:30080
```

**Use Case**: Quick external access for testing.

### LoadBalancer

Provisions cloud load balancer (AWS ALB/NLB, Azure LB, GCP LB).

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-api
spec:
  type: LoadBalancer
  selector:
    app: api
  ports:
  - port: 80
    targetPort: 8080
```

**Result**:

```bash
kubectl get svc my-api
# EXTERNAL-IP: a1b2c3d4.us-east-1.elb.amazonaws.com
```

**Traffic Flow**:

```
Internet
  ↓
Cloud Load Balancer (ALB)
  ↓
NodePort (30080) on Nodes
  ↓
Pod IPs (8080)
```

### ExternalName

DNS alias for external service.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-db
spec:
  type: ExternalName
  externalName: db.external.com
```

```bash
# Inside cluster
nslookup external-db
# Returns: db.external.com
```

---

## Ingress Controllers

**Layer 7** (HTTP) routing. One load balancer for many services.

```mermaid
graph LR
    Internet --> LB[Cloud LB]
    LB --> IC[Ingress Controller<br/>Nginx/Traefik]
    IC -->|/api| API[API Service]
    IC -->|/web| WEB[Web Service]
    IC -->|docs.example.com| DOCS[Docs Service]
```

### Nginx Ingress

```bash
# Install
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm install ingress-nginx ingress-nginx/ingress-nginx
```

### Ingress Resource

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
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
  - host: web.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-service
            port:
              number: 80
  tls:
  - hosts:
    - api.example.com
    secretName: api-tls-secret
```

**Result**:

- `https://api.example.com` → api-service:8080
- `https://web.example.com` → web-service:80

### SSL/TLS with Cert-Manager

```bash
# Install cert-manager
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.13.0/cert-manager.yaml

# Create ClusterIssuer (Let's Encrypt)
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: admin@example.com
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
    - http01:
        ingress:
          class: nginx
```

Add annotation to Ingress:

```yaml
metadata:
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
```

Certificates auto-renew!

---

## Network Policies

**Firewall rules for pods**.

### Default Deny All

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: production
spec:
  podSelector: {}  # All pods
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
  name: allow-external-api
spec:
  podSelector:
    matchLabels:
      app: worker
  policyTypes:
  - Egress
  egress:
  # Allow DNS
  - to:
    - namespaceSelector:
        matchLabels:
          name: kube-system
    ports:
    - protocol: UDP
      port: 53
  # Allow external API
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
kubectl run test --image=busybox --rm -it -- sh

# Try to access restricted service
wget -O- http://api-service:8080

# Should timeout if policy blocks
```

---

## Service Mesh (Istio/Linkerd)

**Sidecar proxy** in every pod for advanced traffic management.

### Istio Architecture

```mermaid
graph TB
    subgraph "Pod"
        App[Application<br/>:8080]
        Envoy[Envoy Proxy<br/>Sidecar]
    end
    
    App -.->|127.0.0.1| Envoy
    Envoy -->|mTLS| OtherPods[Other Pods]
    
    ControlPlane[Istiod<br/>Control Plane] -.->|Config| Envoy
```

### Installation

```bash
# Install Istio
curl -L https://istio.io/downloadIstio | sh -
cd istio-*
export PATH=$PWD/bin:$PATH

istioctl install --set profile=demo -y

# Enable sidecar injection
kubectl label namespace default istio-injection=enabled
```

### Features

#### 1. Mutual TLS (mTLS)

```yaml
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: production
spec:
  mtls:
    mode: STRICT  # All traffic encrypted
```

#### 2. Traffic Splitting (Canary)

```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: api-canary
spec:
  hosts:
  - api-service
  http:
  - match:
    - headers:
        user:
          exact: beta-tester
    route:
    - destination:
        host: api-service
        subset: v2
  - route:
    - destination:
        host: api-service
        subset: v1
      weight: 90
    - destination:
        host: api-service
        subset: v2
      weight: 10  # 10% canary traffic
```

#### 3. Circuit Breaking

```yaml
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: api-circuit-breaker
spec:
  host: api-service
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        http1MaxPendingRequests: 50
        maxRequestsPerConnection: 2
    outlierDetection:
      consecutiveErrors: 5
      interval: 30s
      baseEjectionTime: 30s
```

---

## kube-proxy Modes

kube-proxy implements **Service load balancing**.

### 1. iptables Mode (Default)

```bash
# View service rules
iptables-save | grep my-service

# Example:
# -A KUBE-SERVICES -d 10.96.0.10/32 -p tcp --dport 8080 -j KUBE-SVC-ABC123
# -A KUBE-SVC-ABC123 -m statistic --mode random --probability 0.33 -j KUBE-SEP-POD1
# -A KUBE-SVC-ABC123 -m statistic --mode random --probability 0.50 -j KUBE-SEP-POD2
# -A KUBE-SVC-ABC123 -j KUBE-SEP-POD3
```

**Pros**: Battle-tested  
**Cons**: Doesn't scale beyond ~5000 services

### 2. IPVS Mode (Faster)

```bash
# Enable IPVS mode
kubectl edit cm kube-proxy -n kube-system

# Change:
mode: "ipvs"

# Restart kube-proxy
kubectl delete pods -n kube-system -l k8s-app=kube-proxy

# View IPVS rules
ipvsadm -Ln
```

**Pros**: Better performance, more load balancing algorithms  
**Cons**: Requires IPVS kernel modules

### 3. eBPF Mode (Cilium)

No kube-proxy needed. Cilium replaces it entirely.

```bash
# Install Cilium without kube-proxy
helm install cilium cilium/cilium \
  --set kubeProxyReplacement=strict
```

**Pros**: Highest performance  
**Cons**: Requires modern kernel (5.10+)

---

## Advanced Debugging

### Pod Can't Reach Service

```bash
# 1. Check service exists
kubectl get svc my-service

# 2. Check endpoints (are pods registered?)
kubectl get endpoints my-service

# If no endpoints:
# - Pods not running?
# - Label selector mismatch?

# 3. Test DNS
kubectl run test --image=busybox --rm -it -- nslookup my-service

# 4. Test direct to pod IP
kubectl get pods -o wide
kubectl run test --image=busybox --rm -it -- wget -O- http://<pod-ip>:8080
```

### CoreDNS Issues

```bash
# Check CoreDNS pods
kubectl get pods -n kube-system -l k8s-app=kube-dns

# View logs
kubectl logs -n kube-system -l k8s-app=kube-dns

# Test from pod
kubectl exec -it my-pod -- cat /etc/resolv.conf
# Should show: nameserver 10.96.0.10

# Test resolution
kubectl exec -it my-pod -- nslookup kubernetes.default
```

### Network Policy Blocking Traffic

```bash
# List policies
kubectl get networkpolicies

# Describe policy
kubectl describe networkpolicy my-policy

# Test connectivity
kubectl run test --image=nicolaka/netshoot --rm -it -- bash

# Inside container:
curl http://api-service:8080  # Should timeout if blocked
```

### kube-proxy Issues

```bash
# Check kube-proxy logs
kubectl logs -n kube-system -l k8s-app=kube-proxy

# Common issues:
# - "Failed to sync iptables rules"
# - "Unable to connect to apiserver"

# Restart kube-proxy
kubectl delete pods -n kube-system -l k8s-app=kube-proxy
```

---

## Performance Tuning

### Optimize Pod Network

```yaml
# Use host network for maximum performance (no network namespace)
spec:
  hostNetwork: true
```

⚠️ **Warning**: Bypasses Network Policies, port conflicts possible.

### Reduce DNS Lookups

```yaml
# Increase ndots (default 5 is high)
spec:
  dnsConfig:
    options:
    - name: ndots
      value: "2"
```

### Use Local Traffic Policy

```yaml
# Only route to pods on same node (avoids cross-node hop)
spec:
  externalTrafficPolicy: Local
```

---

## Summary

You've mastered:

- ✅ Kubernetes flat network model
- ✅ CNI plugins (Calico, Cilium, AWS VPC CNI)
- ✅ Services (ClusterIP, NodePort, LoadBalancer)
- ✅ Ingress controllers and SSL/TLS
- ✅ Network Policies for pod isolation
- ✅ Service Mesh (Istio) for mTLS, canary, circuit breaking
- ✅ kube-proxy modes (iptables, IPVS, eBPF)
- ✅ Advanced debugging and performance tuning

**Next**: [Cloud Networking](../05-cloud-networking/README.md) | [Back to Main](../README.md)
