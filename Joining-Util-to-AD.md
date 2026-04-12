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

<p>Before attempting to join the domain, verified that the system was using the domain controllers as its DNS servers.</p>

<pre><code>resolvectl status</code></pre>

<p>Confirmed the following:</p>
<ul>
  <li>Interface: <code>ens18</code></li>
  <li>DNS Servers: <code>172.16.1.12</code> and <code>172.16.1.13</code></li>
  <li>DNS Domain: <code>degenerates.local</code></li>
</ul>

<h3>Step 2 - Verify Netplan Configuration Persistence</h3>

<p>Confirmed that the DNS configuration was also written in the Netplan YAML file so it would persist after reboot.</p>

<pre><code>cat /etc/netplan/50-cloud-init.yaml</code></pre>

<p>The relevant section was:</p>

<pre><code>nameservers:
  addresses: [172.16.1.12, 172.16.1.13]
  search: [degenerates.local]</code></pre>

<h3>Step 3 - Test Domain Name Resolution</h3>

<p>Tested DNS name resolution for the domain.</p>

<pre><code>nslookup degenerates.local</code></pre>

<p>The command returned both domain controller IP addresses, confirming DNS resolution was working correctly.</p>

<h3>Step 4 - Verify Time Synchronization</h3>

<p>Verified that the system clock was synchronized, since Kerberos authentication depends on correct time.</p>

<pre><code>timedatectl</code></pre>

<p>Confirmed:</p>
<ul>
  <li><code>System clock synchronized: yes</code></li>
  <li><code>NTP service: active</code></li>
</ul>

<h3>Step 5 - Confirm Operating System</h3>

<p>Originally expected Util to be Rocky Linux, but after checking the OS it was confirmed to be Ubuntu 24.04.2 LTS.</p>

<pre><code>cat /etc/os-release
hostname</code></pre>

<h3>Step 6 - Install Required Packages</h3>

<p>Installed the packages required for Ubuntu to discover and join the Active Directory domain.</p>

<pre><code>sudo apt update
sudo apt install -y realmd sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin oddjob oddjob-mkhomedir packagekit</code></pre>

<h3>Step 7 - Discover Active Directory Domain</h3>

<p>After confirming DNS, time, and required packages, tested domain discovery.</p>

<pre><code>realm discover degenerates.local</code></pre>

<p>Successful discovery confirmed:</p>
<ul>
  <li>Realm: <code>DEGENERATES.LOCAL</code></li>
  <li>Server software: <code>active-directory</code></li>
  <li>Client software: <code>sssd</code></li>
</ul>

<h3>Step 8 - Join Domain</h3>

<p>Joined the system to the domain using the Administrator account.</p>

<pre><code>sudo realm join degenerates.local -U Administrator</code></pre>

<p>Entered the domain Administrator password when prompted. The command completed successfully.</p>

<h3>Step 9 - Verify Domain Membership</h3>

<p>Verified that the machine was successfully joined to the domain.</p>

<pre><code>realm list</code></pre>

<p>Confirmed the following:</p>
<ul>
  <li><code>type: kerberos-member</code></li>
  <li><code>configured: kerberos-member</code></li>
  <li><code>login-policy: allow-realm-logins</code></li>
</ul>

<h3>Step 10 - Verify Domain User Resolution</h3>

<p>Confirmed that the machine could resolve a domain account from Active Directory.</p>

<pre><code>id Administrator@degenerates.local</code></pre>

<p>The command returned the domain Administrator account details, including UID, GID, and group memberships such as Domain Users and Domain Admins.</p>

<h3>Result</h3>

<p>Util (172.16.1.15) was successfully joined to the <code>degenerates.local</code> Active Directory domain. DNS resolution, time synchronization, package installation, domain discovery, domain join, and post-join validation all completed successfully.</p>

<h3>Working Commands Summary</h3>

<pre><code>resolvectl status
cat /etc/netplan/50-cloud-init.yaml
nslookup degenerates.local
timedatectl
cat /etc/os-release
hostname
sudo apt update
sudo apt install -y realmd sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin oddjob oddjob-mkhomedir packagekit
realm discover degenerates.local
sudo realm join degenerates.local -U Administrator
realm list
id Administrator@degenerates.local</code></pre>

<img width="1735" height="508" alt="{722D4B9E-D9C5-4C14-B635-55A93125BC8F}" src="https://github.com/user-attachments/assets/42141096-f63b-4940-a272-234713ac4038" />
<img width="735" height="165" alt="{26A1771D-4084-4EA9-BAB1-D3C909FF1A3B}" src="https://github.com/user-attachments/assets/c668a534-34ba-48d0-8c48-594026a0012f" />
