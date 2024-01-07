# Hardware Overview

A breakdown of my personal home lab the repository is built off of. The focus was space, efficiency and power.

Mini PCs serve as the primary nodes. These palmtop PCs have gotten quite powerful in recent years, usually running gaming laptop APUs, and have a ton of options. The ones I went with are the AceMagician AM06OPRO, a small dual NIC mini-PC with space for a 2.5" SATA.

My existing home NAS, an older 8-bay QNAP TS-873, also serves NFS, iSCSI, and Object storage to the cluster over the storage switch. The NAS connects to the storage switch over a 10Gbps SPF connection.

* Mini PC Nodes x4: ProxmoxVE v8 cluster
* Mini PC Node x1: Server 2022 Hyper-V standalone node
* Lab WAN Switch: TP-Link TL-SG116E 16 Port Managed Gigabit Switch  
* Lab Storage Switch: SODOLA 8 Port 2.5G Managed Switch w/10G SFP (nodes on 2.5G, NAS on 10G)
* Lab NAS: QNAP TS-873, 48GB RAM, NFS/iSCSI/Object storage served off dedicated 4TB nVME

# Node Hardware Specs

Four of these run the Proxmox cluster, while the 5th runs the Hyper-V node.

* CPU: AMD 5700U (8c/16t), 4.3 GHz, 15w TDP
* RAM: 64GB DDR4-3200
* Boot Drive: 256GB SATA SSD
* Dedicated VM Drive: 2TB nVME
* LAN: Dual NICs, 1Gbps + 2.5Gbps

![acemagician-minipc-front](https://github.com/vintagedon/proxmoxlab/assets/4473026/10543b22-2c81-4a2d-9f1c-111ea091d770)
![acemagician-minipc-back](https://github.com/vintagedon/proxmoxlab/assets/4473026/109a4235-d1a2-4e84-abca-a873c41170b3)
| Technology | # of Nodes | vCPU | vRAM | SSD Storage | Local nVME Storage | NAS NFS Storage |
| ---------- | ---------- | ---- | ---- | ----------- | ------------------ | --------------- |
| Proxmox | 4 | 64 cores | 256G | 256GB boot | 8TB VM storage | 4TB nVME Shared |
| Hyper-V | 1 | 16 cores |  64G | 256GB boot | 2TB VM storage | 4TB nVME Shared |
| Total | 5 | 80 cores | 320G | ----------- | 10TB VM storage | 4TB nVME Shared |

* Power Draw (measured by UPS): 200w +/-25w at idle (includes NAS, firewall, switches, ISP modem, Wifi, and all lab infrastructure)
* Power Cost (using 212.5w as average): 5.1kWh/day x 30 days = 153kWh x .09 (my local power cost) = $13.77/mo average

![2023-12-19 11_29_47-node01 - Proxmox Virtual Environment](https://github.com/vintagedon/proxmoxlab/assets/4473026/e2bfd850-c4c1-46f8-ba03-933b122c1c07)  
<p align="right">(<a href="#readme-top">back to top</a>)</p>

# Node Cost:
Bought all the nodes and upgrades on Black Friday sales; this helped reduce the per node cost by ~$150/node

* Total Cost: $425 per node
* Cost per Node: -- $250 "base" node hardware (500GB nvME, 16GB DDR4-3200)
* RAM Upgrade: $100 -- 64GB DDR4-3200 SODIMMs
* Drive Upgrade: $75 -- 2TB nVME
* hand-me down $0 -- 256GB SATA SSDs for boot drives)

# Hardware Links (Affliate links)  

Amazon links to the hardware I use. These are affiliate links if you wish to support me.

* AceMagician AM06OPRO: https://amzn.to/3GsgQ5j  
* TP-Link TL-SG116E Switch: https://amzn.to/3t0MWlt  
* Sodola Managed 2.5G/10G Managed Switch (8*2.5G+10G SFP): https://amzn.to/3RMwTBt  
* Itellinet Slim CAT6 Patch Cables: https://amzn.to/3v9VgQG
* CyberPower 1500va PFC Sinewave UPS: https://amzn.to/3RTYikN

As an Amazon Associate I earn from qualifying purchases.