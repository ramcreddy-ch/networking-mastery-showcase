# Kubernetes Networking: The Hardest Part of K8s

If you think Docker networking is complex, welcome to the big leagues.

## 1. The "Flat Network" Model

K8s mandates:

1. All pods can communicate with all other pods without NAT.
2. All nodes can communicate with all pods without NAT.
3. The IP a pod sees for itself is the same IP others see for it.

## 2. CNI (Container Network Interface)

K8s doesn't implement the network; plugins do.

- **Calico**: Uses BGP for routing. Supports Network Policies. Standard choice.
- **Cilium**: Uses eBPF for high-performance and observability. The modern choice.
- **Flannel**: Simple overlay (VXLAN). No Network Policy support.
- **AWS VPC CNI**: Pods get real VPC IPs. Fast, but exhausts IPs quickly.

## 3. Services (Internal Load Balancing)

- **ClusterIP**: Stable internal IP. Only accessible within cluster.
- **NodePort**: Opens a port (30000-32767) on EVERY node.
- **LoadBalancer**: Provisions a cloud LB (AWS ALB / Azure LB).

## 4. Ingress (Layer 7 Routing)

Route external HTTP/S traffic to services based on Host/Path.

```mermaid
graph LR
    User -->|Internet| LB[Cloud Load Balancer]
    LB -->|NodePort| Ingress[Ingress Controller (Nginx)]
    Ingress -->|/api| SvcA[API Service]
    Ingress -->|/web| SvcB[Web Service]
```

## 5. Debugging

- **Check Endpoints**: `kubectl get endpoints my-svc` (Are pods actually registered?)
- **Check DNS**: `kubectl run -it --rm --image=busybox:1.28 dns-test -- nslookup my-svc`
- **Check Proxy**: `iptables-save | grep MY_SVC` (If using kube-proxy iptables mode).
