<img width="1319" height="1409" alt="image" src="https://github.com/user-attachments/assets/e3366e7f-4d55-49c9-8ef6-e14fca05d084" />
<img width="1439" height="1281" alt="image" src="https://github.com/user-attachments/assets/05d67a9c-7aeb-46bc-8de0-8689c4e3aece" />


@startuml Network_Diagram

!define ICON_COLOR #4a90d9
skinparam backgroundColor #FEFEFE
skinparam defaultFontName "Segoe UI"
skinparam defaultFontSize 11
skinparam roundcorner 8
skinparam shadowing false
skinparam nodesep 60
skinparam ranksep 40

skinparam rectangle {
  BackgroundColor #FFFFFF
  BorderColor #CCCCCC
  FontColor #333333
}

skinparam cloud {
  BackgroundColor #FFF3E0
  BorderColor #E65100
}

skinparam node {
  BackgroundColor #E3F2FD
  BorderColor #1565C0
}

title **SYS265 Network Topology**\n172.16.1.0/24 (ddc1-LAN)

' ===== WAN =====
cloud "**SYS265-WAN**\n10.0.17.0/24" as WAN #FFF3E0 {
}

' ===== FIREWALL =====
rectangle "**Firewall**" as fw_group #FFF8E1 {
  node "**FW1**\npfSense" as FW1 #FFECB3 {
    label "WAN: 10.0.17.75\nLAN: 172.16.1.2" as fw_label
  }
}

' ===== LAN ZONE =====
rectangle "**ddc1-LAN  —  172.16.1.0/24**" as LAN #F5F5F5 {

  ' --- Domain Controllers ---
  rectangle "**Active Directory / DNS**\nRedundant AD DS + DNS" as ad_group #E8EAF6 {
    node "**DC1**\nWin Server 2019 Core\n172.16.1.12" as DC1
    node "**DC2**\nWin Server 2019 Core\n172.16.1.13" as DC2
  }

  ' --- DHCP Servers ---
  rectangle "**DHCP Services**\nRedundant · Managed via Ansible (SSH/RSA)" as dhcp_group #E8F5E9 {
    node "**DHCP1**\nRockyOS\n172.16.1.10" as DHCP1
    node "**DHCP2**\nRockyOS\n172.16.1.11" as DHCP2
  }

  ' --- File Services ---
  rectangle "**Distributed File System**\nUser profiles & desktop data" as dfs_group #FFF3E0 {
    node "**DFS1**\nWin Server 2019 Core" as DFS1
    node "**DFS2**\nWin Server 2019 Core" as DFS2
  }

  ' --- Infrastructure Servers ---
  rectangle "**Infrastructure Servers**" as infra_group #F3E5F5 {
    node "**Docker**\nUbuntu · 172.16.1.5\nDockerized CMS" as DOCKER
    node "**Util**\nRockyOS · 172.16.1.15\nDomain joined" as UTIL
  }

  ' --- Management Systems ---
  rectangle "**Management Systems**" as mgmt_group #EFEBE9 {
    node "**MGMT1**\nWin Server 2019 (GUI)\n172.16.1.14" as MGMT1
    node "**MGMT2**\nUbuntu · Static IP\nAnsible / Network Mgmt" as MGMT2
  }

  ' --- Client Systems ---
  rectangle "**Client Subnet  —  172.16.1.100 – 150**\nDomain joined · DHCP assigned" as client_group #E0F7FA {
    node "**W1**\nWindows 10" as W1
    node "**W2**\nWindows 10" as W2
  }
}

' ========== RELATIONSHIPS ==========

' WAN to Firewall
WAN -[#E65100,thickness=3]- FW1 : "WAN uplink"

' Firewall to LAN segments
FW1 -[#1565C0,thickness=3]- ad_group : "gateway\n172.16.1.2"

' Domain services
DC1 .[#3F51B5,dashed].> DC2 : "AD replication"
DFS1 .[#E65100,dashed].> DFS2 : "DFS replication"

' DHCP serves clients
DHCP1 -[#388E3C]-> client_group : "DHCP leases"
DHCP2 -[#388E3C]-> client_group : "DHCP failover"

' Clients use AD/DNS
client_group -[#3F51B5]-> ad_group : "AD auth\n+ DNS"

' Clients use DFS
client_group -[#E65100]-> dfs_group : "profiles &\ndesktop data"

' Ansible management
MGMT2 .[#6D4C41,dashed].> DHCP1 : "Ansible\n(SSH/RSA)"
MGMT2 .[#6D4C41,dashed].> DHCP2 : "Ansible\n(SSH/RSA)"

' MGMT1 manages servers
MGMT1 .[#6D4C41,dashed].> ad_group : "server\nmanagement"

' DFS joined to domain
dfs_group -[#3F51B5]-> ad_group : "domain\nmember"

' Util joined to domain
UTIL -[#3F51B5]-> ad_group : "domain\nmember"

' ===== LEGEND =====
legend right
  |<#FFECB3>     | Firewall |
  |<#E8EAF6>     | AD / DNS |
  |<#E8F5E9>     | DHCP Services |
  |<#FFF3E0>     | File Services |
  |<#F3E5F5>     | Infrastructure |
  |<#EFEBE9>     | Management |
  |<#E0F7FA>     | Clients |
  | <#FFFFFF> **—→** | Service flow |
  | <#FFFFFF> **··>** | Management / replication |
endlegend

@enduml

@startuml
skinparam backgroundColor #FEFEFE
skinparam defaultFontName "Segoe UI"
skinparam defaultFontSize 11
skinparam roundcorner 8
skinparam shadowing false
skinparam nodesep 60
skinparam ranksep 40
skinparam node {
  BackgroundColor #E3F2FD
  BorderColor #1565C0
}
skinparam package {
  BackgroundColor #FFFFFF
  BorderColor #CCCCCC
  FontColor #333333
}
skinparam cloud {
  BackgroundColor #FFF3E0
  BorderColor #E65100
}

title SYS265 Network Topology\n172.16.1.0/24 (ddc1-LAN)

cloud "SYS265-WAN\n10.0.17.0/24" as WAN

node "FW1\npfSense\nWAN: 10.0.17.75 | LAN: 172.16.1.2" as FW1 #FFECB3

package "Active Directory / DNS\nRedundant AD DS + DNS" as ad_group #E8EAF6 {
  node "DC1\nWin Server 2022\n172.16.1.12" as DC1
  node "DC2\nWin Server 2022\n172.16.1.13" as DC2
}

package "DHCP Services\nRedundant · Managed via Ansible" as dhcp_group #E8F5E9 {
  node "DHCP1\nUbuntu\n172.16.1.10" as DHCP1
  node "DHCP2\nUbuntu\n172.16.1.11" as DHCP2
}

package "Distributed File System\nUser profiles & desktop data" as dfs_group #FFF3E0 {
  node "DFS1\nWin Server 2019 Core" as DFS1
  node "DFS2\nWin Server 2019 Core" as DFS2
}

package "Infrastructure Servers" as infra_group #F3E5F5 {
  node "Docker\nUbuntu · 172.16.1.5\nDockerized CMS" as DOCKER
  node "Util\nRockyOS · 172.16.1.15\nDomain joined" as UTIL
}

package "Management Systems" as mgmt_group #EFEBE9 {
  node "MGMT1\nWin Server 2022\n172.16.1.14" as MGMT1
  node "MGMT2\nUbuntu · Static IP\nAnsible / Network Mgmt" as MGMT2
}

package "Client Subnet 172.16.1.100-150\nDomain joined · DHCP assigned" as client_group #E0F7FA {
  node "W1\nWindows 11 Pro\n172.16.1.124" as W1
  node "W2\nWindows 11 Pro\n172.16.1.126" as W2
}

WAN -[#E65100,thickness=3]- FW1 : "WAN uplink"
FW1 -[#1565C0,thickness=3]- ad_group : "gateway 172.16.1.2"
DC1 .[#3F51B5,dashed].> DC2 : "AD replication"
DFS1 .[#E65100,dashed].> DFS2 : "DFS replication"
DHCP1 -[#388E3C]-> client_group : "DHCP leases"
DHCP2 -[#388E3C]-> client_group : "DHCP failover"
client_group -[#3F51B5]-> ad_group : "AD auth + DNS"
client_group -[#E65100]-> dfs_group : "profiles & desktop data"
MGMT2 .[#6D4C41,dashed].> DHCP1 : "Ansible (SSH/RSA)"
MGMT2 .[#6D4C41,dashed].> DHCP2 : "Ansible (SSH/RSA)"
MGMT1 .[#6D4C41,dashed].> ad_group : "server management"
dfs_group -[#3F51B5]-> ad_group : "domain member"
UTIL -[#3F51B5]-> ad_group : "domain member"

legend right
|<#FFECB3> | Firewall |
|<#E8EAF6> | AD / DNS |
|<#E8F5E9> | DHCP Services |
|<#FFF3E0> | File Services |
|<#F3E5F5> | Infrastructure |
|<#EFEBE9> | Management |
|<#E0F7FA> | Clients |
|<#FFFFFF> —→ | Service flow |
|<#FFFFFF> ··> | Management / replication |
endlegend
@enduml