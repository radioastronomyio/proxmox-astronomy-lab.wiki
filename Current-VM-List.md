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

# 🖥️ Lab Virtual Machine Overview

| VM Name | Primary Function | Description |
|---------|------------------|-------------|
| ansible01 | Ansible Controller | Primary Ansible controller with Semaphore for orchestrating automation tasks across the lab environment. |
| dc01, dc02 | Domain Controllers | Primary and secondary domain controllers. Hybrid-joined to Microsoft Entra (formerly Azure AD) via AD Connect Sync, with password writeback and passthrough authentication enabled for seamless identity management. |
| docker01 | Database Containers | Hosts containerized database services including MariaDB, PostgreSQL, SQL Server 2022 on Linux, MongoDB, Neo4j, InfluxDB, and Redis. Provides a variety of database options for development and testing. |
| docker02 | Application Containers | Runs containerized applications such as Nginx Proxy Manager for reverse proxy and load balancing, and DbGate for database management and administration. |
| docker03 | Home Server Applications | 'House' docker server hosting various personal and productivity applications: Jellyfin (media server), Navidrome (music streaming), Paperless-ngx (document management), Firefly III (personal finance management), Nextcloud (file hosting), and Audiobookshelf (audiobook server). |
| gitea01 | On-Premises Git Server | Hosts Gitea, an on-premises repository for Infrastructure as Code (IaC). Selectively mirrors repositories to GitHub and Azure DevOps for backup and collaboration. |
| k8s master01, workers01-03 | Kubernetes Cluster | RKE2 Kubernetes cluster with one master and three worker nodes. Total resources: 32 vCPUs, 96GB RAM. Used for container orchestration and microservices deployment. |
| loki01 | Log Management | Runs Loki for centralized log aggregation and management across the lab environment. |
| monitor01 | Metrics Collection | Prometheus server collecting and storing metrics from all VMs and the Kubernetes cluster for monitoring and alerting purposes. |
| pihole02 | DNS Filtering | Provides DNS filtering for lab traffic with conditional forwarding to the domain controllers, enhancing network security and control. |
| port01 | Container Management | Hosts Portainer for easy management and orchestration of Docker containers on docker01, docker02, and docker03. |
| puppet01 | Configuration Management | Puppet server for automated configuration management across the lab, ensuring consistency and ease of maintenance. |
| visualize01 | Data Visualization | Runs Grafana for metrics visualization and OpenWebUI for AI-assisted data analysis and reporting. |
| work01 | Windows Work Environment | Windows 11 Pro 'work' VDI, Entra-Joined, Auto-Pilot, Intune Managed |
| work02 | Linux Work Server | Linux-based server for development, testing, and running various work-related applications and services. |

This table provides an overview of the virtual machines in our lab environment, detailing their primary functions and roles within the infrastructure. Each VM is designed to fulfill specific purposes, from identity management and containerization to monitoring and productivity applications, creating a comprehensive and diverse lab setup for various testing and development scenarios.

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
