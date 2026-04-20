# SYS-265 Group Project — DNS Degenerates Environment Wiki

## Project Overview

This wiki documents the medium-sized enterprise environment built by the DNS Degenerates team for SYS-265. The environment simulates a real-world corporate network built around the `degenerates.local` domain, including redundant domain services, DHCP, file systems, management infrastructure, and containerized services. All systems are deployed and managed across a segmented LAN behind a PFSense firewall, with the goal of passing a series of client-facing milestone acceptance tests.

### Team Members

- Sulaiman Rasooli
- Milo Sanokklis
- Logan Savage

---

## Environment Description

The GROUP-LAN network operates on the `172.16.1.0/24` subnet, separated from the SYS-265-WAN by FW1. The environment includes redundant Active Directory and DNS services under the `degenerates.local` domain, redundant Ubuntu-based DHCP, Ansible-managed nodes, a Dockerized CMS, a Distributed File System for roaming profiles, and domain-joined Windows and Linux workstations. Management is handled through a dedicated GUI server (MGMT1) and an Ansible/network management host (MGMT2).

---

## Networking Diagram

![Networking Diagram](networking-diagram.png)

---

## Systems

The following table lists all systems ("boxes") in the environment. Click the links in each row to navigate to that system's notes page or relevant documentation.

| System | OS / Platform | IP Address(es) | Role | Notes | Docs |
|--------|--------------|----------------|------|-------|------|
| FW1 | PFSense | WAN: 10.0.17.X / LAN: 172.16.1.2 | Firewall between SYS265-WAN and GROUP-LAN | [FW1 Notes](FW1) | [Firewall Setup](/Sulaiman-Champ/SYS265-Final-Project/wiki/Firewall-Setup) |
| Docker | Ubuntu | 172.16.1.5 | Dockerized CMS host | [Docker Notes](Docker) | [Docker Config](/Sulaiman-Champ/SYS265-Final-Project/wiki/Docker) |
| DHCP1 | Ubuntu | 172.16.1.10 | Redundant DHCP (primary) | [DHCP1 Notes](DHCP1) | [DHCP01 & DHCP02 Docs](/Sulaiman-Champ/SYS265-Final-Project/wiki/DHCP01-&-DHCP02-Docs) |
| DHCP2 | Ubuntu | 172.16.1.11 | Redundant DHCP (secondary) | [DHCP2 Notes](DHCP2) | [DHCP01 & DHCP02 Docs](/Sulaiman-Champ/SYS265-Final-Project/wiki/DHCP01-&-DHCP02-Docs) |
| DC1 | Server 2019 Core | 172.16.1.12 | Redundant ADDS and DNS for degenerates.local | [DC1 Notes](DC1) | [AD DS Setup Redundancy](/Sulaiman-Champ/SYS265-Final-Project/wiki/AD-DS-Setup---Redundancy) |
| DC2 | Server 2019 Core | 172.16.1.13 | Redundant ADDS and DNS for degenerates.local | [DC2 Notes](DC2) | [AD DS Setup Redundancy](/Sulaiman-Champ/SYS265-Final-Project/wiki/AD-DS-Setup---Redundancy) |
| MGMT1 | Server 2019 GUI | 172.16.1.14 | Management workstation | [MGMT1 Notes](MGMT1) | |
| MGMT2 | Ubuntu | TBD (outside DHCP scope) | Ansible / Network Management | [MGMT2 Notes](MGMT2) | [MGMT02](/Sulaiman-Champ/SYS265-Final-Project/wiki/MGMT02) · [Ansible Configurations](/Sulaiman-Champ/SYS265-Final-Project/wiki/Ansible-Configurations) |
| DFS1 | Server 2019 Core | TBD | Distributed File System (profiles & desktops) | [DFS1 Notes](DFS1) | [DFS Shares](/Sulaiman-Champ/SYS265-Final-Project/wiki/DFS-Shares) |
| DFS2 | Server 2019 Core | TBD | Distributed File System (profiles & desktops) | [DFS2 Notes](DFS2) | [DFS Shares](/Sulaiman-Champ/SYS265-Final-Project/wiki/DFS-Shares) |
| W1 | Windows 10 | DHCP (.100–.150) | Domain-joined workstation | [W1 Notes](W1) | [Joining W01 & W02 to AD](/Sulaiman-Champ/SYS265-Final-Project/wiki/Joining-W01-&-W02-to-AD) |
| W2 | Windows 10 | DHCP (.100–.150) | Domain-joined workstation | [W2 Notes](W2) | [Joining W01 & W02 to AD](/Sulaiman-Champ/SYS265-Final-Project/wiki/Joining-W01-&-W02-to-AD) |
| Util | Ubuntu | 172.16.1.15 | Domain-joined utility server | [Util Notes](Util) | [Joining Util to AD](/Sulaiman-Champ/SYS265-Final-Project/wiki/Joining-Util-to-AD) · [Util Config](/Sulaiman-Champ/SYS265-Final-Project/wiki/Util-Config) |

---

## RSV

[Remote Support Vector (RSV)](RSV)

- [RVTM](/Sulaiman-Champ/SYS265-Final-Project/wiki/RVTM)
- [RVTM Updated](/Sulaiman-Champ/SYS265-Final-Project/wiki/RVTM-Updated)
- [RVTM2--in case](RVTM2--in-case)

---

## Milestones

### Milestone 1

Routing is functional across all systems and to the internet. Domain users are created and both workstations (W1, W2) are domain joined to `degenerates.local`. Redundant ADDS is operational so that domain services remain available if either DC goes offline. GitHub Wiki, Issues, Labels, Milestones, and Boards are in use. Documentation is current.

- [Milestone 01 Diagram](/Sulaiman-Champ/SYS265-Final-Project/wiki/Milestone-01-Diagram)
- [Firewall Setup](/Sulaiman-Champ/SYS265-Final-Project/wiki/Firewall-Setup)
- [AD DS Setup Redundancy](/Sulaiman-Champ/SYS265-Final-Project/wiki/AD-DS-Setup---Redundancy)
- [Joining W01 & W02 to AD](/Sulaiman-Champ/SYS265-Final-Project/wiki/Joining-W01-&-W02-to-AD)
- [Milestone One Video](https://drive.google.com/file/d/14_oaJToXJ00npLrj1-Dt3aIu47hgRrXh/view?usp=sharing)

### Milestone 2

Redundant Ubuntu DHCP is fully operational. Ansible Controller is configured with nodes managed via SSH/RSA keys. Util is joined to the `degenerates.local` domain. MGMT2 is configured. GitHub project management features remain in active use. Documentation is current.

- [Milestone 02 Diagram](/Sulaiman-Champ/SYS265-Final-Project/wiki/Milestone-02-Diagram)
- [Milestone 02 Diagram Updated](/Sulaiman-Champ/SYS265-Final-Project/wiki/Milestone-02-Diagram-Updated)
- [DNS Config](/Sulaiman-Champ/SYS265-Final-Project/wiki/DNS-Config)
- [DHCP01 & DHCP02 Docs](/Sulaiman-Champ/SYS265-Final-Project/wiki/DHCP01-&-DHCP02-Docs)
- [MGMT02](/Sulaiman-Champ/SYS265-Final-Project/wiki/MGMT02)
- [Joining Util to AD](/Sulaiman-Champ/SYS265-Final-Project/wiki/Joining-Util-to-AD)
- [Ansible Configurations](/Sulaiman-Champ/SYS265-Final-Project/wiki/Ansible-Configurations)
- [Milestone 2 Video](https://drive.google.com/file/d/1dcRITdRvceQ6iOcwpx-pbVdDKhS7yxd4/view?usp=sharing)

### Milestone 3 (Final)

Docker service is deployed with a Dockerized CMS. DFS-based roaming profiles are functioning. Ansible is managing both services and user accounts. Group Policy is fully configured. All Windows systems and at least one Linux system are joined to the `degenerates.local` domain. All documentation is finalized and up to date.

- [Util Config](/Sulaiman-Champ/SYS265-Final-Project/wiki/Util-Config)
- [DFS Shares](/Sulaiman-Champ/SYS265-Final-Project/wiki/DFS-Shares)
- [Docker Config](/Sulaiman-Champ/SYS265-Final-Project/wiki/Docker)
- [Creating an AD security group called linux-admins](/Sulaiman-Champ/SYS265-Final-Project/wiki/Creating-an-AD-security-group-called-linux%E2%80%90admins)
- [Creating a Domain Group Policy that allows W1 & W2 to remote desktop between one another](/Sulaiman-Champ/SYS265-Final-Project/wiki/Creating-a-Domain-Group-Policy-that-allows-W1---W2-to-remote-desktop-between-one-another)
- [Creating a Domain Group Policy that applies corporate wallpaper to W1, W2, and MGMT1](/Sulaiman-Champ/SYS265-Final-Project/wiki/Creating-a-Domain-Group-Policy-that-applies-corporate-wallpaper-to-W1---W2---MGMT1)
- [All Windows systems and at least 1 Linux system joined to degenerates.local domain](/Sulaiman-Champ/SYS265-Final-Project/wiki/All-Windows-systems-and-at-least-1-Linux-system-joined-to-degenerates.local-domain)

---

## General

- [Formatting Prompt](/Sulaiman-Champ/SYS265-Final-Project/wiki/Formatting-Prompt)
- [RVTM](/Sulaiman-Champ/SYS265-Final-Project/wiki/RVTM)
- [RVTM Updated](/Sulaiman-Champ/SYS265-Final-Project/wiki/RVTM-Updated)