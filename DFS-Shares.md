# DFS Profile Redirection — Group Policy
 
**Requirement 10:** Create a Domain Group Policy that moves W1 and W2 user profiles and home directories to a DFS share.
 
**Domain:** `degenerates.local`  
**DFS Servers:** `dfs1-ddc1` (primary), `DFS2-DDC1` (secondary)  
**Affected Users:** `w1-user`, `w2-user` (OU: Workstation Users)
 
---
 
## Step 1 — Create DFS folders and shares
 
Run on **both dfs1-ddc1 and DFS2-DDC1**:
 
```powershell
New-Item -Path "C:\DFS\Profiles" -ItemType Directory -Force
New-Item -Path "C:\DFS\HomeDirectories" -ItemType Directory -Force
 
New-SmbShare -Name "Profiles$" -Path "C:\DFS\Profiles" -FullAccess "degenerates\Domain Admins" -ChangeAccess "degenerates\Domain Users"
New-SmbShare -Name "HomeDirectories$" -Path "C:\DFS\HomeDirectories" -FullAccess "degenerates\Domain Admins" -ChangeAccess "degenerates\Domain Users"
```
 
<img width="569" height="750" alt="{A6F7EBAA-D65A-47C9-ABFE-CB9560D5143B}" src="https://github.com/user-attachments/assets/3129c665-c027-47f1-bea4-3c9da2cb1435" />
 
---
 
## Step 2 — Set NTFS permissions
 
Run on **both DFS servers**:
 
```powershell
$acl = Get-Acl "C:\DFS\Profiles"
$rule = New-Object System.Security.AccessControl.FileSystemAccessRule("degenerates\Domain Users","Modify","ContainerInherit,ObjectInherit","None","Allow")
$acl.SetAccessRule($rule)
Set-Acl "C:\DFS\Profiles" $acl
 
$acl = Get-Acl "C:\DFS\HomeDirectories"
$acl.SetAccessRule($rule)
Set-Acl "C:\DFS\HomeDirectories" $acl
```
 
<img width="832" height="117" alt="{E9CC49EA-104A-4072-8543-FB06A6AB3B51}" src="https://github.com/user-attachments/assets/bb7d8020-4241-40db-a83f-57144fb94201" />

> dfs1-ddc1 example
---
 
## Step 3 — Create DFS namespace and add targets
 
Run from **MGMT1**:
 
```powershell
New-DfsnRoot -TargetPath "\\dfs1-ddc1\Profiles$" -Type DomainV2 -Path "\\degenerates.local\Profiles"
New-DfsnRoot -TargetPath "\\dfs1-ddc1\HomeDirectories$" -Type DomainV2 -Path "\\degenerates.local\HomeDirectories"
 
New-DfsnRootTarget -Path "\\degenerates.local\Profiles" -TargetPath "\\DFS2-DDC1\Profiles$"
New-DfsnRootTarget -Path "\\degenerates.local\HomeDirectories" -TargetPath "\\DFS2-DDC1\HomeDirectories$"
```
 
Verify:
 
```powershell
Get-DfsnRootTarget -Path "\\degenerates.local\Profiles"
Get-DfsnRootTarget -Path "\\degenerates.local\HomeDirectories"
```
 
<img width="1076" height="404" alt="{120DEED2-4E5E-486A-B84C-9BC4E37F0865}" src="https://github.com/user-attachments/assets/cd904f08-6c19-45aa-896c-1166292ee850" />
 
---
 
## Step 4 — Configure DFS replication
 
Run from **MGMT1**:
 
```powershell
# Profiles
New-DfsReplicationGroup -GroupName "ProfilesRG" -DomainName "degenerates.local"
New-DfsReplicatedFolder -GroupName "ProfilesRG" -FolderName "Profiles" -DomainName "degenerates.local"
Add-DfsrMember -GroupName "ProfilesRG" -ComputerName "dfs1-ddc1" -DomainName "degenerates.local"
Add-DfsrMember -GroupName "ProfilesRG" -ComputerName "DFS2-DDC1" -DomainName "degenerates.local"
Set-DfsrMembership -GroupName "ProfilesRG" -FolderName "Profiles" -ComputerName "dfs1-ddc1" -ContentPath "C:\DFS\Profiles" -PrimaryMember $true -DomainName "degenerates.local" -Force
Set-DfsrMembership -GroupName "ProfilesRG" -FolderName "Profiles" -ComputerName "DFS2-DDC1" -ContentPath "C:\DFS\Profiles" -PrimaryMember $false -DomainName "degenerates.local" -Force
Add-DfsrConnection -GroupName "ProfilesRG" -SourceComputerName "dfs1-ddc1" -DestinationComputerName "DFS2-DDC1" -DomainName "degenerates.local"
 
# HomeDirectories
New-DfsReplicationGroup -GroupName "HomeDirectoriesRG" -DomainName "degenerates.local"
New-DfsReplicatedFolder -GroupName "HomeDirectoriesRG" -FolderName "HomeDirectories" -DomainName "degenerates.local"
Add-DfsrMember -GroupName "HomeDirectoriesRG" -ComputerName "dfs1-ddc1" -DomainName "degenerates.local"
Add-DfsrMember -GroupName "HomeDirectoriesRG" -ComputerName "DFS2-DDC1" -DomainName "degenerates.local"
Set-DfsrMembership -GroupName "HomeDirectoriesRG" -FolderName "HomeDirectories" -ComputerName "dfs1-ddc1" -ContentPath "C:\DFS\HomeDirectories" -PrimaryMember $true -DomainName "degenerates.local" -Force
Set-DfsrMembership -GroupName "HomeDirectoriesRG" -FolderName "HomeDirectories" -ComputerName "DFS2-DDC1" -ContentPath "C:\DFS\HomeDirectories" -PrimaryMember $false -DomainName "degenerates.local" -Force
Add-DfsrConnection -GroupName "HomeDirectoriesRG" -SourceComputerName "dfs1-ddc1" -DestinationComputerName "DFS2-DDC1" -DomainName "degenerates.local"
```

 
---
 
## Step 5 — Create and configure the GPO
 
Run from **MGMT1**:
 
```powershell
New-GPO -Name "DFS-ProfileRedirection" -Domain "degenerates.local"
New-GPLink -Name "DFS-ProfileRedirection" -Target "OU=Workstation Users,DC=degenerates,DC=local"
 
$gpo = "DFS-ProfileRedirection"
 
Set-GPRegistryValue -Name $gpo `
  -Key "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders" `
  -ValueName "Personal" -Type ExpandString `
  -Value "\\degenerates.local\HomeDirectories\%USERNAME%"
 
Set-GPRegistryValue -Name $gpo `
  -Key "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders" `
  -ValueName "Desktop" -Type ExpandString `
  -Value "\\degenerates.local\Profiles\%USERNAME%\Desktop"
```
 
<img width="756" height="616" alt="{5A83DF9F-3347-42F0-9362-FF2617FE591E}" src="https://github.com/user-attachments/assets/02c055b3-a9a5-4d85-aa0f-bccf52add4e9" />
 
---
 
## Step 6 — Create users, OU, and set profile paths
 
Run from **MGMT1**:
 
```powershell
New-ADUser -Name "w1-user" -SamAccountName "w1-user" -AccountPassword (ConvertTo-SecureString "ILoveJoe2026!" -AsPlainText -Force) -Enabled $true
New-ADUser -Name "w2-user" -SamAccountName "w2-user" -AccountPassword (ConvertTo-SecureString "ILoveJoe2026!" -AsPlainText -Force) -Enabled $true
 
New-ADOrganizationalUnit -Name "Workstation Users" -Path "DC=degenerates,DC=local"
 
Move-ADObject -Identity "CN=w1-user,CN=Users,DC=degenerates,DC=local" -TargetPath "OU=Workstation Users,DC=degenerates,DC=local"
Move-ADObject -Identity "CN=w2-user,CN=Users,DC=degenerates,DC=local" -TargetPath "OU=Workstation Users,DC=degenerates,DC=local"
 
Get-ADUser -Filter * -SearchBase "OU=Workstation Users,DC=degenerates,DC=local" | ForEach-Object {
    Set-ADUser $_ `
      -ProfilePath "\\degenerates.local\Profiles\$($_.SamAccountName)" `
      -HomeDirectory "\\degenerates.local\HomeDirectories\$($_.SamAccountName)" `
      -HomeDrive "H:"
}
```
 
Verify:
 
```powershell
Get-ADUser -Filter * -SearchBase "OU=Workstation Users,DC=degenerates,DC=local" `
  -Properties ProfilePath, HomeDirectory, HomeDrive | `
  Select-Object Name, ProfilePath, HomeDirectory, HomeDrive
```
 
<img width="752" height="252" alt="{CFAA43E2-B0FB-4DB2-94CD-E46A8819BC90}" src="https://github.com/user-attachments/assets/019e243f-8e94-47c5-8356-46f0bea25caf" />
 
---
 
## Step 7 — Verify on W1 and W2
 
Log into W1 as `w1-user`, log into W2 as `w2-user`. Run on each:
 
```cmd
gpupdate /force
gpresult /r /scope:user
```
 
Confirm `DFS-ProfileRedirection` appears under Applied Group Policy Objects and the Roaming Profile path shows `\\degenerates.local\Profiles\<username>.V6`.
 
<img width="749" height="500" alt="{C8781A0B-0A15-462B-BC5D-9A9FABA3180D}" src="https://github.com/user-attachments/assets/776e0b67-075b-4e2e-893a-9f3d4f60eff7" />
<img width="682" height="477" alt="{6432F116-C484-4EBA-987B-664479B9C275}" src="https://github.com/user-attachments/assets/e4de3b61-de04-47e3-8871-fc904ed86f0a" />
 
---
 
## RVTM — Requirement 10: DFS-Based Profiles via Group Policy
 
Create a Domain Group Policy that moves W1 and W2 user profiles and home directories to a DFS share.
 
### Test Procedure
 
From MGMT1, confirm the GPO exists, is enabled, and is linked to the correct OU:
 
```powershell
Get-GPO -Name "DFS-ProfileRedirection"
(Get-GPInheritance -Target "OU=Workstation Users,DC=degenerates,DC=local").GpoLinks
```
 
Confirm profile and home directory paths are set correctly on both users:
 
```powershell
Get-ADUser -Filter * -SearchBase "OU=Workstation Users,DC=degenerates,DC=local" `
  -Properties ProfilePath, HomeDirectory, HomeDrive | `
  Select-Object Name, ProfilePath, HomeDirectory, HomeDrive
```
 
Log into W1 as `w1-user` and W2 as `w2-user`. On each machine, force a policy update and confirm the GPO is applied:
 
```cmd
gpupdate /force
gpresult /r /scope:user
```
 
Confirm the H: drive is mapped:
 
```powershell
Get-PSDrive H
```
 
Write a test file to H: and confirm it appears on the DFS share from MGMT1:
 
```cmd
echo "DFS test" > H:\test.txt
```
 
```powershell
Get-ChildItem "\\degenerates.local\HomeDirectories\w1-user"
Get-ChildItem "\\degenerates.local\HomeDirectories\w2-user"
```
 
Confirm DFS replication by checking the file also appears on DFS2-DDC1:
 
```powershell
Get-ChildItem "\\DFS2-DDC1\HomeDirectories$\w1-user"
```
 
### Expected Results
 
| # | Test | Expected |
|---|---|---|
| 1 | `gpresult /r` on W1 as w1-user | DFS-ProfileRedirection listed, Roaming Profile path shown |
| 2 | `gpresult /r` on W2 as w2-user | DFS-ProfileRedirection listed, Roaming Profile path shown |
| 3 | H: drive visible on W1 and W2 | Maps to `\\degenerates.local\HomeDirectories\<username>` |
| 4 | Test file written to H: visible on DFS share from MGMT1 | `test.txt` present in HomeDirectories share |