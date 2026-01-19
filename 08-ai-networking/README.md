# Networking for AI & HPC: When TCP needs to step aside

Training 1 Trillion Parameter models requires moving Terabytes of gradients per second. TCP/IP is too slow.

## 1. The Bottleneck

Standard Ethernet + TCP involves:

- Kernel interrupts
- Context switching (User space <-> Kernel space)
- Buffer copying
This adds microsends of latency. In AI clusters (1000s of GPUs), this latency kills scale-out efficiency.

## 2. RDMA (Remote Direct Memory Access)

Allows GPU A on Node 1 to write directly to the memory of GPU B on Node 2, bypassing the CPU and OS kernel entirely.

- **InfiniBand (IB)**: Specialized hardware/cables. Ultra-low latency (< 1us). NVIDIA SuperPODs use this.
- **RoCE (RDMA over Converged Ethernet)**: Running RDMA over standard Ethernet infrastructure. Cheaper, but requires "Lossless Ethernet" (PFC/ECN) configuration.

## 3. GPU-Direct RDMA

Without this: GPU -> System RAM -> NIC -> Network.
With this: GPU -> NIC -> Network.
Massive throughput gains for NCCL (NVIDIA Collective Communication Library) operations like `all-reduce`.

## 4. Topology Matters

- **Fat-Tree**: Standard non-blocking topology.
- **Rail-Optimized**: Ensuring that GPU 1 on Node A talks to GPU 1 on Node B locally via the exact same switch rail to minimize hops.
