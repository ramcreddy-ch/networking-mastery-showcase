# AI & HPC Networking: When TCP Needs to Step Aside

> Training trillion-parameter models requires moving terabytes of gradients per second. Standard networking won't cut it.

## Table of Contents

1. [The AI Networking Challenge](#the-ai-networking-challenge)
2. [RDMA (Remote Direct Memory Access)](#rdma-remote-direct-memory-access)
3. [InfiniBand vs RoCE](#infiniband-vs-roce)
4. [GPU-Direct RDMA](#gpu-direct-rdma)
5. [Network Topologies for AI](#network-topologies-for-ai)
6. [NCCL (NVIDIA Collective Communications)](#nccl-nvidia-collective-communications)
7. [Bandwidth Optimization](#bandwidth-optimization)

---

## The AI Networking Challenge

### The Problem

**Distributed Training** requires constant synchronization:

```
GPU 1 calculates gradients → Send to All GPUs
All GPUs average gradients   → Update weights
Repeat 1000s of times per second
```

**Data Volume**:

```
Model: 175B parameters (GPT-3 scale)
Each parameter: 4 bytes (FP32)
Gradients: 700 GB per iteration

1000 GPUs training:
= 700 GB × 1000 exchanges
= 700 TB of network traffic per iteration!
```

**Standard TCP/IP Bottlenecks**:

1. **Kernel overhead**: Context switching, buffer copying
2. **TCP protocol**: ACK latency, congestion control
3. **CPU bottleneck**: CPU processes every packet

---

## RDMA (Remote Direct Memory Access)

### What Is RDMA?

**Direct memory-to-memory transfer** bypassing the CPU and OS kernel.

```mermaid
graph LR
    subgraph "Node A"
        GPU_A[GPU Memory] --> NIC_A[RDMA NIC]
    end
    
    subgraph "Node B"
        NIC_B[RDMA NIC] --> GPU_B[GPU Memory]
    end
    
    NIC_A -->|Network| NIC_B
    
    CPU_A[CPU A]
    CPU_B[CPU B]
    
    style CPU_A fill:#ddd,stroke:#999,stroke-dasharray: 5 5
    style CPU_B fill:#ddd,stroke:#999,stroke-dasharray: 5 5
```

**Traditional** (TCP/IP):

```
GPU → System RAM → CPU → NIC → Network → NIC → CPU → System RAM → GPU
Latency: ~50µs, CPU usage: 100%
```

**RDMA**:

```
GPU → NIC → Network → NIC → GPU
Latency: <1µs, CPU usage: ~0%
```

### RDMA Operations

1. **RDMA Write**: Write to remote memory without remote CPU knowing
2. **RDMA Read**: Read from remote memory
3. **RDMA Send/Recv**: Message passing (requires remote CPU cooperation)

---

## InfiniBand vs RoCE

| Feature | InfiniBand | RoCE (RDMA over Converged Ethernet) |
|---------|------------|-------------------------------------|
| **Hardware** | Specialized cables/switches | Standard Ethernet |
| **Latency** | <1µs | 1-3µs |
| **Bandwidth** | 200-400 Gbps | 100-200 Gbps |
| **Cost** | Very High | Medium |
| **Lossless** | Built-in | Requires PFC/ECN config |
| **Use Case** | Supercomputers, AI clusters | Cloud, hybrid environments |

### InfiniBand

**NVIDIA SuperPODs** use InfiniBand for maximum performance.

```bash
# Check InfiniBand devices
ibstat

# Example output:
# CA 'mlx5_0'
#   Port 1:
#     State: Active
#     Physical state: LinkUp
#     Rate: 200 Gb/sec (4X HDR)
#     Link layer: InfiniBand
```

**Topology**:

```
Compute Node 1 ─┐
Compute Node 2 ─┼─ InfiniBand Switch (200 Gbps per port)
Compute Node 3 ─┘
```

### RoCE (RDMA over Converged Ethernet)

Runs RDMAover standard Ethernet.

**Requirements**:

- **Lossless Ethernet**: Priority Flow Control (PFC) + Enhanced Congestion Notification (ECN)
- **RDMA-Capable NICs**: Mellanox ConnectX-5 or newer

```bash
# Enable RoCE
sudo modprobe rdma_rxe
sudo rdma link add rxe0 type rxe netdev eth0

# Check RoCE devices
ibv_devices
# device                 node GUID
# ------              ----------------
# rxe0                000000000000eth0
```

**Configuration** (Data Center Bridging):

```bash
# Enable PFC on priority 3
lldptool set-lldp -i eth0 adminStatus=rxtx
lldptool -T -i eth0 -V PFC enableTx=yes enableRx=yes

# Enable ECN
sysctl -w net.ipv4.tcp_ecn=1
```

---

## GPU-Direct RDMA

**Problem**: Without GPU-Direct:

```
GPU A → System RAM → NIC → Network → NIC → System RAM → GPU B
```

**With GPU-Direct**:

```
GPU A → NIC → Network → NIC → GPU B
(Direct transfer, no CPU or system RAM involved)
```

### Configuration

```bash
# Load NVIDIA GPU-Direct driver
modprobe nv_peer_mem

# Verify
cat /sys/module/nv_peer_mem/refcnt
# Should show: >0
```

### Performance Gain

```
Without GPU-Direct:
- GPU memory → PCIe → CPU → PCIe → NIC
- Bandwidth: ~25 GB/s (limited by system RAM)

With GPU-Direct:
- GPU memory → PCIe → NIC (direct path)
- Bandwidth: ~200 GB/s (limited by NIC, not RAM)
```

---

## Network Topologies for AI

### Fat-Tree (Non-Blocking)

```
         Core Switches
        /     |    \
    Agg1    Agg2   Agg3
    / \      / \    / \
  ToR1 ToR2 ToR3 ToR4 ToR5 ToR6
   |    |    |    |    |    |
 Node1 Node2 Node3 Node4 Node5 Node6
```

**Characteristics**:

- Any node can talk to any node at full bandwidth
- Expensive (many switches)
- Standard for large AI clusters

### Rail-Optimized Topology

**Problem**: Fat-tree has many hops (Node → ToR → Agg → Core → Agg → ToR → Node).

**Solution**: Direct connections between GPU groups.

```
Rail 1: GPU 0-3 on each node
Rail 2: GPU 4-7 on each node

Node1 GPU0 ←→ Node2 GPU0 ←→ Node3 GPU0  (same rail)
Node1 GPU4 ←→ Node2 GPU4 ←→ Node3 GPU4  (same rail)
```

**NCCL Optimization**: Keep traffic within same rail to minimize hops.

### Dragonfly Topology

Used in AMD/custom supercomputers.

```
Group 1        Group 2        Group 3
(Routers)      (Routers)      (Routers)
   |  \\─────────/  \\─────────/  |
   |    \\───────────\\──────────  |
Nodes    Nodes        Nodes
```

**Advantage**: Lower diameter (fewer hops) than fat-tree.

---

## NCCL (NVIDIA Collective Communications)

**NCCL** = Library for multi-GPU/multi-node communication.

### Collective Operations

1. **All-Reduce**: Sum gradients across all GPUs
2. **Broadcast**: Send data from one GPU to all
3. **All-Gather**: Each GPU shares its data with all
4. **Reduce-Scatter**: Partition and reduce

```python
import torch.distributed as dist

# Initialize NCCL backend
dist.init_process_group(backend='nccl')

# All-reduce (sum tensors across all GPUs)
tensor = torch.randn(1000, 1000).cuda()
dist.all_reduce(tensor, op=dist.ReduceOp.SUM)
```

### Ring All-Reduce Algorithm

**Problem**: Naive approach sends N×(N-1) messages.

**Ring approach**: Only N steps, each GPU sends once.

```
Step 1: GPU0→GPU1, GPU1→GPU2, GPU2→GPU3, GPU3→GPU0
Step 2: GPU0→GPU1, GPU1→GPU2, GPU2→GPU3, GPU3→GPU0
...
```

**Bandwidth**: Optimal—uses full NIC bandwidth.

### NCCL Environment Variables

```bash
# Enable RDMA
export NCCL_IB_DISABLE=0          # Enable InfiniBand
export NCCL_NET_GDR_LEVEL=3       # GPU-Direct level 3 (full)

# Optimize for specific topology
export NCCL_TOPO_FILE=/path/to/topo.xml

# Debug
export NCCL_DEBUG=INFO
export NCCL_DEBUG_SUBSYS=INIT,NET
```

### Bandwidth Test

```bash
# Install NCCL tests
git clone https://github.com/NVIDIA/nccl-tests.git
cd nccl-tests
make CUDA_HOME=/usr/local/cuda NCCL_HOME=/usr/local/nccl

# Run all-reduce bandwidth test
./build/all_reduce_perf -b 8 -e 1G -f 2 -g 8

# Example output:
# Size     Time    AlgBw    BusBw
# 1GB      10ms    100GB/s  175GB/s
```

---

## Bandwidth Optimization

### Network Bandwidth Hierarchy

```
GPU Memory Bandwidth:    900 GB/s   (NVIDIA A100)
PCIe Gen4 x16:            32 GB/s
InfiniBand HDR:           25 GB/s   (200 Gbps)
RoCE (100G Ethernet):     12.5 GB/s
TCP/IP (10G Ethernet):    1.25 GB/s
```

**Bottleneck**: Network is usually the slowest link.

### Gradient Compression

**Problem**: 700 GB gradients × 1000 GPUs = too much bandwidth.

**Solutions**:

1. **FP16 instead of FP32** (2× less bandwidth)
2. **Gradient Compression**: Only send top-K gradients
3. **Quantization**: 8-bit or 4-bit gradients

```python
# PyTorch with FP16 (Automatic Mixed Precision)
from torch.cuda.amp import autocast, GradScaler

scaler = GradScaler()

for data, target in dataloader:
    with autocast():  # Use FP16 for forward pass
        output = model(data)
        loss = criterion(output, target)
    
    scaler.scale(loss).backward()  # Backward in FP16
    scaler.step(optimizer)
    scaler.update()
```

### Overlapping Communication & Computation

**Naive**:

```
Compute gradients  (10ms)
Communicate        (10ms)
Total: 20ms
```

**Optimized**:

```
Layer 1: Compute (10ms) ┐
Layer 2: Compute (10ms) ├─ Overlap with communication
Layer N: Compute (10ms) ┘
Total: ~12ms (40% faster!)
```

---

## Storage Network Separation

**Problem**: Training reads data from storage while communicating gradients.

**Solution**: Separate networks.

```
Compute Network: InfiniBand (gradient sync)
Storage Network: Ethernet/NFS (data loading)
Management Network: 1G Ethernet (SSH, monitoring)
```

**Result**: Storage I/O doesn't interfere with training bandwidth.

---

## Summary

You've mastered:

- ✅ AI networking bottlenecks and solutions
- ✅ RDMA fundamentals (bypass CPU for memory-to-memory transfer)
- ✅ InfiniBand vs RoCE trade-offs
- ✅ GPU-Direct RDMA for maximum throughput
- ✅ Network topologies (Fat-Tree, Rail-Optimized, Dragonfly)
- ✅ NCCL collective operations and tuning
- ✅ Bandwidth optimization strategies

**Next**: [Back to Main](../README.md)
