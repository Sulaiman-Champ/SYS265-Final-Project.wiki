<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ansible Management Server Setup: Ubuntu, Linux Nodes, and Windows Nodes</h1>
<p>This guide walks through configuring an Ubuntu-based Ansible management server and connecting it to both Linux and Windows managed nodes. Every step is written for beginners — no prior knowledge of Ansible or SSH is assumed.</p>
<hr>
<h2>System Overview</h2>
<p>The environment in this guide consists of the following machines:</p>

Item | Detail
-- | --
Management Server OS | Ubuntu Server (hostname: MGMT02)
Required Packages | ansible, sshpass, python3-paramiko
Authentication Method | SSH key-based (Linux) and password (Windows)
Managed Node Types | Linux (any distro), Windows (with OpenSSH)
Remote Access Method | SSH (port 22)


<p>The management server runs Ansible and initiates all connections. Managed nodes do not run Ansible — they only receive and execute instructions.</p>
<hr>
<h2>Ubuntu Management Server Setup</h2>
<p>All commands in this section are run on <strong>MGMT02</strong> (the Ubuntu management server) unless stated otherwise.</p>
<h3>Package Installation</h3>
<p>Update the package list and install the required software:</p>
<pre><code class="language-bash">sudo apt update
sudo apt install ansible sshpass python3-paramiko -y
</code></pre>
<p><code>ansible</code> is the automation engine. <code>sshpass</code> allows Ansible to authenticate with SSH passwords. <code>python3-paramiko</code> provides Python-based SSH support used by some Ansible modules.</p>
<p>After installation, verify Ansible is available:</p>
<pre><code class="language-bash">ansible --version
</code></pre>
<p>You should see output showing the Ansible version and Python interpreter path.</p>
<hr>
<h3>Deployer Account Setup</h3>
<p>A dedicated <code>deployer</code> account is used for all Ansible connections. This account is created on the management server and on every managed node.</p>
<p>On MGMT02, run the following script to create and configure the deployer account:</p>
<pre><code class="language-bash">sudo bash deployer_config.sh
</code></pre>
<blockquote>
<p><strong>Script placeholder:</strong> <code>deployer_config.sh</code>
This script creates the <code>deployer</code> user, configures passwordless sudo access, and enables both password and SSH key authentication for that account. Replace this placeholder with the actual script provided by your administrator.</p>
</blockquote>
<p>After the script runs, confirm the user exists:</p>
<pre><code class="language-bash">id deployer
</code></pre>
<hr>
<h3>SSH Key Generation</h3>
<p>Ansible will use SSH key authentication to connect to Linux managed nodes without requiring a password on each connection.</p>
<p>Run the following script on MGMT02 to generate a public/private SSH key pair for the deployer account:</p>
<pre><code class="language-bash">sudo bash keygen.sh
</code></pre>
<blockquote>
<p><strong>Script placeholder:</strong> <code>keygen.sh</code>
This script generates an SSH key pair for the <code>deployer</code> user, typically storing the private key at <code>/home/deployer/.ssh/id_rsa</code> and the public key at <code>/home/deployer/.ssh/id_rsa.pub</code>. Replace this placeholder with the actual script provided by your administrator.</p>
</blockquote>
<hr>
<h3>Distributing the Deployer Configuration to Linux Nodes</h3>
<p>Before Ansible can manage a Linux node, the <code>deployer</code> user must exist on that node. Copy the <code>deployer_config.sh</code> script to each Linux host using SCP, then run it remotely.</p>
<p>Replace <code>&lt;linux-node-ip&gt;</code> with the IP address of the target Linux host. This command copies the script to the default <code>champuser</code> account's home directory on the remote system:</p>
<pre><code class="language-bash">scp deployer_config.sh champuser@&lt;linux-node-ip&gt;:/home/champuser/
</code></pre>
<p>Log in to the remote system and run the script:</p>
<pre><code class="language-bash">ssh champuser@&lt;linux-node-ip&gt; "sudo bash /home/champuser/deployer_config.sh"
</code></pre>
<p>Repeat this process for each Linux node in your environment.</p>
<hr>
<h3>Pushing the SSH Public Key to Linux Nodes</h3>
<p>Once the <code>deployer</code> account exists on each Linux node, push the public SSH key from MGMT02 so Ansible can authenticate without a password.</p>
<p>Run the following script on MGMT02:</p>
<pre><code class="language-bash">sudo bash push_pub_key.sh
</code></pre>
<blockquote>
<p><strong>Script placeholder:</strong> <code>push_pub_key.sh</code>
This script copies the deployer's public key (<code>id_rsa.pub</code>) to each Linux managed node using <code>ssh-copy-id</code> or an equivalent method. The key is added to <code>/home/deployer/.ssh/authorized_keys</code> on each node. Replace this placeholder with the actual script provided by your administrator.</p>
</blockquote>
<hr>
<h3>Ansible Connectivity Test — Linux Nodes</h3>
<p>Create an Ansible inventory file that lists your Linux managed nodes. An inventory file tells Ansible which machines to manage.</p>
<p>Create a file named <code>inventory_linux.ini</code> with the following content:</p>
<pre><code class="language-ini">[linux]
192.168.1.101
192.168.1.102

[linux:vars]
ansible_user=deployer
ansible_ssh_private_key_file=/home/deployer/.ssh/id_rsa
</code></pre>
<p>Replace the IP addresses with those of your actual Linux nodes.</p>
<p>Run the Ansible ping test:</p>
<pre><code class="language-bash">ansible -i inventory_linux.ini linux -m ping
</code></pre>
<p>Expected successful output:</p>
<pre><code>192.168.1.101 | SUCCESS =&gt; {
    "changed": false,
    "ping": "pong"
}
192.168.1.102 | SUCCESS =&gt; {
    "changed": false,
    "ping": "pong"
}
</code></pre>
<p>Each <code>SUCCESS</code> with <code>"ping": "pong"</code> confirms that Ansible can reach and authenticate with that node.</p>
<hr>
<h2>Windows Node Configuration</h2>
<p>All commands in this section are run on the <strong>Windows managed node</strong> unless stated otherwise. Steps are provided for both GUI and PowerShell methods where applicable.</p>
<blockquote>
<p><strong>Image placeholder 1:</strong> Screenshot of the Windows Services panel showing <code>OpenSSH SSH Server</code> in the list.</p>
</blockquote>
<h3>OpenSSH Installation</h3>
<p>Windows nodes are managed over SSH using the OpenSSH Server feature.</p>
<p><strong>Verify if OpenSSH Server is already installed — GUI method:</strong></p>
<p>Open the <strong>Services</strong> application (press <code>Win + R</code>, type <code>services.msc</code>, press Enter). Look for an entry named <code>OpenSSH SSH Server</code>.</p>
<p><strong>Verify if OpenSSH Server is already installed — PowerShell method:</strong></p>
<pre><code class="language-powershell">Get-WindowsCapability -Online | Where-Object Name -like 'OpenSSH.Server*'
</code></pre>
<p>If the <code>State</code> shows <code>Installed</code>, skip the installation step below.</p>
<p><strong>Install OpenSSH Server using PowerShell:</strong></p>
<pre><code class="language-powershell">Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
</code></pre>
<p>If the above command fails (common on Windows Server editions), use the manual method:</p>
<blockquote>
<p><strong>Download placeholder:</strong> Download the latest Win32-OpenSSH release from the official GitHub releases page. The download URL changes with each release — check the repository for the current version.</p>
</blockquote>
<p>Extract the downloaded archive to the following path:</p>
<pre><code>C:\Program Files\OpenSSH\
</code></pre>
<p>After extraction, open PowerShell as Administrator and run the install script included in the archive:</p>
<pre><code class="language-powershell">cd "C:\Program Files\OpenSSH"
powershell.exe -ExecutionPolicy Bypass -File install-sshd.ps1
</code></pre>
<hr>
<h3>Service Configuration</h3>
<p>Start the SSH service and configure it to start automatically whenever Windows boots:</p>
<pre><code class="language-powershell">Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
</code></pre>
<p>Confirm the service is running:</p>
<pre><code class="language-powershell">Get-Service sshd
</code></pre>
<p>The <code>Status</code> column should show <code>Running</code>.</p>
<hr>
<h3>SSH Configuration</h3>
<p>The SSH configuration file controls how connections are accepted. Open it in Notepad or any text editor. The file is located at:</p>
<pre><code>%ProgramData%\ssh\sshd_config
</code></pre>
<p>In PowerShell, open the file directly:</p>
<pre><code class="language-powershell">notepad "$env:ProgramData\ssh\sshd_config"
</code></pre>
<p>Make the following changes to the file:</p>
<p>Ensure these lines are present and not commented out (remove the <code>#</code> at the start of the line if present):</p>
<pre><code>AllowGroups *
PasswordAuthentication yes
PermitEmptyPasswords yes
</code></pre>
<p>Find the following lines and comment them out by adding a <code>#</code> at the beginning. These lines restrict SSH access to administrators only and will prevent Ansible from connecting with a standard user account:</p>
<pre><code>#Match Group administrators
#       AuthorizedKeysFile __PROGRAMDATA__/ssh/administrators_authorized_keys
</code></pre>
<p>Save the file, then restart the SSH service for the changes to take effect:</p>
<pre><code class="language-powershell">Restart-Service sshd
</code></pre>
<blockquote>
<p><strong>Image placeholder 2:</strong> Screenshot of the sshd_config file open in Notepad with the relevant lines highlighted.</p>
</blockquote>
<hr>
<h3>Default Shell Configuration</h3>
<p>Ansible sends commands to Windows nodes over SSH. By default, Windows SSH sessions use <code>cmd.exe</code>. Set PowerShell as the default shell so Ansible commands work correctly:</p>
<pre><code class="language-powershell">New-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
</code></pre>
<p>Restart the SSH service again:</p>
<pre><code class="language-powershell">Restart-Service sshd
</code></pre>
<hr>
<h3>Ansible Connectivity Test — Windows Nodes</h3>
<p>Return to the Ubuntu management server (MGMT02).</p>
<p>Create an Ansible inventory file for your Windows nodes named <code>inventory_windows.ini</code>:</p>
<pre><code class="language-ini">[windows]
192.168.1.201
192.168.1.202

[windows:vars]
ansible_user=deployer
ansible_password=YourPasswordHere
ansible_connection=ssh
ansible_shell_type=powershell
</code></pre>
<p>Replace the IP addresses and password with the values for your environment.</p>
<p>Run the Ansible Windows ping test:</p>
<pre><code class="language-bash">ansible -i inventory_windows.ini windows -m win_ping
</code></pre>
<p>Expected successful output:</p>
<pre><code>192.168.1.201 | SUCCESS =&gt; {
    "changed": false,
    "ping": "pong"
}
192.168.1.202 | SUCCESS =&gt; {
    "changed": false,
    "ping": "pong"
}
</code></pre>
<p>Each <code>SUCCESS</code> response confirms that Ansible can communicate with the Windows node via SSH and PowerShell.</p>
<hr>
<h2>Testing and Validation</h2>
<p>This section brings all connectivity checks together in one place. Run each test in order from the Ubuntu management server (MGMT02).</p>
<blockquote>
<p><strong>Image placeholder 3:</strong> Diagram showing MGMT02 connecting to Linux and Windows nodes via SSH.</p>
</blockquote>
<h3>Verify SSH Access to Linux Nodes</h3>
<p>Test a direct SSH connection to a Linux node using the deployer account:</p>
<pre><code class="language-bash">ssh deployer@&lt;linux-node-ip&gt;
</code></pre>
<p>If the connection succeeds, you will see a shell prompt from the remote Linux system. Type <code>exit</code> to return to MGMT02.</p>
<p>If prompted for a password, the SSH key was not pushed correctly. Re-run <code>push_pub_key.sh</code> and try again.</p>
<hr>
<h3>Verify SSH Access to Windows Nodes</h3>
<p>Test a direct SSH connection to a Windows node:</p>
<pre><code class="language-bash">ssh deployer@&lt;windows-node-ip&gt;
</code></pre>
<p>If the connection succeeds, you will see a PowerShell prompt. Type <code>exit</code> to return to MGMT02.</p>
<hr>
<h3>Run Ansible Ping Against Linux Hosts</h3>
<pre><code class="language-bash">ansible -i inventory_linux.ini linux -m ping
</code></pre>
<p>Expected output: <code>SUCCESS</code> with <code>"ping": "pong"</code> for each host.</p>
<hr>
<h3>Run Ansible win_ping Against Windows Hosts</h3>
<pre><code class="language-bash">ansible -i inventory_windows.ini windows -m win_ping
</code></pre>
<p>Expected output: <code>SUCCESS</code> with <code>"ping": "pong"</code> for each host.</p>
<hr>
<h2>Troubleshooting</h2>
<h3>SSH Connection Failures</h3>
<p>If SSH cannot connect to a node, verify the node is reachable on the network:</p>
<pre><code class="language-bash">ping &lt;node-ip&gt;
</code></pre>
<p>Check that port 22 is open on the target node:</p>
<pre><code class="language-bash">nc -zv &lt;node-ip&gt; 22
</code></pre>
<p>If the port is not open, check the firewall on the target node. For Windows nodes, allow port 22 through Windows Firewall:</p>
<pre><code class="language-powershell">New-NetFirewallRule -Name "OpenSSH-Server-In-TCP" -DisplayName "OpenSSH Server (sshd)" -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22
</code></pre>
<hr>
<h3>Key Authentication Issues</h3>
<p>If Ansible returns a <code>Permission denied (publickey)</code> error for a Linux node, the public key may not have been accepted. Check whether the key exists on the remote node:</p>
<pre><code class="language-bash">ssh champuser@&lt;linux-node-ip&gt; "cat /home/deployer/.ssh/authorized_keys"
</code></pre>
<p>If the file is empty or missing, re-run <code>push_pub_key.sh</code>. If the file has content, check that the permissions on the <code>.ssh</code> directory and <code>authorized_keys</code> file are correct on the remote node:</p>
<pre><code class="language-bash">ssh champuser@&lt;linux-node-ip&gt; "chmod 700 /home/deployer/.ssh &amp;&amp; chmod 600 /home/deployer/.ssh/authorized_keys"
</code></pre>
<hr>
<h3>Incorrect Permissions on SSH Keys</h3>
<p>SSH private keys must not be readable by other users. On MGMT02, check the permissions on the deployer's private key:</p>
<pre><code class="language-bash">ls -la /home/deployer/.ssh/id_rsa
</code></pre>
<p>The output should show <code>-rw-------</code> (readable only by the owner). If it shows anything else, fix it:</p>
<pre><code class="language-bash">sudo chmod 600 /home/deployer/.ssh/id_rsa
sudo chown deployer:deployer /home/deployer/.ssh/id_rsa
</code></pre>
<hr>
<h3>Windows Firewall Blocking Port 22</h3>
<p>If SSH connections to Windows nodes time out but the node is reachable by ping, check whether Windows Firewall is blocking port 22. On the Windows node:</p>
<pre><code class="language-powershell">Get-NetFirewallRule -DisplayName "*SSH*"
</code></pre>
<p>If no rules appear, add one:</p>
<pre><code class="language-powershell">New-NetFirewallRule -Name "OpenSSH-Server-In-TCP" -DisplayName "OpenSSH Server (sshd)" -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22
</code></pre>
<hr>
<h3>Incorrect Shell Configuration on Windows</h3>
<p>If Ansible connects to a Windows node but commands fail with unexpected errors, the default shell may not be set to PowerShell. Verify the registry entry:</p>
<pre><code class="language-powershell">Get-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name DefaultShell
</code></pre>
<p>The value should point to <code>powershell.exe</code>. If it does not, re-run the <code>New-ItemProperty</code> command from the Default Shell Configuration section and restart the <code>sshd</code> service.</p>
<hr>
<h3>Inventory Misconfiguration</h3>
<p>If Ansible reports <code>No hosts matched</code> or skips hosts unexpectedly, verify the inventory file is formatted correctly. Common mistakes include:</p>
<ul>
<li>Typos in IP addresses</li>
<li>Missing blank line between groups</li>
<li>Variables defined outside the correct group variable block</li>
</ul>
<p>Test the inventory file by listing the hosts Ansible sees:</p>
<pre><code class="language-bash">ansible -i inventory_linux.ini linux --list-hosts
ansible -i inventory_windows.ini windows --list-hosts
</code></pre>
<p>The output should show exactly the hosts you expect. If hosts are missing, open the inventory file and check for formatting errors.</p>
<blockquote>
<p><strong>Image placeholder 4:</strong> Screenshot of a terminal showing successful ansible ping output for both Linux and Windows nodes.</p>
</blockquote>
<hr>
<h2>Summary</h2>
<p>At this point your environment should be fully operational:</p>
<ul>
<li>The deployer account exists on MGMT02 and all managed nodes</li>
<li>SSH key authentication is working for Linux nodes</li>
<li>Windows nodes are configured with OpenSSH, PowerShell as the default shell, and password authentication enabled</li>
<li>Ansible can reach and ping all Linux and Windows nodes from MGMT02</li>
</ul>
<p>From here, you can begin writing Ansible playbooks to automate tasks across your managed nodes.</p></body></html><!--EndFragment-->
</body>
</html><html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ansible Management Server Setup: Ubuntu, Linux Nodes, and Windows Nodes</h1>
<p>This guide walks through configuring an Ubuntu-based Ansible management server and connecting it to both Linux and Windows managed nodes. Every step is written for beginners — no prior knowledge of Ansible or SSH is assumed.</p>
<hr>
<h2>System Overview</h2>
<p>The environment in this guide consists of the following machines:</p>

Item | Detail
-- | --
Management Server OS | Ubuntu Server (hostname: MGMT02)
Required Packages | ansible, sshpass, python3-paramiko
Authentication Method | SSH key-based (Linux) and password (Windows)
Managed Node Types | Linux (any distro), Windows (with OpenSSH)
Remote Access Method | SSH (port 22)


<p>The management server runs Ansible and initiates all connections. Managed nodes do not run Ansible — they only receive and execute instructions.</p>
<hr>
<h2>Ubuntu Management Server Setup</h2>
<p>All commands in this section are run on <strong>MGMT02</strong> (the Ubuntu management server) unless stated otherwise.</p>
<h3>Package Installation</h3>
<p>Update the package list and install the required software:</p>
<pre><code class="language-bash">sudo apt update
sudo apt install ansible sshpass python3-paramiko -y
</code></pre>
<p><code>ansible</code> is the automation engine. <code>sshpass</code> allows Ansible to authenticate with SSH passwords. <code>python3-paramiko</code> provides Python-based SSH support used by some Ansible modules.</p>
<p>After installation, verify Ansible is available:</p>
<pre><code class="language-bash">ansible --version
</code></pre>
<p>You should see output showing the Ansible version and Python interpreter path.</p>
<hr>
<h3>Deployer Account Setup</h3>
<p>A dedicated <code>deployer</code> account is used for all Ansible connections. This account is created on the management server and on every managed node.</p>
<p>On MGMT02, run the following script to create and configure the deployer account:</p>
<pre><code class="language-bash">sudo bash deployer_config.sh
</code></pre>
<blockquote>
<p><strong>Script placeholder:</strong> <code>deployer_config.sh</code>
This script creates the <code>deployer</code> user, configures passwordless sudo access, and enables both password and SSH key authentication for that account. Replace this placeholder with the actual script provided by your administrator.</p>
</blockquote>
<p>After the script runs, confirm the user exists:</p>
<pre><code class="language-bash">id deployer
</code></pre>
<hr>
<h3>SSH Key Generation</h3>
<p>Ansible will use SSH key authentication to connect to Linux managed nodes without requiring a password on each connection.</p>
<p>Run the following script on MGMT02 to generate a public/private SSH key pair for the deployer account:</p>
<pre><code class="language-bash">sudo bash keygen.sh
</code></pre>
<blockquote>
<p><strong>Script placeholder:</strong> <code>keygen.sh</code>
This script generates an SSH key pair for the <code>deployer</code> user, typically storing the private key at <code>/home/deployer/.ssh/id_rsa</code> and the public key at <code>/home/deployer/.ssh/id_rsa.pub</code>. Replace this placeholder with the actual script provided by your administrator.</p>
</blockquote>
<hr>
<h3>Distributing the Deployer Configuration to Linux Nodes</h3>
<p>Before Ansible can manage a Linux node, the <code>deployer</code> user must exist on that node. Copy the <code>deployer_config.sh</code> script to each Linux host using SCP, then run it remotely.</p>
<p>Replace <code>&lt;linux-node-ip&gt;</code> with the IP address of the target Linux host. This command copies the script to the default <code>champuser</code> account's home directory on the remote system:</p>
<pre><code class="language-bash">scp deployer_config.sh champuser@&lt;linux-node-ip&gt;:/home/champuser/
</code></pre>
<p>Log in to the remote system and run the script:</p>
<pre><code class="language-bash">ssh champuser@&lt;linux-node-ip&gt; "sudo bash /home/champuser/deployer_config.sh"
</code></pre>
<p>Repeat this process for each Linux node in your environment.</p>
<hr>
<h3>Pushing the SSH Public Key to Linux Nodes</h3>
<p>Once the <code>deployer</code> account exists on each Linux node, push the public SSH key from MGMT02 so Ansible can authenticate without a password.</p>
<p>Run the following script on MGMT02:</p>
<pre><code class="language-bash">sudo bash push_pub_key.sh
</code></pre>
<blockquote>
<p><strong>Script placeholder:</strong> <code>push_pub_key.sh</code>
This script copies the deployer's public key (<code>id_rsa.pub</code>) to each Linux managed node using <code>ssh-copy-id</code> or an equivalent method. The key is added to <code>/home/deployer/.ssh/authorized_keys</code> on each node. Replace this placeholder with the actual script provided by your administrator.</p>
</blockquote>
<hr>
<h3>Ansible Connectivity Test — Linux Nodes</h3>
<p>Create an Ansible inventory file that lists your Linux managed nodes. An inventory file tells Ansible which machines to manage.</p>
<p>Create a file named <code>inventory_linux.ini</code> with the following content:</p>
<pre><code class="language-ini">[linux]
192.168.1.101
192.168.1.102

[linux:vars]
ansible_user=deployer
ansible_ssh_private_key_file=/home/deployer/.ssh/id_rsa
</code></pre>
<p>Replace the IP addresses with those of your actual Linux nodes.</p>
<p>Run the Ansible ping test:</p>
<pre><code class="language-bash">ansible -i inventory_linux.ini linux -m ping
</code></pre>
<p>Expected successful output:</p>
<pre><code>192.168.1.101 | SUCCESS =&gt; {
    "changed": false,
    "ping": "pong"
}
192.168.1.102 | SUCCESS =&gt; {
    "changed": false,
    "ping": "pong"
}
</code></pre>
<p>Each <code>SUCCESS</code> with <code>"ping": "pong"</code> confirms that Ansible can reach and authenticate with that node.</p>
<hr>
<h2>Windows Node Configuration</h2>
<p>All commands in this section are run on the <strong>Windows managed node</strong> unless stated otherwise. Steps are provided for both GUI and PowerShell methods where applicable.</p>
<blockquote>
<p><strong>Image placeholder 1:</strong> Screenshot of the Windows Services panel showing <code>OpenSSH SSH Server</code> in the list.</p>
</blockquote>
<h3>OpenSSH Installation</h3>
<p>Windows nodes are managed over SSH using the OpenSSH Server feature.</p>
<p><strong>Verify if OpenSSH Server is already installed — GUI method:</strong></p>
<p>Open the <strong>Services</strong> application (press <code>Win + R</code>, type <code>services.msc</code>, press Enter). Look for an entry named <code>OpenSSH SSH Server</code>.</p>
<p><strong>Verify if OpenSSH Server is already installed — PowerShell method:</strong></p>
<pre><code class="language-powershell">Get-WindowsCapability -Online | Where-Object Name -like 'OpenSSH.Server*'
</code></pre>
<p>If the <code>State</code> shows <code>Installed</code>, skip the installation step below.</p>
<p><strong>Install OpenSSH Server using PowerShell:</strong></p>
<pre><code class="language-powershell">Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
</code></pre>
<p>If the above command fails (common on Windows Server editions), use the manual method:</p>
<blockquote>
<p><strong>Download placeholder:</strong> Download the latest Win32-OpenSSH release from the official GitHub releases page. The download URL changes with each release — check the repository for the current version.</p>
</blockquote>
<p>Extract the downloaded archive to the following path:</p>
<pre><code>C:\Program Files\OpenSSH\
</code></pre>
<p>After extraction, open PowerShell as Administrator and run the install script included in the archive:</p>
<pre><code class="language-powershell">cd "C:\Program Files\OpenSSH"
powershell.exe -ExecutionPolicy Bypass -File install-sshd.ps1
</code></pre>
<hr>
<h3>Service Configuration</h3>
<p>Start the SSH service and configure it to start automatically whenever Windows boots:</p>
<pre><code class="language-powershell">Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
</code></pre>
<p>Confirm the service is running:</p>
<pre><code class="language-powershell">Get-Service sshd
</code></pre>
<p>The <code>Status</code> column should show <code>Running</code>.</p>
<hr>
<h3>SSH Configuration</h3>
<p>The SSH configuration file controls how connections are accepted. Open it in Notepad or any text editor. The file is located at:</p>
<pre><code>%ProgramData%\ssh\sshd_config
</code></pre>
<p>In PowerShell, open the file directly:</p>
<pre><code class="language-powershell">notepad "$env:ProgramData\ssh\sshd_config"
</code></pre>
<p>Make the following changes to the file:</p>
<p>Ensure these lines are present and not commented out (remove the <code>#</code> at the start of the line if present):</p>
<pre><code>AllowGroups *
PasswordAuthentication yes
PermitEmptyPasswords yes
</code></pre>
<p>Find the following lines and comment them out by adding a <code>#</code> at the beginning. These lines restrict SSH access to administrators only and will prevent Ansible from connecting with a standard user account:</p>
<pre><code>#Match Group administrators
#       AuthorizedKeysFile __PROGRAMDATA__/ssh/administrators_authorized_keys
</code></pre>
<p>Save the file, then restart the SSH service for the changes to take effect:</p>
<pre><code class="language-powershell">Restart-Service sshd
</code></pre>
<blockquote>
<p><strong>Image placeholder 2:</strong> Screenshot of the sshd_config file open in Notepad with the relevant lines highlighted.</p>
</blockquote>
<hr>
<h3>Default Shell Configuration</h3>
<p>Ansible sends commands to Windows nodes over SSH. By default, Windows SSH sessions use <code>cmd.exe</code>. Set PowerShell as the default shell so Ansible commands work correctly:</p>
<pre><code class="language-powershell">New-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
</code></pre>
<p>Restart the SSH service again:</p>
<pre><code class="language-powershell">Restart-Service sshd
</code></pre>
<hr>
<h3>Ansible Connectivity Test — Windows Nodes</h3>
<p>Return to the Ubuntu management server (MGMT02).</p>
<p>Create an Ansible inventory file for your Windows nodes named <code>inventory_windows.ini</code>:</p>
<pre><code class="language-ini">[windows]
192.168.1.201
192.168.1.202

[windows:vars]
ansible_user=deployer
ansible_password=YourPasswordHere
ansible_connection=ssh
ansible_shell_type=powershell
</code></pre>
<p>Replace the IP addresses and password with the values for your environment.</p>
<p>Run the Ansible Windows ping test:</p>
<pre><code class="language-bash">ansible -i inventory_windows.ini windows -m win_ping
</code></pre>
<p>Expected successful output:</p>
<pre><code>192.168.1.201 | SUCCESS =&gt; {
    "changed": false,
    "ping": "pong"
}
192.168.1.202 | SUCCESS =&gt; {
    "changed": false,
    "ping": "pong"
}
</code></pre>
<p>Each <code>SUCCESS</code> response confirms that Ansible can communicate with the Windows node via SSH and PowerShell.</p>
<hr>
<h2>Testing and Validation</h2>
<p>This section brings all connectivity checks together in one place. Run each test in order from the Ubuntu management server (MGMT02).</p>
<blockquote>
<p><strong>Image placeholder 3:</strong> Diagram showing MGMT02 connecting to Linux and Windows nodes via SSH.</p>
</blockquote>
<h3>Verify SSH Access to Linux Nodes</h3>
<p>Test a direct SSH connection to a Linux node using the deployer account:</p>
<pre><code class="language-bash">ssh deployer@&lt;linux-node-ip&gt;
</code></pre>
<p>If the connection succeeds, you will see a shell prompt from the remote Linux system. Type <code>exit</code> to return to MGMT02.</p>
<p>If prompted for a password, the SSH key was not pushed correctly. Re-run <code>push_pub_key.sh</code> and try again.</p>
<hr>
<h3>Verify SSH Access to Windows Nodes</h3>
<p>Test a direct SSH connection to a Windows node:</p>
<pre><code class="language-bash">ssh deployer@&lt;windows-node-ip&gt;
</code></pre>
<p>If the connection succeeds, you will see a PowerShell prompt. Type <code>exit</code> to return to MGMT02.</p>
<hr>
<h3>Run Ansible Ping Against Linux Hosts</h3>
<pre><code class="language-bash">ansible -i inventory_linux.ini linux -m ping
</code></pre>
<p>Expected output: <code>SUCCESS</code> with <code>"ping": "pong"</code> for each host.</p>
<hr>
<h3>Run Ansible win_ping Against Windows Hosts</h3>
<pre><code class="language-bash">ansible -i inventory_windows.ini windows -m win_ping
</code></pre>
<p>Expected output: <code>SUCCESS</code> with <code>"ping": "pong"</code> for each host.</p>
<hr>
<h2>Troubleshooting</h2>
<h3>SSH Connection Failures</h3>
<p>If SSH cannot connect to a node, verify the node is reachable on the network:</p>
<pre><code class="language-bash">ping &lt;node-ip&gt;
</code></pre>
<p>Check that port 22 is open on the target node:</p>
<pre><code class="language-bash">nc -zv &lt;node-ip&gt; 22
</code></pre>
<p>If the port is not open, check the firewall on the target node. For Windows nodes, allow port 22 through Windows Firewall:</p>
<pre><code class="language-powershell">New-NetFirewallRule -Name "OpenSSH-Server-In-TCP" -DisplayName "OpenSSH Server (sshd)" -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22
</code></pre>
<hr>
<h3>Key Authentication Issues</h3>
<p>If Ansible returns a <code>Permission denied (publickey)</code> error for a Linux node, the public key may not have been accepted. Check whether the key exists on the remote node:</p>
<pre><code class="language-bash">ssh champuser@&lt;linux-node-ip&gt; "cat /home/deployer/.ssh/authorized_keys"
</code></pre>
<p>If the file is empty or missing, re-run <code>push_pub_key.sh</code>. If the file has content, check that the permissions on the <code>.ssh</code> directory and <code>authorized_keys</code> file are correct on the remote node:</p>
<pre><code class="language-bash">ssh champuser@&lt;linux-node-ip&gt; "chmod 700 /home/deployer/.ssh &amp;&amp; chmod 600 /home/deployer/.ssh/authorized_keys"
</code></pre>
<hr>
<h3>Incorrect Permissions on SSH Keys</h3>
<p>SSH private keys must not be readable by other users. On MGMT02, check the permissions on the deployer's private key:</p>
<pre><code class="language-bash">ls -la /home/deployer/.ssh/id_rsa
</code></pre>
<p>The output should show <code>-rw-------</code> (readable only by the owner). If it shows anything else, fix it:</p>
<pre><code class="language-bash">sudo chmod 600 /home/deployer/.ssh/id_rsa
sudo chown deployer:deployer /home/deployer/.ssh/id_rsa
</code></pre>
<hr>
<h3>Windows Firewall Blocking Port 22</h3>
<p>If SSH connections to Windows nodes time out but the node is reachable by ping, check whether Windows Firewall is blocking port 22. On the Windows node:</p>
<pre><code class="language-powershell">Get-NetFirewallRule -DisplayName "*SSH*"
</code></pre>
<p>If no rules appear, add one:</p>
<pre><code class="language-powershell">New-NetFirewallRule -Name "OpenSSH-Server-In-TCP" -DisplayName "OpenSSH Server (sshd)" -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22
</code></pre>
<hr>
<h3>Incorrect Shell Configuration on Windows</h3>
<p>If Ansible connects to a Windows node but commands fail with unexpected errors, the default shell may not be set to PowerShell. Verify the registry entry:</p>
<pre><code class="language-powershell">Get-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name DefaultShell
</code></pre>
<p>The value should point to <code>powershell.exe</code>. If it does not, re-run the <code>New-ItemProperty</code> command from the Default Shell Configuration section and restart the <code>sshd</code> service.</p>
<hr>
<h3>Inventory Misconfiguration</h3>
<p>If Ansible reports <code>No hosts matched</code> or skips hosts unexpectedly, verify the inventory file is formatted correctly. Common mistakes include:</p>
<ul>
<li>Typos in IP addresses</li>
<li>Missing blank line between groups</li>
<li>Variables defined outside the correct group variable block</li>
</ul>
<p>Test the inventory file by listing the hosts Ansible sees:</p>
<pre><code class="language-bash">ansible -i inventory_linux.ini linux --list-hosts
ansible -i inventory_windows.ini windows --list-hosts
</code></pre>
<p>The output should show exactly the hosts you expect. If hosts are missing, open the inventory file and check for formatting errors.</p>
<blockquote>
<p><strong>Image placeholder 4:</strong> Screenshot of a terminal showing successful ansible ping output for both Linux and Windows nodes.</p>
</blockquote>
<hr>
<h2>Summary</h2>
<p>At this point your environment should be fully operational:</p>
<ul>
<li>The deployer account exists on MGMT02 and all managed nodes</li>
<li>SSH key authentication is working for Linux nodes</li>
<li>Windows nodes are configured with OpenSSH, PowerShell as the default shell, and password authentication enabled</li>
<li>Ansible can reach and ping all Linux and Windows nodes from MGMT02</li>
</ul>
<p>From here, you can begin writing Ansible playbooks to automate tasks across your managed nodes.</p></body></html><!--EndFragment-->
</body>
</html>