# Current VM List 🖥️

## Overview

This page provides an up-to-date list of all Virtual Machines (VMs) currently running in the Project Synapse lab environment. Each VM is configured to support various aspects of the lab’s infrastructure, from AI workloads to DevOps practices. This list will be regularly updated as the lab evolves and new VMs are added or existing ones are reconfigured.

## VM Table

| VM Name       | vCPUs | vRAM  | OS Disk   | OS          | Description                         |
|---------------|-------|-------|-----------|-------------|-------------------------------------|
| dc01          | 2     | 6144  | nvme 125G | Server 2022 | Primary Domain Controller (PDC)     |
| monitor01     | 2     | 4096  | nvme 32G  | Ubuntu 2404 | Prometheus                          |
| k8sworker01   | 8     | 32768 | nvme 32G  | Ubuntu 2404 | RKE2 Worker                         |
| pihole02      | 1     | 2048  | nvme 32G  | Ubuntu 2404 | Lab Pihole w/Conditional Forwarding |
| gitea01       | 1     | 2048  | nvme 32G  | Ubuntu 2404 | Local repository for IaC            |
| ansible01     | 1     | 2048  | nvme 32G  | Ubuntu 2404 | Ansible control node                |
| docker01      | 4     | 16384 | nvme 32G  | Ubuntu 2404 | Databases / Light support apps      |
| k8sworker02   | 8     | 32758 | nvme 32G  | Ubuntu 2404 | RKE2 Worker                         |
| k8sworker03   | 8     | 32768 | nvme 32G  | Ubuntu 2404 | RKE2 Worker                         |
| loki01        | 1     | 2048  | nvme 32G  | Ubuntu 2404 | Log aggregation (Loki)              |
| visualize01   | 1     | 2048  | nvme 32G  | Ubuntu 2404 | Grafana                             |
| dc02          | 2     | 6144  | nvme 125G | Server 2022 | Read-Only Domain Controller (RODC)  |
| work01        | 2     | 6144  | nvme 125G | Server 2022 | Work VDI                            |
| work02        | 1     | 2048  | nvme 32G  | Server 2022 | Work VDI                            |
| port01        | 1     | 2048  | nvme 32G  | Ubuntu 2404 | Portainer Business Edition          |
| k8smaster01   | 4     | 8192  | nvme 32G  | Ubuntu 2404 | RKE2 Master                         |

## Detailed VM Descriptions

* ansible01: ansible w/semaphore primary controller
* dc01 / dc02 (domain controllers): primary and secondary domain controllers; hybrid joined to Entra via AD Connect Sync w/password writeback and passthru enabled
* docker01: containerized databases: mariadb, postgres, SQL Server 2022 on Linux, mongodb, neo4j, influxdb, redis
* docker02: containerized apps: ngnix proxy manager, DbGate, 
* docker03: 'house' docker server: jellyfin, navidrome, Paperless-ngx, firefly III, nextcloud, audiobookshelf
* gitea01: on-prem repository for Infrastructure as Code, mirrors items to Github and Azure DevOps repositories selectively
* k8s master01 and workers01-03: RKE2 Kubernetes cluster, 32vCPU, 96GB RAM total
* loki01: Loki log management
* monitor01: prometheus server (metrics for the cluster and all VMs)
* pihole02: DNS filtering for lab traffic w/conditional forwarding to the DCs
* port01: Portainer, managing docker01, docker02, and docker03
* puppet01: Configuration management for the lab
* visualize01: grafana, openwebui, and similar
* work01: Windows work VDI
* work02: Linux work server

## Update Log
- **[Sep 1 2024]**: Refresh of original wiki page

Example entries:
- **[Date]**: Added VM [Name] for [Purpose].
- **[Date]**: Reconfigured VM [Name] to [New Configuration].
- **[Date]**: Decommissioned VM [Name].

## Notes

This VM list is essential for tracking resource allocation and understanding the current setup of the Project Synapse lab. If any changes are made to the VMs, this page will be updated to reflect those changes.

---

For any questions or further information, please refer to the [Contact Page](https://github.com/your-repo/wiki/Contact) or open an issue in the repository.
