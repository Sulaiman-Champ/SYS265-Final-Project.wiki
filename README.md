# SYS-265 Group Project — Environment Wiki

## Project Overview

This wiki documents the medium-sized enterprise environment built by the SYS-265 group project team. The environment simulates a real-world corporate network, including redundant domain services, DHCP, file systems, management infrastructure, and containerized services. All systems are deployed and managed across a segmented LAN behind a PFSense firewall, with the goal of passing a series of client-facing milestone acceptance tests.

### Team Members

- Sulaiman Rasooli
- Milo Sanokklis
- Logan Savage

---

## Environment Description

The GROUP-LAN network operates on the `172.16.1.0/24` subnet, separated from the SYS-265-WAN by FW1. The environment includes redundant Active Directory and DNS services, redundant Linux-based DHCP, Ansible-managed nodes, a Dockerized CMS, a Distributed File System for roaming profiles, and domain-joined Windows and Linux workstations. Management is handled through a dedicated GUI server (MGMT1) and an Ansible/network management host (MGMT2).

---

## Networking Diagram

![Networking Diagram](networking-diagram.png)

---

## Systems

The following table lists all systems ("boxes") in the environment. Click the link in each row to navigate to that system's notes page.

| System | OS / Platform | IP Address(es) | Role | Notes |
|--------|--------------|----------------|------|-------|
| FW1 | PFSense | WAN: 10.0.17.X / LAN: 172.16.1.2 | Firewall between SYS265-WAN and GROUP-LAN | [FW1 Notes](FW1) |
| Docker | Ubuntu | 172.16.1.5 | Dockerized CMS host | [Docker Notes](Docker) |
| DHCP1 | RockyOS | 172.16.1.10 | Redundant DHCP (primary) | [DHCP1 Notes](DHCP1) |
| DHCP2 | RockyOS | 172.16.1.11 | Redundant DHCP (secondary) | [DHCP2 Notes](DHCP2) |
| DC1 | Server 2019 Core | 172.16.1.12 | Redundant ADDS and DNS | [DC1 Notes](DC1) |
| DC2 | Server 2019 Core | 172.16.1.13 | Redundant ADDS and DNS | [DC2 Notes](DC2) |
| MGMT1 | Server 2019 GUI | 172.16.1.14 | Management workstation | [MGMT1 Notes](MGMT1) |
| MGMT2 | Ubuntu | TBD (outside DHCP scope) | Ansible / Network Management | [MGMT2 Notes](MGMT2) |
| DFS1 | Server 2019 Core | TBD | Distributed File System (profiles & desktops) | [DFS1 Notes](DFS1) |
| DFS2 | Server 2019 Core | TBD | Distributed File System (profiles & desktops) | [DFS2 Notes](DFS2) |
| W1 | Windows 10 | DHCP (.100–.150) | Domain-joined workstation | [W1 Notes](W1) |
| W2 | Windows 10 | DHCP (.100–.150) | Domain-joined workstation | [W2 Notes](W2) |
| Util | RockyOS | 172.16.1.15 | Domain-joined utility server | [Util Notes](Util) |

---

## RSV

[Remote Support Vector (RSV)](RSV)

---

## Milestones

### Milestone 1

Routing is functional across all systems and to the internet. Domain users are created and both workstations (W1, W2) are domain joined. Redundant ADDS is operational so that domain services remain available if either DC goes offline. GitHub Wiki, Issues, Labels, Milestones, and Boards are in use. Documentation is current.

### Milestone 2

Redundant Linux DHCP is fully operational. Ansible Controller is configured with nodes managed via SSH/RSA keys. Util is domain joined. MGMT2 is configured. GitHub project management features remain in active use. Documentation is current.

### Milestone 3 (Final)

Docker service is deployed with a Dockerized CMS. DFS-based roaming profiles are functioning. Ansible is managing both services and user accounts. Group Policy is fully configured. All documentation is finalized and up to date.