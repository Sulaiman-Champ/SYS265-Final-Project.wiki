<img width="1552" height="1649" alt="image" src="https://github.com/user-attachments/assets/a2d4cb00-dcfe-4006-aada-a9bc2852e9f2" />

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
package "ddc1-LAN 172.16.1.0/24" as LAN #F5F5F5 {
  package "Active Directory / DNS\nRedundant AD DS + DNS" as ad_group #E8EAF6 {
    node "DC1\nWin Server 2022\n172.16.1.12" as DC1
    node "DC2\nWin Server 2022\n172.16.1.13" as DC2
  }
  package "DHCP Services\nRedundant · Managed via Ansible" as dhcp_group #E8F5E9 {
    node "DHCP1\nUbuntu\n172.16.1.10" as DHCP1
    node "DHCP2\nUbuntu\n172.16.1.11" as DHCP2
  }
  package "Distributed File System\nUser profiles & home dirs via GPO" as dfs_group #FFF3E0 {
    node "DFS1\nWin Server 2022\n172.16.1.123" as DFS1
    node "DFS2\nWin Server 2022\n172.16.1.122" as DFS2
  }
  package "Infrastructure Servers" as infra_group #F3E5F5 {
    node "Docker\nUbuntu · 172.16.1.5\nWiki App (Grav)" as DOCKER
    node "Util\nUbuntu · 172.16.1.15\nDomain joined · members of linux-admins can sudo to root" as UTIL
  }
  package "Management Systems" as mgmt_group #EFEBE9 {
    node "MGMT1\nWin Server 2022\n172.16.1.14\nCorporate Wallpaper GPO" as MGMT1
    node "MGMT2\nUbuntu · 172.16.1.20\nAnsible Controller" as MGMT2
  }
  package "Client Subnet 172.16.1.100-150\nDomain joined · DHCP assigned" as client_group #E0F7FA {
    node "W1\nWindows 11 Pro\n172.16.1.124\nRDP + Wallpaper GPO" as W1
    node "W2\nWindows 11 Pro\n172.16.1.128\nRDP + Wallpaper GPO" as W2
  }
}
WAN -[#E65100,thickness=3]- FW1 : "WAN uplink"
FW1 -[#1565C0,thickness=3]- LAN : "gateway 172.16.1.2"
DC1 .[#3F51B5,dashed].> DC2 : "AD replication"
DFS1 .[#E65100,dashed].> DFS2 : "DFS replication"
DHCP1 -[#388E3C]-> client_group : "DHCP leases"
DHCP2 -[#388E3C]-> client_group : "DHCP failover"
client_group -[#3F51B5]-> ad_group : "AD auth + DNS"
MGMT1 -[#3F51B5]-> ad_group : "AD auth + DNS"
dfs_group -[#3F51B5]-> ad_group : "AD auth + DNS"
UTIL -[#3F51B5]-> ad_group : "AD auth + DNS"
client_group -[#E65100]-> dfs_group : "profiles & home dirs (GPO)"
MGMT2 .[#6D4C41,dashed].> DHCP1 : "Ansible (SSH/RSA)"
MGMT2 .[#6D4C41,dashed].> DHCP2 : "Ansible (SSH/RSA)"
MGMT2 .[#6D4C41,dashed].> UTIL : "Ansible · apt pkg · yum pkg\nnew Linux user · app deploy"
MGMT2 .[#6D4C41,dashed].> DC1 : "Ansible · new Windows user"
MGMT2 .[#6D4C41,dashed].> DFS1 : "Ansible (SSH/RSA)"
MGMT2 .[#6D4C41,dashed].> DFS2 : "Ansible (SSH/RSA)"
MGMT2 .[#6D4C41,dashed].> MGMT1 : "Ansible (SSH/RSA)"
W1 .[#9C27B0,dashed].> W2 : "RDP (GPO)"
W2 .[#9C27B0,dashed].> W1 : "RDP (GPO)"
legend right
|<#FFECB3> | Firewall |
|<#F5F5F5> | LAN |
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