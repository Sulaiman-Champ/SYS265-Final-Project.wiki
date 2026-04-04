<html><body>
<!--StartFragment--><html><head></head><body><h1>Redundant Active Directory Domain Services — Build Guide</h1>
<blockquote>
<p>Windows Server 2019 Core — CLI only, no GUI.<br>
Domain: <code>degenerates.local</code> | DC01-DDC1 (<code>172.16.1.12</code>) + DC02-DDC1 (<code>172.16.1.13</code>) — redundant AD DS and DNS.</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ul>
<li><a href="#prerequisites">Prerequisites</a></li>
<li><a href="#phase-1--prepare-all-servers">Phase 1 — Prepare all servers</a></li>
<li><a href="#phase-2--promote-dc01-first-dc--forest-root">Phase 2 — Promote DC01-DDC1 (first DC / forest root)</a></li>
<li><a href="#phase-3--promote-dc02-additional-dc">Phase 3 — Promote DC02-DDC1 (additional DC)</a></li>
<li><a href="#phase-4--verify-replication">Phase 4 — Verify replication</a></li>
<li><a href="#phase-5--ad-sites-and-services">Phase 5 — AD Sites and Services</a></li>
<li><a href="#phase-6--fsmo-role-distribution">Phase 6 — FSMO role distribution</a></li>
<li><a href="#phase-7--read-only-dc-optional">Phase 7 — Read-Only DC (optional)</a></li>
<li><a href="#phase-8--dns-redundancy">Phase 8 — DNS redundancy</a></li>
<li><a href="#troubleshooting--static-ip-on-server-core">Troubleshooting — Static IP on Server Core</a></li>
<li><a href="#health-monitoring-commands">Health monitoring commands</a></li>
<li><a href="#redundancy-testing-and-validation">Redundancy Testing and Validation</a></li>
</ul>
<hr>
<h2>Prerequisites</h2>
<ul>
<li>Two or more Windows Server 2019 Core installs (Core or minimal GUI) with static IPs</li>
<li>All servers on the same network with name resolution between them</li>
<li>NTP configured — Kerberos breaks if clock skew exceeds 5 minutes</li>
<li>Confirm you are logged in as <strong>domain administrator</strong> (not local admin) after first promotion:</li>
</ul>
<pre><code class="language-powershell">whoami
# Should return: degenerates\administrator  — NOT .\administrator
</code></pre>
<hr>
<h2>Phase 1 — Prepare all servers</h2>
<p>Run on <strong>every server</strong> that will become a domain controller.</p>
<h3>Set hostname and static IP</h3>
<pre><code class="language-powershell"># On DC01-DDC1
Rename-Computer -NewName "DC01-DDC1" -Force
Restart-Computer

# On DC02-DDC1
Rename-Computer -NewName "DC02-DDC1" -Force
Restart-Computer
</code></pre>
<p>After reboot, set a static IP using <code>netsh</code> (more reliable on Server Core than PowerShell cmdlets — see <a href="#troubleshooting--static-ip-on-server-core">troubleshooting</a>):</p>
<pre><code class="language-powershell">netsh interface ip set address name="Ethernet" static 172.16.1.12 255.255.255.0 172.16.1.2
netsh interface ip set dns name="Ethernet" static 8.8.8.8
</code></pre>
<p>Repeat for DC02-DDC1 with IP <code>172.16.1.13</code>, pointing DNS at DC01-DDC1 once it's promoted:</p>
<pre><code class="language-powershell">netsh interface ip set address name="Ethernet" static 172.16.1.13 255.255.255.0 172.16.1.2
netsh interface ip set dns name="Ethernet" static 172.16.1.12
</code></pre>
<h3>Install AD DS role</h3>
<pre><code class="language-powershell">Install-WindowsFeature -Name AD-Domain-Services, DNS -IncludeManagementTools
</code></pre>
<hr>
<h2>Phase 2 — Promote DC01-DDC1 (first DC / forest root)</h2>
<p>Creates a new forest, makes DC01-DDC1 the first domain controller, and installs DNS.</p>
<pre><code class="language-powershell">Install-ADDSForest -DomainName "degenerates.local"
</code></pre>
<p>Read through the install prompts. The server will auto-reboot when complete.</p>
<p>After reboot, verify you are domain administrator and the domain is healthy:</p>
<pre><code class="language-powershell">whoami
# Expected: degenerates\administrator

Get-ADDomain
Get-ADForest
netdom query fsmo
</code></pre>
<p>All five FSMO roles should be on DC01-DDC1.</p>
<hr>
<h2>Phase 3 — Promote DC02-DDC1 (additional DC)</h2>
<p>On DC02-DDC1, point DNS at DC01-DDC1 first so it can resolve the domain:</p>
<pre><code class="language-powershell">netsh interface ip set dns name="Ethernet" static 172.16.1.12
</code></pre>
<p>Join the domain:</p>
<pre><code class="language-powershell">Add-Computer -DomainName "degenerates.local" -Credential (Get-Credential) -Restart
</code></pre>
<p>After reboot, promote DC02-DDC1 as an additional domain controller:</p>
<pre><code class="language-powershell">Install-ADDSDomainController `
  -DomainName "degenerates.local" `
  -InstallDns:$true `
  -CreateDnsDelegation:$false `
  -Credential (Get-Credential DEGENERATES\Administrator) `
  -SafeModeAdministratorPassword (ConvertTo-SecureString "YourDSRMPassword!" -AsPlainText -Force) `
  -Force:$true
</code></pre>
<p>DC02-DDC1 will reboot and begin replicating the AD database from DC01-DDC1. Both DCs now hold a full writable copy.</p>
<hr>
<h2>Phase 4 — Verify replication</h2>
<pre><code class="language-powershell"># Replication partner status
Get-ADReplicationPartnerMetadata -Target "DC01-DDC1" -Scope Domain

# Force an immediate sync
Sync-ADObject -Object (Get-ADDomain).DistinguishedName -Source DC01-DDC1 -Destination DC02-DDC1

# Full replication diagnostics
repadmin /replsummary
repadmin /showrepl
dcdiag /test:replications /v
</code></pre>
<p>No errors in <code>dcdiag</code> = healthy replication.</p>
<hr>
<h2>Phase 5 — AD Sites and Services</h2>
<p>Required if DC01-DDC1 and DC02-DDC1 are in <strong>different physical locations</strong>. Defines replication scheduling over WAN links.</p>
<pre><code class="language-powershell"># Create sites
New-ADReplicationSite -Name "Site-A"
New-ADReplicationSite -Name "Site-B"

# Associate subnets with sites
New-ADReplicationSubnet -Name "172.16.1.0/24" -Site "Site-A"
New-ADReplicationSubnet -Name "10.10.1.0/24"  -Site "Site-B"

# Create a site link
New-ADReplicationSiteLink `
  -Name "SiteA-SiteB" `
  -SitesIncluded "Site-A","Site-B" `
  -Cost 100 `
  -ReplicationFrequencyInMinutes 15 `
  -InterSiteTransportProtocol IP

# Move DCs into their sites
Move-ADDirectoryServer -Identity "DC01-DDC1" -Site "Site-A"
Move-ADDirectoryServer -Identity "DC02-DDC1" -Site "Site-B"
</code></pre>
<hr>
<h2>Phase 6 — FSMO role distribution</h2>
<p>By default all five FSMO roles land on DC01-DDC1. Distributing them improves load balance. Keep Schema Master and Domain Naming Master on a DC that is always online.</p>
<pre><code class="language-powershell"># Move RID Master and Infrastructure Master to DC02-DDC1
Move-ADDirectoryServerOperationMasterRole -Identity "DC02-DDC1" `
  -OperationMasterRole RIDMaster, InfrastructureMaster

# Verify placement
netdom query fsmo
</code></pre>
<hr>
<h2>Phase 7 — Read-Only DC (optional)</h2>
<p>For branch offices or DMZ environments. Replicates AD data but cannot be written to.</p>
<pre><code class="language-powershell">Install-ADDSDomainController `
  -DomainName "degenerates.local" `
  -ReadOnlyReplica:$true `
  -SiteName "Site-B" `
  -InstallDns:$true `
  -Credential (Get-Credential DEGENERATES\Administrator) `
  -SafeModeAdministratorPassword (ConvertTo-SecureString "YourDSRMPassword!" -AsPlainText -Force) `
  -Force:$true
</code></pre>
<hr>
<h2>Phase 8 — DNS redundancy</h2>
<p>AD-integrated DNS zones replicate automatically with AD, so DC02-DDC1 has DNS after promotion. Verify both DCs host the same zones:</p>
<pre><code class="language-powershell">Get-DnsServerZone -ComputerName DC01-DDC1
Get-DnsServerZone -ComputerName DC02-DDC1
</code></pre>
<p>Both should show <code>degenerates.local</code> as an <code>ActiveDirectory</code>-replication-scope zone.</p>
<p>Update DHCP to hand out <strong>both DC IPs</strong> as DNS servers so clients fail over automatically:</p>
<ul>
<li>Primary DNS: <code>172.16.1.12</code> (DC01-DDC1)</li>
<li>Secondary DNS: <code>172.16.1.13</code> (DC02-DDC1)</li>
</ul>
<hr>
<h2>Troubleshooting — Static IP on Server Core</h2>
<p>Server Core's <code>sconfig</code> and the PowerShell <code>New-NetIPAddress</code> cmdlet can both produce errors that are confusing but fixable. Use <code>netsh</code> as the most reliable path.</p>
<h3>Common errors and fixes</h3>
<p><strong>"Failed to release DHCP lease — Result code 83"</strong> (sconfig)<br>
Benign. No active DHCP lease existed to release. Verify the IP took with <code>ipconfig /all</code> and move on.</p>
<p><strong><code>$nic</code> is null / InterfaceIndex argument is null</strong><br>
The hardcoded index <code>-eq 1</code> didn't match. Find the real index first:</p>
<pre><code class="language-powershell">Get-NetAdapter | Select-Object Name, InterfaceIndex, Status
</code></pre>
<p>Then filter by name instead of index:</p>
<pre><code class="language-powershell">$nic = Get-NetAdapter | Where-Object {$_.Status -eq "Up"} | Select-Object -First 1
</code></pre>
<p><strong><code>Net-NetIPAddress</code> not recognised</strong><br>
Typo — the cmdlet is <code>New-NetIPAddress</code> (New, not Net).</p>
<p><strong>IP shows as <code>(Duplicate)</code> or falls back to <code>169.254.x.x</code> (APIPA)</strong><br>
Windows Duplicate Address Detection (DAD) is flagging a conflict — often a ghost binding from a previous config on the same machine, not another device on the network. Full reset:</p>
<pre><code class="language-powershell"># 1. Flush everything
netsh interface ip set address name="Ethernet" dhcp
arp -d *
ipconfig /flushdns

# 2. Disable DAD
netsh interface ipv4 set interface "Ethernet" dadtransmits=0 store=persistent

# 3. Apply static config
netsh interface ip set address name="Ethernet" static 172.16.1.12 255.255.255.0 172.16.1.2
netsh interface ip set dns name="Ethernet" static 8.8.8.8

# 4. Bounce the adapter
Disable-NetAdapter -Name "Ethernet" -Confirm:$false
Start-Sleep -Seconds 3
Enable-NetAdapter -Name "Ethernet" -Confirm:$false
Start-Sleep -Seconds 5

ipconfig /all
</code></pre>
<p><strong>Gateway unreachable / ARP table empty</strong><br>
Check the ARP table after a failed ping:</p>
<pre><code class="language-powershell">ping 172.16.1.2 -n 1
arp -a 172.16.1.2
</code></pre>
<ul>
<li>No ARP entry → layer 2 problem (wrong vSwitch in Hyper-V/VMware, or gateway not up)</li>
<li>ARP entry present but ping fails → routing/IP config issue, apply the DAD reset above</li>
</ul>
<p><strong>Scan for IP conflicts before assigning</strong></p>
<pre><code class="language-powershell">1..50 | ForEach-Object {
    $ip = "172.16.1.$_"
    if (Test-Connection -ComputerName $ip -Count 1 -Quiet -TimeoutSeconds 1) {
        Write-Host "$ip is IN USE" -ForegroundColor Red
    }
}
</code></pre>
<hr>
<h2>Health monitoring commands</h2>
<p>Run these regularly or add to a scheduled task:</p>
<pre><code class="language-powershell"># Full domain controller health check
dcdiag /v /test:replications /test:connectivity /test:dns

# Replication summary
repadmin /replsummary

# All DC status at a glance
Get-ADDomainController -Filter * | `
  Select-Object Name, Site, IsReadOnly, IsGlobalCatalog, OperationMasterRoles

# FSMO role holders
netdom query fsmo

# Enable Global Catalog on a DC
Set-ADObject `
  -Identity "CN=NTDS Settings,CN=DC02-DDC1,CN=Servers,CN=Site-B,CN=Sites,CN=Configuration,DC=degenerates,DC=local" `
  -Replace @{options='1'}

# Verify GC status
Get-ADDomainController -Identity DC02-DDC1 | Select-Object IsGlobalCatalog
</code></pre>
<hr>
<h2>Key operational notes</h2>
<p><strong>NTP</strong> — all DCs must be within 5 minutes of each other. Point non-PDC DCs at the PDC Emulator. Point the PDC Emulator at an external NTP pool.</p>
<p><strong>DSRM password</strong> — the Safe Mode Administrator Password set during promotion is a break-glass credential. Store it offline securely. Required for AD restores.</p>
<p><strong>Backups</strong> — AD replication is not a substitute for backup. Take regular System State backups of at least one DC:</p>
<pre><code class="language-powershell">wbadmin start systemstatebackup -backuptarget:E: -quiet
</code></pre>
<hr>
<h2>Redundancy Testing and Validation</h2>
<h3>1. Confirm both DCs are operational</h3>
<pre><code class="language-powershell"># Run from either DC — both should appear healthy
Get-ADDomainController -Filter * | Select-Object Name, Site, IsGlobalCatalog, IsReadOnly, OperationMasterRoles
dcdiag /test:replications /test:connectivity /test:dns /v
repadmin /replsummary
</code></pre>
<h3>2. Verify replication is in sync</h3>
<pre><code class="language-powershell"># Check replication metadata — look for 0 failures
repadmin /showrepl
repadmin /replsummary

# Confirm a change made on DC01-DDC1 appears on DC02-DDC1
# Create a test user on DC01-DDC1
New-ADUser -Name "TestRedundancy" -SamAccountName "testredundancy" -Enabled $false

# Force immediate replication
repadmin /syncall /AdeP

# Check DC02-DDC1 received it
Get-ADUser -Identity "testredundancy" -Server "DC02-DDC1"

# Clean up
Remove-ADUser -Identity "testredundancy" -Confirm:$false
</code></pre>
<h3>3. Simulate DC01-DDC1 failure</h3>
<p>Shut down or disconnect DC01-DDC1, then from a domain-joined machine or DC02-DDC1 itself:</p>
<pre><code class="language-powershell"># Authentication should still work via DC02-DDC1
nltest /dsgetdc:degenerates.local
# Confirm the returned DC is DC02-DDC1

# Verify logins still process
whoami /fqdn

# Check DNS is still resolving via DC02-DDC1
nslookup degenerates.local 172.16.1.13
Resolve-DnsName degenerates.local -Server 172.16.1.13
</code></pre>
<p>Bring DC01-DDC1 back online and confirm it rejoins replication cleanly:</p>
<pre><code class="language-powershell">repadmin /showrepl
dcdiag /test:replications /v
</code></pre>
<h3>4. Simulate DC02-DDC1 failure</h3>
<p>Repeat the above with DC02-DDC1 offline, confirming DC01-DDC1 handles all requests alone:</p>
<pre><code class="language-powershell">nltest /dsgetdc:degenerates.local
nslookup degenerates.local 172.16.1.12
Resolve-DnsName degenerates.local -Server 172.16.1.12
</code></pre>
<h3>5. DNS redundancy validation</h3>
<pre><code class="language-powershell"># Both DCs should answer authoritatively for the domain
nslookup degenerates.local 172.16.1.12
nslookup degenerates.local 172.16.1.13

# Confirm AD DNS SRV records exist on both
nslookup -type=SRV _ldap._tcp.degenerates.local 172.16.1.12
nslookup -type=SRV _ldap._tcp.degenerates.local 172.16.1.13

# Both should return the same SRV records pointing to both DCs
</code></pre>
<h3>6. FSMO role seizure test (disaster recovery)</h3>
<p>If DC01-DDC1 is unrecoverably lost and holds FSMO roles, seize them from DC02-DDC1:</p>
<pre><code class="language-powershell"># Only run this if DC01-DDC1 is permanently offline — cannot be undone safely
netdom query fsmo

# Seize all roles to DC02-DDC1
ntdsutil
# At the ntdsutil prompt:
#   roles
#   connections
#   connect to server DC02-DDC1
#   quit
#   seize schema master
#   seize naming master
#   seize pdc
#   seize rid master
#   seize infrastructure master
#   quit
#   quit
</code></pre>
<blockquote>
<p><strong>Warning:</strong> Only seize FSMO roles if the original role holder is permanently gone. If DC01-DDC1 comes back online after a seizure, you will have a USN rollback conflict. Transfer roles gracefully whenever possible.</p>
</blockquote>
<h3>7. Expected passing results summary</h3>

Test | Pass condition
-- | --
dcdiag /test:replications | No errors on either DC
repadmin /replsummary | 0 failures, replication delta < 15 min
Test user replicates | Object visible on DC02-DDC1 within seconds of syncall
DC01-DDC1 offline | nltest returns DC02-DDC1, logins succeed
DC02-DDC1 offline | nltest returns DC01-DDC1, logins succeed
DNS on both DCs | Both return identical SRV and A records
DC returns online | repadmin /showrepl shows 0 failures after resync

</body></html><!--EndFragment-->
</body>
</html># Redundant Active Directory Domain Services — Build Guide

> Windows Server 2019 Core — CLI only, no GUI.  
> Domain: `degenerates.local` | DC01-DDC1 (`172.16.1.12`) + DC02-DDC1 (`172.16.1.13`) — redundant AD DS and DNS.

---

## Table of Contents

- [[Prerequisites](https://github.com/Sulaiman-Champ/SYS265-Final-Project/wiki/AD-DS-Setup---Redundancy/_edit#prerequisites)](#prerequisites)
- [[Phase 1 — Prepare all servers](https://github.com/Sulaiman-Champ/SYS265-Final-Project/wiki/AD-DS-Setup---Redundancy/_edit#phase-1--prepare-all-servers)](#phase-1--prepare-all-servers)
- [[Phase 2 — Promote DC01-DDC1 (first DC / forest root)](https://github.com/Sulaiman-Champ/SYS265-Final-Project/wiki/AD-DS-Setup---Redundancy/_edit#phase-2--promote-dc01-first-dc--forest-root)](#phase-2--promote-dc01-first-dc--forest-root)
- [[Phase 3 — Promote DC02-DDC1 (additional DC)](https://github.com/Sulaiman-Champ/SYS265-Final-Project/wiki/AD-DS-Setup---Redundancy/_edit#phase-3--promote-dc02-additional-dc)](#phase-3--promote-dc02-additional-dc)
- [[Phase 4 — Verify replication](https://github.com/Sulaiman-Champ/SYS265-Final-Project/wiki/AD-DS-Setup---Redundancy/_edit#phase-4--verify-replication)](#phase-4--verify-replication)
- [[Phase 5 — AD Sites and Services](https://github.com/Sulaiman-Champ/SYS265-Final-Project/wiki/AD-DS-Setup---Redundancy/_edit#phase-5--ad-sites-and-services)](#phase-5--ad-sites-and-services)
- [[Phase 6 — FSMO role distribution](https://github.com/Sulaiman-Champ/SYS265-Final-Project/wiki/AD-DS-Setup---Redundancy/_edit#phase-6--fsmo-role-distribution)](#phase-6--fsmo-role-distribution)
- [[Phase 7 — Read-Only DC (optional)](https://github.com/Sulaiman-Champ/SYS265-Final-Project/wiki/AD-DS-Setup---Redundancy/_edit#phase-7--read-only-dc-optional)](#phase-7--read-only-dc-optional)
- [[Phase 8 — DNS redundancy](https://github.com/Sulaiman-Champ/SYS265-Final-Project/wiki/AD-DS-Setup---Redundancy/_edit#phase-8--dns-redundancy)](#phase-8--dns-redundancy)
- [[Troubleshooting — Static IP on Server Core](https://github.com/Sulaiman-Champ/SYS265-Final-Project/wiki/AD-DS-Setup---Redundancy/_edit#troubleshooting--static-ip-on-server-core)](#troubleshooting--static-ip-on-server-core)
- [[Health monitoring commands](https://github.com/Sulaiman-Champ/SYS265-Final-Project/wiki/AD-DS-Setup---Redundancy/_edit#health-monitoring-commands)](#health-monitoring-commands)
- [[Redundancy Testing and Validation](https://github.com/Sulaiman-Champ/SYS265-Final-Project/wiki/AD-DS-Setup---Redundancy/_edit#redundancy-testing-and-validation)](#redundancy-testing-and-validation)

---

## Prerequisites

- Two or more Windows Server 2019 Core installs (Core or minimal GUI) with static IPs
- All servers on the same network with name resolution between them
- NTP configured — Kerberos breaks if clock skew exceeds 5 minutes
- Confirm you are logged in as **domain administrator** (not local admin) after first promotion:

```powershell
whoami
# Should return: degenerates\administrator  — NOT .\administrator
```

---

## Phase 1 — Prepare all servers

Run on **every server** that will become a domain controller.

### Set hostname and static IP

```powershell
# On DC01-DDC1
Rename-Computer -NewName "DC01-DDC1" -Force
Restart-Computer

# On DC02-DDC1
Rename-Computer -NewName "DC02-DDC1" -Force
Restart-Computer
```

After reboot, set a static IP using `netsh` (more reliable on Server Core than PowerShell cmdlets — see [[troubleshooting](https://github.com/Sulaiman-Champ/SYS265-Final-Project/wiki/AD-DS-Setup---Redundancy/_edit#troubleshooting--static-ip-on-server-core)](#troubleshooting--static-ip-on-server-core)):

```powershell
netsh interface ip set address name="Ethernet" static 172.16.1.12 255.255.255.0 172.16.1.2
netsh interface ip set dns name="Ethernet" static 8.8.8.8
```

Repeat for DC02-DDC1 with IP `172.16.1.13`, pointing DNS at DC01-DDC1 once it's promoted:

```powershell
netsh interface ip set address name="Ethernet" static 172.16.1.13 255.255.255.0 172.16.1.2
netsh interface ip set dns name="Ethernet" static 172.16.1.12
```

### Install AD DS role

```powershell
Install-WindowsFeature -Name AD-Domain-Services, DNS -IncludeManagementTools
```

---

## Phase 2 — Promote DC01-DDC1 (first DC / forest root)

Creates a new forest, makes DC01-DDC1 the first domain controller, and installs DNS.

```powershell
Install-ADDSForest -DomainName "degenerates.local"
```

Read through the install prompts. The server will auto-reboot when complete.

After reboot, verify you are domain administrator and the domain is healthy:

```powershell
whoami
# Expected: degenerates\administrator

Get-ADDomain
Get-ADForest
netdom query fsmo
```

All five FSMO roles should be on DC01-DDC1.

---

## Phase 3 — Promote DC02-DDC1 (additional DC)

On DC02-DDC1, point DNS at DC01-DDC1 first so it can resolve the domain:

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

## Phase 4 — Verify replication

```powershell
# Replication partner status
Get-ADReplicationPartnerMetadata -Target "DC01-DDC1" -Scope Domain

# Force an immediate sync
Sync-ADObject -Object (Get-ADDomain).DistinguishedName -Source DC01-DDC1 -Destination DC02-DDC1

# Full replication diagnostics
repadmin /replsummary
repadmin /showrepl
dcdiag /test:replications /v
```

No errors in `dcdiag` = healthy replication.

---

## Phase 5 — AD Sites and Services

Required if DC01-DDC1 and DC02-DDC1 are in **different physical locations**. Defines replication scheduling over WAN links.

```powershell
# Create sites
New-ADReplicationSite -Name "Site-A"
New-ADReplicationSite -Name "Site-B"

# Associate subnets with sites
New-ADReplicationSubnet -Name "172.16.1.0/24" -Site "Site-A"
New-ADReplicationSubnet -Name "10.10.1.0/24"  -Site "Site-B"

# Create a site link
New-ADReplicationSiteLink `
  -Name "SiteA-SiteB" `
  -SitesIncluded "Site-A","Site-B" `
  -Cost 100 `
  -ReplicationFrequencyInMinutes 15 `
  -InterSiteTransportProtocol IP

# Move DCs into their sites
Move-ADDirectoryServer -Identity "DC01-DDC1" -Site "Site-A"
Move-ADDirectoryServer -Identity "DC02-DDC1" -Site "Site-B"
```

---

## Phase 6 — FSMO role distribution

By default all five FSMO roles land on DC01-DDC1. Distributing them improves load balance. Keep Schema Master and Domain Naming Master on a DC that is always online.

```powershell
# Move RID Master and Infrastructure Master to DC02-DDC1
Move-ADDirectoryServerOperationMasterRole -Identity "DC02-DDC1" `
  -OperationMasterRole RIDMaster, InfrastructureMaster

# Verify placement
netdom query fsmo
```

---

## Phase 7 — Read-Only DC (optional)

For branch offices or DMZ environments. Replicates AD data but cannot be written to.

```powershell
Install-ADDSDomainController `
  -DomainName "degenerates.local" `
  -ReadOnlyReplica:$true `
  -SiteName "Site-B" `
  -InstallDns:$true `
  -Credential (Get-Credential DEGENERATES\Administrator) `
  -SafeModeAdministratorPassword (ConvertTo-SecureString "YourDSRMPassword!" -AsPlainText -Force) `
  -Force:$true
```

---

## Phase 8 — DNS redundancy

AD-integrated DNS zones replicate automatically with AD, so DC02-DDC1 has DNS after promotion. Verify both DCs host the same zones:

```powershell
Get-DnsServerZone -ComputerName DC01-DDC1
Get-DnsServerZone -ComputerName DC02-DDC1
```

Both should show `degenerates.local` as an `ActiveDirectory`-replication-scope zone.

Update DHCP to hand out **both DC IPs** as DNS servers so clients fail over automatically:
- Primary DNS: `172.16.1.12` (DC01-DDC1)
- Secondary DNS: `172.16.1.13` (DC02-DDC1)

---

## Troubleshooting — Static IP on Server Core

Server Core's `sconfig` and the PowerShell `New-NetIPAddress` cmdlet can both produce errors that are confusing but fixable. Use `netsh` as the most reliable path.

### Common errors and fixes

**"Failed to release DHCP lease — Result code 83"** (sconfig)  
Benign. No active DHCP lease existed to release. Verify the IP took with `ipconfig /all` and move on.

**`$nic` is null / InterfaceIndex argument is null**  
The hardcoded index `-eq 1` didn't match. Find the real index first:
```powershell
Get-NetAdapter | Select-Object Name, InterfaceIndex, Status
```
Then filter by name instead of index:
```powershell
$nic = Get-NetAdapter | Where-Object {$_.Status -eq "Up"} | Select-Object -First 1
```

**`Net-NetIPAddress` not recognised**  
Typo — the cmdlet is `New-NetIPAddress` (New, not Net).

**IP shows as `(Duplicate)` or falls back to `169.254.x.x` (APIPA)**  
Windows Duplicate Address Detection (DAD) is flagging a conflict — often a ghost binding from a previous config on the same machine, not another device on the network. Full reset:

```powershell
# 1. Flush everything
netsh interface ip set address name="Ethernet" dhcp
arp -d *
ipconfig /flushdns

# 2. Disable DAD
netsh interface ipv4 set interface "Ethernet" dadtransmits=0 store=persistent

# 3. Apply static config
netsh interface ip set address name="Ethernet" static 172.16.1.12 255.255.255.0 172.16.1.2
netsh interface ip set dns name="Ethernet" static 8.8.8.8

# 4. Bounce the adapter
Disable-NetAdapter -Name "Ethernet" -Confirm:$false
Start-Sleep -Seconds 3
Enable-NetAdapter -Name "Ethernet" -Confirm:$false
Start-Sleep -Seconds 5

ipconfig /all
```

**Gateway unreachable / ARP table empty**  
Check the ARP table after a failed ping:
```powershell
ping 172.16.1.2 -n 1
arp -a 172.16.1.2
```
- No ARP entry → layer 2 problem (wrong vSwitch in Hyper-V/VMware, or gateway not up)
- ARP entry present but ping fails → routing/IP config issue, apply the DAD reset above

**Scan for IP conflicts before assigning**
```powershell
1..50 | ForEach-Object {
    $ip = "172.16.1.$_"
    if (Test-Connection -ComputerName $ip -Count 1 -Quiet -TimeoutSeconds 1) {
        Write-Host "$ip is IN USE" -ForegroundColor Red
    }
}
```

---

## Health monitoring commands

Run these regularly or add to a scheduled task:

```powershell
# Full domain controller health check
dcdiag /v /test:replications /test:connectivity /test:dns

# Replication summary
repadmin /replsummary

# All DC status at a glance
Get-ADDomainController -Filter * | `
  Select-Object Name, Site, IsReadOnly, IsGlobalCatalog, OperationMasterRoles

# FSMO role holders
netdom query fsmo

# Enable Global Catalog on a DC
Set-ADObject `
  -Identity "CN=NTDS Settings,CN=DC02-DDC1,CN=Servers,CN=Site-B,CN=Sites,CN=Configuration,DC=degenerates,DC=local" `
  -Replace @{options='1'}

# Verify GC status
Get-ADDomainController -Identity DC02-DDC1 | Select-Object IsGlobalCatalog
```

---

## Key operational notes

**NTP** — all DCs must be within 5 minutes of each other. Point non-PDC DCs at the PDC Emulator. Point the PDC Emulator at an external NTP pool.

**DSRM password** — the Safe Mode Administrator Password set during promotion is a break-glass credential. Store it offline securely. Required for AD restores.

**Backups** — AD replication is not a substitute for backup. Take regular System State backups of at least one DC:
```powershell
wbadmin start systemstatebackup -backuptarget:E: -quiet
```

---

## Redundancy Testing and Validation

### 1. Confirm both DCs are operational

```powershell
# Run from either DC — both should appear healthy
Get-ADDomainController -Filter * | Select-Object Name, Site, IsGlobalCatalog, IsReadOnly, OperationMasterRoles
dcdiag /test:replications /test:connectivity /test:dns /v
repadmin /replsummary
```

### 2. Verify replication is in sync

```powershell
# Check replication metadata — look for 0 failures
repadmin /showrepl
repadmin /replsummary

# Confirm a change made on DC01-DDC1 appears on DC02-DDC1
# Create a test user on DC01-DDC1
New-ADUser -Name "TestRedundancy" -SamAccountName "testredundancy" -Enabled $false

# Force immediate replication
repadmin /syncall /AdeP

# Check DC02-DDC1 received it
Get-ADUser -Identity "testredundancy" -Server "DC02-DDC1"

# Clean up
Remove-ADUser -Identity "testredundancy" -Confirm:$false
```

### 3. Simulate DC01-DDC1 failure

Shut down or disconnect DC01-DDC1, then from a domain-joined machine or DC02-DDC1 itself:

```powershell
# Authentication should still work via DC02-DDC1
nltest /dsgetdc:degenerates.local
# Confirm the returned DC is DC02-DDC1

# Verify logins still process
whoami /fqdn

# Check DNS is still resolving via DC02-DDC1
nslookup degenerates.local 172.16.1.13
Resolve-DnsName degenerates.local -Server 172.16.1.13
```

Bring DC01-DDC1 back online and confirm it rejoins replication cleanly:

```powershell
repadmin /showrepl
dcdiag /test:replications /v
```

### 4. Simulate DC02-DDC1 failure

Repeat the above with DC02-DDC1 offline, confirming DC01-DDC1 handles all requests alone:

```powershell
nltest /dsgetdc:degenerates.local
nslookup degenerates.local 172.16.1.12
Resolve-DnsName degenerates.local -Server 172.16.1.12
```

### 5. DNS redundancy validation

```powershell
# Both DCs should answer authoritatively for the domain
nslookup degenerates.local 172.16.1.12
nslookup degenerates.local 172.16.1.13

# Confirm AD DNS SRV records exist on both
nslookup -type=SRV _ldap._tcp.degenerates.local 172.16.1.12
nslookup -type=SRV _ldap._tcp.degenerates.local 172.16.1.13

# Both should return the same SRV records pointing to both DCs
```

### 6. FSMO role seizure test (disaster recovery)

If DC01-DDC1 is unrecoverably lost and holds FSMO roles, seize them from DC02-DDC1:

```powershell
# Only run this if DC01-DDC1 is permanently offline — cannot be undone safely
netdom query fsmo

# Seize all roles to DC02-DDC1
ntdsutil
# At the ntdsutil prompt:
#   roles
#   connections
#   connect to server DC02-DDC1
#   quit
#   seize schema master
#   seize naming master
#   seize pdc
#   seize rid master
#   seize infrastructure master
#   quit
#   quit
```

> **Warning:** Only seize FSMO roles if the original role holder is permanently gone. If DC01-DDC1 comes back online after a seizure, you will have a USN rollback conflict. Transfer roles gracefully whenever possible.

### 7. Expected passing results summary

| Test | Pass condition |
|------|---------------|
| `dcdiag /test:replications` | No errors on either DC |
| `repadmin /replsummary` | 0 failures, replication delta < 15 min |
| Test user replicates | Object visible on DC02-DDC1 within seconds of `syncall` |
| DC01-DDC1 offline | `nltest` returns DC02-DDC1, logins succeed |
| DC02-DDC1 offline | `nltest` returns DC01-DDC1, logins succeed |
| DNS on both DCs | Both return identical SRV and A records |
| DC returns online | `repadmin /showrepl` shows 0 failures after resync |