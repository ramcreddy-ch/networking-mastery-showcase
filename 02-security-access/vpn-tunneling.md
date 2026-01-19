# VPN Tunneling: Secure Remote Access & Site Connectivity

> Connecting private networks across the public internet, securely.

## Table of Contents

1. [VPN Fundamentals](#vpn-fundamentals)
2. [Site-to-Site VPN](#site-to-site-vpn)
3. [Remote Access VPN](#remote-access-vpn)
4. [VPN Protocols Compared](#vpn-protocols-compared)
5. [SSH Tunnels & Port Forwarding](#ssh-tunnels--port-forwarding)
6. [Zero Trust Network Access (ZTNA)](#zero-trust-network-access-ztna)
7. [Cloud VPN (AWS, Azure, GCP)](#cloud-vpn-aws-azure-gcp)

---

## VPN Fundamentals

**Virtual Private Network**: Creates an encrypted tunnel over public internet to connect:

- Remote users → Corporate network
- Office → Cloud VPC
- Cloud → Cloud (multi-cloud)

```mermaid
graph LR
    A[User Laptop] -.->|Encrypted Tunnel| B[Internet]
    B -.-> C[VPN Gateway]
    C --> D[Corporate Network]
```

---

## Site-to-Site VPN

Connects **entire networks** together.

### Use Case

```
Office Network (192.168.1.0/24)
        ↓
    VPN Tunnel
        ↓
AWS VPC (10.0.0.0/16)
```

### IPsec Components

**Phase 1 (IKE - Internet Key Exchange)**:

- Establish secure channel
- Authenticate endpoints
- Exchange keys

**Phase 2 (IPsec)**:

- Encrypt actual data
- Create Security Associations (SAs)

### AWS Site-to-Site VPN Example

```hcl
# Customer Gateway (your router)
resource "aws_customer_gateway" "office" {
  bgp_asn    = 65000
  ip_address = "203.0.113.5"  # Your public IP
  type       = "ipsec.1"
}

# Virtual Private Gateway (AWS side)
resource "aws_vpn_gateway" "main" {
  vpc_id = aws_vpc.main.id
}

# VPN Connection
resource "aws_vpn_connection" "office_to_aws" {
  vpn_gateway_id      = aws_vpn_gateway.main.id
  customer_gateway_id = aws_customer_gateway.office.id
  type                = "ipsec.1"
  static_routes_only  = true
}

# Static route
resource "aws_vpn_connection_route" "office" {
  destination_cidr_block = "192.168.1.0/24"
  vpn_connection_id      = aws_vpn_connection.office_to_aws.id
}
```

### Configuration (StrongSwan Example)

```bash
# /etc/ipsec.conf
conn aws-vpn
    type=tunnel
    authby=secret
    left=%defaultroute                 # Local IP (auto-detect)
    leftid=203.0.113.5                # Your public IP
    leftsubnet=192.168.1.0/24         # Your local network
    right=52.94.236.1                 # AWS VPN endpoint
    rightsubnet=10.0.0.0/16           # AWS VPC CIDR
    ike=aes256-sha2_256-modp2048      # Phase 1 encryption
    esp=aes256-sha2_256               # Phase 2 encryption
    keyexchange=ikev2
    ikelifetime=28800s
    lifetime=3600s
    dpddelay=10s
    dpdtimeout=30s
    dpdaction=restart
    auto=start

# /etc/ipsec.secrets
203.0.113.5 52.94.236.1 : PSK "your-pre-shared-key"
```

```bash
# Start VPN
systemctl start strongswan
ipsec status

# Check tunnel
ipsec statusall | grep ESTABLISHED
```

---

## Remote Access VPN

Individual users dial in from anywhere.

### OpenVPN (Traditional)

**Server Setup**:

```bash
# Install
apt install openvpn easy-rsa

# Generate CA and certs
make-cadir ~/openvpn-ca
cd ~/openvpn-ca
./easyrsa init-pki
./easyrsa build-ca
./easyrsa build-server-full server nopass
./easyrsa gen-dh

# Server config (/etc/openvpn/server.conf)
port 1194
proto udp
dev tun
ca /etc/openvpn/ca.crt
cert /etc/openvpn/server.crt
key /etc/openvpn/server.key
dh /etc/openvpn/dh.pem
server 10.8.0.0 255.255.255.0  # VPN IP pool
push "route 10.0.0.0 255.255.0.0"  # Push routes to clients
keepalive 10 120
cipher AES-256-CBC
auth SHA256
user nobody
group nogroup
persist-key
persist-tun
status /var/log/openvpn-status.log
verb 3

# Start
systemctl start openvpn@server
```

**Client Config**:

```
client
dev tun
proto udp
remote vpn.example.com 1194
resolv-retry infinite
nobind
user nobody
group nogroup
persist-key
persist-tun
ca ca.crt
cert client.crt
key client.key
cipher AES-256-CBC
auth SHA256
verb 3
```

```bash
# Connect
openvpn --config client.ovpn
```

### WireGuard (Modern)

**Faster, simpler, more secure**.

**Server Setup**:

```bash
# Install
apt install wireguard

# Generate keys
wg genkey | tee privatekey | wg pubkey > publickey

# Server config (/etc/wireguard/wg0.conf)
[Interface]
Address = 10.0.0.1/24
ListenPort = 51820
PrivateKey = <SERVER_PRIVATE_KEY>

# Enable routing
PostUp = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE

[Peer]  # Client 1
PublicKey = <CLIENT_1_PUBLIC_KEY>
AllowedIPs = 10.0.0.2/32

[Peer]  # Client 2
PublicKey = <CLIENT_2_PUBLIC_KEY>
AllowedIPs = 10.0.0.3/32

# Start
wg-quick up wg0
systemctl enable wg-quick@wg0
```

**Client Config**:

```ini
[Interface]
Address = 10.0.0.2/32
PrivateKey = <CLIENT_PRIVATE_KEY>
DNS = 10.0.0.1

[Peer]
PublicKey = <SERVER_PUBLIC_KEY>
Endpoint = vpn.example.com:51820
AllowedIPs = 10.0.0.0/24, 192.168.1.0/24  # Routes via VPN
PersistentKeepalive = 25
```

```bash
# Connect
wg-quick up wg0

# Check status
wg show
```

---

## VPN Protocols Compared

| Protocol | Port | Speed | Security | Use Case |
|----------|------|-------|----------|----------|
| **IPsec** | UDP 500, 4500 | Medium | High | Site-to-Site (Enterprise) |
| **OpenVPN** | UDP/TCP 1194 | Slow | High | Remote Access (Traditional) |
| **WireGuard** | UDP 51820 | Fast | Modern | Remote Access (Modern) |
| **SSTP** | TCP 443 | Medium | High | Bypasses firewalls (Windows) |
| **L2TP/IPsec** | UDP 1701, 500 | Medium | High | Legacy mobile |

---

## SSH Tunnels & Port Forwarding

**Quick and dirty VPN alternative**.

### Local Port Forwarding

Access remote service on local port.

```bash
# Forward local 5432 → remote DB
ssh -L 5432:localhost:5432 user@bastion-host

# Now connect to localhost:5432
psql -h localhost -p 5432 -U admin
```

### Remote Port Forwarding

Expose local service to remote network.

```bash
# Make local :8080 available on remote :9090
ssh -R 9090:localhost:8080 user@public-server

# Remote users can now access http://public-server:9090
```

### Dynamic Port Forwarding (SOCKS Proxy)

```bash
# Create SOCKS proxy on local :1080
ssh -D 1080 user@bastion-host

# Configure browser to use SOCKS5 localhost:1080
# All traffic now routes through bastion
```

### SSH Jump Host (ProxyJump)

```bash
# ~/.ssh/config
Host internal-server
    HostName 10.0.1.5
    User admin
    ProxyJump bastion-host

Host bastion-host
    HostName bastion.example.com
    User admin

# Now just:
ssh internal-server
```

---

## Zero Trust Network Access (ZTNA)

**Modern replacement for VPN**.

### Traditional VPN Problem

```
VPN → Full network access
Compromised laptop → Entire network exposed
```

### ZTNA Approach

```mermaid
graph TD
    A[User] -->|1. Authenticate| B[Identity Provider]
    B -->|2. Verify Device| C[Device Posture Check]
    C -->|3. Request Access| D[ZTNA Gateway]
    D -->|4. Check Policy| E[Access Control]
    E -->|5. Grant App-Specific Access| F[Application]
    
    D -.->|No Network Access| G[Other Apps]
```

**Principles**:

- Authenticate user **and** device
- Grant access to **specific apps**, not network
- Continuous verification

### Tools

- **Cloudflare Zero Trust** (formerly Access)
- **Zscaler Private Access (ZPA)**
- **Tailscale** (Wireguard-based)

### Example: Tailscale

```bash
# Install
curl -fsSL https://tailscale.com/install.sh | sh

# Connect
tailscale up

# View network
tailscale status

# SSH to any device on tailnet
ssh admin@device-name.tailscale.net
```

---

## Cloud VPN (AWS, Azure, GCP)

### AWS VPN Options

1. **Site-to-Site VPN** (covered above)
2. **Client VPN** (managed OpenVPN)

```hcl
resource "aws_ec2_client_vpn_endpoint" "main" {
  server_certificate_arn = aws_acm_certificate.vpn.arn
  client_cidr_block      = "10.100.0.0/16"  # IP pool for clients
  
  authentication_options {
    type                       = "certificate-authentication"
    root_certificate_chain_arn = aws_acm_certificate.root.arn
  }
  
  connection_log_options {
    enabled              = true
    cloudwatch_log_group = aws_cloudwatch_log_group.vpn.name
  }
}
```

### Azure VPN Gateway

```bash
# Create VPN Gateway
az network vnet-gateway create \
  --name VPN-Gateway \
  --resource-group MyRG \
  --vnet MyVNet \
  --public-ip-addresses VPN-GW-IP \
  --gateway-type Vpn \
  --vpn-type RouteBased \
  --sku VpnGw1
```

### GCP Cloud VPN

```hcl
resource "google_compute_vpn_tunnel" "tunnel1" {
  name          = "office-to-gcp"
  peer_ip       = "203.0.113.5"  # Your public IP
  shared_secret = var.vpn_secret
  
  target_vpn_gateway = google_compute_vpn_gateway.target_gateway.id
  
  local_traffic_selector  = ["10.128.0.0/20"]  # GCP subnet
  remote_traffic_selector = ["192.168.1.0/24"] # Office subnet
}
```

---

## Performance & Troubleshooting

### Measuring VPN Performance

```bash
# Test latency
ping -c 100 10.0.0.1  # Endpoint on other side

# Test bandwidth
iperf3 -c 10.0.0.1

# Check packet loss
mtr 10.0.0.1
```

### Common Issues

#### 1. Tunnel Established but No Traffic

```bash
# Check routing
ip route show

# Ensure route exists for remote subnet
# Example: 10.0.0.0/16 via 10.8.0.1

# Fix: Add route
ip route add 10.0.0.0/16 via 10.8.0.1
```

#### 2. MTU Issues

VPN adds overhead (IPsec ~60 bytes, OpenVPN ~80 bytes).

```bash
# If large packets fail, reduce MTU
ip link set dev tun0 mtu 1400

# Or in OpenVPN config:
tun-mtu 1400
```

#### 3. DNS Not Working

```bash
# OpenVPN: Push DNS to clients
push "dhcp-option DNS 10.0.0.2"

# WireGuard client config:
DNS = 10.0.0.1
```

---

## Security Best Practices

- ✅ Use **strong encryption** (AES-256, SHA-256 minimum)
- ✅ Enable **Perfect Forward Secrecy** (PFS)
- ✅ Require **multi-factor authentication** (MFA)
- ✅ Implement **split tunneling** (only corporate traffic over VPN)
- ✅ Log all connections and monitor for anomalies
- ✅ Rotate **PSK / certificates** regularly
- ✅ Use **IKEv2** (not IKEv1)

---

## Summary

You've mastered:

- ✅ Site-to-Site VPN (IPsec, AWS/Azure/GCP)
- ✅ Remote Access VPN (OpenVPN, WireGuard)
- ✅ VPN protocol selection and trade-offs
- ✅ SSH tunneling for quick access
- ✅ Zero Trust Network Access (ZTNA)
- ✅ Cloud VPN setup and troubleshooting

**Next**: [CDN & Caching](./cdn-caching.md) | [Back to Firewalls](./firewalls.md)
