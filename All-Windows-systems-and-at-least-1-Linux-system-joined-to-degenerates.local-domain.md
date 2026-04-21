## **All Windows Systems and 1 Linux System are domain-joined to the degenerates.local domain:**
<img width="851" height="986" alt="{6ED532F2-41F3-4866-B1A0-96EFACF6FC8F}" src="https://github.com/user-attachments/assets/3ef7504c-2dea-4958-a383-46236c164f76" />
<img width="783" height="948" alt="{EF5F44AC-7199-456D-B21D-0950DA3A3324}" src="https://github.com/user-attachments/assets/c3704360-4523-4939-a1ae-b4406abe1c98" />


## RVTM — Requirement 5: Active Directory Infrastructure
 
MGMT1, DC01-DDC1, DC02-DDC1, dfs1-ddc1, DFS2-DDC1, and all workstations must be joined to degenerates.local. At least one Linux system must also be domain joined.
 
### Test Procedure
 
From MGMT1, list all domain-joined computers and confirm all expected systems are present:
 
```powershell
Get-ADComputer -Filter * | Select-Object Name, DNSHostName | Sort-Object Name
```
 
Confirm each system individually:
 
```powershell
Get-ADComputer -Identity "DC01-DDC1"
Get-ADComputer -Identity "DC02-DDC1"
Get-ADComputer -Identity "dfs1-ddc1"
Get-ADComputer -Identity "DFS2-DDC1"
Get-ADComputer -Identity "MGMT1"
Get-ADComputer -Identity "W01-DDC1"
Get-ADComputer -Identity "W02-DDC1"
```
 
From each Windows workstation, confirm domain membership:
 
```cmd
systeminfo | findstr /B /C:"Domain"
whoami
```
 
### Expected Results
 
| # | Test | Expected |
|---|---|---|
| 1 | `Get-ADComputer -Filter *` from MGMT1 | All systems listed — DCs, DFS, MGMT1, W1, W2, Util |
| 2 | `whoami` on W1 | `degenerates\w1-user` |
| 3 | `whoami` on W2 | `degenerates\w2-user` |