# DNS Deep Dive: usage in K8s, Cloud, and Web

"It's always DNS." - ancient DevOps proverb.

## 1. How DNS Works (The recursive journey)

1. **Client**: "What is google.com?" checks local `/etc/hosts`.
2. **Resolver (ISP/8.8.8.8)**: Checks cache. If missing...
3. **Root Server (.)**: "I don't know, ask the COM TLD server."
4. **TLD Server (.com)**: "Ask Google's Name Server (ns1.google.com)."
5. **Authoritative Server**: "It is 142.250.190.46."

## 2. Key Record Types

- **A**: Maps Hostname -> IPv4 (e.g., api.app.com -> 1.2.3.4)
- **AAAA**: Maps Hostname -> IPv6
- **CNAME**: Maps Hostname -> Hostname (e.g., <www.app.com> -> app.com). *Cannot be used on Root domain*.
- **MX**: Mail Exchange (Email routing)
- **TXT**: Verification strings (SPF, Google Site Verification)
- **NS**: Name Server (Delegation)

## 3. DNS in Kubernetes (CoreDNS)

Inside a pod, names look like this: `my-svc.my-ns.svc.cluster.local`.

- **my-svc**: Service Name
- **my-ns**: Namespace
- **svc**: Resource type
- **cluster.local**: Cluster domain

**Debugging Pod DNS**:

```bash
# Don't use ping for DNS debug, use nslookup or dig
kubectl exec -it my-pod -- nslookup myservice
```

If `nslookup` fails but IP connectivity works, CoreDNS is likely effectively unreachable or crashing.

## 4. TTL (Time To Live)

The caching duration.

- **Low TTL (60s)**: Good for failover/migration. Higher load on servers.
- **High TTL (24h)**: Good for static infra. Hard to rollback changes quickly.
