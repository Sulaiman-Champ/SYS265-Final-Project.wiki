<img width="870" height="880" alt="image" src="https://github.com/user-attachments/assets/c81bb891-bed2-49dc-a308-038bbd155850" />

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

title SYS265 Network Topology\n172.16.1.0/24 (ddc1-LAN)

cloud "SYS265-WAN\n10.0.17.0/24" as WAN #FFF3E0

rectangle "Firewall" as fw_group #FFF8E1 {
  node "FW1\npfSense\nWAN: 10.0.17.75\nLAN: 172.16.1.2" as FW1 #FFECB3
}

rectangle "ddc1-LAN — 172.16.1.0/24" as LAN #F5F5F5 {

  rectangle "Active Directory / DNS\nRedundant AD DS + DNS" as ad_group #E8EAF6 {
    node "DC1\nWin Server 2022\n172.16.1.12" as DC1
    node "DC2\nWin Server 2022\n172.16.1.13" as DC2
  }

  rectangle "Management Systems" as mgmt_group #EFEBE9 {
    node "MGMT1\nWin Server 2022\n172.16.1.14" as MGMT1
  }

  rectangle "Client Subnet — 172.16.1.100 – 150\nDomain joined · DHCP assigned" as client_group #E0F7FA {
    node "W1\nWindows 11 Pro\n172.16.1.124" as W1
    node "W2\nWindows 11 Pro\n172.16.1.126" as W2
  }
}

WAN -[#E65100,thickness=3]- FW1 : "WAN uplink"
FW1 -[#1565C0,thickness=3]- ad_group : "gateway\n172.16.1.2"
DC1 .[#3F51B5,dashed].> DC2 : "AD replication"
client_group -[#3F51B5]-> ad_group : "AD auth\n+ DNS"
MGMT1 .[#6D4C41,dashed].> ad_group : "server\nmanagement"

legend right
|<#FFECB3> | Firewall |
|<#E8EAF6> | AD / DNS |
|<#EFEBE9> | Management |
|<#E0F7FA> | Clients |
| <#FFFFFF> —→ | Service flow |
| <#FFFFFF> ··> | Management / replication |
endlegend

@enduml