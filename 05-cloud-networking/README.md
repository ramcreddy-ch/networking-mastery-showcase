# Cloud Networking: AWS vs Azure vs GCP

Building networks that span regions and providers.

## 1. AWS VPC (Virtual Private Cloud)

- **Region scope**. Spans all Availability Zones (AZs).
- **Subnets**: Are AZ-specific. You need one per AZ for HA.
- **Gateways**:
  - **IGW (Internet Gateway)**: For Public Subnets.
  - **NAT Gateway**: For Private Subnets to reach the internet (outbound only).
- **VPC Peering**: Non-transitive. A<->B and B<->C doesn't mean A<->C. You need Transit Gateway for that.

## 2. Azure VNet (Virtual Network)

- **Global VNet Peering**: Allows peering across regions easily.
- **Subnets**: Can span the whole region (unlike AWS).
- **Network Security Groups (NSG)**: Applied to Subnets or NICs.

## 3. GCP VPC

- **Global**. A single VPC can span the entire world.
- **Subnets**: Are Regional.
- **Firewall Rules**: Applied via Tags to instances, not just IP ranges.

## 4. Hybrid Connectivity

- **Direct Connect (AWS) / ExpressRoute (Azure)**: Dedicated physical fiber from your datacenter to the cloud. Lower latency, consistent bandwidth.
- **Site-to-Site VPN**: Encrypted tunnel over public internet. Valid backup for Direct Connect.
