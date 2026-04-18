<html><body>
<!--StartFragment--><html><head></head><body><h1>DFS Profile Redirection — Group Policy</h1>
<p><strong>Requirement 10:</strong> Create a Domain Group Policy that moves W1 and W2 user profiles and home directories to a DFS share.</p>
<p><strong>Domain:</strong> <code>degenerates.local</code><br>
<strong>DFS Servers:</strong> <code>dfs1-ddc1</code> (primary), <code>DFS2-DDC1</code> (secondary)<br>
<strong>Affected Users:</strong> <code>w1-user</code>, <code>w2-user</code> (OU: Workstation Users)</p>
<hr>
<h2>Step 1 — Create DFS folders and shares</h2>
<p>Run on <strong>both dfs1-ddc1 and DFS2-DDC1</strong>:</p>
<pre><code class="language-powershell">New-Item -Path "C:\DFS\Profiles" -ItemType Directory -Force
New-Item -Path "C:\DFS\HomeDirectories" -ItemType Directory -Force

New-SmbShare -Name "Profiles$" -Path "C:\DFS\Profiles" -FullAccess "degenerates\Domain Admins" -ChangeAccess "degenerates\Domain Users"
New-SmbShare -Name "HomeDirectories$" -Path "C:\DFS\HomeDirectories" -FullAccess "degenerates\Domain Admins" -ChangeAccess "degenerates\Domain Users"
</code></pre>
&lt;!-- SCREENSHOT: New-Item and New-SmbShare output on dfs1-ddc1 and DFS2-DDC1 --&gt;
<hr>
<h2>Step 2 — Set NTFS permissions</h2>
<p>Run on <strong>both DFS servers</strong>:</p>
<pre><code class="language-powershell">$acl = Get-Acl "C:\DFS\Profiles"
$rule = New-Object System.Security.AccessControl.FileSystemAccessRule("degenerates\Domain Users","Modify","ContainerInherit,ObjectInherit","None","Allow")
$acl.SetAccessRule($rule)
Set-Acl "C:\DFS\Profiles" $acl

$acl = Get-Acl "C:\DFS\HomeDirectories"
$acl.SetAccessRule($rule)
Set-Acl "C:\DFS\HomeDirectories" $acl
</code></pre>
&lt;!-- SCREENSHOT: ACL commands completing on both DFS servers --&gt;
<hr>
<h2>Step 3 — Create DFS namespace and add targets</h2>
<p>Run from <strong>MGMT1</strong>:</p>
<pre><code class="language-powershell">New-DfsnRoot -TargetPath "\\dfs1-ddc1\Profiles$" -Type DomainV2 -Path "\\degenerates.local\Profiles"
New-DfsnRoot -TargetPath "\\dfs1-ddc1\HomeDirectories$" -Type DomainV2 -Path "\\degenerates.local\HomeDirectories"

New-DfsnRootTarget -Path "\\degenerates.local\Profiles" -TargetPath "\\DFS2-DDC1\Profiles$"
New-DfsnRootTarget -Path "\\degenerates.local\HomeDirectories" -TargetPath "\\DFS2-DDC1\HomeDirectories$"
</code></pre>
<p>Verify:</p>
<pre><code class="language-powershell">Get-DfsnRootTarget -Path "\\degenerates.local\Profiles"
Get-DfsnRootTarget -Path "\\degenerates.local\HomeDirectories"
</code></pre>
&lt;!-- SCREENSHOT: Get-DfsnRootTarget showing both targets Online for Profiles and HomeDirectories --&gt;
<hr>
<h2>Step 4 — Configure DFS replication</h2>
<p>Run from <strong>MGMT1</strong>:</p>
<pre><code class="language-powershell"># Profiles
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
</code></pre>
&lt;!-- SCREENSHOT: Replication group and connection output showing State: Normal for both groups --&gt;
<hr>
<h2>Step 5 — Create and configure the GPO</h2>
<p>Run from <strong>MGMT1</strong>:</p>
<pre><code class="language-powershell">New-GPO -Name "DFS-ProfileRedirection" -Domain "degenerates.local"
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
</code></pre>
&lt;!-- SCREENSHOT: Set-GPRegistryValue output showing UserVersion incrementing for Personal and Desktop --&gt;
<hr>
<h2>Step 6 — Create users, OU, and set profile paths</h2>
<p>Run from <strong>MGMT1</strong>:</p>
<pre><code class="language-powershell">New-ADUser -Name "w1-user" -SamAccountName "w1-user" -AccountPassword (ConvertTo-SecureString "ILoveJoe2026!" -AsPlainText -Force) -Enabled $true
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
</code></pre>
<p>Verify:</p>
<pre><code class="language-powershell">Get-ADUser -Filter * -SearchBase "OU=Workstation Users,DC=degenerates,DC=local" `
  -Properties ProfilePath, HomeDirectory, HomeDrive | `
  Select-Object Name, ProfilePath, HomeDirectory, HomeDrive
</code></pre>
&lt;!-- SCREENSHOT: Get-ADUser output showing correct ProfilePath and HomeDirectory for w1-user and w2-user --&gt;
<hr>
<h2>Step 7 — Verify on W1 and W2</h2>
<p>Log into W1 as <code>w1-user</code>, log into W2 as <code>w2-user</code>. Run on each:</p>
<pre><code class="language-cmd">gpupdate /force
gpresult /r /scope:user
</code></pre>
<p>Confirm <code>DFS-ProfileRedirection</code> appears under Applied Group Policy Objects and the Roaming Profile path shows <code>\\degenerates.local\Profiles\&lt;username&gt;.V6</code>.</p>
&lt;!-- SCREENSHOT: gpresult /r output on W01-DDC1 showing DFS-ProfileRedirection applied and Roaming Profile path --&gt;
&lt;!-- SCREENSHOT: gpresult /r output on W02-DDC1 showing DFS-ProfileRedirection applied and Roaming Profile path --&gt;
<hr>
<h2>RVTM — Requirement 10</h2>

Requirement | Description | Documentation | Test | Result
-- | -- | -- | -- | --
10 | Domain GPO moves W1 and W2 user profiles and home directories to a DFS share | This page | See test below | Pass

</body></html><!--EndFragment-->
</body>
</html>