<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Management Server Setup Guide — MGMT02-ddc1 (Ubuntu Server Core/Minimal)</h1>
<p>This guide walks through the complete setup of a management server running Ubuntu Server in a minimal (core) installation. The server is configured with a static IP address, SSH hardened for key-based authentication only, and Ansible installed under a dedicated <code>deployer</code> account. Every step is written explicitly so that someone setting up a management server for the first time can follow along without prior experience.</p>

<h2>System Overview</h2>
<p>The table below summarises the configuration used throughout this guide. Every command and configuration file in the following sections is written to match these values exactly. If your environment differs, substitute the appropriate values wherever these appear.</p>

Detail | Value
-- | --
Operating System | Ubuntu Server (core / minimal installation)
Hostname | MGMT02-ddc1
IP Address | 172.16.1.20/24
Default Gateway | 172.16.1.1
DNS Server (Primary) | 172.16.1.12
DNS Server (Secondary) | 172.16.1.13
Installed Services | SSH, Ansible
Ansible Execution Account | deployer
Authentication Method | SSH key-based (password auth disabled)


<blockquote>
<p><strong>Note:</strong> The gateway <code>172.16.1.1</code> is used as an example throughout this guide. Replace it with the actual gateway address for your network if it differs.</p>
</blockquote>
<hr>
<h2>Part 1 — Initial System Preparation</h2>
<h3>Verifying the Hostname</h3>
<p>Before making any other changes, confirm the server's hostname is set correctly. The hostname is the name the server uses to identify itself on the network and in log files.</p>
<p>Log in to the server and run:</p>
<pre><code class="language-bash">hostnamectl
</code></pre>
<p>Look for the line beginning with <code>Static hostname</code>. It should read <code>MGMT02-ddc1</code>. If it shows anything else, set it now:</p>
<pre><code class="language-bash">sudo hostnamectl set-hostname MGMT02-ddc1
</code></pre>
<p>Confirm the change has taken effect:</p>
<pre><code class="language-bash">hostnamectl
</code></pre>
<p>The hostname change takes effect immediately for new shell sessions. The current terminal session will still show the old name in the prompt until you log out and back in.</p>
<p>&nbsp;</p>
<p>Open the <code>/etc/hosts</code> file and ensure the new hostname is present alongside the loopback address. This prevents certain tools (including Ansible) from producing hostname resolution warnings:</p>
<pre><code class="language-bash">sudo nano /etc/hosts
</code></pre>
<p>Confirm the file contains a line similar to the following. If it is missing or incorrect, add or update it:</p>
<pre><code>127.0.1.1   MGMT02-ddc1
</code></pre>
<p>Save and close with <code>Ctrl + O</code>, then <code>Enter</code>, then <code>Ctrl + X</code>.</p>
<p>&nbsp;</p>
<hr>
<h3>Updating the System</h3>
<p>Before installing any software, update the package index and apply any outstanding upgrades. This ensures that all packages installed later are compatible with the current state of the OS and reduces the risk of dependency conflicts.</p>
<pre><code class="language-bash">sudo apt update
</code></pre>
<pre><code class="language-bash">sudo apt upgrade -y
</code></pre>
<p>After the upgrade finishes, check whether a reboot is required. A reboot is necessary if a kernel or system library was updated:</p>
<pre><code class="language-bash">ls /var/run/reboot-required
</code></pre>
<p>If the file exists, reboot before continuing:</p>
<pre><code class="language-bash">sudo reboot
</code></pre>
<p>Log back in after the reboot and continue with the next section.</p>
<p>&nbsp;</p>
<hr>
<h2>Part 2 — Network Configuration</h2>
<p>The management server must have a static IP address. If the server's IP address were to change — for example, because it was assigned dynamically by a DHCP server — Ansible and other tools that reference this server by IP would stop working. Ubuntu Server uses <code>netplan</code> for network configuration. All static IP settings are written into a YAML file that netplan reads and applies.</p>
<h3>Identifying the Network Interface</h3>
<p>First, find out the name of the network interface that connects this server to the management network. Run:</p>
<pre><code class="language-bash">ip link show
</code></pre>
<p>The output lists all interfaces on the system. The loopback interface (<code>lo</code>) can be ignored — it is an internal virtual interface. Look for the interface that corresponds to the physical or virtual network adapter. Common names include <code>ens18</code>, <code>ens3</code>, <code>enp0s3</code>, and <code>eth0</code>. The name depends on the hardware and hypervisor being used. In this guide, <code>ens18</code> is used as the example. Replace it with the name shown on your system wherever it appears.</p>
<p>&nbsp;</p>
<blockquote>
<img width="941" height="113" alt="image" src="https://github.com/user-attachments/assets/96590318-9a1b-44ef-bc0a-23724d86ea28" />
</blockquote>
<p>&nbsp;</p>
<hr>
<h3>Writing the Netplan Configuration</h3>
<p>Netplan configuration files are stored in <code>/etc/netplan/</code>. List the files currently present:</p>
<pre><code class="language-bash">ls /etc/netplan/
</code></pre>
<p>There will typically be one file, often named <code>00-installer-config.yaml</code> or <code>01-netcfg.yaml</code>. Open it with a text editor. Replace the filename below with the one shown on your system:</p>
<pre><code class="language-bash">sudo nano /etc/netplan/00-installer-config.yaml
</code></pre>
<p>Delete any existing content and replace it entirely with the configuration below. Netplan uses YAML, which is whitespace-sensitive — each level of indentation must use exactly two spaces. Do not use tabs.</p>
<pre><code class="language-yaml">network:
  version: 2
  ethernets:
    ens18:
      dhcp4: false
      addresses:
        - 172.16.1.20/24
      routes:
        - to: default
          via: 172.16.1.1
      nameservers:
        addresses:
          - 172.16.1.12
          - 172.16.1.13
</code></pre>
<p>A brief explanation of each field:</p>
<ul>
<li><code>dhcp4: false</code> disables automatic IP assignment. The address below is used instead.</li>
<li><code>addresses</code> sets the static IP. The <code>/24</code> is the subnet prefix, equivalent to a netmask of <code>255.255.255.0</code>.</li>
<li><code>routes</code> defines the default gateway — the router used to reach destinations outside the local <code>172.16.1.0/24</code> network.</li>
<li><code>nameservers</code> specifies the DNS resolvers this server uses when resolving hostnames. These are the internal DNS servers for the <code>ddc1</code> environment.</li>
</ul>
<p>Save the file with <code>Ctrl + O</code>, then <code>Enter</code>, then <code>Ctrl + X</code>.</p>
<p>&nbsp;</p>
<hr>
<h3>Applying and Verifying the Network Configuration</h3>
<p>Before applying the configuration, check it for syntax errors:</p>
<pre><code class="language-bash">sudo netplan generate
</code></pre>
<p>If no output is produced, the file is valid. If an error is shown, re-open the file and correct the line indicated in the error message — most YAML errors are caused by incorrect indentation.</p>
<p>Apply the configuration:</p>
<pre><code class="language-bash">sudo netplan apply
</code></pre>
<p>Confirm the static IP has been applied to the interface:</p>
<pre><code class="language-bash">ip addr show ens18
</code></pre>
<p>The output should include <code>172.16.1.20/24</code> on the <code>ens18</code> interface. Verify basic network connectivity by pinging the default gateway:</p>
<pre><code class="language-bash">ping -c 4 172.16.1.1
</code></pre>
<p>Test DNS resolution to confirm the nameservers are reachable and responding:</p>
<pre><code class="language-bash">resolvectl status
</code></pre>
<p>Look for <code>DNS Servers: 172.16.1.12 172.16.1.13</code> in the output for the <code>ens18</code> interface.</p>
<p>&nbsp;</p>
<blockquote>
<img width="831" height="149" alt="image" src="https://github.com/user-attachments/assets/52e5b8af-6e80-48f1-8ba6-ffa458f71a8c" />
</blockquote>
<p>&nbsp;</p>
<hr>
<h2>Part 3 — SSH Setup and Hardening</h2>
<p>SSH (Secure Shell) is the primary method used to access this server remotely and is also the transport that Ansible uses to connect to managed hosts. The default SSH configuration allows password-based authentication, which is less secure than key-based authentication. This section hardens the SSH configuration to permit key-based authentication only.</p>
<h3>Verifying the SSH Service</h3>
<p>On a minimal Ubuntu Server install, OpenSSH is typically installed and running by default. Confirm this:</p>
<pre><code class="language-bash">sudo systemctl status ssh
</code></pre>
<p>The output should show <code>Active: active (running)</code>. If the service is not installed, install it now:</p>
<pre><code class="language-bash">sudo apt install openssh-server -y
</code></pre>
<p>Then enable and start it:</p>
<pre><code class="language-bash">sudo systemctl enable ssh
sudo systemctl start ssh
</code></pre>
<p>&nbsp;</p>
<hr>
<h3>Hardening the SSH Configuration</h3>
<p>The SSH daemon is configured through the file <code>/etc/ssh/sshd_config</code>. Before making any changes, create a backup of the original file so it can be restored if needed:</p>
<pre><code class="language-bash">sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.backup
</code></pre>
<p>Open the configuration file:</p>
<pre><code class="language-bash">sudo vi /etc/ssh/sshd_config
</code></pre>
<p>Locate and change the following directives. Some may already exist in the file with different values — find them and update them. Others may be commented out (preceded by a <code>#</code>) — uncomment them by removing the <code>#</code> and set the value as shown. Any directive not listed below should be left at its default.</p>
<pre><code>Port 22
PermitRootLogin no
PubkeyAuthentication yes
AuthorizedKeysFile .ssh/authorized_keys
PasswordAuthentication no
ChallengeResponseAuthentication no
UsePAM yes
X11Forwarding no
PrintMotd no
AcceptEnv LANG LC_*
Subsystem sftp /usr/lib/openssh/sftp-server
</code></pre>
<p>A brief explanation of the security-relevant changes:</p>
<ul>
<li><code>PermitRootLogin no</code> prevents anyone from logging in directly as the <code>root</code> user over SSH. All privileged actions must go through a normal account using <code>sudo</code>.</li>
<li><code>PubkeyAuthentication yes</code> enables key-based authentication, which requires a private key on the client and a matching public key on the server.</li>
<li><code>PasswordAuthentication no</code> disables password-based login entirely. Once this is set, only clients with an authorised SSH key can connect.</li>
<li><code>ChallengeResponseAuthentication no</code> disables keyboard-interactive authentication, which is another form of password prompt.</li>
<li><code>X11Forwarding no</code> disables graphical application forwarding, which is unnecessary and a potential attack surface on a server without a GUI.</li>
</ul>
<blockquote>
<p><strong>Important:</strong> Do not close your existing SSH session after saving this file. Open a second SSH session to test that you can still connect before your original session ends. If you lock yourself out, you will need console access to the server to fix the configuration.</p>
</blockquote>
<p>Save the file with <code>Ctrl + O</code>, then <code>Enter</code>, then <code>Ctrl + X</code>.</p>
<p>&nbsp;</p>
<hr>
<h3>Restarting and Confirming SSH</h3>
<p>Validate the configuration for syntax errors before restarting:</p>
<pre><code class="language-bash">sudo sshd -t
</code></pre>
<p>If no output is produced, the configuration file is valid. Restart the SSH service to apply the changes:</p>
<pre><code class="language-bash">sudo systemctl restart ssh
</code></pre>
<p>Confirm the service restarted successfully:</p>
<pre><code class="language-bash">sudo systemctl status ssh
</code></pre>
<p>The service should show <code>Active: active (running)</code>.</p>
<p>&nbsp;</p>
<hr>
<h2>Part 4 — The deployer Account</h2>
<p>Ansible must not run as <code>root</code>. Running automation tools as root is dangerous because a mistake in a playbook could overwrite system files or make irreversible changes with no restrictions. Instead, a dedicated account named <code>deployer</code> is used. This account has no interactive password (it can only be accessed via SSH key), and it is granted the ability to run commands as root via <code>sudo</code> without needing to enter a password — which is required for unattended Ansible execution.</p>
<h3>Creating the deployer Account</h3>
<p>The <code>deployer</code> account is created using a dedicated provisioning script. The link to that script is provided below.</p>
<blockquote>
<p><strong>[PLACEHOLDER — deployer Account Creation Script]</strong>
Replace this line with the link or path to the script that creates the <code>deployer</code> account.
Example: <code>https://your-internal-wiki/scripts/create-deployer-account.sh</code></p>
</blockquote>
<p>If the script is not yet available, the account can be created manually. Run the following command, which creates the account with no password set and no home directory prompt:</p>
<pre><code class="language-bash">sudo useradd --create-home --shell /bin/bash deployer
</code></pre>
<p>Lock the password to prevent password-based login as this account:</p>
<pre><code class="language-bash">sudo passwd --lock deployer
</code></pre>
<p>Confirm the account was created:</p>
<pre><code class="language-bash">id deployer
</code></pre>
<p>The output should show the <code>deployer</code> user with a UID, GID, and group membership.</p>
<p>&nbsp;</p>
<hr>
<h3>Granting Passwordless sudo Privileges</h3>
<p>Ansible frequently needs to run commands with elevated privileges on managed hosts — for example, to install packages or restart services. To do this without requiring a password prompt (which would break unattended automation), the <code>deployer</code> account must be granted passwordless <code>sudo</code> access.</p>
<p>The correct and safe way to do this on Ubuntu is to create a dedicated sudoers file for the account inside <code>/etc/sudoers.d/</code>. This directory is included by the main <code>sudoers</code> file, and placing configuration here keeps it separate from the system-managed content.</p>
<p>Create the file using <code>visudo</code> with a specific filename, which automatically validates the syntax before saving:</p>
<pre><code class="language-bash">sudo visudo -f /etc/sudoers.d/deployer
</code></pre>
<p>Add the following single line to the file:</p>
<pre><code>deployer ALL=(ALL) NOPASSWD:ALL
</code></pre>
<p>This line means: the <code>deployer</code> account, from any host (<code>ALL</code>), may run any command (<code>ALL</code>) as any user (<code>(ALL)</code>), without being prompted for a password (<code>NOPASSWD</code>).</p>
<p>Save and exit. Because <code>visudo</code> is used, the file is checked for syntax errors on exit. If a syntax error is detected, <code>visudo</code> will warn you and offer to re-open the file — always correct the error before exiting, as a malformed sudoers file can prevent all sudo access on the system.</p>
<p>Verify the file was written correctly:</p>
<pre><code class="language-bash">sudo cat /etc/sudoers.d/deployer
</code></pre>
<p>Test that the account can run a sudo command without a password by switching to the <code>deployer</code> user and testing:</p>
<pre><code class="language-bash">sudo -u deployer sudo whoami
</code></pre>
<p>The output should be <code>root</code>, confirming that passwordless sudo is working.</p>
<p>&nbsp;</p>
<hr>
<h3>Setting Up the SSH Directory for deployer</h3>
<p>The <code>deployer</code> account needs an <code>.ssh</code> directory to store its <code>authorized_keys</code> file. This file holds the public key(s) that are permitted to log in as <code>deployer</code>.</p>
<p>Create the directory with the correct ownership and permissions. SSH will refuse to use the <code>authorized_keys</code> file if the permissions are too permissive:</p>
<pre><code class="language-bash">sudo mkdir -p /home/deployer/.ssh
</code></pre>
<pre><code class="language-bash">sudo chmod 700 /home/deployer/.ssh
</code></pre>
<pre><code class="language-bash">sudo touch /home/deployer/.ssh/authorized_keys
</code></pre>
<pre><code class="language-bash">sudo chmod 600 /home/deployer/.ssh/authorized_keys
</code></pre>
<pre><code class="language-bash">sudo chown -R deployer:deployer /home/deployer/.ssh
</code></pre>
<p>Confirm the permissions are correct:</p>
<pre><code class="language-bash">ls -la /home/deployer/.ssh/
</code></pre>
<p>The <code>.ssh</code> directory should show permissions <code>drwx------</code> (700) and the <code>authorized_keys</code> file should show <code>-rw-------</code> (600), both owned by <code>deployer</code>.</p>
<p>&nbsp;</p>
<hr>
<h3>Creating the Personal SSH Keypair</h3>
<p>An SSH keypair consists of two files: a private key (kept secret on the machine you connect from) and a public key (placed on any server you want to connect to). The private key never leaves the machine it was created on.</p>
<p>The keypair for the <code>deployer</code> account is generated using a dedicated script. The link to that script is provided below.</p>
<blockquote>
<p><strong>[PLACEHOLDER — SSH Keypair Creation Script]</strong>
Replace this line with the link or path to the script that generates the SSH keypair for the <code>deployer</code> account.
Example: <code>https://your-internal-wiki/scripts/create-deployer-keypair.sh</code></p>
</blockquote>
<p>If the script is not yet available, the keypair can be created manually. Switch to the <code>deployer</code> account and generate the key:</p>
<pre><code class="language-bash">sudo -u deployer bash
</code></pre>
<pre><code class="language-bash">ssh-keygen -t ed25519 -C "deployer@MGMT02-ddc1" -f /home/deployer/.ssh/id_ed25519
</code></pre>
<p>When prompted for a passphrase, press <code>Enter</code> twice to create a key with no passphrase. A passphrase-protected key would require a password prompt every time Ansible runs, which prevents unattended automation.</p>
<p>Exit the <code>deployer</code> shell session:</p>
<pre><code class="language-bash">exit
</code></pre>
<p>Confirm the key files were created:</p>
<pre><code class="language-bash">sudo ls -la /home/deployer/.ssh/
</code></pre>
<p>You should see two new files: <code>id_ed25519</code> (the private key) and <code>id_ed25519.pub</code> (the public key). The private key file must be readable only by its owner — permissions should be <code>-rw-------</code> (600).</p>
<p>&nbsp;</p>
<blockquote>
<p><strong>[Image Placeholder 3]</strong> — Screenshot showing the output of <code>ls -la /home/deployer/.ssh/</code> with the keypair files present and correct permissions visible.</p>
</blockquote>
<p>&nbsp;</p>
<hr>
<h3>Pushing the Public Key to Managed Hosts</h3>
<p>For Ansible to connect to a managed host using key-based authentication, the <code>deployer</code> account's public key must be added to the <code>authorized_keys</code> file on that host. This process is handled by a dedicated script.</p>
<blockquote>
<p><strong>[PLACEHOLDER — Public Key Push Script]</strong>
Replace this line with the link or path to the script that copies the <code>deployer</code> public key to managed hosts.
Example: <code>https://your-internal-wiki/scripts/push-deployer-pubkey.sh</code></p>
</blockquote>
<p>If the script is not yet available, the public key can be pushed manually using <code>ssh-copy-id</code>. Run the following from the <code>MGMT02-ddc1</code> server, replacing <code>172.16.1.X</code> with the IP address of the managed host and <code>adminuser</code> with a user account that already has SSH access on that host:</p>
<pre><code class="language-bash">sudo -u deployer ssh-copy-id -i /home/deployer/.ssh/id_ed25519.pub adminuser@172.16.1.X
</code></pre>
<p>This command will prompt for the <code>adminuser</code> password on the remote host once, then append the public key to the remote user's <code>authorized_keys</code> file. After this runs, the <code>deployer</code> account on <code>MGMT02-ddc1</code> can SSH to that host without a password.</p>
<p>Repeat this step for every managed host that Ansible will connect to.</p>
<p>&nbsp;</p>
<hr>
<h2>Part 5 — Ansible Installation and Configuration</h2>
<p>Ansible is an agentless automation tool. It connects to managed hosts over SSH and runs tasks defined in YAML files called playbooks. No software needs to be installed on the managed hosts — only Python (which is present on all modern Linux systems) is required there.</p>
<h3>Installing Ansible</h3>
<p>Ansible is available from Ubuntu's default repositories. Install it as follows:</p>
<pre><code class="language-bash">sudo apt update
sudo apt install ansible -y
</code></pre>
<p>Confirm the installation succeeded and check the version:</p>
<pre><code class="language-bash">ansible --version
</code></pre>
<p>The output will show the installed version of Ansible along with the Python version and configuration file paths. Make note of the <code>config file</code> path shown — it indicates whether a system-level <code>ansible.cfg</code> is active.</p>
<p>&nbsp;</p>
<hr>
<h3>Configuring the Ansible Inventory</h3>
<p>The inventory file tells Ansible which hosts it should manage and how to group them. Ansible's default inventory location is <code>/etc/ansible/hosts</code>, but in this setup a project-specific inventory is used under the <code>deployer</code> account's home directory, which is cleaner and easier to manage.</p>
<p>Create the Ansible project directory:</p>
<pre><code class="language-bash">sudo mkdir -p /home/deployer/ansible
sudo chown deployer:deployer /home/deployer/ansible
</code></pre>
<p>Switch to the <code>deployer</code> account to create the inventory file:</p>
<pre><code class="language-bash">sudo -u deployer bash
</code></pre>
<pre><code class="language-bash">cd /home/deployer/ansible
</code></pre>
<pre><code class="language-bash">nano inventory.ini
</code></pre>
<p>Add the following content. This is a basic INI-format inventory that groups hosts into logical categories. Replace the IP addresses with the actual addresses of your managed hosts:</p>
<pre><code class="language-ini">[all_hosts]
server01 ansible_host=172.16.1.30
server02 ansible_host=172.16.1.31
dhcp01   ansible_host=172.16.1.10
dhcp02   ansible_host=172.16.1.11

[dhcp_servers]
dhcp01   ansible_host=172.16.1.10
dhcp02   ansible_host=172.16.1.11

[application_servers]
server01 ansible_host=172.16.1.30
server02 ansible_host=172.16.1.31

[all_hosts:vars]
ansible_user=deployer
ansible_ssh_private_key_file=/home/deployer/.ssh/id_ed25519
ansible_python_interpreter=/usr/bin/python3
</code></pre>
<p>A brief explanation of the inventory structure:</p>
<ul>
<li>Each line inside a group block (<code>[group_name]</code>) defines one managed host. The short name on the left (e.g. <code>server01</code>) is how Ansible refers to the host in output and playbooks. <code>ansible_host</code> is the actual IP or DNS name used to connect.</li>
<li><code>[all_hosts:vars]</code> defines variables that apply to every host in the <code>all_hosts</code> group. These tell Ansible which user to connect as, which private key to use, and where Python is located on the managed hosts.</li>
<li>Groups like <code>[dhcp_servers]</code> and <code>[application_servers]</code> allow playbooks to target specific subsets of your infrastructure.</li>
</ul>
<p>Save and exit with <code>Ctrl + O</code>, then <code>Enter</code>, then <code>Ctrl + X</code>.</p>
<p>&nbsp;</p>
<hr>
<h3>Configuring ansible.cfg</h3>
<p>The <code>ansible.cfg</code> file controls Ansible's global behaviour — things like which inventory to use, where to find roles, and how SSH connections are managed. Create the configuration file in the same directory as the inventory:</p>
<pre><code class="language-bash">nano /home/deployer/ansible/ansible.cfg
</code></pre>
<p>Add the following content:</p>
<pre><code class="language-ini">[defaults]
inventory         = /home/deployer/ansible/inventory.ini
remote_user       = deployer
private_key_file  = /home/deployer/.ssh/id_ed25519
host_key_checking = false
retry_files_enabled = false
stdout_callback   = yaml

[privilege_escalation]
become        = true
become_method = sudo
become_user   = root
become_ask_pass = false
</code></pre>
<p>A brief explanation of the key settings:</p>
<ul>
<li><code>inventory</code> tells Ansible where to find the host list by default, so you do not need to specify <code>-i inventory.ini</code> on every command.</li>
<li><code>host_key_checking = false</code> disables the SSH prompt that asks you to confirm a new host's fingerprint. In a managed, internal network this is acceptable, and it prevents Ansible from hanging on first connection to a new host.</li>
<li><code>become = true</code> and <code>become_method = sudo</code> tell Ansible to escalate privileges using <code>sudo</code> for every task by default. <code>become_ask_pass = false</code> confirms that no password prompt is needed — this is valid because the <code>deployer</code> account was granted passwordless sudo in Part 4.</li>
<li><code>stdout_callback = yaml</code> makes Ansible's output easier to read by using YAML formatting instead of the default one-line format.</li>
</ul>
<p>Save and exit.</p>
<p>Exit the <code>deployer</code> shell:</p>
<pre><code class="language-bash">exit
</code></pre>
<p>&nbsp;</p>
<blockquote>
<p><strong>[Image Placeholder 4]</strong> — Screenshot showing the contents of <code>/home/deployer/ansible/ansible.cfg</code> and <code>inventory.ini</code> as they appear in the terminal after being created.</p>
</blockquote>
<p>&nbsp;</p>
<hr>
<h2>Part 6 — Testing and Validation</h2>
<p>This section verifies that every component configured in this guide is working correctly. The tests are designed to be run in sequence. If a test fails, the troubleshooting notes at the end of this section explain the most common causes and how to fix them.</p>
<h3>Verifying Passwordless SSH from the deployer Account</h3>
<p>The first test confirms that the <code>deployer</code> account can connect to a managed host without being prompted for a password or accepting a host key fingerprint.</p>
<p>Switch to the <code>deployer</code> account:</p>
<pre><code class="language-bash">sudo -u deployer bash
</code></pre>
<p>Attempt an SSH connection to one of the managed hosts. Replace <code>172.16.1.30</code> with the IP of a host you pushed the public key to in Part 4:</p>
<pre><code class="language-bash">ssh -i /home/deployer/.ssh/id_ed25519 deployer@172.16.1.30
</code></pre>
<p>If the connection opens a shell on the remote host without any prompts for a password, key-based SSH is working correctly. Type <code>exit</code> to return to the management server.</p>
<p>If you are prompted for a password, the public key was not correctly placed in the <code>authorized_keys</code> file on the remote host. Refer to the troubleshooting notes at the end of this section.</p>
<p>&nbsp;</p>
<hr>
<h3>Running the Ansible Ping Module</h3>
<p>The Ansible <code>ping</code> module is not a network ping — it connects to each host over SSH, verifies that Python is available, and returns a <code>pong</code> response. It is the standard first test after setting up a new Ansible environment.</p>
<p>Make sure you are still in the <code>deployer</code> account and in the Ansible project directory:</p>
<pre><code class="language-bash">cd /home/deployer/ansible
</code></pre>
<p>Run the ping module against all hosts defined in the inventory:</p>
<pre><code class="language-bash">ansible all -m ping
</code></pre>
<p>This command reads <code>ansible.cfg</code> automatically (because it is in the current directory), loads the inventory, connects to every host, and runs the ping module.</p>
<p>&nbsp;</p>
<hr>
<h3>Expected Output</h3>
<p>A fully successful run against two hosts produces output similar to the following:</p>
<pre><code>server01 | SUCCESS =&gt; {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
server02 | SUCCESS =&gt; {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
dhcp01 | SUCCESS =&gt; {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
dhcp02 | SUCCESS =&gt; {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
</code></pre>
<p>Every host should show <code>SUCCESS</code> and <code>"ping": "pong"</code>. A <code>changed: false</code> result is expected — the ping module does not make any changes to the remote host.</p>
<p>To test connectivity to a specific group only, replace <code>all</code> with the group name:</p>
<pre><code class="language-bash">ansible dhcp_servers -m ping
</code></pre>
<p>To test a single host by its inventory name:</p>
<pre><code class="language-bash">ansible server01 -m ping
</code></pre>
<p>&nbsp;</p>
<blockquote>
<p><strong>[Image Placeholder 5]</strong> — Screenshot showing the terminal output of <code>ansible all -m ping</code> with all hosts returning <code>SUCCESS</code> and <code>"ping": "pong"</code>.</p>
</blockquote>
<p>&nbsp;</p>
<hr>
<h3>Troubleshooting Common Failures</h3>
<p>The notes below cover the most frequently encountered failures when setting up this environment for the first time. Each entry describes the symptom, explains the root cause, and gives the specific steps to resolve it.</p>
<hr>
<h4>Permission denied (publickey)</h4>
<p>This error appears when SSH on the remote host cannot find or accept the <code>deployer</code> account's public key.</p>
<p>The most common causes are:</p>
<ul>
<li>The public key was never pushed to the remote host. Re-run the key push script or <code>ssh-copy-id</code> command from Part 4 for that host.</li>
<li>The <code>authorized_keys</code> file on the remote host has incorrect permissions. SSH will silently ignore the file if it is world-readable. Log in to the remote host using another account and run:</li>
</ul>
<pre><code class="language-bash">chmod 700 /home/deployer/.ssh
chmod 600 /home/deployer/.ssh/authorized_keys
chown -R deployer:deployer /home/deployer/.ssh
</code></pre>
<ul>
<li>The private key file on <code>MGMT02-ddc1</code> has incorrect permissions. Check:</li>
</ul>
<pre><code class="language-bash">ls -la /home/deployer/.ssh/id_ed25519
</code></pre>
<p>The permissions must be <code>-rw-------</code> (600). If they are not, correct them:</p>
<pre><code class="language-bash">sudo chmod 600 /home/deployer/.ssh/id_ed25519
</code></pre>
<p>&nbsp;</p>
<h4>UNREACHABLE — Connection timed out or refused</h4>
<p>This error means Ansible could not establish a TCP connection to the managed host.</p>
<p>Check whether the remote host is online and reachable from the management server:</p>
<pre><code class="language-bash">ping -c 4 172.16.1.30
</code></pre>
<p>If the ping fails, the host is offline or there is a routing problem. If the ping succeeds but SSH is refused, the SSH service on the remote host may not be running:</p>
<pre><code class="language-bash">ssh deployer@172.16.1.30
</code></pre>
<p>If you receive <code>Connection refused</code>, log into the remote host using console access and start the SSH service:</p>
<pre><code class="language-bash">sudo systemctl start ssh
sudo systemctl enable ssh
</code></pre>
<p>Also verify that a firewall on the remote host is not blocking port 22:</p>
<pre><code class="language-bash">sudo ufw status
</code></pre>
<p>If the firewall is active and port 22 is not listed as allowed, add it:</p>
<pre><code class="language-bash">sudo ufw allow 22/tcp
</code></pre>
<p>&nbsp;</p>
<h4>sudo: a password is required</h4>
<p>This error appears in Ansible output when the <code>deployer</code> account's passwordless sudo configuration is missing or incorrect on a managed host.</p>
<p>Log into the affected managed host using another method and verify the sudoers file:</p>
<pre><code class="language-bash">sudo cat /etc/sudoers.d/deployer
</code></pre>
<p>It should contain exactly:</p>
<pre><code>deployer ALL=(ALL) NOPASSWD:ALL
</code></pre>
<p>If the file is missing or contains different content, recreate it using <code>visudo</code>:</p>
<pre><code class="language-bash">sudo visudo -f /etc/sudoers.d/deployer
</code></pre>
<p>Also check the file permissions on the sudoers file itself. If the file is world-writable, <code>sudo</code> will refuse to use it as a security measure:</p>
<pre><code class="language-bash">sudo ls -la /etc/sudoers.d/deployer
</code></pre>
<p>The permissions must be <code>-r--r-----</code> (440) or <code>-r--------</code> (400). If they are not, correct them:</p>
<pre><code class="language-bash">sudo chmod 440 /etc/sudoers.d/deployer
</code></pre>
<p>&nbsp;</p>
<h4>Host key verification failed</h4>
<p>This error occurs when Ansible encounters a host whose SSH fingerprint does not match what is stored in the <code>known_hosts</code> file. This can happen after a host has been reinstalled and received a new SSH key.</p>
<p>Because <code>host_key_checking = false</code> is set in <code>ansible.cfg</code>, this error should not occur in this setup. If it does, verify that Ansible is reading the correct configuration file. Run the following and look at the <code>config file</code> line in the output:</p>
<pre><code class="language-bash">ansible --version
</code></pre>
<p>If it is reading a different <code>ansible.cfg</code> (for example, <code>/etc/ansible/ansible.cfg</code> instead of <code>/home/deployer/ansible/ansible.cfg</code>), make sure the command is being run from the <code>/home/deployer/ansible</code> directory, or specify the config file explicitly:</p>
<pre><code class="language-bash">ANSIBLE_CONFIG=/home/deployer/ansible/ansible.cfg ansible all -m ping
</code></pre>
<p>If you need to remove a stale host key for a specific IP address:</p>
<pre><code class="language-bash">ssh-keygen -R 172.16.1.30
</code></pre>
<p>&nbsp;</p>
<h4>Ansible reads the wrong inventory</h4>
<p>If Ansible reports that no hosts match or targets zero hosts, it may be reading a different inventory file — typically the default <code>/etc/ansible/hosts</code>, which is empty.</p>
<p>Confirm which inventory is being used by running:</p>
<pre><code class="language-bash">ansible all --list-hosts
</code></pre>
<p>If the output shows <code>0</code> hosts or hosts you did not add, Ansible is not reading the project inventory. Ensure you are running commands from within <code>/home/deployer/ansible/</code>, or pass the inventory explicitly:</p>
<pre><code class="language-bash">ansible all -m ping -i /home/deployer/ansible/inventory.ini
</code></pre>
<hr>
<p><em>End of guide.</em></p></body></html><!--EndFragment-->
</body>
</html># Management Server Setup Guide — MGMT02-ddc1 (Ubuntu Server Core/Minimal)

This guide walks through the complete setup of a management server running Ubuntu Server in a minimal (core) installation. The server is configured with a static IP address, SSH hardened for key-based authentication only, and Ansible installed under a dedicated `deployer` account. Every step is written explicitly so that someone setting up a management server for the first time can follow along without prior experience.

---

## Table of Contents

- [[System Overview](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#system-overview)](#system-overview)
- [[Part 1 — Initial System Preparation](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#part-1--initial-system-preparation)](#part-1--initial-system-preparation)
  - [[Verifying the Hostname](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#verifying-the-hostname)](#verifying-the-hostname)
  - [[Updating the System](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#updating-the-system)](#updating-the-system)
- [[Part 2 — Network Configuration](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#part-2--network-configuration)](#part-2--network-configuration)
  - [[Identifying the Network Interface](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#identifying-the-network-interface)](#identifying-the-network-interface)
  - [[Writing the Netplan Configuration](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#writing-the-netplan-configuration)](#writing-the-netplan-configuration)
  - [[Applying and Verifying the Network Configuration](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#applying-and-verifying-the-network-configuration)](#applying-and-verifying-the-network-configuration)
- [[Part 3 — SSH Setup and Hardening](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#part-3--ssh-setup-and-hardening)](#part-3--ssh-setup-and-hardening)
  - [[Verifying the SSH Service](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#verifying-the-ssh-service)](#verifying-the-ssh-service)
  - [[Hardening the SSH Configuration](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#hardening-the-ssh-configuration)](#hardening-the-ssh-configuration)
  - [[Restarting and Confirming SSH](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#restarting-and-confirming-ssh)](#restarting-and-confirming-ssh)
- [[Part 4 — The deployer Account](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#part-4--the-deployer-account)](#part-4--the-deployer-account)
  - [[Creating the deployer Account](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#creating-the-deployer-account)](#creating-the-deployer-account)
  - [[Granting Passwordless sudo Privileges](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#granting-passwordless-sudo-privileges)](#granting-passwordless-sudo-privileges)
  - [[Setting Up the SSH Directory for deployer](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#setting-up-the-ssh-directory-for-deployer)](#setting-up-the-ssh-directory-for-deployer)
  - [[Creating the Personal SSH Keypair](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#creating-the-personal-ssh-keypair)](#creating-the-personal-ssh-keypair)
  - [[Pushing the Public Key to Managed Hosts](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#pushing-the-public-key-to-managed-hosts)](#pushing-the-public-key-to-managed-hosts)
- [[Part 5 — Ansible Installation and Configuration](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#part-5--ansible-installation-and-configuration)](#part-5--ansible-installation-and-configuration)
  - [[Installing Ansible](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#installing-ansible)](#installing-ansible)
  - [[Configuring the Ansible Inventory](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#configuring-the-ansible-inventory)](#configuring-the-ansible-inventory)
  - [[Configuring ansible.cfg](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#configuring-ansiblecfg)](#configuring-ansiblecfg)
- [[Part 6 — Testing and Validation](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#part-6--testing-and-validation)](#part-6--testing-and-validation)
  - [[Verifying Passwordless SSH from the deployer Account](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#verifying-passwordless-ssh-from-the-deployer-account)](#verifying-passwordless-ssh-from-the-deployer-account)
  - [[Running the Ansible Ping Module](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#running-the-ansible-ping-module)](#running-the-ansible-ping-module)
  - [[Expected Output](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#expected-output)](#expected-output)
  - [[Troubleshooting Common Failures](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#troubleshooting-common-failures)](#troubleshooting-common-failures)

---

## System Overview

The table below summarises the configuration used throughout this guide. Every command and configuration file in the following sections is written to match these values exactly. If your environment differs, substitute the appropriate values wherever these appear.

| Detail | Value |
|---|---|
| Operating System | Ubuntu Server (core / minimal installation) |
| Hostname | `MGMT02-ddc1` |
| IP Address | `172.16.1.20/24` |
| Default Gateway | `172.16.1.1` |
| DNS Server (Primary) | `172.16.1.12` |
| DNS Server (Secondary) | `172.16.1.13` |
| Installed Services | SSH, Ansible |
| Ansible Execution Account | `deployer` |
| Authentication Method | SSH key-based (password auth disabled) |

> **Note:** The gateway `172.16.1.1` is used as an example throughout this guide. Replace it with the actual gateway address for your network if it differs.

---

## Part 1 — Initial System Preparation

### Verifying the Hostname

Before making any other changes, confirm the server's hostname is set correctly. The hostname is the name the server uses to identify itself on the network and in log files.

Log in to the server and run:

```bash
hostnamectl
```

Look for the line beginning with `Static hostname`. It should read `MGMT02-ddc1`. If it shows anything else, set it now:

```bash
sudo hostnamectl set-hostname MGMT02-ddc1
```

Confirm the change has taken effect:

```bash
hostnamectl
```

The hostname change takes effect immediately for new shell sessions. The current terminal session will still show the old name in the prompt until you log out and back in.

&nbsp;

Open the `/etc/hosts` file and ensure the new hostname is present alongside the loopback address. This prevents certain tools (including Ansible) from producing hostname resolution warnings:

```bash
sudo nano /etc/hosts
```

Confirm the file contains a line similar to the following. If it is missing or incorrect, add or update it:

```
127.0.1.1   MGMT02-ddc1
```

Save and close with `Ctrl + O`, then `Enter`, then `Ctrl + X`.

&nbsp;

---

### Updating the System

Before installing any software, update the package index and apply any outstanding upgrades. This ensures that all packages installed later are compatible with the current state of the OS and reduces the risk of dependency conflicts.

```bash
sudo apt update
```

```bash
sudo apt upgrade -y
```

After the upgrade finishes, check whether a reboot is required. A reboot is necessary if a kernel or system library was updated:

```bash
ls /var/run/reboot-required
```

If the file exists, reboot before continuing:

```bash
sudo reboot
```

Log back in after the reboot and continue with the next section.

&nbsp;

---

## Part 2 — Network Configuration

The management server must have a static IP address. If the server's IP address were to change — for example, because it was assigned dynamically by a DHCP server — Ansible and other tools that reference this server by IP would stop working. Ubuntu Server uses `netplan` for network configuration. All static IP settings are written into a YAML file that netplan reads and applies.

### Identifying the Network Interface

First, find out the name of the network interface that connects this server to the management network. Run:

```bash
ip link show
```

The output lists all interfaces on the system. The loopback interface (`lo`) can be ignored — it is an internal virtual interface. Look for the interface that corresponds to the physical or virtual network adapter. Common names include `ens18`, `ens3`, `enp0s3`, and `eth0`. The name depends on the hardware and hypervisor being used. In this guide, `ens18` is used as the example. Replace it with the name shown on your system wherever it appears.

&nbsp;

> **[Image Placeholder 1]** — Screenshot showing the output of `ip link show` with the management network interface visible and in the `UP` state.

&nbsp;

---

### Writing the Netplan Configuration

Netplan configuration files are stored in `/etc/netplan/`. List the files currently present:

```bash
ls /etc/netplan/
```

There will typically be one file, often named `00-installer-config.yaml` or `01-netcfg.yaml`. Open it with a text editor. Replace the filename below with the one shown on your system:

```bash
sudo nano /etc/netplan/00-installer-config.yaml
```

Delete any existing content and replace it entirely with the configuration below. Netplan uses YAML, which is whitespace-sensitive — each level of indentation must use exactly two spaces. Do not use tabs.

```yaml
network:
  version: 2
  ethernets:
    ens18:
      dhcp4: false
      addresses:
        - 172.16.1.20/24
      routes:
        - to: default
          via: 172.16.1.1
      nameservers:
        addresses:
          - 172.16.1.12
          - 172.16.1.13
```

A brief explanation of each field:

- `dhcp4: false` disables automatic IP assignment. The address below is used instead.
- `addresses` sets the static IP. The `/24` is the subnet prefix, equivalent to a netmask of `255.255.255.0`.
- `routes` defines the default gateway — the router used to reach destinations outside the local `172.16.1.0/24` network.
- `nameservers` specifies the DNS resolvers this server uses when resolving hostnames. These are the internal DNS servers for the `ddc1` environment.

Save the file with `Ctrl + O`, then `Enter`, then `Ctrl + X`.

&nbsp;

---

### Applying and Verifying the Network Configuration

Before applying the configuration, check it for syntax errors:

```bash
sudo netplan generate
```

If no output is produced, the file is valid. If an error is shown, re-open the file and correct the line indicated in the error message — most YAML errors are caused by incorrect indentation.

Apply the configuration:

```bash
sudo netplan apply
```

Confirm the static IP has been applied to the interface:

```bash
ip addr show ens18
```

The output should include `172.16.1.20/24` on the `ens18` interface. Verify basic network connectivity by pinging the default gateway:

```bash
ping -c 4 172.16.1.1
```

Test DNS resolution to confirm the nameservers are reachable and responding:

```bash
resolvectl status
```

Look for `DNS Servers: 172.16.1.12 172.16.1.13` in the output for the `ens18` interface.

&nbsp;

> **[Image Placeholder 2]** — Screenshot showing the output of `ip addr show ens18` with `172.16.1.20/24` visible and the interface in the `UP` state.

&nbsp;

---

## Part 3 — SSH Setup and Hardening

SSH (Secure Shell) is the primary method used to access this server remotely and is also the transport that Ansible uses to connect to managed hosts. The default SSH configuration allows password-based authentication, which is less secure than key-based authentication. This section hardens the SSH configuration to permit key-based authentication only.

### Verifying the SSH Service

On a minimal Ubuntu Server install, OpenSSH is typically installed and running by default. Confirm this:

```bash
sudo systemctl status ssh
```

The output should show `Active: active (running)`. If the service is not installed, install it now:

```bash
sudo apt install openssh-server -y
```

Then enable and start it:

```bash
sudo systemctl enable ssh
sudo systemctl start ssh
```

&nbsp;

---

### Hardening the SSH Configuration

The SSH daemon is configured through the file `/etc/ssh/sshd_config`. Before making any changes, create a backup of the original file so it can be restored if needed:

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.backup
```

Open the configuration file:

```bash
sudo nano /etc/ssh/sshd_config
```

Locate and change the following directives. Some may already exist in the file with different values — find them and update them. Others may be commented out (preceded by a `#`) — uncomment them by removing the `#` and set the value as shown. Any directive not listed below should be left at its default.

```
Port 22
PermitRootLogin no
PubkeyAuthentication yes
AuthorizedKeysFile .ssh/authorized_keys
PasswordAuthentication no
ChallengeResponseAuthentication no
UsePAM yes
X11Forwarding no
PrintMotd no
AcceptEnv LANG LC_*
Subsystem sftp /usr/lib/openssh/sftp-server
```

A brief explanation of the security-relevant changes:

- `PermitRootLogin no` prevents anyone from logging in directly as the `root` user over SSH. All privileged actions must go through a normal account using `sudo`.
- `PubkeyAuthentication yes` enables key-based authentication, which requires a private key on the client and a matching public key on the server.
- `PasswordAuthentication no` disables password-based login entirely. Once this is set, only clients with an authorised SSH key can connect.
- `ChallengeResponseAuthentication no` disables keyboard-interactive authentication, which is another form of password prompt.
- `X11Forwarding no` disables graphical application forwarding, which is unnecessary and a potential attack surface on a server without a GUI.

> **Important:** Do not close your existing SSH session after saving this file. Open a second SSH session to test that you can still connect before your original session ends. If you lock yourself out, you will need console access to the server to fix the configuration.

Save the file with `Ctrl + O`, then `Enter`, then `Ctrl + X`.

&nbsp;

---

### Restarting and Confirming SSH

Validate the configuration for syntax errors before restarting:

```bash
sudo sshd -t
```

If no output is produced, the configuration file is valid. Restart the SSH service to apply the changes:

```bash
sudo systemctl restart ssh
```

Confirm the service restarted successfully:

```bash
sudo systemctl status ssh
```

The service should show `Active: active (running)`.

&nbsp;

---

## Part 4 — The deployer Account

Ansible must not run as `root`. Running automation tools as root is dangerous because a mistake in a playbook could overwrite system files or make irreversible changes with no restrictions. Instead, a dedicated account named `deployer` is used. This account has no interactive password (it can only be accessed via SSH key), and it is granted the ability to run commands as root via `sudo` without needing to enter a password — which is required for unattended Ansible execution.

### Creating the deployer Account

The `deployer` account is created using a dedicated provisioning script. The link to that script is provided below.

> **[PLACEHOLDER — deployer Account Creation Script]**
> Replace this line with the link or path to the script that creates the `deployer` account.
> Example: `https://your-internal-wiki/scripts/create-deployer-account.sh`

If the script is not yet available, the account can be created manually. Run the following command, which creates the account with no password set and no home directory prompt:

```bash
sudo useradd --create-home --shell /bin/bash deployer
```

Lock the password to prevent password-based login as this account:

```bash
sudo passwd --lock deployer
```

Confirm the account was created:

```bash
id deployer
```

The output should show the `deployer` user with a UID, GID, and group membership.

&nbsp;

---

### Granting Passwordless sudo Privileges

Ansible frequently needs to run commands with elevated privileges on managed hosts — for example, to install packages or restart services. To do this without requiring a password prompt (which would break unattended automation), the `deployer` account must be granted passwordless `sudo` access.

The correct and safe way to do this on Ubuntu is to create a dedicated sudoers file for the account inside `/etc/sudoers.d/`. This directory is included by the main `sudoers` file, and placing configuration here keeps it separate from the system-managed content.

Create the file using `visudo` with a specific filename, which automatically validates the syntax before saving:

```bash
sudo visudo -f /etc/sudoers.d/deployer
```

Add the following single line to the file:

```
deployer ALL=(ALL) NOPASSWD:ALL
```

This line means: the `deployer` account, from any host (`ALL`), may run any command (`ALL`) as any user (`(ALL)`), without being prompted for a password (`NOPASSWD`).

Save and exit. Because `visudo` is used, the file is checked for syntax errors on exit. If a syntax error is detected, `visudo` will warn you and offer to re-open the file — always correct the error before exiting, as a malformed sudoers file can prevent all sudo access on the system.

Verify the file was written correctly:

```bash
sudo cat /etc/sudoers.d/deployer
```

Test that the account can run a sudo command without a password by switching to the `deployer` user and testing:

```bash
sudo -u deployer sudo whoami
```

The output should be `root`, confirming that passwordless sudo is working.

&nbsp;

---

### Setting Up the SSH Directory for deployer

The `deployer` account needs an `.ssh` directory to store its `authorized_keys` file. This file holds the public key(s) that are permitted to log in as `deployer`.

Create the directory with the correct ownership and permissions. SSH will refuse to use the `authorized_keys` file if the permissions are too permissive:

```bash
sudo mkdir -p /home/deployer/.ssh
```

```bash
sudo chmod 700 /home/deployer/.ssh
```

```bash
sudo touch /home/deployer/.ssh/authorized_keys
```

```bash
sudo chmod 600 /home/deployer/.ssh/authorized_keys
```

```bash
sudo chown -R deployer:deployer /home/deployer/.ssh
```

Confirm the permissions are correct:

```bash
ls -la /home/deployer/.ssh/
```

The `.ssh` directory should show permissions `drwx------` (700) and the `authorized_keys` file should show `-rw-------` (600), both owned by `deployer`.

&nbsp;

---

### Creating the Personal SSH Keypair

An SSH keypair consists of two files: a private key (kept secret on the machine you connect from) and a public key (placed on any server you want to connect to). The private key never leaves the machine it was created on.

The keypair for the `deployer` account is generated using a dedicated script. The link to that script is provided below.

> **[PLACEHOLDER — SSH Keypair Creation Script]**
> Replace this line with the link or path to the script that generates the SSH keypair for the `deployer` account.
> Example: `https://your-internal-wiki/scripts/create-deployer-keypair.sh`

If the script is not yet available, the keypair can be created manually. Switch to the `deployer` account and generate the key:

```bash
sudo -u deployer bash
```

```bash
ssh-keygen -t ed25519 -C "deployer@MGMT02-ddc1" -f /home/deployer/.ssh/id_ed25519
```

When prompted for a passphrase, press `Enter` twice to create a key with no passphrase. A passphrase-protected key would require a password prompt every time Ansible runs, which prevents unattended automation.

Exit the `deployer` shell session:

```bash
exit
```

Confirm the key files were created:

```bash
sudo ls -la /home/deployer/.ssh/
```

You should see two new files: `id_ed25519` (the private key) and `id_ed25519.pub` (the public key). The private key file must be readable only by its owner — permissions should be `-rw-------` (600).

&nbsp;

> **[Image Placeholder 3]** — Screenshot showing the output of `ls -la /home/deployer/.ssh/` with the keypair files present and correct permissions visible.

&nbsp;

---

### Pushing the Public Key to Managed Hosts

For Ansible to connect to a managed host using key-based authentication, the `deployer` account's public key must be added to the `authorized_keys` file on that host. This process is handled by a dedicated script.

> **[PLACEHOLDER — Public Key Push Script]**
> Replace this line with the link or path to the script that copies the `deployer` public key to managed hosts.
> Example: `https://your-internal-wiki/scripts/push-deployer-pubkey.sh`

If the script is not yet available, the public key can be pushed manually using `ssh-copy-id`. Run the following from the `MGMT02-ddc1` server, replacing `172.16.1.X` with the IP address of the managed host and `adminuser` with a user account that already has SSH access on that host:

```bash
sudo -u deployer ssh-copy-id -i /home/deployer/.ssh/id_ed25519.pub adminuser@172.16.1.X
```

This command will prompt for the `adminuser` password on the remote host once, then append the public key to the remote user's `authorized_keys` file. After this runs, the `deployer` account on `MGMT02-ddc1` can SSH to that host without a password.

Repeat this step for every managed host that Ansible will connect to.

&nbsp;

---

## Part 5 — Ansible Installation and Configuration

Ansible is an agentless automation tool. It connects to managed hosts over SSH and runs tasks defined in YAML files called playbooks. No software needs to be installed on the managed hosts — only Python (which is present on all modern Linux systems) is required there.

### Installing Ansible

Ansible is available from Ubuntu's default repositories. Install it as follows:

```bash
sudo apt update
sudo apt install ansible -y
```

Confirm the installation succeeded and check the version:

```bash
ansible --version
```

The output will show the installed version of Ansible along with the Python version and configuration file paths. Make note of the `config file` path shown — it indicates whether a system-level `ansible.cfg` is active.

&nbsp;

---

### Configuring the Ansible Inventory

The inventory file tells Ansible which hosts it should manage and how to group them. Ansible's default inventory location is `/etc/ansible/hosts`, but in this setup a project-specific inventory is used under the `deployer` account's home directory, which is cleaner and easier to manage.

Create the Ansible project directory:

```bash
sudo mkdir -p /home/deployer/ansible
sudo chown deployer:deployer /home/deployer/ansible
```

Switch to the `deployer` account to create the inventory file:

```bash
sudo -u deployer bash
```

```bash
cd /home/deployer/ansible
```

```bash
nano inventory.ini
```

Add the following content. This is a basic INI-format inventory that groups hosts into logical categories. Replace the IP addresses with the actual addresses of your managed hosts:

```ini
[all_hosts]
server01 ansible_host=172.16.1.30
server02 ansible_host=172.16.1.31
dhcp01   ansible_host=172.16.1.10
dhcp02   ansible_host=172.16.1.11

[dhcp_servers]
dhcp01   ansible_host=172.16.1.10
dhcp02   ansible_host=172.16.1.11

[application_servers]
server01 ansible_host=172.16.1.30
server02 ansible_host=172.16.1.31

[all_hosts:vars]
ansible_user=deployer
ansible_ssh_private_key_file=/home/deployer/.ssh/id_ed25519
ansible_python_interpreter=/usr/bin/python3
```

A brief explanation of the inventory structure:

- Each line inside a group block (`[group_name]`) defines one managed host. The short name on the left (e.g. `server01`) is how Ansible refers to the host in output and playbooks. `ansible_host` is the actual IP or DNS name used to connect.
- `[all_hosts:vars]` defines variables that apply to every host in the `all_hosts` group. These tell Ansible which user to connect as, which private key to use, and where Python is located on the managed hosts.
- Groups like `[dhcp_servers]` and `[application_servers]` allow playbooks to target specific subsets of your infrastructure.

Save and exit with `Ctrl + O`, then `Enter`, then `Ctrl + X`.

&nbsp;

---

### Configuring ansible.cfg

The `ansible.cfg` file controls Ansible's global behaviour — things like which inventory to use, where to find roles, and how SSH connections are managed. Create the configuration file in the same directory as the inventory:

```bash
nano /home/deployer/ansible/ansible.cfg
```

Add the following content:

```ini
[defaults]
inventory         = /home/deployer/ansible/inventory.ini
remote_user       = deployer
private_key_file  = /home/deployer/.ssh/id_ed25519
host_key_checking = false
retry_files_enabled = false
stdout_callback   = yaml

[privilege_escalation]
become        = true
become_method = sudo
become_user   = root
become_ask_pass = false
```

A brief explanation of the key settings:

- `inventory` tells Ansible where to find the host list by default, so you do not need to specify `-i inventory.ini` on every command.
- `host_key_checking = false` disables the SSH prompt that asks you to confirm a new host's fingerprint. In a managed, internal network this is acceptable, and it prevents Ansible from hanging on first connection to a new host.
- `become = true` and `become_method = sudo` tell Ansible to escalate privileges using `sudo` for every task by default. `become_ask_pass = false` confirms that no password prompt is needed — this is valid because the `deployer` account was granted passwordless sudo in Part 4.
- `stdout_callback = yaml` makes Ansible's output easier to read by using YAML formatting instead of the default one-line format.

Save and exit.

Exit the `deployer` shell:

```bash
exit
```

&nbsp;

> **[Image Placeholder 4]** — Screenshot showing the contents of `/home/deployer/ansible/ansible.cfg` and `inventory.ini` as they appear in the terminal after being created.

&nbsp;

---

## Part 6 — Testing and Validation

This section verifies that every component configured in this guide is working correctly. The tests are designed to be run in sequence. If a test fails, the troubleshooting notes at the end of this section explain the most common causes and how to fix them.

### Verifying Passwordless SSH from the deployer Account

The first test confirms that the `deployer` account can connect to a managed host without being prompted for a password or accepting a host key fingerprint.

Switch to the `deployer` account:

```bash
sudo -u deployer bash
```

Attempt an SSH connection to one of the managed hosts. Replace `172.16.1.30` with the IP of a host you pushed the public key to in Part 4:

```bash
ssh -i /home/deployer/.ssh/id_ed25519 deployer@172.16.1.30
```

If the connection opens a shell on the remote host without any prompts for a password, key-based SSH is working correctly. Type `exit` to return to the management server.

If you are prompted for a password, the public key was not correctly placed in the `authorized_keys` file on the remote host. Refer to the troubleshooting notes at the end of this section.

&nbsp;

---

### Running the Ansible Ping Module

The Ansible `ping` module is not a network ping — it connects to each host over SSH, verifies that Python is available, and returns a `pong` response. It is the standard first test after setting up a new Ansible environment.

Make sure you are still in the `deployer` account and in the Ansible project directory:

```bash
cd /home/deployer/ansible
```

Run the ping module against all hosts defined in the inventory:

```bash
ansible all -m ping
```

This command reads `ansible.cfg` automatically (because it is in the current directory), loads the inventory, connects to every host, and runs the ping module.

&nbsp;

---

### Expected Output

A fully successful run against two hosts produces output similar to the following:

```
server01 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
server02 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
dhcp01 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
dhcp02 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
```

Every host should show `SUCCESS` and `"ping": "pong"`. A `changed: false` result is expected — the ping module does not make any changes to the remote host.

To test connectivity to a specific group only, replace `all` with the group name:

```bash
ansible dhcp_servers -m ping
```

To test a single host by its inventory name:

```bash
ansible server01 -m ping
```

&nbsp;

> **[Image Placeholder 5]** — Screenshot showing the terminal output of `ansible all -m ping` with all hosts returning `SUCCESS` and `"ping": "pong"`.

&nbsp;

---

### Troubleshooting Common Failures

The notes below cover the most frequently encountered failures when setting up this environment for the first time. Each entry describes the symptom, explains the root cause, and gives the specific steps to resolve it.

---

#### Permission denied (publickey)

This error appears when SSH on the remote host cannot find or accept the `deployer` account's public key.

The most common causes are:

- The public key was never pushed to the remote host. Re-run the key push script or `ssh-copy-id` command from Part 4 for that host.
- The `authorized_keys` file on the remote host has incorrect permissions. SSH will silently ignore the file if it is world-readable. Log in to the remote host using another account and run:

```bash
chmod 700 /home/deployer/.ssh
chmod 600 /home/deployer/.ssh/authorized_keys
chown -R deployer:deployer /home/deployer/.ssh
```

- The private key file on `MGMT02-ddc1` has incorrect permissions. Check:

```bash
ls -la /home/deployer/.ssh/id_ed25519
```

The permissions must be `-rw-------` (600). If they are not, correct them:

```bash
sudo chmod 600 /home/deployer/.ssh/id_ed25519
```

&nbsp;

#### UNREACHABLE — Connection timed out or refused

This error means Ansible could not establish a TCP connection to the managed host.

Check whether the remote host is online and reachable from the management server:

```bash
ping -c 4 172.16.1.30
```

If the ping fails, the host is offline or there is a routing problem. If the ping succeeds but SSH is refused, the SSH service on the remote host may not be running:

```bash
ssh deployer@172.16.1.30
```

If you receive `Connection refused`, log into the remote host using console access and start the SSH service:

```bash
sudo systemctl start ssh
sudo systemctl enable ssh
```

Also verify that a firewall on the remote host is not blocking port 22:

```bash
sudo ufw status
```

If the firewall is active and port 22 is not listed as allowed, add it:

```bash
sudo ufw allow 22/tcp
```

&nbsp;

#### sudo: a password is required

This error appears in Ansible output when the `deployer` account's passwordless sudo configuration is missing or incorrect on a managed host.

Log into the affected managed host using another method and verify the sudoers file:

```bash
sudo cat /etc/sudoers.d/deployer
```

It should contain exactly:

```
deployer ALL=(ALL) NOPASSWD:ALL
```

If the file is missing or contains different content, recreate it using `visudo`:

```bash
sudo visudo -f /etc/sudoers.d/deployer
```

Also check the file permissions on the sudoers file itself. If the file is world-writable, `sudo` will refuse to use it as a security measure:

```bash
sudo ls -la /etc/sudoers.d/deployer
```

The permissions must be `-r--r-----` (440) or `-r--------` (400). If they are not, correct them:

```bash
sudo chmod 440 /etc/sudoers.d/deployer
```

&nbsp;

#### Host key verification failed

This error occurs when Ansible encounters a host whose SSH fingerprint does not match what is stored in the `known_hosts` file. This can happen after a host has been reinstalled and received a new SSH key.

Because `host_key_checking = false` is set in `ansible.cfg`, this error should not occur in this setup. If it does, verify that Ansible is reading the correct configuration file. Run the following and look at the `config file` line in the output:

```bash
ansible --version
```

If it is reading a different `ansible.cfg` (for example, `/etc/ansible/ansible.cfg` instead of `/home/deployer/ansible/ansible.cfg`), make sure the command is being run from the `/home/deployer/ansible` directory, or specify the config file explicitly:

```bash
ANSIBLE_CONFIG=/home/deployer/ansible/ansible.cfg ansible all -m ping
```

If you need to remove a stale host key for a specific IP address:

```bash
ssh-keygen -R 172.16.1.30
```

&nbsp;

#### Ansible reads the wrong inventory

If Ansible reports that no hosts match or targets zero hosts, it may be reading a different inventory file — typically the default `/etc/ansible/hosts`, which is empty.

Confirm which inventory is being used by running:

```bash
ansible all --list-hosts
```

If the output shows `0` hosts or hosts you did not add, Ansible is not reading the project inventory. Ensure you are running commands from within `/home/deployer/ansible/`, or pass the inventory explicitly:

```bash
ansible all -m ping -i /home/deployer/ansible/inventory.ini
```

---

*End of guide.*