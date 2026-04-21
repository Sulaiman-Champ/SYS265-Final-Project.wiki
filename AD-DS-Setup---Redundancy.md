# Redundant Active Directory Domain Services — Build Guide
 
Windows Server 2019 Core, CLI only, no GUI. Domain: `degenerates.local` | DC01-DDC1 (`172.16.1.12`) + DC02-DDC1 (`172.16.1.13`) — redundant AD DS and DNS.
 
---
 
## Phase 1 — Prepare All Servers
 
### Set Hostname
 
Run on DC01-DDC1:
 
```powershell
Rename-Computer -NewName "DC01-DDC1" -Force
Restart-Computer
```
 
Run on DC02-DDC1:
 
```powershell
Rename-Computer -NewName "DC02-DDC1" -Force
Restart-Computer
```
 
### Set Static IP
 
Run on DC01-DDC1 after reboot:
 
```powershell
netsh interface ip set address name="Ethernet" static 172.16.1.12 255.255.255.0 172.16.1.2
netsh interface ip set dns name="Ethernet" static 8.8.8.8
```
 
Run on DC02-DDC1 after reboot:
 
```powershell
netsh interface ip set address name="Ethernet" static 172.16.1.13 255.255.255.0 172.16.1.2
netsh interface ip set dns name="Ethernet" static 172.16.1.12
```
 
### Install AD DS Role
 
Run on both servers:
 
```powershell
Install-WindowsFeature -Name AD-Domain-Services, DNS -IncludeManagementTools
```
 
---
 
## Phase 2 — Promote DC01-DDC1
 
This creates a new forest and makes DC01-DDC1 the first domain controller with DNS installed. The server will auto-reboot when complete.
 
```powershell
Install-ADDSForest -DomainName "degenerates.local"
```
 
After reboot, verify domain administrator context and domain health:
 
```powershell
whoami
Get-ADDomain
Get-ADForest
netdom query fsmo
```
 
All five FSMO roles should be on DC01-DDC1.
 
<img width="478" height="159" alt="{AEE4BEF3-CDAE-4B30-931D-6ECAFB946FC2}" src="https://github.com/user-attachments/assets/766acfbf-97e5-4170-9306-35c3b8eed278" />
 
---
 
## Phase 3 — Promote DC02-DDC1
 
Point DC02-DDC1 DNS at DC01-DDC1 so it can resolve the domain before joining:
 
```powershell
netsh interface ip set dns name="Ethernet" static 172.16.1.12
```
 
Join the domain:
 
```powershell
Add-Computer -DomainName "degenerates.local" -Credential (Get-Credential) -Restart
```
 
After reboot, promote DC02-DDC1 as an additional domain controller:
 
```powershell
Install-ADDSDomainController `
  -DomainName "degenerates.local" `
  -InstallDns:$true `
  -CreateDnsDelegation:$false `
  -Credential (Get-Credential DEGENERATES\Administrator) `
  -SafeModeAdministratorPassword (ConvertTo-SecureString "YourDSRMPassword!" -AsPlainText -Force) `
  -Force:$true
```
 
DC02-DDC1 will reboot and begin replicating the AD database from DC01-DDC1. Both DCs now hold a full writable copy.
 
---
 
## Phase 4 — Verify Replication
 
Check replication partner status and force an immediate sync:
 
```powershell
Get-ADReplicationPartnerMetadata -Target "DC01-DDC1" -Scope Domain
Sync-ADObject -Object (Get-ADDomain).DistinguishedName -Source DC01-DDC1 -Destination DC02-DDC1
repadmin /replsummary
repadmin /showrepl
dcdiag /test:replications /v
```
 
No errors in `dcdiag` confirms healthy replication.
 
<img width="696" height="300" alt="{3288BC34-06EB-4290-96EA-3A1099EC7295}" src="https://github.com/user-attachments/assets/cf63628e-eaf1-4785-a82d-914d41dde858" />
 
<img width="800" height="685" alt="{9D96234F-22F4-4166-8FD4-F27BE6523178}" src="https://github.com/user-attachments/assets/003210e5-c613-4793-9f84-0a2021980eef" />

---
 
## Phase 5 — DNS Redundancy
 
AD-integrated DNS zones replicate automatically with AD, so DC02-DDC1 has DNS after promotion. Verify both DCs host the same zones:
 
```powershell
Get-DnsServerZone -ComputerName DC01-DDC1
Get-DnsServerZone -ComputerName DC02-DDC1
```
 
Both should show `degenerates.local` as an `ActiveDirectory`-replication-scope zone. Update DHCP to hand out both DC IPs as DNS servers so clients fail over automatically — primary `172.16.1.12`, secondary `172.16.1.13`.
 
---

 
## Redundancy Testing and Validation
 
### Confirm Both DCs Are Operational
 
```powershell
Get-ADDomainController -Filter * | Select-Object Name, Site, IsGlobalCatalog, IsReadOnly, OperationMasterRoles
dcdiag /test:replications /test:connectivity /test:dns /v
repadmin /replsummary
```
 
### Verify Replication Is in Sync
 
Create a test user on DC01-DDC1, force replication, and confirm it appears on DC02-DDC1:
 
```powershell
New-ADUser -Name "TestRedundancy" -SamAccountName "testredundancy" -Enabled $false
repadmin /syncall /AdeP
Get-ADUser -Identity "testredundancy" -Server "DC02-DDC1"
Remove-ADUser -Identity "testredundancy" -Confirm:$false
```
 
### Simulate DC01-DDC1 Failure
 
Shut down DC01-DDC1, then from a domain-joined machine confirm DC02-DDC1 is handling authentication and DNS:
 
```powershell
nltest /dsgetdc:degenerates.local
whoami /fqdn
nslookup degenerates.local 172.16.1.13
Resolve-DnsName degenerates.local -Server 172.16.1.13
```
 
After bringing DC01-DDC1 back online, confirm it rejoins replication cleanly:
 
```powershell
repadmin /showrepl
dcdiag /test:replications /v
```
 
### Simulate DC02-DDC1 Failure
 
Repeat with DC02-DDC1 offline, confirming DC01-DDC1 handles all requests alone:
 
```powershell
nltest /dsgetdc:degenerates.local
nslookup degenerates.local 172.16.1.12
Resolve-DnsName degenerates.local -Server 172.16.1.12
```
 
### DNS Redundancy Validation
 
Confirm both DCs answer authoritatively and return identical SRV records:
 
```powershell
nslookup degenerates.local 172.16.1.12
nslookup degenerates.local 172.16.1.13
nslookup -type=SRV _ldap._tcp.degenerates.local 172.16.1.12
nslookup -type=SRV _ldap._tcp.degenerates.local 172.16.1.13
```
 
 
### Expected Results Summary
 
| Test | Pass condition |
|---|---|
| `dcdiag /test:replications` | No errors on either DC |
| `repadmin /replsummary` | 0 failures, replication delta < 15 min |
| Test user replicates | Object visible on DC02-DDC1 within seconds of syncall |
| DC01-DDC1 offline | nltest returns DC02-DDC1, logins succeed |
| DC02-DDC1 offline | nltest returns DC01-DDC1, logins succeed |
| DNS on both DCs | Both return identical SRV and A records |
| DC returns online | repadmin /showrepl shows 0 failures after resync |
 