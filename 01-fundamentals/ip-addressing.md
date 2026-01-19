# IP Addressing & Subnetting: Stop Guessing CIDRs

Understanding IP addressing is non-negotiable for configuring VPCs, Kubernetes Service ranges, and Firewall rules.

## 1. CIDR (Classless Inter-Domain Routing)

The suffix `/xx` tells you how many bits are fixed for the network.

| CIDR | Subnet Mask | Total IPs | Usable IPs | Common Use Case |
|------|-------------|-----------|------------|-----------------|
| `/32` | 255.255.255.255 | 1 | 1 | Single Host (Firewall rule) |
| `/24` | 255.255.255.0 | 256 | 254 | Standard LAN / Subnet |
| `/20` | 255.255.240.0 | 4,096 | 4,094 | AWS VPC Subnet |
| `/16` | 255.255.0.0 | 65,536 | 65,534 | Entire AWS VPC |
| `/0` | 0.0.0.0 | All | All | "Allow from Anywhere" |

**Formula**: $2^{(32 - n)} - 2$ (where n is the CIDR suffix). The `-2` is for Network Address and Broadcast Address.

## 2. Private vs Public IPs (RFC 1918)

You cannot route these over the public internet. If you see them in a public DNS record, something is wrong.

- `10.0.0.0/8` (10.0.0.0 - 10.255.255.255) -> Big Enterprise / Cloud VPCs
- `172.16.0.0/12` (172.16.0.0 - 172.31.255.255) -> Docker / AWS Default
- `192.168.0.0/16` (192.168.0.0 - 192.168.255.255) -> Home Routers

## 3. Real-World Pitfall: VPC Peering Overlap

**Scenario**: You have VPC A (`10.0.0.0/16`) and VPC B (`10.0.0.0/16`).
**Problem**: You cannot peer them. The routes conflict.
**Fix**: Plan ahead! Give Prod `10.1.0.0/16` and Dev `10.2.0.0/16`.

## 4. IPv6

- **Format**: 128-bit hex (e.g., `2001:0db8:85a3:0000:0000:8a2e:0370:7334`)
- **Why**: We ran out of IPv4.
- **K8s**: Dual-stack clusters allow both IPv4 and IPv6 communication.
