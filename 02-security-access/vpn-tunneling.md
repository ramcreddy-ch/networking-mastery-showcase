# VPN Tunneling: Connecting Worlds securely

## 1. Site-to-Site VPN

Connects an entire corporate office network to the Cloud VPC.

- **Protocol**: Usually IPsec (IKEv1/IKEv2).
- **Experience**: Users in the office can access cloud DBs directly without dialling in.
- **Cloud Components**: AWS Virtual Private Gateway (VGW) <-> Customer Gateway (CGW).

## 2. Remote Access VPN (Client-to-Site)

For individual employees working from home.

- **Protocols**:
  - **OpenVPN**: The industry standard, SSL/TLS based. High overhead but very secure.
  - **WireGuard**: Modern, kernel-level, extremely fast, smaller attack surface.
- **Zero Trust Network Access (ZTNA)**: The modern replacement. Instead of "Grant network access," it verifies "Identity + Device Health" for specific apps.

## 3. SSH Tunnels (The "Poor Man's VPN")

Useful for quick debugging.
**Local Port Forwarding**:

```bash
# Check remote DB on local 5432
ssh -L 5432:localhost:5432 user@bastion-host
```

**Bastion Hosts (Jump Boxes)**: A hardened EC2 instance in public subnet used as a gateway to private instances.

## 4. Encryption Protocols

- **IPsec**: encrypts packets at Layer 3.
- **SSL/TLS**: encrypts payload at Layer 4/7 (VPNs over HTTPS).
