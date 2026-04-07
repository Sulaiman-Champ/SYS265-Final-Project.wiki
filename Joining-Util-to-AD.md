<h2>Joining Util to degenerates.local Domain</h2>

<p>This document covers the process of joining the Ubuntu server (Util, 172.16.1.15) to the <code>degenerates.local</code> Active Directory domain using <code>realm join</code>. The system was Ubuntu 24.04.2 LTS rather than the expected Rocky Linux.</p>

<h3>Environment</h3>

<table>
  <tr><th>Machine</th><th>IP</th><th>OS</th><th>Role</th></tr>
  <tr><td>DC01-DDC1</td><td>172.16.1.12</td><td>Windows Server 2022</td><td>Primary Domain Controller / DNS</td></tr>
  <tr><td>DC02-DDC1</td><td>172.16.1.13</td><td>Windows Server 2022</td><td>Secondary Domain Controller / DNS</td></tr>
  <tr><td>Util</td><td>172.16.1.15</td><td>Ubuntu 24.04.2 LTS</td><td>Infrastructure</td></tr>
</table>

<h3>Step 1 - Verify DNS Resolution</h3>

<p>Before attempting to join the domain, verified that the workstation could resolve <code>degenerates.local</code> by running:</p>

<pre><code>resolvectl status</code></pre>

<p>Confirmed DNS servers were set to domain controllers:</p>
<ul>
  <li>Interface: <code>ens18</code></li>
  <li>DNS Servers: <code>172.16.1.12</code> and <code>172.16.1.13</code></li>
  <li>DNS Domain: <code>degenerates.local</code></li>
</ul>

<h3>Step 2 - Verify Netplan Configuration Persistence</h3>

<p>Confirmed DNS settings persisted in Netplan configuration:</p>

<pre><code>cat /etc/netplan/50-cloud-init.yaml</code></pre>

<p>Netplan YAML confirmed correct DNS servers and search domain:</p>

<pre><code>nameservers:
  addresses: [172.16.1.12, 172.16.1.13]
  search: [degenerates.local]</code></pre>

<h3>Step 3 - Test Domain Name Resolution</h3>

<pre><code>nslookup degenerates.local</code></pre>

<p>Returned both domain controller IP addresses, confirming DNS resolution worked correctly.</p>

<h3>Step 4 - Verify Time Synchronization</h3>

<pre><code>timedatectl</code></pre>

<p>Confirmed:</p>
<ul>
  <li><code>System clock synchronized: yes</code></li>
  <li><code>NTP service: active</code></li>
</ul>

<h3>Step 5 - Confirm Operating System</h3>

<pre><code>cat /etc/os-release
hostname</code></pre>

<p>System identified as Ubuntu 24.04.2 LTS (not Rocky Linux as initially expected).</p>

<h3>Step 6 - Discover Active Directory Domain</h3>

<pre><code>realm discover degenerates.local</code></pre>

<p>Successful discovery confirmed:</p>
<ul>
  <li>Realm: <code>DEGENERATES.LOCAL</code></li>
  <li>Server software: <code>active-directory</code></li>
  <li>Client software: <code>sssd</code></li>
</ul>

<h3>Step 7 - Join Domain</h3>

<pre><code>sudo realm join degenerates.local -U Administrator</code></pre>

<p>Entered domain Administrator password when prompted. Command completed successfully.</p>

<h3>Step 8 - Verify Domain Membership</h3>

<pre><code>realm list</code></pre>

<p>Confirmed successful membership:</p>
<ul>
  <li><code>type: kerberos-member</code></li>
  <li><code>configured: kerberos-member</code></li>
  <li><code>login-policy: allow-realm-logins</code></li>
</ul>

<h3>Step 9 - Verify Domain User Resolution</h3>

<pre><code>id Administrator@degenerates.local</code></pre>

<p>Successfully returned domain Administrator account details including UID, GID, and group memberships (Domain Users, Domain Admins).</p>

<h3>Result</h3>

<p>Util (172.16.1.15) was successfully joined to <code>degenerates.local</code> Active Directory domain. DNS resolution, time synchronization, domain discovery, domain join, and post-join validation all completed successfully. The system is fully functional as a domain member.</p>

<h3>Working Commands Summary</h3>

<pre><code>resolvectl status
cat /etc/netplan/50-cloud-init.yaml  
nslookup degenerates.local
timedatectl
cat /etc/os-release
hostname
realm discover degenerates.local
sudo realm join degenerates.local -U Administrator
realm list
id Administrator@degenerates.local</code></pre>