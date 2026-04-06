<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Domain Join - W01 and W02</title>
</head>
<body>

<h1>Joining W01 and W02 to the degenerates.local Domain</h1>

<h2>Overview</h2>
<p>
  This document covers the process of joining the two Windows 11 Pro workstations
  (<strong>w01-ddc1</strong> and <strong>w02-ddc1</strong>) to the <strong>degenerates.local</strong>
  Active Directory domain. Both workstations were already receiving their IP addresses from the DHCP
  servers (DHCP01 at 172.16.1.10 and DHCP02 at 172.16.1.11), and the DHCP scope was already configured
  to hand out the domain controllers as DNS servers (172.16.1.12 and 172.16.1.13), so no static IP
  configuration was needed on the workstations.
</p>

<h2>Environment</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <thead>
    <tr>
      <th>Machine</th>
      <th>IP</th>
      <th>OS</th>
      <th>Role</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>DC01-DDC1</td>
      <td>172.16.1.12</td>
      <td>Windows Server 2022</td>
      <td>Primary Domain Controller / DNS</td>
    </tr>
    <tr>
      <td>DC02-DDC1</td>
      <td>172.16.1.13</td>
      <td>Windows Server 2022</td>
      <td>Secondary Domain Controller / DNS</td>
    </tr>
    <tr>
      <td>W01-DDC1</td>
      <td>172.16.1.124</td>
      <td>Windows 11 Pro</td>
      <td>Workstation 1</td>
    </tr>
    <tr>
      <td>W02-DDC1</td>
      <td>172.16.1.126</td>
      <td>Windows 11 Pro</td>
      <td>Workstation 2</td>
    </tr>
  </tbody>
</table>

<hr>

<h2>Step 1 — Verify DNS Resolution</h2>
<p>
  Before attempting to join the domain, we verified that the workstation could resolve
  <strong>degenerates.local</strong> by running the following command in PowerShell:
</p>
<pre><code>ping degenerates.local</code></pre>
<p>
  A successful reply confirmed that the workstation's DNS was correctly pointing to the domain
  controllers and could resolve the domain name. This is a required step — if DNS resolution fails,
  the domain join will also fail.
</p>

<hr>

<h2>Step 2 — Verify Network Connectivity</h2>
<p>
  We confirmed the workstation's network configuration using:
</p>
<pre><code>ipconfig /all</code></pre>
<p>We verified the following were correct before proceeding:</p>
<ul>
  <li>IP Address was in the DHCP range (172.16.1.100–150)</li>
  <li>Default Gateway was set to <strong>172.16.1.2</strong> (FW1)</li>
  <li>DNS Servers were set to <strong>172.16.1.12</strong> and <strong>172.16.1.13</strong></li>
  <li>DHCP was enabled and the lease was active</li>
</ul>

<hr>

<h2>Step 3 — Join the Domain via GUI</h2>
<p>We joined the domain through the Windows GUI using the following steps:</p>
<ol>
  <li>Open <strong>Settings</strong></li>
  <li>Navigate to <strong>System &rarr; About</strong></li>
  <li>Click <strong>Domain or workgroup</strong></li>
  <li>Click <strong>Change</strong></li>
  <li>Select <strong>Domain</strong> and type: <code>degenerates.local</code></li>
  <li>Click <strong>OK</strong></li>
  <li>Enter domain credentials when prompted:
    <ul>
      <li>Username: <code>administrator</code></li>
      <li>Password: (domain admin password)</li>
    </ul>
  </li>
  <li>Click <strong>OK</strong> and restart the machine when prompted</li>
</ol>

<hr>

<h2>Step 4 — Verify Domain Join on the Workstation</h2>
<p>
  After restarting, we ran the following command on the workstation to confirm it had successfully
  joined the domain:
</p>
<pre><code>ipconfig /all</code></pre>
<p>We confirmed the following in the output:</p>
<ul>
  <li><strong>Primary DNS Suffix:</strong> degenerates.local</li>
  <li><strong>DNS Suffix Search List:</strong> degenerates.local</li>
  <li><strong>DNS Servers:</strong> 172.16.1.12 and 172.16.1.13</li>
</ul>

<hr>

<h2>Step 5 — Verify Domain Join from DC01</h2>
<p>
  We confirmed both workstations appeared in Active Directory by running the following commands
  on DC01:
</p>
<pre><code>Get-ADComputer -Filter * | Select-Object Name, DNSHostName, Enabled</code></pre>
<pre><code>Get-ADComputer -Filter * -Properties * | Select-Object Name, IPV4Address, OperatingSystem</code></pre>
<p>The output confirmed all domain-joined machines including both workstations:</p>
<table border="1" cellpadding="6" cellspacing="0">
  <thead>
    <tr>
      <th>Name</th>
      <th>IP</th>
      <th>Operating System</th>
      <th>Enabled</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>DC01-DDC1</td>
      <td>172.16.1.12</td>
      <td>Windows Server 2022 Standard Evaluation</td>
      <td>True</td>
    </tr>
    <tr>
      <td>DC02-DDC1</td>
      <td>172.16.1.13</td>
      <td>Windows Server 2022 Standard Evaluation</td>
      <td>True</td>
    </tr>
    <tr>
      <td>MGMT01-DDC1</td>
      <td>172.16.1.14</td>
      <td>Windows Server 2022 Standard Evaluation</td>
      <td>True</td>
    </tr>
    <tr>
      <td>W01-DDC1</td>
      <td>172.16.1.124</td>
      <td>Windows 11 Pro</td>
      <td>True</td>
    </tr>
    <tr>
      <td>W02-DDC1</td>
      <td>172.16.1.126</td>
      <td>Windows 11 Pro</td>
      <td>True</td>
    </tr>
  </tbody>
</table>

<hr>

<h2>Result</h2>
<p>
  Both <strong>W01-DDC1</strong> and <strong>W02-DDC1</strong> were successfully joined to the
  <strong>degenerates.local</strong> domain and are visible in Active Directory on both DC01 and DC02,
  confirming that AD replication between the two domain controllers is also functioning correctly.
</p>

</body>
</html>