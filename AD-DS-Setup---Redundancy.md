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
 
## RVTM — Requirement 1: Redundant AD Infrastructure
 
Redundant AD infrastructure using DC01-DDC1 and DC02-DDC1. One should be able to turn off DC01-DDC1 or DC02-DDC1 and still be able to manage AD and login via W1, W2, and MGMT1.
 
### Derived Requirement 1.1 — Connectivity
 
W1, W2, and MGMT1 should be able to reach internet resources via FW1 by name and by IP address.
 
### Test Procedure
 
With both DC01-DDC1 and DC02-DDC1 running, confirm both DCs are healthy from MGMT1:
 
```powershell
Get-ADDomainController -Filter * | Select-Object Name, Site, IsGlobalCatalog
dcdiag /test:replications /v
repadmin /replsummary
```
 
Shut down DC01-DDC1. From W1, log in as `w1-user` — login must succeed. From MGMT1, confirm DC02-DDC1 is handling requests:
 
```powershell
nltest /dsgetdc:degenerates.local
Get-ADUser -Filter * | Select-Object Name
```
 
Bring DC01-DDC1 back online, then repeat with DC02-DDC1 offline to confirm DC01-DDC1 handles all requests alone.
 
For requirement 1.1, run the following from W1, W2, and MGMT1:
 
```cmd
ping 8.8.8.8
ping google.com
nslookup degenerates.local
```
 
### Expected Results
 
| # | Test | Expected | Result | Screenshot |
|---|---|---|---|---|
| 1 | `dcdiag /test:replications` on both DCs | No errors | | |
| 2 | `repadmin /replsummary` | 0 failures | | |
| 3 | Login to W1 with DC01-DDC1 offline | Login succeeds via DC02-DDC1 | | |
| 4 | `nltest /dsgetdc` with DC01-DDC1 offline | Returns DC02-DDC1 | | |
| 5 | AD management from MGMT1 with DC01-DDC1 offline | `Get-ADUser` returns results | | |
| 6 | Repeat tests 3–5 with DC02-DDC1 offline | Same results via DC01-DDC1 | | |
| 1.1 | `ping 8.8.8.8` from W1, W2, MGMT1 | Reply received | | |
| 1.1 | `ping google.com` from W1, W2, MGMT1 | Reply received — DNS resolving | | |
 
---