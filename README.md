# SAN Network Failover Cluster on Windows Server 2022

A minor project that builds a **two-node high-availability failover cluster** on Windows Server 2022, with shared storage provided by an **iSCSI SAN**. If one node fails, the other takes over and services keep running.

**Author:** Sujal Lamichhane
**Program:** BCS (NT & CS), Forbes College, Bharatpur-2, Chitwan
**Supervisor:** Rajan Dhital
**Date:** July 2024

> Full report: [`docs/SAN-Network-Cluster-Setup.docx`](docs/SAN-Network-Cluster-Setup.docx)

---

## Why this project

- Single-server setups are a single point of failure, so downtime means lost service and possibly lost data.
- Storage and compute are hard to scale on demand without shared infrastructure.
- Managing data integrity across several servers is error-prone without central management.

## Objectives

1. Implement a failover cluster on Windows Server 2022 using a SAN for high availability.
2. Configure shared storage across nodes for efficient use and scalability.
3. Validate the setup with failover and performance testing.

## Architecture

| Role | Hostname | IP Address | Services |
|---|---|---|---|
| Domain Controller / SAN | DC | 192.168.100.100 | Active Directory Domain Services, iSCSI Target Server |
| Cluster Node 1 | Node1 | 192.168.100.101 | Failover Clustering, iSCSI Initiator |
| Cluster Node 2 | Node2 | 192.168.100.102 | Failover Clustering, iSCSI Initiator |

| iSCSI Virtual Disk | Size | Purpose |
|---|---|---|
| `QUORUM1G` | 1 GB | Cluster quorum |
| `DATA2G` | 2 GB | Shared data volume |

Network: bridged, `192.168.100.0/24`. The iSCSI targets are hosted on the Domain Controller.

## Requirements

- At least two servers (physical or virtual) running Windows Server 2022, plus one for the Domain Controller / iSCSI target
- A bridged network where all machines can reach each other
- Windows Server 2022 licenses with the Failover Clustering feature

## Implementation overview

1. **Domain Controller:** install AD DS and the iSCSI Target Server role, then create a domain user.
2. **Cluster nodes:** install Windows Server 2022 on Node1 and Node2 (run `sysprep` first if the VMs are cloned), set static IPs, and join both to the domain.
3. **Shared disks:** create `QUORUM1G` and `DATA2G` on the iSCSI Target Server and connect both nodes with the iSCSI Initiator.
4. **Disks online:** on Node1, bring the disks online, initialize them, format as NTFS, and assign drive letters.
5. **Failover Clustering:** install the feature on both nodes.
6. **Create the cluster:** run cluster validation, then create the cluster in Failover Cluster Manager.

## Screenshots

| Step | Screenshot |
|---|---|
| Install AD DS role | [01](screenshots/01-ad-ds-role.png) |
| Install iSCSI Target Server role | [02](screenshots/02-iscsi-target-role.png) |
| Create iSCSI virtual disk | [03](screenshots/03-iscsi-vdisk-confirm.png), [04](screenshots/04-iscsi-vdisk-created.png) |
| Connect nodes with iSCSI Initiator | [05](screenshots/05-iscsi-initiator-menu.png), [06](screenshots/06-iscsi-initiator-connect.png) |
| Bring shared disks online | [07](screenshots/07-disk-management.png) |
| Add Failover Clustering feature | [08](screenshots/08-failover-clustering-feature.png) |
| Create the cluster | [09](screenshots/09-create-cluster-menu.png), [10](screenshots/10-create-cluster-wizard.png), [11](screenshots/11-select-servers.png), [12](screenshots/12-cluster-summary.png) |
| Cluster nodes up | [13](screenshots/13-cluster-nodes.png) |

![Cluster nodes in Failover Cluster Manager](screenshots/13-cluster-nodes.png)

## Expected outcome

- A working two-node failover cluster on Windows Server 2022
- Seamless failover for critical services
- Shared storage used by both nodes
- Failover and performance tests that confirm reliability

## Approach

A hybrid design: physical servers with virtualized (iSCSI) storage, balancing the performance of physical clustering against the cost and flexibility of virtual clustering.

## Repository layout

```
.
├── README.md
├── docs/
│   └── SAN-Network-Cluster-Setup.docx   # Full project report
└── screenshots/                  # Setup screenshots, numbered by step
```

## References

- Microsoft Docs: Failover Clustering
- [Server World](https://www.server-world.info/en/)
- iSCSI Target and Initiator Configuration Guide
