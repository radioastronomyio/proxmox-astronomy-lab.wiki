# 🖥️ Mini Lab Overview

📋 Table of Contents

1. [Introduction](#introduction)
2. [Node Specifications](#node-specifications)
   - [Node01 - Node03 (Mini PCs)](#node01---node03-mini-pcs)
   - [Node04 (mATX Desktop - AI Worker + Bulk Storage)](#node04-matx-desktop---ai-worker--bulk-storage)
   - [NAS01 (QNAP TS-873)](#nas01-qnap-ts-873)
3. [Network Infrastructure](#network-infrastructure)
4. [Storage Performance](#storage-performance)
5. [Design Philosophy](#design-philosophy)

## 🚀 Introduction

This is the original prototype lab, built on mini PCs and 10G/2.5G. It was meant to serve as a Proof of Concept, making it easy to scale to 10G and beyond by just upgrading the components. Surprisingly, this turned out to be a very capable little lab on it's own, and if I wasn't set on going to 10G, could do a lot of work just here.

The idea currently is to keep the mini lab as a 'sub-cluster' for compute and monitoring of the 'lab proper'. 

The concentration is always on entperise-grade features in a small form factor without breaking the bank.

## 💽 Hardware Notes

Some of the equipment I use and my thoughts:

* nVME SSD drives: Samsung PM983. Great drives with high endurance. Can be had with 80%+ life left on eBay; 1.92TB for ~$135.00 on eBay, 3.84TB for ~$275. 1.3 DWPD; this will last you a LONG time in a home lab
* SATA SSD drives: Intel DC4510; general workload drive with good performance and high endurance. Can be had with 80%+ life left on eBay; 1.92TB for ~$130.00 on eBay, 3.84TB for ~$300. 1.3 DWPD; this will last you a LONG time in a home lab
* SAS HDD drives: Hitachi Ultrastar HE8 Helium drives, **all day long**. The QNAP has been running these for almost 6y and had 2 failures with thousands of power on hours logged. The 12G SAS version HUH728080AL5201 can be found on Ebay for ~$60
* Networking Cards: Mellanox ConnectX-4 Lx CX4121C. A dual 10G/25G port card with wide compatibility including QNAP and Proxmox.
* 2.5Gbps Switches: The market has been flooded with these 2.5Gbps/10Gbps budget switches. I've found both Mokerlink and Sodola to have solid managed switches with features like dynamic LACP, SNMP for monitoring, and other enterprise features.

## 🧩 Node Specifications

### 💻 Node01 - Node03 (Mini PCs)

These mini PCs are a bit of a recent revolution, and are built around laptop gaming APUs, which usually have high core counts, basic integrated graphics, dual NICs, and decent storage options. They make average desktops, but for the cost, these are S-Tier lab nodes.

* 💡 Low TDP of just 15W, ensuring energy efficiency
* 💰 Cost-effective at around $275 per unit
* 🔌 Dual 2.5G NICs for flexible networking
* 💾 Combination of NVMe and SATA drives for tiered storage
* 🚀 Laptop gaming APUs deliver desktop-class performance in a small form factor

| Component | Specification |
|-----------|---------------|
| CPU | AMD Ryzen 5700U |
| Cores / Threads | 8 / 16 |
| Base Frequency | 1.8 GHz |
| Boost Frequency | Up to 4.3 GHz |
| PassMark Score | ~15,000 (single-thread: ~2,500) |
| RAM | 64GB DDR4 |
| Storage | 2TB NVMe SSD (Samsung PM983)<br>2TB SATA SSD (Intel DC4510) |
| Network | 2 x 2.5 Gbps NICs |

![acemagician-minipc-front](https://github.com/vintagedon/proxmoxlab/assets/4473026/10543b22-2c81-4a2d-9f1c-111ea091d770)
![acemagician-minipc-back](https://github.com/vintagedon/proxmoxlab/assets/4473026/109a4235-d1a2-4e84-abca-a873c41170b3)

### 🖥️ Node04 (AI Worker)

In the mini PC framework, it's just not possible to get to 10G speeds in any kind of plug-and-play way. There are some SFF options, but not mini PC. In the same vein, there are some eGPU options, but they run on PCIex4, which cripples any cards capable of doing 'real' AI work.

Thus, node04 is a desktop build in a spacious case, with tons of cooling and a 360mm AIO for the CPU. It's also using a Connect X-4 dual port 10G (SFP+)/25G (SFP28).

| Component | Specification |
|-----------|---------------|
| CPU | AMD Ryzen 3700X |
| Cores / Threads | 8 / 16 |
| Base Frequency | 3.6 GHz |
| Boost Frequency | Up to 4.4 GHz |
| PassMark Score | ~22,000 (single-thread: ~2,700) |
| RAM | 128GB DDR4 |
| GPU | NVIDIA GeForce RTX 3090 24GB (ordered, awaiting arrival) |
| Storage | 4TB NVMe SSD (Samsung PM983)<br>2 x 4TB SATA SSD (Intel DC4510) |
| Network | 2 x 2.5 Gbps NICs<br>1 x 10G SFP+ NIC |

### 🗄️ NAS01 (QNAP TS-873)

This NAS is an older QNAP model that was originally used as a 'house NAS'. It has been repurposed and dedicated to lab storage after being wiped clean. We've upgraded it with a ConnectX-4 card and a dual 2.5G card. Despite its age, it's performing admirably in its new role and can fully saturate the 10G link.

| Component | Specification |
|-----------|---------------|
| CPU | AMD R-Series RX-421ND |
| Cores / Frequency | 4 / 2.1 GHz |
| RAM | 48GB |
| Storage | 8 x 8TB SATA SSD in RAID6 (43TB usable space) |
| | 2 x 2TB NVMe SSD (cache) |
| | 2 x 2TB M.2 SATA SSD (S3 storage) |
| Network | 1 x 1 Gbps NIC<br>1 x 10G SFP+ NIC (ConnectX-4)<br>2 x 2.5G NIC |

## 🌐 Network Infrastructure

The network speeds provided below are estimates that include reasonable overheads. For a quick approximation of real-world throughput, we use the following formula:

```
Estimated Throughput = (Link Speed * 0.8) / 8
```

This accounts for protocol overheads and typical real-world performance.

### 🔀 LabSwitch02

| Ports | Specification | Theoretical Throughput |
|-------|---------------|------------------------|
| 1-16 | 2.5 Gbps | ~300 MB/s per port |
| 17-18 | 10G SFP+ | ~1.25 GB/s per port |

Node01-03 use LACP for 5 Gbps connections (~600 MB/s theoretical throughput)

## 💾 Storage Performance

In our lab setup, we don't use traditional shared storage for VMs due to the limited IOPS available over the 2.5G links, even when LACP is employed. Instead, shared storage is primarily used for S3 storage for Kubernetes, backups, NFS and SMB shares, and similar purposes that benefit more from throughput than from high IOPS.

| Drive Type | Metric | Raw Performance | 2.5G x2 Cap | 10G Cap |
|------------|--------|-----------------|-------------|---------|
| NVMe SSD (Samsung PM983) | Sequential Read | Up to 3,000 MB/s | 600 MB/s | 1,250 MB/s |
| | Sequential Write | Up to 1,900 MB/s | 600 MB/s | 1,250 MB/s |
| | Random Read (4K QD32) | Up to 420,000 IOPS | N/A | N/A |
| | Random Write (4K QD32) | Up to 100,000 IOPS | N/A | N/A |
| | Endurance | Up to 1.3 DWPD | N/A | N/A |
| SATA SSD (Intel DC4510) | Sequential Read | Up to 560 MB/s | 560 MB/s | 560 MB/s |
| | Sequential Write | Up to 510 MB/s | 510 MB/s | 510 MB/s |
| | Random Read (4K QD32) | Up to 97,000 IOPS | N/A | N/A |
| | Random Write (4K QD32) | Up to 36,000 IOPS | N/A | N/A |
| | Endurance | Up to 1.7 DWPD | N/A | N/A |

Note: DWPD = Drive Writes Per Day, indicating the number of times the entire drive can be overwritten each day during the warranty period.

## 🏗️ Design Philosophy

1. 🔀 **Performance Balance**: The lab is designed to provide a balance of compute, storage, and network performance, allowing for a wide range of workloads and experiments.

2. 📈 **Scalability**: The use of multiple identical nodes (Node01-03) allows for easy scaling and testing of distributed systems.

3. 🧠 **Specialized Roles**: Node04 is configured for AI workloads and bulk storage, providing additional resources for computationally intensive tasks.

4. 🗄️ **Tiered Storage**: By utilizing both NVMe and SATA SSDs, the lab can simulate tiered storage scenarios and optimize performance for different workload types.

5. 🌐 **Network Flexibility**: The combination of 2.5 Gbps, 10 Gbps, and LACP configurations allows for testing various network topologies and performance scenarios.

6. 🏢 **Enterprise-Grade Components**: The use of data center SSDs (Intel DC4510) and enterprise NVMe drives (Samsung PM983) ensures reliability, consistent performance, and power loss protection. These drives are often sourced from the secondary market with 80%+ life remaining, balancing cost and quality.

7. 💰 **Cost-Effective Enterprise Features**: By leveraging a mix of new mini PCs and used enterprise gear, the lab provides enterprise-grade features and performance at a fraction of the cost of new equipment.

This lab design provides a robust platform for experimenting with various enterprise technologies, DevOps practices, and modern infrastructure concepts, all while maintaining a relatively compact and energy-efficient footprint.

## 🖼️ Latest Lab Photo

![PXL_20240830_044038905](https://github.com/user-attachments/assets/e3d7b757-26c9-4cca-9bd5-b98bb5e4eee0)
