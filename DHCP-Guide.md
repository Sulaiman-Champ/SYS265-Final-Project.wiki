<html>
<body>
<!--StartFragment--><html><head></head><body><h1>DHCP Server Setup Guide — Ubuntu Server (Core / Minimal Install)</h1>
<p>This guide walks through the complete process of installing, configuring, and verifying a DHCP server on Ubuntu Server using the <code>isc-dhcp-server</code> package. It is written for administrators who may be setting up a DHCP server for the first time, so every step is explained in full detail with the reasoning behind each action. A second server configured for redundancy is also covered, followed by a complete testing and verification section.</p>
<hr>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#environment-overview">Environment Overview</a></li>
<li><a href="https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#part-1--primary-dhcp-server-dhcp01-ddc1">Part 1 — Primary DHCP Server (dhcp01-ddc1)</a>
<ul>
<li><a href="https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#preparing-the-system">Preparing the System</a></li>
<li><a href="https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#configuring-a-static-ip-address">Configuring a Static IP Address</a></li>
<li><a href="https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#installing-the-dhcp-server-package">Installing the DHCP Server Package</a></li>
<li><a href="https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#editing-the-dhcp-configuration-file">Editing the DHCP Configuration File</a></li>
<li><a href="https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#binding-the-dhcp-service-to-a-network-interface">Binding the DHCP Service to a Network Interface</a></li>
<li><a href="https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#enabling-and-starting-the-dhcp-service">Enabling and Starting the DHCP Service</a></li>
<li><a href="https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#verifying-the-service-is-running">Verifying the Service is Running</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#part-2--secondary-dhcp-server-dhcp02-ddc1">Part 2 — Secondary DHCP Server (dhcp02-ddc1)</a>
<ul>
<li><a href="https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#steps-that-are-identical-to-the-primary-server">Steps That Are Identical to the Primary Server</a></li>
<li><a href="https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#steps-that-must-be-different-on-the-secondary-server">Steps That Must Be Different on the Secondary Server</a></li>
<li><a href="https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#configuring-failover-on-the-primary-server">Configuring Failover on the Primary Server</a></li>
<li><a href="https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#configuring-failover-on-the-secondary-server">Configuring Failover on the Secondary Server</a></li>
<li><a href="https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#restarting-both-servers-after-failover-configuration">Restarting Both Servers After Failover Configuration</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#part-3--testing-and-verification">Part 3 — Testing and Verification</a>
<ul>
<li><a href="https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#verifying-the-primary-server-is-serving-leases">Verifying the Primary Server is Serving Leases</a></li>
<li><a href="https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#verifying-the-correct-ip-range-is-being-assigned">Verifying the Correct IP Range is Being Assigned</a></li>
<li><a href="https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#testing-redundancy--simulating-primary-server-failure">Testing Redundancy — Simulating Primary Server Failure</a></li>
<li><a href="https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#confirming-a-client-receives-an-ip-when-the-primary-is-offline">Confirming a Client Receives an IP When the Primary is Offline</a></li>
</ul>
</li>
</ul>
<hr>
<h2>Environment Overview</h2>
<p>Before starting, it is important to have a clear picture of the network environment being configured. Both servers will serve the same subnet, and their roles are defined in advance.</p>

Detail | Primary Server | Secondary Server
-- | -- | --
Hostname | dhcp01-ddc1 | dhcp02-ddc1
Operating System | Ubuntu Server (minimal) | Ubuntu Server (minimal)
Static IP Address | 172.16.1.10 | 172.16.1.11
Subnet | 172.16.1.0/24 | 172.16.1.0/24
DHCP Scope (Range) | 172.16.1.100 – 172.16.1.150 | 172.16.1.100 – 172.16.1.150
Default Gateway | 172.16.1.1 | 172.16.1.1
DNS Server(s) | 8.8.8.8, 8.8.4.4 | 8.8.8.8, 8.8.4.4
Lease Time (Default) | 600 seconds | 600 seconds
Lease Time (Maximum) | 7200 seconds | 7200 seconds


<blockquote>
<p><strong>Note:</strong> The gateway <code>172.16.1.1</code> and DNS addresses above are examples. Substitute these with the correct values for your network. The addresses used for the DHCP scope (<code>172.16.1.100–150</code>) are the only addresses that will be automatically assigned to clients. The rest of the <code>172.16.1.0/24</code> range remains available for static assignments.</p>
</blockquote>
<hr>
<h2>Part 1 — Primary DHCP Server (dhcp01-ddc1)</h2>
<h3>Preparing the System</h3>
<p>Before installing any software, it is good practice to update the package lists and upgrade any outdated packages on the system. This ensures that when new packages are installed, they are compatible with the current state of the OS and its libraries.</p>
<p>Log into the server as a user with <code>sudo</code> privileges and run the following two commands. The first refreshes the list of available packages from Ubuntu's repositories. The second upgrades any packages that have newer versions available.</p>
<pre><code class="language-bash">sudo apt update
sudo apt upgrade -y
</code></pre>
<p>The <code>-y</code> flag automatically confirms any prompts that would otherwise ask for your approval. After the upgrade completes, it is recommended to reboot the server if a kernel update was applied. You can check whether a reboot is required by running:</p>
<pre><code class="language-bash">ls /var/run/reboot-required
</code></pre>
<p>If that file exists, reboot before continuing:</p>
<pre><code class="language-bash">sudo reboot
</code></pre>
<p>&nbsp;</p>
<hr>
<h3>Configuring a Static IP Address</h3>
<p>A DHCP server must have a static (fixed) IP address. If the DHCP server itself received its IP address from another DHCP server on the network, there is a risk that its IP address could change, which would cause clients to lose contact with it. This section explains how to configure a static IP using Ubuntu's <code>netplan</code> system, which is the default network configuration tool on Ubuntu Server 18.04 and later.</p>
<p>First, identify the name of the network interface that is connected to the <code>172.16.1.0/24</code> network. Run the following command to list all network interfaces and their current IP assignments:</p>
<pre><code class="language-bash">ip addr show
</code></pre>
<p>Look through the output for the interface that either currently holds an address in the <code>172.16.1.x</code> range, or the interface that has a link state of <code>UP</code> and is connected to your switch or router. Common interface names are <code>ens3</code>, <code>ens18</code>, <code>eth0</code>, or <code>enp0s3</code>. For the purposes of this guide, the interface name <code>ens18</code> will be used. Replace this name with the actual interface name shown on your system.</p>
<p>&nbsp;</p>
<p>Next, navigate to the directory where netplan configuration files are stored:</p>
<pre><code class="language-bash">ls /etc/netplan/
</code></pre>
<p>This will show one or more <code>.yaml</code> files. There is typically a file named something like <code>00-installer-config.yaml</code> or <code>01-netcfg.yaml</code>. Open the file that exists on your system using <code>nano</code>. Replace the filename below with the one shown in your system:</p>
<pre><code class="language-bash">sudo nano /etc/netplan/00-installer-config.yaml
</code></pre>
<p>Delete any existing content and replace it exactly with the configuration below. Be careful with the indentation — YAML is whitespace-sensitive and an incorrect indent will cause an error. Two spaces per indent level is the standard for netplan files.</p>
<pre><code class="language-yaml">network:
  version: 2
  ethernets:
    ens18:
      dhcp4: false
      addresses:
        - 172.16.1.10/24
      routes:
        - to: default
          via: 172.16.1.1
      nameservers:
        addresses:
          - 8.8.8.8
          - 8.8.4.4
</code></pre>
<p>A brief explanation of each field:</p>
<ul>
<li><code>dhcp4: false</code> tells the system not to request an IP address automatically. The address is being set manually below.</li>
<li><code>addresses</code> sets the static IP. The <code>/24</code> notation is the subnet mask, equivalent to <code>255.255.255.0</code>.</li>
<li><code>routes</code> defines the default gateway — the router that traffic uses to reach destinations outside the local network.</li>
<li><code>nameservers</code> sets the DNS resolvers the server itself will use for looking up domain names.</li>
</ul>
<p>Save the file by pressing <code>Ctrl + O</code>, then press <code>Enter</code> to confirm the filename, then press <code>Ctrl + X</code> to exit.</p>
<p>Apply the new network configuration with:</p>
<pre><code class="language-bash">sudo netplan apply
</code></pre>
<p>Verify the static IP has been applied correctly:</p>
<pre><code class="language-bash">ip addr show ens18
</code></pre>
<p>The output should show <code>172.16.1.10/24</code> assigned to the interface. You can also test connectivity with a quick ping:</p>
<pre><code class="language-bash">ping -c 4 172.16.1.1
</code></pre>
<p>&nbsp;</p>
<blockquote>
<p><strong>[Image Placeholder 1]</strong> — Screenshot showing the output of <code>ip addr show</code> after the static IP has been successfully applied, with <code>172.16.1.10/24</code> visible on <code>ens18</code>.</p>
</blockquote>
<p>&nbsp;</p>
<hr>
<h3>Installing the DHCP Server Package</h3>
<p>The DHCP server software used in this guide is <code>isc-dhcp-server</code>, which is maintained by the Internet Systems Consortium and is the most widely used open-source DHCP server for Linux. Install it with the following command:</p>
<pre><code class="language-bash">sudo apt install isc-dhcp-server -y
</code></pre>
<p>After installation completes, you may see a message indicating that the service failed to start. This is expected at this stage because the server has not been configured yet. The configuration is done in the next section, and the service will be started after that.</p>
<p>&nbsp;</p>
<hr>
<h3>Editing the DHCP Configuration File</h3>
<p>The main configuration file for <code>isc-dhcp-server</code> is located at <code>/etc/dhcp/dhcpd.conf</code>. This file controls everything about how the DHCP server behaves — what network it serves, what IP range it assigns, how long leases last, and what gateway and DNS values it hands out to clients.</p>
<p>Before editing the live configuration file, it is good practice to make a backup of the original file so you can restore it if something goes wrong:</p>
<pre><code class="language-bash">sudo cp /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.backup
</code></pre>
<p>Now open the configuration file in a text editor:</p>
<pre><code class="language-bash">sudo nano /etc/dhcp/dhcpd.conf
</code></pre>
<p>The file contains a large amount of commented-out example text. You can either clear the file entirely and replace it with the configuration below, or scroll through and find the relevant sections to edit. Clearing and replacing is easier and less error-prone for a fresh setup. Replace the entire contents with the following:</p>
<pre><code class="language-conf"># Global DHCP server settings
# These apply to all subnets unless overridden at the subnet level

default-lease-time 600;
max-lease-time 7200;

# This setting tells the DHCP server that it is the authoritative
# server for the network. This means it will respond to clients
# even if they request an address outside its known range.
authoritative;

# Log DHCP activity to the system log
log-facility local7;

# Subnet declaration for the 172.16.1.0/24 network
subnet 172.16.1.0 netmask 255.255.255.0 {

  # The range of IP addresses to assign to clients
  range 172.16.1.100 172.16.1.150;

  # The default gateway that clients should use
  option routers 172.16.1.1;

  # The subnet mask to send to clients
  option subnet-mask 255.255.255.0;

  # DNS servers for clients to use for name resolution
  option domain-name-servers 8.8.8.8, 8.8.4.4;

  # Optional: domain name to assign to clients
  option domain-name "ddc1.local";

}
</code></pre>
<p>&nbsp;</p>
<p>Here is a more detailed explanation of the key lines:</p>
<ul>
<li><code>default-lease-time 600</code> — When a client receives an IP address, it receives it for a "lease" period. After 600 seconds (10 minutes), the client will try to renew the lease. For production environments, a longer default such as <code>86400</code> (24 hours) is common.</li>
<li><code>max-lease-time 7200</code> — This is the maximum amount of time (in seconds) that any lease can be extended to, even if the client requests a longer one.</li>
<li><code>authoritative</code> — Declaring the server as authoritative means it will send DHCPNAK (negative acknowledgment) messages to clients that have stale or incorrect leases. Without this, those clients may become stuck. On any network where this is the only or primary DHCP server, this directive should always be present.</li>
<li><code>subnet 172.16.1.0 netmask 255.255.255.0</code> — This opens the subnet block and defines which network this configuration applies to.</li>
<li><code>range 172.16.1.100 172.16.1.150</code> — Only addresses within this range will be dynamically assigned. Addresses outside this range (such as <code>172.16.1.1</code> through <code>172.16.1.99</code>, and <code>172.16.1.151</code> through <code>172.16.1.254</code>) are left free for static assignments.</li>
<li><code>option routers</code> — This tells clients which IP address to use as their default gateway (the router they send traffic to when the destination is outside the local subnet).</li>
<li><code>option domain-name-servers</code> — These are the DNS server addresses clients will use to resolve hostnames to IP addresses.</li>
</ul>
<p>Save the file with <code>Ctrl + O</code>, then <code>Enter</code>, then <code>Ctrl + X</code>.</p>
<p>&nbsp;</p>
<blockquote>
<p><strong>[Image Placeholder 2]</strong> — Screenshot showing the completed <code>/etc/dhcp/dhcpd.conf</code> file as it appears in nano after being configured.</p>
</blockquote>
<p>&nbsp;</p>
<hr>
<h3>Binding the DHCP Service to a Network Interface</h3>
<p>By default, <code>isc-dhcp-server</code> needs to be told which network interface it should listen on. If this is not configured, the service will refuse to start. This is configured in a separate file from <code>dhcpd.conf</code>.</p>
<p>Open the interface configuration file:</p>
<pre><code class="language-bash">sudo nano /etc/default/isc-dhcp-server
</code></pre>
<p>Look for the line that reads:</p>
<pre><code>INTERFACESv4=""
</code></pre>
<p>Change it to specify the name of the network interface identified earlier. Using <code>ens18</code> as the example:</p>
<pre><code>INTERFACESv4="ens18"
</code></pre>
<p>If you are not using IPv6, ensure the IPv6 line remains empty or is left as-is:</p>
<pre><code>INTERFACESv6=""
</code></pre>
<p>Save and close the file with <code>Ctrl + O</code>, then <code>Enter</code>, then <code>Ctrl + X</code>.</p>
<p>&nbsp;</p>
<hr>
<h3>Enabling and Starting the DHCP Service</h3>
<p>Now that the configuration is complete, the DHCP service can be started. Two actions need to be taken here: enabling the service and starting it. Enabling a service means it will automatically start every time the server is rebooted. Starting the service means it begins running immediately without requiring a reboot.</p>
<p>Enable the service so it starts on boot:</p>
<pre><code class="language-bash">sudo systemctl enable isc-dhcp-server
</code></pre>
<p>Start the service immediately:</p>
<pre><code class="language-bash">sudo systemctl start isc-dhcp-server
</code></pre>
<p>If the service fails to start, it usually indicates a syntax error in the configuration file. The next section explains how to diagnose this.</p>
<p>&nbsp;</p>
<hr>
<h3>Verifying the Service is Running</h3>
<p>After starting the service, confirm that it is running correctly and that there are no errors. The most direct way to check the service status is:</p>
<pre><code class="language-bash">sudo systemctl status isc-dhcp-server
</code></pre>
<p>Look for the line that reads <code>Active: active (running)</code>. If it shows <code>failed</code> instead, there is a configuration error that must be resolved.</p>
<p>&nbsp;</p>
<blockquote>
<p><strong>[Image Placeholder 3]</strong> — Screenshot showing <code>systemctl status isc-dhcp-server</code> output with the service in <code>active (running)</code> state.</p>
</blockquote>
<p>&nbsp;</p>
<p>If the status shows a failure, view the detailed logs to find out exactly what went wrong:</p>
<pre><code class="language-bash">sudo journalctl -u isc-dhcp-server --no-pager | tail -30
</code></pre>
<p>Common errors at this stage are:</p>
<ul>
<li>A typo or missing semicolon in <code>dhcpd.conf</code> — the log will show the line number where the syntax error was found.</li>
<li>The interface name in <code>/etc/default/isc-dhcp-server</code> does not match the actual interface name on the system.</li>
<li>The subnet declared in <code>dhcpd.conf</code> does not match the IP address assigned to the interface.</li>
</ul>
<p>Once the service is running, you can also confirm that the DHCP server is actively listening on UDP port 67:</p>
<pre><code class="language-bash">sudo ss -ulnp | grep dhcp
</code></pre>
<p>UDP port 67 is the standard port for DHCP servers. If the command returns a line containing <code>0.0.0.0:67</code> or the server's IP address with port <code>67</code>, the service is ready to receive requests.</p>
<p>To view current DHCP leases (once clients have connected), the lease database is stored at:</p>
<pre><code class="language-bash">cat /var/lib/dhcp/dhcpd.leases
</code></pre>
<p>This file will be empty until at least one client has requested and received an IP address from this server.</p>
<p>&nbsp;</p>
<hr>
<h2>Part 2 — Secondary DHCP Server (dhcp02-ddc1)</h2>
<p>Having a second DHCP server provides redundancy. If the primary server goes offline, the secondary server takes over and continues to assign IP addresses to clients. Without a secondary server, any device that attempts to join or renew its lease on the network while the primary is offline will fail to receive an IP address and lose network access.</p>
<p>The ISC DHCP server supports a native failover protocol that allows two servers to share the lease database and coordinate which one is currently responsible for responding to requests.</p>
<hr>
<h3>Steps That Are Identical to the Primary Server</h3>
<p>The following steps must be carried out on <code>dhcp02-ddc1</code> in exactly the same way as on the primary server. There is no difference in procedure for these steps:</p>
<ul>
<li>Updating and upgrading the system packages (<code>apt update &amp;&amp; apt upgrade</code>)</li>
<li>Installing the <code>isc-dhcp-server</code> package</li>
<li>Binding the DHCP service to the correct interface in <code>/etc/default/isc-dhcp-server</code></li>
</ul>
<p>The subnet block inside <code>dhcpd.conf</code> also uses the same subnet, the same IP range, the same gateway, and the same DNS servers. The secondary server must be prepared to serve the exact same scope as the primary, because if the primary goes offline, the secondary takes over in its entirety.</p>
<hr>
<h3>Steps That Must Be Different on the Secondary Server</h3>
<p>There are two important differences for the secondary server:</p>
<p><strong>1. The static IP address must be different.</strong></p>
<p>The secondary server has its own identity on the network and must not share an IP address with the primary. Configure the static IP on <code>dhcp02-ddc1</code> as <code>172.16.1.11/24</code> in its netplan file. Follow the same steps from the <a href="https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#configuring-a-static-ip-address">Configuring a Static IP Address</a> section, substituting <code>172.16.1.11</code> wherever <code>172.16.1.10</code> appears.</p>
<p><strong>2. The <code>dhcpd.conf</code> file must include different failover settings.</strong></p>
<p>This is the most significant difference. The failover configuration tells each server its own role (primary or secondary), the IP address of its peer, and how to behave when the peer becomes unreachable. This is explained fully in the following sections.</p>
<hr>
<h3>Configuring Failover on the Primary Server</h3>
<p>The failover configuration is added inside <code>/etc/dhcp/dhcpd.conf</code> on the primary server. Open the file again on <code>dhcp01-ddc1</code>:</p>
<pre><code class="language-bash">sudo nano /etc/dhcp/dhcpd.conf
</code></pre>
<p>Replace the existing contents with the following complete configuration, which includes the failover peer block:</p>
<pre><code class="language-conf"># Global settings
default-lease-time 600;
max-lease-time 7200;
authoritative;
log-facility local7;

# Failover peer declaration (must appear before the subnet block)
failover peer "dhcp-failover" {
  primary;
  address 172.16.1.10;
  port 647;
  peer address 172.16.1.11;
  peer port 647;
  max-response-delay 30;
  max-unacked-updates 10;
  mclt 1800;
  split 128;
  load balance max seconds 3;
}

# Subnet declaration
subnet 172.16.1.0 netmask 255.255.255.0 {

  pool {
    failover peer "dhcp-failover";
    range 172.16.1.100 172.16.1.150;
  }

  option routers 172.16.1.1;
  option subnet-mask 255.255.255.0;
  option domain-name-servers 8.8.8.8, 8.8.4.4;
  option domain-name "ddc1.local";

}
</code></pre>
<p>&nbsp;</p>
<p>Here is what the failover-specific parameters mean:</p>
<ul>
<li><code>primary</code> — Declares that this server is the primary in the failover pair. The secondary server uses <code>secondary</code> instead.</li>
<li><code>address 172.16.1.10</code> — The IP address of this server (the primary).</li>
<li><code>port 647</code> — The TCP port this server listens on for communications from its failover peer. Port 647 is the IANA-assigned port for DHCP failover.</li>
<li><code>peer address 172.16.1.11</code> — The IP address of the secondary server.</li>
<li><code>peer port 647</code> — The port the secondary server is listening on.</li>
<li><code>max-response-delay 30</code> — If this server does not hear from its peer for 30 seconds, it assumes the peer is down.</li>
<li><code>max-unacked-updates 10</code> — How many lease updates can be sent to the peer without acknowledgment before the server considers the connection to have failed.</li>
<li><code>mclt 1800</code> — The Maximum Client Lead Time, in seconds. This is the maximum amount of time that one server can extend a lease beyond what the other server knows about. It is only set on the primary. A value of 1800 (30 minutes) is a common default.</li>
<li><code>split 128</code> — This controls load balancing. The value <code>128</code> means a 50/50 split — both servers share the responding responsibility equally during normal operation. Values range from 0 to 256.</li>
<li><code>load balance max seconds 3</code> — If the server that is supposed to respond (based on the split) does not do so within 3 seconds, the other server steps in and responds instead.</li>
</ul>
<p>Note that the <code>range</code> directive has moved inside a <code>pool</code> block. This is required when using failover — the <code>failover peer</code> directive must be inside a <code>pool</code> block, and the <code>range</code> must also be inside that same pool.</p>
<p>Save and close the file.</p>
<p>&nbsp;</p>
<hr>
<h3>Configuring Failover on the Secondary Server</h3>
<p>On <code>dhcp02-ddc1</code>, open the configuration file:</p>
<pre><code class="language-bash">sudo nano /etc/dhcp/dhcpd.conf
</code></pre>
<p>The secondary server's configuration is nearly identical to the primary, with two critical differences: the role keyword changes from <code>primary</code> to <code>secondary</code>, and the <code>address</code> and <code>peer address</code> values are swapped. The <code>mclt</code> and <code>split</code> directives are <strong>not included</strong> on the secondary — they are only valid on the primary and will cause an error if placed in the secondary's config.</p>
<pre><code class="language-conf"># Global settings
default-lease-time 600;
max-lease-time 7200;
authoritative;
log-facility local7;

# Failover peer declaration
failover peer "dhcp-failover" {
  secondary;
  address 172.16.1.11;
  port 647;
  peer address 172.16.1.10;
  peer port 647;
  max-response-delay 30;
  max-unacked-updates 10;
  load balance max seconds 3;
}

# Subnet declaration
subnet 172.16.1.0 netmask 255.255.255.0 {

  pool {
    failover peer "dhcp-failover";
    range 172.16.1.100 172.16.1.150;
  }

  option routers 172.16.1.1;
  option subnet-mask 255.255.255.0;
  option domain-name-servers 8.8.8.8, 8.8.4.4;
  option domain-name "ddc1.local";

}
</code></pre>
<p>The reason <code>mclt</code> is only on the primary is that it is a negotiated value agreed upon during the initial failover handshake. The primary proposes it; the secondary accepts it. If both servers declare it, the startup will fail. Similarly, <code>split</code> is a primary-only directive because the primary is the one responsible for deciding which server responds to which client based on the MAC address hash.</p>
<p>Save and close the file.</p>
<p>&nbsp;</p>
<hr>
<h3>Restarting Both Servers After Failover Configuration</h3>
<p>Once both configuration files are saved, restart the DHCP service on both servers. It is important to restart the primary first so it enters the <code>partner-down</code> or <code>normal</code> state before the secondary tries to connect to it.</p>
<p>On <code>dhcp01-ddc1</code> (primary):</p>
<pre><code class="language-bash">sudo systemctl restart isc-dhcp-server
sudo systemctl status isc-dhcp-server
</code></pre>
<p>Then on <code>dhcp02-ddc1</code> (secondary):</p>
<pre><code class="language-bash">sudo systemctl restart isc-dhcp-server
sudo systemctl status isc-dhcp-server
</code></pre>
<p>Both services should show <code>active (running)</code>. After a few seconds, the two servers will establish a TCP connection on port 647 and begin synchronising their lease databases. You can confirm the failover connection is active by examining the logs on either server:</p>
<pre><code class="language-bash">sudo journalctl -u isc-dhcp-server --no-pager | grep -i failover
</code></pre>
<p>Look for messages indicating the failover state has changed to <code>normal</code>. A message like <code>failover peer dhcp-failover: I move from startup to normal</code> confirms the two servers are communicating and the failover pair is healthy.</p>
<p>&nbsp;</p>
<blockquote>
<p><strong>[Image Placeholder 4]</strong> — Screenshot showing the failover log output on the secondary server, with the state transitioning to <code>normal</code>.</p>
</blockquote>
<p>&nbsp;</p>
<hr>
<h2>Part 3 — Testing and Verification</h2>
<p>This section covers how to confirm that the DHCP server is working correctly, that the right IP addresses are being assigned, and that the secondary server takes over when the primary is offline.</p>
<hr>
<h3>Verifying the Primary Server is Serving Leases</h3>
<p>The most direct way to confirm the DHCP server is working is to connect a client to the network and observe whether it receives an IP address in the expected range (<code>172.16.1.100–150</code>).</p>
<p>On a Linux client connected to the <code>172.16.1.0/24</code> network, you can manually request a DHCP lease. First, identify the client's network interface name using <code>ip addr show</code>, then run:</p>
<pre><code class="language-bash">sudo dhclient -v ens18
</code></pre>
<p>The <code>-v</code> flag enables verbose output, which shows the full DHCP conversation: the DISCOVER, OFFER, REQUEST, and ACK messages. A successful exchange looks similar to this:</p>
<pre><code>DHCPDISCOVER on ens18 to 255.255.255.255 port 67
DHCPOFFER of 172.16.1.103 from 172.16.1.10
DHCPREQUEST for 172.16.1.103 on ens18 to 255.255.255.255 port 67
DHCPACK of 172.16.1.103 from 172.16.1.10
</code></pre>
<p>The <code>DHCPACK</code> line confirms the server at <code>172.16.1.10</code> has assigned the IP <code>172.16.1.103</code> to the client. If you see <code>DHCPACK of ... from 172.16.1.11</code>, it means the secondary server responded instead, which is also valid during normal load-balanced operation.</p>
<p>Back on the DHCP server (<code>dhcp01-ddc1</code>), confirm the lease was recorded:</p>
<pre><code class="language-bash">cat /var/lib/dhcp/dhcpd.leases
</code></pre>
<p>You should see a new lease block containing the client's MAC address, the assigned IP, and the start and end times of the lease.</p>
<p>&nbsp;</p>
<hr>
<h3>Verifying the Correct IP Range is Being Assigned</h3>
<p>To confirm that addresses are being assigned only within the configured range (<code>172.16.1.100–172.16.1.150</code>), examine the lease file and look at the <code>binding state active</code> entries:</p>
<pre><code class="language-bash">grep "lease" /var/lib/dhcp/dhcpd.leases
</code></pre>
<p>Every IP address shown in the output should fall within the range <code>172.16.1.100</code> to <code>172.16.1.150</code>. If an address outside this range appears, it may indicate a misconfiguration in the <code>dhcpd.conf</code> file, and the range line should be reviewed.</p>
<p>You can also use <code>awk</code> to extract and display just the IP addresses that currently have active leases:</p>
<pre><code class="language-bash">awk '/^lease/ {ip=$2} /binding state active/ {print ip}' /var/lib/dhcp/dhcpd.leases
</code></pre>
<p>All returned IPs should be within <code>172.16.1.100–172.16.1.150</code>.</p>
<p>&nbsp;</p>
<hr>
<h3>Testing Redundancy — Simulating Primary Server Failure</h3>
<p>To test whether the secondary server takes over when the primary goes offline, the simplest method is to stop the DHCP service on the primary server while a client attempts to obtain or renew a lease.</p>
<p>On <code>dhcp01-ddc1</code>, stop the DHCP service:</p>
<pre><code class="language-bash">sudo systemctl stop isc-dhcp-server
</code></pre>
<p>Verify it is no longer running:</p>
<pre><code class="language-bash">sudo systemctl status isc-dhcp-server
</code></pre>
<p>The output should show <code>Active: inactive (dead)</code>.</p>
<p>Now, on the secondary server (<code>dhcp02-ddc1</code>), check the logs to observe the failover state transition. After the <code>max-response-delay</code> threshold (30 seconds) has passed without hearing from the primary, the secondary server detects that the primary is gone and transitions to <code>partner-down</code> state, which allows it to serve the entire pool on its own:</p>
<pre><code class="language-bash">sudo journalctl -u isc-dhcp-server -f
</code></pre>
<p>Look for a log entry similar to:</p>
<pre><code>failover peer dhcp-failover: I move from normal to partner-down
</code></pre>
<p>This confirms the secondary has detected the failure and is now operating independently.</p>
<p>&nbsp;</p>
<blockquote>
<p><strong>[Image Placeholder 5]</strong> — Screenshot of the secondary server's journal showing the failover state change from <code>normal</code> to <code>partner-down</code> after the primary is stopped.</p>
</blockquote>
<p>&nbsp;</p>
<hr>
<h3>Confirming a Client Receives an IP When the Primary is Offline</h3>
<p>With the primary DHCP service stopped, attempt to obtain a new lease on a client. Release any existing lease first:</p>
<pre><code class="language-bash">sudo dhclient -r ens18
</code></pre>
<p>Then request a new lease:</p>
<pre><code class="language-bash">sudo dhclient -v ens18
</code></pre>
<p>In the verbose output, observe the <code>from</code> address in the <code>DHCPACK</code> line. It should now show <code>172.16.1.11</code> — the secondary server's IP — instead of <code>172.16.1.10</code>. This confirms that the secondary server is successfully responding to DHCP requests in the absence of the primary.</p>
<pre><code>DHCPACK of 172.16.1.108 from 172.16.1.11
</code></pre>
<p>The assigned IP address should still fall within the <code>172.16.1.100–172.16.1.150</code> range, and the lease should appear in the secondary server's lease file at <code>/var/lib/dhcp/dhcpd.leases</code>.</p>
<p>Once testing is complete, bring the primary server back online:</p>
<pre><code class="language-bash">sudo systemctl start isc-dhcp-server
</code></pre>
<p>The two servers will re-establish their failover connection and re-synchronise the lease database. The failover state on both servers will transition back to <code>normal</code> automatically within a few seconds. Monitor the primary server's logs to confirm:</p>
<pre><code class="language-bash">sudo journalctl -u isc-dhcp-server --no-pager | grep -i failover | tail -10
</code></pre>
<p>You should see the state transition from <code>recover</code> to <code>normal</code>, indicating the failover pair is healthy and both servers are working together again.</p>
<hr>
<p><em>End of guide.</em></p></body></html><!--EndFragment-->
</body>
</html># DHCP Server Setup Guide — Ubuntu Server (Core / Minimal Install)

This guide walks through the complete process of installing, configuring, and verifying a DHCP server on Ubuntu Server using the `isc-dhcp-server` package. It is written for administrators who may be setting up a DHCP server for the first time, so every step is explained in full detail with the reasoning behind each action. A second server configured for redundancy is also covered, followed by a complete testing and verification section.

---

## Table of Contents

- [[Environment Overview](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#environment-overview)](#environment-overview)
- [[Part 1 — Primary DHCP Server (dhcp01-ddc1)](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#part-1--primary-dhcp-server-dhcp01-ddc1)](#part-1--primary-dhcp-server-dhcp01-ddc1)
  - [[Preparing the System](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#preparing-the-system)](#preparing-the-system)
  - [[Configuring a Static IP Address](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#configuring-a-static-ip-address)](#configuring-a-static-ip-address)
  - [[Installing the DHCP Server Package](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#installing-the-dhcp-server-package)](#installing-the-dhcp-server-package)
  - [[Editing the DHCP Configuration File](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#editing-the-dhcp-configuration-file)](#editing-the-dhcp-configuration-file)
  - [[Binding the DHCP Service to a Network Interface](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#binding-the-dhcp-service-to-a-network-interface)](#binding-the-dhcp-service-to-a-network-interface)
  - [[Enabling and Starting the DHCP Service](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#enabling-and-starting-the-dhcp-service)](#enabling-and-starting-the-dhcp-service)
  - [[Verifying the Service is Running](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#verifying-the-service-is-running)](#verifying-the-service-is-running)
- [[Part 2 — Secondary DHCP Server (dhcp02-ddc1)](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#part-2--secondary-dhcp-server-dhcp02-ddc1)](#part-2--secondary-dhcp-server-dhcp02-ddc1)
  - [[Steps That Are Identical to the Primary Server](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#steps-that-are-identical-to-the-primary-server)](#steps-that-are-identical-to-the-primary-server)
  - [[Steps That Must Be Different on the Secondary Server](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#steps-that-must-be-different-on-the-secondary-server)](#steps-that-must-be-different-on-the-secondary-server)
  - [[Configuring Failover on the Primary Server](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#configuring-failover-on-the-primary-server)](#configuring-failover-on-the-primary-server)
  - [[Configuring Failover on the Secondary Server](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#configuring-failover-on-the-secondary-server)](#configuring-failover-on-the-secondary-server)
  - [[Restarting Both Servers After Failover Configuration](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#restarting-both-servers-after-failover-configuration)](#restarting-both-servers-after-failover-configuration)
- [[Part 3 — Testing and Verification](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#part-3--testing-and-verification)](#part-3--testing-and-verification)
  - [[Verifying the Primary Server is Serving Leases](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#verifying-the-primary-server-is-serving-leases)](#verifying-the-primary-server-is-serving-leases)
  - [[Verifying the Correct IP Range is Being Assigned](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#verifying-the-correct-ip-range-is-being-assigned)](#verifying-the-correct-ip-range-is-being-assigned)
  - [[Testing Redundancy — Simulating Primary Server Failure](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#testing-redundancy--simulating-primary-server-failure)](#testing-redundancy--simulating-primary-server-failure)
  - [[Confirming a Client Receives an IP When the Primary is Offline](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#confirming-a-client-receives-an-ip-when-the-primary-is-offline)](#confirming-a-client-receives-an-ip-when-the-primary-is-offline)

---

## Environment Overview

Before starting, it is important to have a clear picture of the network environment being configured. Both servers will serve the same subnet, and their roles are defined in advance.

| Detail | Primary Server | Secondary Server |
|---|---|---|
| Hostname | `dhcp01-ddc1` | `dhcp02-ddc1` |
| Operating System | Ubuntu Server (minimal) | Ubuntu Server (minimal) |
| Static IP Address | `172.16.1.10` | `172.16.1.11` |
| Subnet | `172.16.1.0/24` | `172.16.1.0/24` |
| DHCP Scope (Range) | `172.16.1.100 – 172.16.1.150` | `172.16.1.100 – 172.16.1.150` |
| Default Gateway | `172.16.1.1` | `172.16.1.1` |
| DNS Server(s) | `8.8.8.8, 8.8.4.4` | `8.8.8.8, 8.8.4.4` |
| Lease Time (Default) | 600 seconds | 600 seconds |
| Lease Time (Maximum) | 7200 seconds | 7200 seconds |

> **Note:** The gateway `172.16.1.1` and DNS addresses above are examples. Substitute these with the correct values for your network. The addresses used for the DHCP scope (`172.16.1.100–150`) are the only addresses that will be automatically assigned to clients. The rest of the `172.16.1.0/24` range remains available for static assignments.

---

## Part 1 — Primary DHCP Server (dhcp01-ddc1)

### Preparing the System

Before installing any software, it is good practice to update the package lists and upgrade any outdated packages on the system. This ensures that when new packages are installed, they are compatible with the current state of the OS and its libraries.

Log into the server as a user with `sudo` privileges and run the following two commands. The first refreshes the list of available packages from Ubuntu's repositories. The second upgrades any packages that have newer versions available.

```bash
sudo apt update
sudo apt upgrade -y
```

The `-y` flag automatically confirms any prompts that would otherwise ask for your approval. After the upgrade completes, it is recommended to reboot the server if a kernel update was applied. You can check whether a reboot is required by running:

```bash
ls /var/run/reboot-required
```

If that file exists, reboot before continuing:

```bash
sudo reboot
```

&nbsp;

---

### Configuring a Static IP Address

A DHCP server must have a static (fixed) IP address. If the DHCP server itself received its IP address from another DHCP server on the network, there is a risk that its IP address could change, which would cause clients to lose contact with it. This section explains how to configure a static IP using Ubuntu's `netplan` system, which is the default network configuration tool on Ubuntu Server 18.04 and later.

First, identify the name of the network interface that is connected to the `172.16.1.0/24` network. Run the following command to list all network interfaces and their current IP assignments:

```bash
ip addr show
```

Look through the output for the interface that either currently holds an address in the `172.16.1.x` range, or the interface that has a link state of `UP` and is connected to your switch or router. Common interface names are `ens3`, `ens18`, `eth0`, or `enp0s3`. For the purposes of this guide, the interface name `ens18` will be used. Replace this name with the actual interface name shown on your system.

&nbsp;

Next, navigate to the directory where netplan configuration files are stored:

```bash
ls /etc/netplan/
```

This will show one or more `.yaml` files. There is typically a file named something like `00-installer-config.yaml` or `01-netcfg.yaml`. Open the file that exists on your system using `nano`. Replace the filename below with the one shown in your system:

```bash
sudo nano /etc/netplan/00-installer-config.yaml
```

Delete any existing content and replace it exactly with the configuration below. Be careful with the indentation — YAML is whitespace-sensitive and an incorrect indent will cause an error. Two spaces per indent level is the standard for netplan files.

```yaml
network:
  version: 2
  ethernets:
    ens18:
      dhcp4: false
      addresses:
        - 172.16.1.10/24
      routes:
        - to: default
          via: 172.16.1.1
      nameservers:
        addresses:
          - 8.8.8.8
          - 8.8.4.4
```

A brief explanation of each field:

- `dhcp4: false` tells the system not to request an IP address automatically. The address is being set manually below.
- `addresses` sets the static IP. The `/24` notation is the subnet mask, equivalent to `255.255.255.0`.
- `routes` defines the default gateway — the router that traffic uses to reach destinations outside the local network.
- `nameservers` sets the DNS resolvers the server itself will use for looking up domain names.

Save the file by pressing `Ctrl + O`, then press `Enter` to confirm the filename, then press `Ctrl + X` to exit.

Apply the new network configuration with:

```bash
sudo netplan apply
```

Verify the static IP has been applied correctly:

```bash
ip addr show ens18
```

The output should show `172.16.1.10/24` assigned to the interface. You can also test connectivity with a quick ping:

```bash
ping -c 4 172.16.1.1
```

&nbsp;

> **[Image Placeholder 1]** — Screenshot showing the output of `ip addr show` after the static IP has been successfully applied, with `172.16.1.10/24` visible on `ens18`.

&nbsp;

---

### Installing the DHCP Server Package

The DHCP server software used in this guide is `isc-dhcp-server`, which is maintained by the Internet Systems Consortium and is the most widely used open-source DHCP server for Linux. Install it with the following command:

```bash
sudo apt install isc-dhcp-server -y
```

After installation completes, you may see a message indicating that the service failed to start. This is expected at this stage because the server has not been configured yet. The configuration is done in the next section, and the service will be started after that.

&nbsp;

---

### Editing the DHCP Configuration File

The main configuration file for `isc-dhcp-server` is located at `/etc/dhcp/dhcpd.conf`. This file controls everything about how the DHCP server behaves — what network it serves, what IP range it assigns, how long leases last, and what gateway and DNS values it hands out to clients.

Before editing the live configuration file, it is good practice to make a backup of the original file so you can restore it if something goes wrong:

```bash
sudo cp /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.backup
```

Now open the configuration file in a text editor:

```bash
sudo nano /etc/dhcp/dhcpd.conf
```

The file contains a large amount of commented-out example text. You can either clear the file entirely and replace it with the configuration below, or scroll through and find the relevant sections to edit. Clearing and replacing is easier and less error-prone for a fresh setup. Replace the entire contents with the following:

```conf
# Global DHCP server settings
# These apply to all subnets unless overridden at the subnet level

default-lease-time 600;
max-lease-time 7200;

# This setting tells the DHCP server that it is the authoritative
# server for the network. This means it will respond to clients
# even if they request an address outside its known range.
authoritative;

# Log DHCP activity to the system log
log-facility local7;

# Subnet declaration for the 172.16.1.0/24 network
subnet 172.16.1.0 netmask 255.255.255.0 {

  # The range of IP addresses to assign to clients
  range 172.16.1.100 172.16.1.150;

  # The default gateway that clients should use
  option routers 172.16.1.1;

  # The subnet mask to send to clients
  option subnet-mask 255.255.255.0;

  # DNS servers for clients to use for name resolution
  option domain-name-servers 8.8.8.8, 8.8.4.4;

  # Optional: domain name to assign to clients
  option domain-name "ddc1.local";

}
```

&nbsp;

Here is a more detailed explanation of the key lines:

- `default-lease-time 600` — When a client receives an IP address, it receives it for a "lease" period. After 600 seconds (10 minutes), the client will try to renew the lease. For production environments, a longer default such as `86400` (24 hours) is common.
- `max-lease-time 7200` — This is the maximum amount of time (in seconds) that any lease can be extended to, even if the client requests a longer one.
- `authoritative` — Declaring the server as authoritative means it will send DHCPNAK (negative acknowledgment) messages to clients that have stale or incorrect leases. Without this, those clients may become stuck. On any network where this is the only or primary DHCP server, this directive should always be present.
- `subnet 172.16.1.0 netmask 255.255.255.0` — This opens the subnet block and defines which network this configuration applies to.
- `range 172.16.1.100 172.16.1.150` — Only addresses within this range will be dynamically assigned. Addresses outside this range (such as `172.16.1.1` through `172.16.1.99`, and `172.16.1.151` through `172.16.1.254`) are left free for static assignments.
- `option routers` — This tells clients which IP address to use as their default gateway (the router they send traffic to when the destination is outside the local subnet).
- `option domain-name-servers` — These are the DNS server addresses clients will use to resolve hostnames to IP addresses.

Save the file with `Ctrl + O`, then `Enter`, then `Ctrl + X`.

&nbsp;

> **[Image Placeholder 2]** — Screenshot showing the completed `/etc/dhcp/dhcpd.conf` file as it appears in nano after being configured.

&nbsp;

---

### Binding the DHCP Service to a Network Interface

By default, `isc-dhcp-server` needs to be told which network interface it should listen on. If this is not configured, the service will refuse to start. This is configured in a separate file from `dhcpd.conf`.

Open the interface configuration file:

```bash
sudo nano /etc/default/isc-dhcp-server
```

Look for the line that reads:

```
INTERFACESv4=""
```

Change it to specify the name of the network interface identified earlier. Using `ens18` as the example:

```
INTERFACESv4="ens18"
```

If you are not using IPv6, ensure the IPv6 line remains empty or is left as-is:

```
INTERFACESv6=""
```

Save and close the file with `Ctrl + O`, then `Enter`, then `Ctrl + X`.

&nbsp;

---

### Enabling and Starting the DHCP Service

Now that the configuration is complete, the DHCP service can be started. Two actions need to be taken here: enabling the service and starting it. Enabling a service means it will automatically start every time the server is rebooted. Starting the service means it begins running immediately without requiring a reboot.

Enable the service so it starts on boot:

```bash
sudo systemctl enable isc-dhcp-server
```

Start the service immediately:

```bash
sudo systemctl start isc-dhcp-server
```

If the service fails to start, it usually indicates a syntax error in the configuration file. The next section explains how to diagnose this.

&nbsp;

---

### Verifying the Service is Running

After starting the service, confirm that it is running correctly and that there are no errors. The most direct way to check the service status is:

```bash
sudo systemctl status isc-dhcp-server
```

Look for the line that reads `Active: active (running)`. If it shows `failed` instead, there is a configuration error that must be resolved.

&nbsp;

> **[Image Placeholder 3]** — Screenshot showing `systemctl status isc-dhcp-server` output with the service in `active (running)` state.

&nbsp;

If the status shows a failure, view the detailed logs to find out exactly what went wrong:

```bash
sudo journalctl -u isc-dhcp-server --no-pager | tail -30
```

Common errors at this stage are:

- A typo or missing semicolon in `dhcpd.conf` — the log will show the line number where the syntax error was found.
- The interface name in `/etc/default/isc-dhcp-server` does not match the actual interface name on the system.
- The subnet declared in `dhcpd.conf` does not match the IP address assigned to the interface.

Once the service is running, you can also confirm that the DHCP server is actively listening on UDP port 67:

```bash
sudo ss -ulnp | grep dhcp
```

UDP port 67 is the standard port for DHCP servers. If the command returns a line containing `0.0.0.0:67` or the server's IP address with port `67`, the service is ready to receive requests.

To view current DHCP leases (once clients have connected), the lease database is stored at:

```bash
cat /var/lib/dhcp/dhcpd.leases
```

This file will be empty until at least one client has requested and received an IP address from this server.

&nbsp;

---

## Part 2 — Secondary DHCP Server (dhcp02-ddc1)

Having a second DHCP server provides redundancy. If the primary server goes offline, the secondary server takes over and continues to assign IP addresses to clients. Without a secondary server, any device that attempts to join or renew its lease on the network while the primary is offline will fail to receive an IP address and lose network access.

The ISC DHCP server supports a native failover protocol that allows two servers to share the lease database and coordinate which one is currently responsible for responding to requests.

---

### Steps That Are Identical to the Primary Server

The following steps must be carried out on `dhcp02-ddc1` in exactly the same way as on the primary server. There is no difference in procedure for these steps:

- Updating and upgrading the system packages (`apt update && apt upgrade`)
- Installing the `isc-dhcp-server` package
- Binding the DHCP service to the correct interface in `/etc/default/isc-dhcp-server`

The subnet block inside `dhcpd.conf` also uses the same subnet, the same IP range, the same gateway, and the same DNS servers. The secondary server must be prepared to serve the exact same scope as the primary, because if the primary goes offline, the secondary takes over in its entirety.

---

### Steps That Must Be Different on the Secondary Server

There are two important differences for the secondary server:

**1. The static IP address must be different.**

The secondary server has its own identity on the network and must not share an IP address with the primary. Configure the static IP on `dhcp02-ddc1` as `172.16.1.11/24` in its netplan file. Follow the same steps from the [[Configuring a Static IP Address](https://claude.ai/chat/55e4ada9-1436-4da6-b4ed-32cc29166640#configuring-a-static-ip-address)](#configuring-a-static-ip-address) section, substituting `172.16.1.11` wherever `172.16.1.10` appears.

**2. The `dhcpd.conf` file must include different failover settings.**

This is the most significant difference. The failover configuration tells each server its own role (primary or secondary), the IP address of its peer, and how to behave when the peer becomes unreachable. This is explained fully in the following sections.

---

### Configuring Failover on the Primary Server

The failover configuration is added inside `/etc/dhcp/dhcpd.conf` on the primary server. Open the file again on `dhcp01-ddc1`:

```bash
sudo nano /etc/dhcp/dhcpd.conf
```

Replace the existing contents with the following complete configuration, which includes the failover peer block:

```conf
# Global settings
default-lease-time 600;
max-lease-time 7200;
authoritative;
log-facility local7;

# Failover peer declaration (must appear before the subnet block)
failover peer "dhcp-failover" {
  primary;
  address 172.16.1.10;
  port 647;
  peer address 172.16.1.11;
  peer port 647;
  max-response-delay 30;
  max-unacked-updates 10;
  mclt 1800;
  split 128;
  load balance max seconds 3;
}

# Subnet declaration
subnet 172.16.1.0 netmask 255.255.255.0 {

  pool {
    failover peer "dhcp-failover";
    range 172.16.1.100 172.16.1.150;
  }

  option routers 172.16.1.1;
  option subnet-mask 255.255.255.0;
  option domain-name-servers 8.8.8.8, 8.8.4.4;
  option domain-name "ddc1.local";

}
```

&nbsp;

Here is what the failover-specific parameters mean:

- `primary` — Declares that this server is the primary in the failover pair. The secondary server uses `secondary` instead.
- `address 172.16.1.10` — The IP address of this server (the primary).
- `port 647` — The TCP port this server listens on for communications from its failover peer. Port 647 is the IANA-assigned port for DHCP failover.
- `peer address 172.16.1.11` — The IP address of the secondary server.
- `peer port 647` — The port the secondary server is listening on.
- `max-response-delay 30` — If this server does not hear from its peer for 30 seconds, it assumes the peer is down.
- `max-unacked-updates 10` — How many lease updates can be sent to the peer without acknowledgment before the server considers the connection to have failed.
- `mclt 1800` — The Maximum Client Lead Time, in seconds. This is the maximum amount of time that one server can extend a lease beyond what the other server knows about. It is only set on the primary. A value of 1800 (30 minutes) is a common default.
- `split 128` — This controls load balancing. The value `128` means a 50/50 split — both servers share the responding responsibility equally during normal operation. Values range from 0 to 256.
- `load balance max seconds 3` — If the server that is supposed to respond (based on the split) does not do so within 3 seconds, the other server steps in and responds instead.

Note that the `range` directive has moved inside a `pool` block. This is required when using failover — the `failover peer` directive must be inside a `pool` block, and the `range` must also be inside that same pool.

Save and close the file.

&nbsp;

---

### Configuring Failover on the Secondary Server

On `dhcp02-ddc1`, open the configuration file:

```bash
sudo nano /etc/dhcp/dhcpd.conf
```

The secondary server's configuration is nearly identical to the primary, with two critical differences: the role keyword changes from `primary` to `secondary`, and the `address` and `peer address` values are swapped. The `mclt` and `split` directives are **not included** on the secondary — they are only valid on the primary and will cause an error if placed in the secondary's config.

```conf
# Global settings
default-lease-time 600;
max-lease-time 7200;
authoritative;
log-facility local7;

# Failover peer declaration
failover peer "dhcp-failover" {
  secondary;
  address 172.16.1.11;
  port 647;
  peer address 172.16.1.10;
  peer port 647;
  max-response-delay 30;
  max-unacked-updates 10;
  load balance max seconds 3;
}

# Subnet declaration
subnet 172.16.1.0 netmask 255.255.255.0 {

  pool {
    failover peer "dhcp-failover";
    range 172.16.1.100 172.16.1.150;
  }

  option routers 172.16.1.1;
  option subnet-mask 255.255.255.0;
  option domain-name-servers 8.8.8.8, 8.8.4.4;
  option domain-name "ddc1.local";

}
```

The reason `mclt` is only on the primary is that it is a negotiated value agreed upon during the initial failover handshake. The primary proposes it; the secondary accepts it. If both servers declare it, the startup will fail. Similarly, `split` is a primary-only directive because the primary is the one responsible for deciding which server responds to which client based on the MAC address hash.

Save and close the file.

&nbsp;

---

### Restarting Both Servers After Failover Configuration

Once both configuration files are saved, restart the DHCP service on both servers. It is important to restart the primary first so it enters the `partner-down` or `normal` state before the secondary tries to connect to it.

On `dhcp01-ddc1` (primary):

```bash
sudo systemctl restart isc-dhcp-server
sudo systemctl status isc-dhcp-server
```

Then on `dhcp02-ddc1` (secondary):

```bash
sudo systemctl restart isc-dhcp-server
sudo systemctl status isc-dhcp-server
```

Both services should show `active (running)`. After a few seconds, the two servers will establish a TCP connection on port 647 and begin synchronising their lease databases. You can confirm the failover connection is active by examining the logs on either server:

```bash
sudo journalctl -u isc-dhcp-server --no-pager | grep -i failover
```

Look for messages indicating the failover state has changed to `normal`. A message like `failover peer dhcp-failover: I move from startup to normal` confirms the two servers are communicating and the failover pair is healthy.

&nbsp;

> **[Image Placeholder 4]** — Screenshot showing the failover log output on the secondary server, with the state transitioning to `normal`.

&nbsp;

---

## Part 3 — Testing and Verification

This section covers how to confirm that the DHCP server is working correctly, that the right IP addresses are being assigned, and that the secondary server takes over when the primary is offline.

---

### Verifying the Primary Server is Serving Leases

The most direct way to confirm the DHCP server is working is to connect a client to the network and observe whether it receives an IP address in the expected range (`172.16.1.100–150`).

On a Linux client connected to the `172.16.1.0/24` network, you can manually request a DHCP lease. First, identify the client's network interface name using `ip addr show`, then run:

```bash
sudo dhclient -v ens18
```

The `-v` flag enables verbose output, which shows the full DHCP conversation: the DISCOVER, OFFER, REQUEST, and ACK messages. A successful exchange looks similar to this:

```
DHCPDISCOVER on ens18 to 255.255.255.255 port 67
DHCPOFFER of 172.16.1.103 from 172.16.1.10
DHCPREQUEST for 172.16.1.103 on ens18 to 255.255.255.255 port 67
DHCPACK of 172.16.1.103 from 172.16.1.10
```

The `DHCPACK` line confirms the server at `172.16.1.10` has assigned the IP `172.16.1.103` to the client. If you see `DHCPACK of ... from 172.16.1.11`, it means the secondary server responded instead, which is also valid during normal load-balanced operation.

Back on the DHCP server (`dhcp01-ddc1`), confirm the lease was recorded:

```bash
cat /var/lib/dhcp/dhcpd.leases
```

You should see a new lease block containing the client's MAC address, the assigned IP, and the start and end times of the lease.

&nbsp;

---

### Verifying the Correct IP Range is Being Assigned

To confirm that addresses are being assigned only within the configured range (`172.16.1.100–172.16.1.150`), examine the lease file and look at the `binding state active` entries:

```bash
grep "lease" /var/lib/dhcp/dhcpd.leases
```

Every IP address shown in the output should fall within the range `172.16.1.100` to `172.16.1.150`. If an address outside this range appears, it may indicate a misconfiguration in the `dhcpd.conf` file, and the range line should be reviewed.

You can also use `awk` to extract and display just the IP addresses that currently have active leases:

```bash
awk '/^lease/ {ip=$2} /binding state active/ {print ip}' /var/lib/dhcp/dhcpd.leases
```

All returned IPs should be within `172.16.1.100–172.16.1.150`.

&nbsp;

---

### Testing Redundancy — Simulating Primary Server Failure

To test whether the secondary server takes over when the primary goes offline, the simplest method is to stop the DHCP service on the primary server while a client attempts to obtain or renew a lease.

On `dhcp01-ddc1`, stop the DHCP service:

```bash
sudo systemctl stop isc-dhcp-server
```

Verify it is no longer running:

```bash
sudo systemctl status isc-dhcp-server
```

The output should show `Active: inactive (dead)`.

Now, on the secondary server (`dhcp02-ddc1`), check the logs to observe the failover state transition. After the `max-response-delay` threshold (30 seconds) has passed without hearing from the primary, the secondary server detects that the primary is gone and transitions to `partner-down` state, which allows it to serve the entire pool on its own:

```bash
sudo journalctl -u isc-dhcp-server -f
```

Look for a log entry similar to:

```
failover peer dhcp-failover: I move from normal to partner-down
```

This confirms the secondary has detected the failure and is now operating independently.

&nbsp;

> **[Image Placeholder 5]** — Screenshot of the secondary server's journal showing the failover state change from `normal` to `partner-down` after the primary is stopped.

&nbsp;

---

### Confirming a Client Receives an IP When the Primary is Offline

With the primary DHCP service stopped, attempt to obtain a new lease on a client. Release any existing lease first:

```bash
sudo dhclient -r ens18
```

Then request a new lease:

```bash
sudo dhclient -v ens18
```

In the verbose output, observe the `from` address in the `DHCPACK` line. It should now show `172.16.1.11` — the secondary server's IP — instead of `172.16.1.10`. This confirms that the secondary server is successfully responding to DHCP requests in the absence of the primary.

```
DHCPACK of 172.16.1.108 from 172.16.1.11
```

The assigned IP address should still fall within the `172.16.1.100–172.16.1.150` range, and the lease should appear in the secondary server's lease file at `/var/lib/dhcp/dhcpd.leases`.

Once testing is complete, bring the primary server back online:

```bash
sudo systemctl start isc-dhcp-server
```

The two servers will re-establish their failover connection and re-synchronise the lease database. The failover state on both servers will transition back to `normal` automatically within a few seconds. Monitor the primary server's logs to confirm:

```bash
sudo journalctl -u isc-dhcp-server --no-pager | grep -i failover | tail -10
```

You should see the state transition from `recover` to `normal`, indicating the failover pair is healthy and both servers are working together again.

---

