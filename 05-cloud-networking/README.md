# Cloud Networking: AWS, Azure, GCP Deep Dive

> Multi-cloud mastery: Build networks that span regions and providers.

## Table of Contents

1. [AWS VPC Architecture](#aws-vpc-architecture)
2. [Azure Virtual Networks](#azure-virtual-networks)
3. [GCP VPC (Global by Default)](#gcp-vpc-global-by-default)
4. [Hybrid Connectivity](#hybrid-connectivity)
5. [Multi-Cloud Networking](#multi-cloud-networking)
6. [Transit Gateways & Hubs](#transit-gateways--hubs)
7. [PrivateLink & VPC Endpoints](#privatelink--vpc-endpoints)
8. [Cost Optimization](#cost-optimization)

---

## AWS VPC Architecture

### VPC Fundamentals

**VPC** = Virtual Private Cloud. Isolated network in AWS.

```hcl
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true
  
  tags = {
    Name = "production-vpc"
  }
}
```

### Subnets (AZ-Specific)

```hcl
# Public subnet (has route to Internet Gateway)
resource "aws_subnet" "public_az1" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.1.0/24"
  availability_zone = "us-east-1a"
  
  tags = {
    Name = "public-az1"
  }
}

# Private subnet (no direct internet)
resource "aws_subnet" "private_az1" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.10.0/24"
  availability_zone = "us-east-1a"
  
  tags = {
    Name = "private-az1"
  }
}
```

### Internet Gateway (IGW)

```hcl
resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id
}

# Route table for public subnet
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id
  
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }
}

resource "aws_route_table_association" "public_az1" {
  subnet_id      = aws_subnet.public_az1.id
  route_table_id = aws_route_table.public.id
}
```

### NAT Gateway

Allows private subnet to reach internet (outbound only).

```hcl
# Elastic IP for NAT Gateway
resource "aws_eip" "nat" {
  domain = "vpc"
}

# NAT Gateway in public subnet
resource "aws_nat_gateway" "main" {
  allocation_id = aws_eip.nat.id
  subnet_id     = aws_subnet.public_az1.id
}

# Route table for private subnet
resource "aws_route_table" "private" {
  vpc_id = aws_vpc.main.id
  
  route {
    cidr_block     = "0.0.0.0/0"
    nat_gateway_id = aws_nat_gateway.main.id
  }
}
```

**Cost Note**: NAT Gateway costs $0.045/hour + $0.045/GB. Consider NAT Instance for dev environments.

### VPC Peering

Connect two VPCs.

```hcl
resource "aws_vpc_peering_connection" "prod_to_dev" {
  vpc_id        = aws_vpc.prod.id
  peer_vpc_id   = aws_vpc.dev.id
  auto_accept   = true
  
  tags = {
    Name = "prod-to-dev-peering"
  }
}

# Add routes in both VPCs
resource "aws_route" "prod_to_dev" {
  route_table_id            = aws_route_table.prod.id
  destination_cidr_block    = "10.1.0.0/16"  # Dev VPC CIDR
  vpc_peering_connection_id = aws_vpc_peering_connection.prod_to_dev.id
}
```

**Limitations**:

- **Non-transitive**: A↔B, B↔C doesn't mean A↔C
- **No overlapping CIDRs**: 10.0.0.0/16 cannot peer with 10.0.0.0/16

### Transit Gateway

**Solves**: VPC peering doesn't scale (N² connections).

```hcl
resource "aws_ec2_transit_gateway" "main" {
  description = "Central hub for all VPCs"
  
  default_route_table_association = "enable"
  default_route_table_propagation = "enable"
}

# Attach VPCs
resource "aws_ec2_transit_gateway_vpc_attachment" "prod" {
  subnet_ids         = [aws_subnet.private_az1.id]
  transit_gateway_id = aws_ec2_transit_gateway.main.id
  vpc_id             = aws_vpc.prod.id
}

resource "aws_ec2_transit_gateway_vpc_attachment" "dev" {
  subnet_ids         = [aws_subnet.dev_private.id]
  transit_gateway_id = aws_ec2_transit_gateway.main.id
  vpc_id             = aws_vpc.dev.id
}
```

**Result**: All VPCs can communicate through TGW (hub-and-spoke).

```mermaid
graph TB
    TGW[Transit Gateway]
    VPC1[Prod VPC] --> TGW
    VPC2[Dev VPC] --> TGW
    VPC3[Staging VPC] --> TGW
    OnPrem[On-Premises] --> TGW
```

---

## Azure Virtual Networks

### VNet Fundamentals

```hcl
resource "azurerm_virtual_network" "main" {
  name                = "prod-vnet"
  address_space       = ["10.0.0.0/16"]
  location            = "eastus"
  resource_group_name = azurerm_resource_group.main.name
}

# Subnet
resource "azurerm_subnet" "web" {
  name                 = "web-subnet"
  resource_group_name  = azurerm_resource_group.main.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = ["10.0.1.0/24"]
}
```

### Global VNet Peering

**Advantage**: Can peer across regions easily.

```hcl
resource "azurerm_virtual_network_peering" "east_to_west" {
  name                      = "east-to-west"
  resource_group_name       = azurerm_resource_group.main.name
  virtual_network_name      = azurerm_virtual_network.east.name
  remote_virtual_network_id = azurerm_virtual_network.west.id
  
  allow_forwarded_traffic   = true
  allow_gateway_transit     = false
}

# Reverse peering (required)
resource "azurerm_virtual_network_peering" "west_to_east" {
  name                      = "west-to-east"
  resource_group_name       = azurerm_resource_group.main.name
  virtual_network_name      = azurerm_virtual_network.west.name
  remote_virtual_network_id = azurerm_virtual_network.east.id
  
  allow_forwarded_traffic = true
}
```

### Network Security Groups (NSGs)

```hcl
resource "azurerm_network_security_group" "web" {
  name                = "web-nsg"
  location            = "eastus"
  resource_group_name = azurerm_resource_group.main.name
  
  security_rule {
    name                       = "AllowHTTPS"
    priority                   = 100
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "443"
    source_address_prefix      = "*"
    destination_address_prefix = "*"
  }
  
  security_rule {
    name                       = "AllowSSH"
    priority                   = 110
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "22"
    source_address_prefix      = "203.0.113.0/24"  # Bastion only
    destination_address_prefix = "*"
  }
}

# Associate with subnet
resource "azurerm_subnet_network_security_group_association" "web" {
  subnet_id                 = azurerm_subnet.web.id
  network_security_group_id = azurerm_network_security_group.web.id
}
```

---

## GCP VPC (Global by Default)

### Global VPC

**Key Difference**: One VPC spans the entire world.

```hcl
resource "google_compute_network" "main" {
  name                    = "prod-vpc"
  auto_create_subnetworks = false  # Use custom subnets
}

# Subnet in us-central1
resource "google_compute_subnetwork" "us_central1" {
  name          = "us-central1-subnet"
  ip_cidr_range = "10.0.1.0/24"
  region        = "us-central1"
  network       = google_compute_network.main.id
}

# Subnet in europe-west1
resource "google_compute_subnetwork" "europe_west1" {
  name          = "europe-west1-subnet"
  ip_cidr_range = "10.0.2.0/24"
  region        = "europe-west1"
  network       = google_compute_network.main.id
}
```

**Result**: VMs in USA and Europe can communicate without peering!

### Firewall Rules (Tag-Based)

```hcl
resource "google_compute_firewall" "allow_http" {
  name    = "allow-http"
  network = google_compute_network.main.name
  
  allow {
    protocol = "tcp"
    ports    = ["80", "443"]
  }
  
  source_ranges = ["0.0.0.0/0"]
  target_tags   = ["web-server"]  # Only applies to instances with this tag
}

resource "google_compute_firewall" "allow_ssh" {
  name    = "allow-ssh"
  network = google_compute_network.main.name
  
  allow {
    protocol = "tcp"
    ports    = ["22"]
  }
  
  source_ranges = ["35.235.240.0/20"]  # GCP IAP range
  target_tags   = ["ssh-access"]
}
```

### Shared VPC

One VPC, multiple projects can use it.

```hcl
# Host project
resource "google_compute_shared_vpc_host_project" "host" {
  project = "host-project-id"
}

# Attach service project
resource "google_compute_shared_vpc_service_project" "service" {
  host_project    = google_compute_shared_vpc_host_project.host.project
  service_project = "service-project-id"
}
```

**Use Case**: Central network team manages VPC, app teams use it.

---

## Hybrid Connectivity

### AWS Direct Connect

Dedicated fiber from on-prem to AWS. **Not** over internet.

```hcl
# Virtual Interface
resource "aws_dx_gateway" "main" {
  name            = "prod-dx-gateway"
  amazon_side_asn = 64512
}

# Associate with VPC
resource "aws_dx_gateway_association" "main" {
  dx_gateway_id         = aws_dx_gateway.main.id
  associated_gateway_id = aws_vpn_gateway.main.id
}
```

**Benefits**:

- Predictable bandwidth (1 Gbps, 10 Gbps)
- Lower latency (<10ms vs 50ms over internet)
- Consistent performance

**Cost**: $0.30/hour (1 Gbps) + $0.02/GB outbound

### Azure ExpressRoute

```hcl
resource "azurerm_express_route_circuit" "main" {
  name                  = "prod-expressroute"
  resource_group_name   = azurerm_resource_group.main.name
  location              = "eastus"
  service_provider_name = "Equinix"
  peering_location      = "Silicon Valley"
  bandwidth_in_mbps     = 1000
  
  sku {
    tier   = "Standard"
    family = "MeteredData"
  }
}
```

### GCP Cloud Interconnect

```bash
# Dedicated Interconnect (10 Gbps or 100 Gbps)
gcloud compute interconnects attachments create on-prem \
  --region=us-central1 \
  --router=cloud-router \
  --interconnect=my-interconnect
```

---

## Multi-Cloud Networking

### Cross-Cloud VPN

Connect AWS ↔ Azure or AWS ↔ GCP.

**Example: AWS ↔ Azure**

1. **AWS Side**: Site-to-Site VPN
2. **Azure Side**: VPN Gateway

```hcl
# Azure VPN Gateway
resource "azurerm_virtual_network_gateway" "vpn" {
  name                = "azure-vpn-gw"
  location            = "eastus"
  resource_group_name = azurerm_resource_group.main.name
  
  type     = "Vpn"
  vpn_type = "RouteBased"
  
  ip_configuration {
    subnet_id            = azurerm_subnet.gateway.id
    public_ip_address_id = azurerm_public_ip.vpn.id
  }
}

# Local Network Gateway (represents AWS)
resource "azurerm_local_network_gateway" "aws" {
  name                = "aws-gateway"
  location            = "eastus"
  resource_group_name = azurerm_resource_group.main.name
  
  gateway_address = "52.94.236.1"  # AWS VPN endpoint
  address_space   = ["10.0.0.0/16"]  # AWS VPC CIDR
}

# VPN Connection
resource "azurerm_virtual_network_gateway_connection" "aws_to_azure" {
  name                = "aws-to-azure"
  location            = "eastus"
  resource_group_name = azurerm_resource_group.main.name
  
  type                       = "IPsec"
  virtual_network_gateway_id = azurerm_virtual_network_gateway.vpn.id
  local_network_gateway_id   = azurerm_local_network_gateway.aws.id
  
  shared_key = var.vpn_psk
}
```

---

## Transit Gateways & Hubs

### AWS Transit Gateway (TGW)

**Use Case**: Connect 100+ VPCs, on-prem, and remote offices.

```hcl
# Fine-grained routing with route tables
resource "aws_ec2_transit_gateway_route_table" "prod" {
  transit_gateway_id = aws_ec2_transit_gateway.main.id
  
  tags = {
    Name = "prod-rt"
  }
}

# Isolate prod from dev
resource "aws_ec2_transit_gateway_route_table" "dev" {
  transit_gateway_id = aws_ec2_transit_gateway.main.id
  
  tags = {
    Name = "dev-rt"
  }
}

# Prod can reach on-prem
resource "aws_ec2_transit_gateway_route" "prod_to_onprem" {
  destination_cidr_block         = "192.168.0.0/16"
  transit_gateway_attachment_id  = aws_ec2_transit_gateway_vpc_attachment.vpn.id
  transit_gateway_route_table_id = aws_ec2_transit_gateway_route_table.prod.id
}
```

### Azure Virtual WAN

```hcl
resource "azurerm_virtual_wan" "main" {
  name                = "prod-vwan"
  resource_group_name = azurerm_resource_group.main.name
  location            = "eastus"
}

resource "azurerm_virtual_hub" "eastus" {
  name                = "eastus-hub"
  resource_group_name = azurerm_resource_group.main.name
  location            = "eastus"
  virtual_wan_id      = azurerm_virtual_wan.main.id
  address_prefix      = "10.100.0.0/23"
}
```

---

## PrivateLink & VPC Endpoints

### AWS PrivateLink

Access AWS services **without internet**.

```hcl
# Interface endpoint for S3
resource "aws_vpc_endpoint" "s3" {
  vpc_id            = aws_vpc.main.id
  service_name      = "com.amazonaws.us-east-1.s3"
  vpc_endpoint_type = "Interface"
  
  subnet_ids = [
    aws_subnet.private_az1.id,
    aws_subnet.private_az2.id
  ]
  
  security_group_ids = [
    aws_security_group.vpc_endpoint.id
  ]
}

# Gateway endpoint (no cost for S3/DynamoDB)
resource "aws_vpc_endpoint" "s3_gateway" {
  vpc_id       = aws_vpc.main.id
  service_name = "com.amazonaws.us-east-1.s3"
  
  route_table_ids = [aws_route_table.private.id]
}
```

**Result**: EC2 instances in private subnet can access S3 without NAT Gateway.

### Azure Private Endpoint

```hcl
resource "azurerm_private_endpoint" "storage" {
  name                = "storage-private-endpoint"
  location            = "eastus"
  resource_group_name = azurerm_resource_group.main.name
  subnet_id           = azurerm_subnet.private.id
  
  private_service_connection {
    name                           = "storage-connection"
    private_connection_resource_id = azurerm_storage_account.main.id
    subresource_names              = ["blob"]
    is_manual_connection           = false
  }
}
```

---

## Cost Optimization

### Data Transfer Costs

| Scenario | AWS Cost |
|----------|----------|
| **Same AZ** | Free |
| **Cross-AZ (same region)** | $0.01/GB |
| **Cross-Region** | $0.02/GB |
| **Internet Outbound** | $0.09/GB (first 10 TB) |
| **NAT Gateway** | $0.045/hour + $0.045/GB |

### Optimization Strategies

#### 1. Use VPC Endpoints

```bash
# Before: EC2 → NAT Gateway → Internet → S3
# Cost: NAT Gateway + Internet egress

# After: EC2 → VPC Endpoint → S3
# Cost: VPC Endpoint only ($0.01/GB)
```

#### 2. Keep Traffic in Same AZ

```yaml
# Kubernetes Topology-Aware Routing
spec:
  externalTrafficPolicy: Local  # Don't route cross-AZ
```

#### 3. Use CloudFront for Static Content

```bash
# Before: Users → EC2 (cross-region traffic)
# After: Users → CloudFront Edge → S3 (low cost)
```

---

## Summary

You've mastered:

- ✅ AWS VPC (subnets, IGW, NAT, peering, Transit Gateway)
- ✅ Azure VNet (global peering, NSGs, ExpressRoute)
- ✅ GCP VPC (global by default, tag-based firewalls, Shared VPC)
- ✅ Hybrid connectivity (Direct Connect, ExpressRoute, Cloud Interconnect)
- ✅ Multi-cloud networking (cross-cloud VPNs)
- ✅ Transit hubs (TGW, Virtual WAN)
- ✅ PrivateLink & VPC Endpoints
- ✅ Cost optimization strategies

**Next**: [Managed K8s Networking](../06-managed-k8s-networking/README.md) | [Back to Main](../README.md)
