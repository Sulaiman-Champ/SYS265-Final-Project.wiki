<h1>Creating linux-admins AD Security Group with Sudo Access on Util</h1>

<h2>Overview</h2>
<p>
  This document covers the process of creating an Active Directory security group called
  <strong>linux-admins</strong> and configuring it so that members of the group can sudo to root
  on <strong>util-ddc1</strong> (Ubuntu, 172.16.1.15), which is domain joined to
  <strong>degenerates.local</strong>.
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
      <td>Primary Domain Controller</td>
    </tr>
    <tr>
      <td>util-ddc1</td>
      <td>172.16.1.15</td>
      <td>Ubuntu</td>
      <td>Domain joined Linux system</td>
    </tr>
  </tbody>
</table>

<hr>

<h2>Step 1 — Create the linux-admins Security Group on DC01</h2>
<p>
  On DC01, we created a new Global Security group called <strong>linux-admins</strong>
  using PowerShell:
</p>
<pre><code>New-ADGroup -Name "linux-admins" -GroupScope Global -GroupCategory Security -Description "Linux sudo admins"</code></pre>

<hr>

<h2>Step 2 — Add Administrator to the linux-admins Group</h2>
<p>
  We added the domain Administrator account as a member of the linux-admins group:
</p>
<pre><code>Add-ADGroupMember -Identity "linux-admins" -Members "administrator"</code></pre>

<p>We verified the group and its membership with:</p>
<pre><code>Get-ADGroupMember -Identity "linux-admins"</code></pre>
<pre><code>Get-ADGroup -Identity "linux-admins"</code></pre>

<p>The output confirmed:</p>
<ul>
  <li>Group <strong>linux-admins</strong> was created successfully as a Global Security group ✅</li>
  <li><strong>Administrator</strong> was added as a member ✅</li>
</ul>

<hr>

<h2>Step 3 — Create the Sudoers File on Util</h2>
<p>
  On util-ddc1, we created a sudoers file for the linux-admins group:
</p>
<pre><code>sudo nano /etc/sudoers.d/linux-admins</code></pre>

<p>We added the following single line to the file:</p>
<pre><code>%linux-admins@degenerates.local ALL=(ALL) ALL</code></pre>

<p>Saved the file with <strong>Ctrl+X → Y → Enter</strong>, then set the correct permissions:</p>
<pre><code>sudo chmod 440 /etc/sudoers.d/linux-admins</code></pre>

<p>We verified the file was created correctly with:</p>
<pre><code>cat /etc/sudoers.d/linux-admins</code></pre>

<hr>

<h2>Step 4 — Configure sssd to Enumerate AD Groups</h2>
<p>
  After creating the sudoers file, we found that the linux-admins group was not being
  picked up by sssd on Util. Running <code>id administrator@degenerates.local</code> did
  not show linux-admins in the group list. We resolved this by enabling group enumeration
  in the sssd configuration.
</p>

<p>We edited the sssd config file:</p>
<pre><code>sudo nano /etc/sssd/sssd.conf</code></pre>

<p>
  We added <code>enumerate = True</code> as the first line under the
  <code>[domain/degenerates.local]</code> section so it looked like this:
</p>
<pre><code>[domain/degenerates.local]
enumerate = True
…</code></pre>

<p>Then we flushed the sssd cache and restarted the service:</p>
<pre><code>sudo sss_cache -E</code></pre>
<pre><code>sudo systemctl restart sssd</code></pre>

<p>We verified that sssd could now see the group:</p>
<pre><code>getent group linux-admins@degenerates.local</code></pre>

<p>We also verified with the id command:</p>
<pre><code>id administrator@degenerates.local</code></pre>

<p>The output confirmed <strong>linux-admins@degenerates.local</strong> was now showing in the groups list ✅</p>

<hr>

<h2>Step 5 — Test sudo Access Locally on Util</h2>
<p>
  We switched to the Administrator domain account on Util:
</p>
<pre><code>su - administrator@degenerates.local</code></pre>

<p>Then ran:</p>
<pre><code>sudo su</code></pre>

<p>We verified the result with:</p>
<pre><code>whoami</code></pre>
<pre><code>hostname</code></pre>

<hr>

<h2>Step 6 — Test sudo Access Remotely via SSH from W02</h2>
<p>
  To further verify the setup, we SSHed into Util from <strong>w02-ddc1</strong>
  (Windows 11 Pro, 172.16.1.128) as the domain Administrator. This demonstrates that
  a domain user can log into a Linux machine remotely from a Windows workstation and
  escalate to root via the linux-admins group membership.
</p>

<p>On W02, we confirmed we were logged in as the domain admin:</p>
<pre><code>hostname</code></pre>
<pre><code>whoami</code></pre>
<p>Output confirmed: hostname = <code>w02-ddc1</code> and whoami = <code>degenerates\administrator</code> ✅</p>

<p>We then SSHed into Util from W02:</p>
<pre><code>ssh administrator@degenerates.local@172.16.1.15</code></pre>

<p>Once logged in, we escalated to root:</p>
<pre><code>sudo su</code></pre>

<p>We verified the result with:</p>
<pre><code>whoami</code></pre>
<pre><code>hostname</code></pre>
<pre><code>ip a</code></pre>

<hr>

<h2>Result</h2>
<p>
  Both tests confirmed a successful root shell:
</p>
<ul>
  <li><strong>whoami</strong> returned <code>root</code> ✅</li>
  <li><strong>hostname</strong> returned <code>util-ddc1</code> ✅</li>
  <li><strong>ip a</strong> confirmed IP address <code>172.16.1.15</code> ✅</li>
  <li>Prompt changed to <code>root@util-ddc1:/#</code> ✅</li>
  <li>SSH from W02 as a domain user confirmed remote access works ✅</li>
</ul>
<p>
  Members of the <strong>linux-admins</strong> Active Directory security group can
  successfully sudo to root on <strong>util-ddc1</strong>. This satisfies requirement
  <strong>3.6</strong>.
</p>

<img width="1737" height="392" alt="{71CFCC10-5C81-4C23-AA36-A3A6D289A420}" src="https://github.com/user-attachments/assets/4f74ca9b-799b-4180-9ff6-2331d36611dd" />
<img width="1729" height="1015" alt="{B86321A5-337C-4375-AB2A-21F77CCCD777}" src="https://github.com/user-attachments/assets/c64ba168-1ae0-4515-b4f9-2a37dabf7427" />
