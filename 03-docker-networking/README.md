# Docker Networking: From Local to Overlay

Containers are useless if they can't talk to each other.

## 1. The Drivers

- **Bridge (default)**: Creates a private internal network on the host (`172.17.x.x`). Containers can talk to each other by IP, or by Name if using a user-defined bridge.
  - *Best for*: Standalone containers or Docker Compose.
- **Host**: Removes network isolation. Container shares the host's IP/Namespace.
  - *Pros*: Maximum performance (no NAT).
  - *Cons*: Port conflicts (can't run two nginx on port 80).
- **Overlay**: Spans multiple hosts (Swarm/K8s). Uses VXLAN tunneling.
- **Macvlan**: Assigns a real MAC address to the container. It appears as a physical device on your network.
  - *Use Case*: Legacy apps that need to be on the corporate LAN directly.

## 2. Docker DNS

Docker has an embedded DNS server at `127.0.0.11`.

- **User-Defined Bridge**: Automatic service discovery. `ping db` works.
- **Default Bridge**: No automatic DNS. Must use `--link` (legacy) or IP.

## 3. Communication Patterns

- **Container to Container (Same network)**: Direct via Name/IP.
- **Container to Host**: Use `host.docker.internal` (Mac/Windows) or `172.17.0.1` (Linux Gateway).
- **Host to Container**: Only possible if you `-p` (publish) ports. `localhost:8080` -> container:80.

## 4. Troubleshooting

```bash
# View network details
docker network inspect my-network

# Install debugging tools inside a container
docker exec -it my-app apt-get update && apt-get install -y iputils-ping dnsutils net-tools
```
