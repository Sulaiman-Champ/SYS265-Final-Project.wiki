<html>
<body>
<!--StartFragment--><html><head></head><body><h1>pfSense Firewall Setup Guide — fw01-ddc1</h1>
<p>This guide walks through the complete installation and configuration of a pfSense firewall from first boot through to a fully operational state. It covers the initial console-based setup, static IP assignment for both interfaces, and all required configuration steps inside the pfSense web interface. The guide is written for a lab environment where the WAN interface is connected to a private upstream network, which requires a specific setting to be adjusted from the default pfSense behaviour.</p>
<p>Every step is written explicitly so that someone configuring a pfSense firewall for the first time can follow along without prior experience.</p>
<hr>
<h2>System Overview</h2>
<p>The table below defines the exact values used throughout this guide. Every command and configuration field in the following sections corresponds to these values. If your environment uses different addresses, substitute your values wherever these appear.</p>

Detail | Value
-- | --
Hostname | fw01-ddc1
WAN IP Address | 10.0.17.75/24
WAN Subnet Mask | 255.255.255.0
WAN Upstream Gateway | 10.0.17.2
LAN IP Address | 172.16.1.2/24
LAN Subnet Mask | 255.255.255.0
DNS Server (Primary) | 8.8.8.8
DNS Server (Secondary) | 4.4.4.4
Web Interface Address | https://172.16.1.2
Default Web UI Credentials | admin / pfsense


<blockquote>
<p><strong>Important:</strong> The WAN address <code>10.0.17.75</code> is a private IP address. By default, pfSense blocks private and bogon networks on the WAN interface as a security measure intended for deployments where the WAN connects directly to the public internet. Because this is a lab environment where the WAN connects to an internal upstream network, this block must be disabled. This step is covered explicitly in Part 3 of this guide.</p>
</blockquote>
<hr>
<h2>Part 1 — First Boot</h2>
<h3>Initial Boot — Interface Assignment</h3>
<p>After the first reboot, pfSense will boot to a text-based console menu. The very first thing pfSense asks during initial boot (if interfaces have not been previously assigned) is whether VLANs should be set up. For this guide, VLANs are not required at this stage.</p>
<p>When prompted:</p>
<pre><code>Should VLANs be set up now?
</code></pre>
<p>Type <code>n</code> and press <code>Enter</code>.</p>
<p>&nbsp;</p>
<p>pfSense will then list the network interfaces it has detected on the system. The output will look similar to the following, though the interface names will depend on your hardware or hypervisor:</p>
<pre><code>em0   00:0c:29:aa:bb:01  (up)
em1   00:0c:29:aa:bb:02  (up)
</code></pre>
<p>You will be asked to assign these interfaces to WAN and LAN roles.</p>
<p>When prompted for the WAN interface, type the name of the interface that is connected to the upstream network (the one that will receive the <code>10.0.17.75</code> address). In this example that is <code>em0</code>. Type <code>em0</code> and press <code>Enter</code>.</p>
<p>When prompted for the LAN interface, type the name of the interface connected to your internal network (the one that will receive the <code>172.16.1.2</code> address). Type <code>em1</code> and press <code>Enter</code>.</p>
<p>When asked if any optional interfaces should be assigned, press <code>Enter</code> to skip.</p>
<p>Confirm the assignment when prompted by typing <code>y</code> and pressing <code>Enter</code>.</p>
<p>&nbsp;</p>
<p>pfSense will apply the assignments and return to the main console menu. The LAN interface will initially be assigned a default IP of <code>192.168.1.1</code>. This will be changed in the next section.</p>
<blockquote>
<img width="892" height="113" alt="image" src="https://github.com/user-attachments/assets/b613a7e6-9cec-4602-9625-a1a8da72d00c" />
</blockquote>
<p>&nbsp;</p>
<hr>
<h2>Part 2 — Console Configuration</h2>
<p>The console menu is used to set the static IP addresses for both the WAN and LAN interfaces before the web interface is accessible. All steps in this section are performed directly at the pfSense console.</p>
<p>The main console menu presents the following numbered options:</p>
<pre><code>0) Logout (SSH only)
1) Assign Interfaces
2) Set interface(s) IP address
3) Reset webConfigurator password
4) Reset to factory defaults
5) Reboot system
6) Halt system
7) Ping host
8) Shell
9) pfTop
10) Filter Logs
11) Restart webConfigurator
12) PHP shell + pfSense tools
13) Update from console
14) Disable Secure Shell (sshd)
15) Restore recent configuration
16) Restart PHP-FPM
</code></pre>
<p>&nbsp;</p>
<h3>Setting the LAN IP Address</h3>
<p>From the console menu, type <code>2</code> and press <code>Enter</code> to enter the interface IP configuration screen.</p>
<p>pfSense will list the available interfaces. Select the number corresponding to the LAN interface (<code>em1</code> in this guide).</p>
<p>When asked whether DHCP should be used for this interface, type <code>n</code> and press <code>Enter</code>. A static address is required.</p>
<p>Enter the IP address:</p>
<pre><code>172.16.1.2
</code></pre>
<p>Press <code>Enter</code>.</p>
<p>Enter the subnet bit count. For a <code>/24</code> network (255.255.255.0), enter:</p>
<pre><code>24
</code></pre>
<p>Press <code>Enter</code>.</p>
<p>When asked for the upstream gateway for the LAN interface, press <code>Enter</code> to leave it blank. LAN interfaces do not use a gateway — that is only configured on the WAN interface.</p>
<p>When asked whether to configure the IPv6 address using DHCP6, type <code>n</code> and press <code>Enter</code>. When asked to enter the IPv6 address, press <code>Enter</code> to leave it blank.</p>
<p>When asked whether to enable the DHCP server on this interface, type <code>n</code>
<blockquote>
<p>When asked whether to revert to HTTP for the web interface, type <code>n</code> and press <code>Enter</code> to keep HTTPS.</p>
<p>pfSense will confirm the LAN IP address has been set and display the web interface URL:</p>
<pre><code>The IPv4 LAN address has been set to 172.16.1.2/24
You can now access the webConfigurator by opening the following URL:
https://172.16.1.2/
</code></pre>
<p>&nbsp;</p>
<h3>Setting the WAN IP Address</h3>
<p>From the console menu, type <code>2</code> and press <code>Enter</code> again.</p>
<p>Select the number corresponding to the WAN interface (<code>em0</code>).</p>
<p>When asked whether DHCP should be used, type <code>n</code> and press <code>Enter</code>.</p>
<p>Enter the WAN IP address:</p>
<pre><code>10.0.17.75
</code></pre>
<p>Press <code>Enter</code>.</p>
<p>Enter the subnet bit count:</p>
<pre><code>24
</code></pre>
<p>Press <code>Enter</code>.</p>
<p>When asked for the upstream gateway address, enter:</p>
<pre><code>10.0.17.2
</code></pre>
<p>Press <code>Enter</code>.</p>
<p>When asked about IPv6 configuration, press <code>Enter</code> to skip.</p>
<p>pfSense will confirm the WAN address has been set. The console menu will now show both interfaces with their assigned addresses, similar to:</p>
<pre><code>WAN (wan)   -&gt; em0  -&gt; v4: 10.0.17.75/24
LAN (lan)   -&gt; em1  -&gt; v4: 172.16.1.2/24
</code></pre>
<p>&nbsp;</p>
<blockquote>
<img width="654" height="210" alt="image" src="https://github.com/user-attachments/assets/c7745053-5921-4a23-baec-047e44670cf1" />
</blockquote>
<p>&nbsp;</p>
<hr>
<h2>Part 3 — Web Interface Configuration</h2>
<p>With both interfaces configured, the pfSense web interface (called the webConfigurator) is now accessible from any machine on the LAN network. All remaining configuration is performed through this interface.</p>
<h3>Accessing the Web Interface</h3>
<p>On a client machine connected to the LAN network (<code>172.16.1.0/24</code>), open a web browser and navigate to:</p>
<pre><code>https://172.16.1.2
</code></pre>
<p>Because pfSense uses a self-signed TLS certificate by default, the browser will display a security warning. This is expected. In most browsers, click <code>Advanced</code> and then <code>Proceed</code> (or the equivalent option) to continue to the login page.</p>
<p>Log in with the default credentials:</p>
<ul>
<li>Username: <code>admin</code></li>
<li>Password: <code>pfsense</code></li>
</ul>
<p>After logging in, the pfSense Setup Wizard may launch automatically. If it does, it can be followed to complete initial configuration, or it can be closed and the configuration steps below can be performed manually. This guide uses the manual approach so that each setting is visible and understood independently.</p>
<p>&nbsp;</p>
<h3>Running the Setup Wizard</h3>
<p>If the Setup Wizard launches, it will step through the following screens. The values to enter at each step are listed below.</p>
<p><strong>Step 1 — General Information</strong></p>
<ul>
<li>Hostname: <code>fw01-ddc1</code></li>
<li>Domain: <code>ddc1.local</code> (or the domain appropriate for your environment)</li>
<li>Primary DNS Server: <code>8.8.8.8</code></li>
<li>Secondary DNS Server: <code>4.4.4.4</code></li>
<li>Uncheck <code>Override DNS</code> if you want pfSense to use only the DNS servers specified above, rather than ones learned from the WAN connection.</li>
</ul>
<p>Click <code>Next</code>.</p>
<p><strong>Step 2 — Time Server Information</strong></p>
<p>Leave the NTP server as the default (<code>2.pfsense.pool.ntp.org</code>) unless you have a specific internal time server to use. Set the timezone to match your location.</p>
<p>Click <code>Next</code>.</p>
<p><strong>Step 3 — Configure WAN Interface</strong></p>
<ul>
<li>Selected Type: <code>Static</code></li>
<li>IP Address: <code>10.0.17.75</code></li>
<li>Subnet Mask: <code>/24</code></li>
<li>Upstream Gateway: <code>10.0.17.2</code></li>
<li>Uncheck <code>Block private networks and loopback addresses</code> — this is required because the WAN IP is in a private range.</li>
<li>Uncheck <code>Block bogon networks</code> — also required for lab environments using private WAN addressing.</li>
</ul>
<p>Click <code>Next</code>.</p>
<p><strong>Step 4 — Configure LAN Interface</strong></p>
<ul>
<li>IP Address: <code>172.16.1.2</code></li>
<li>Subnet Mask: <code>/24</code></li>
</ul>
<p>Click <code>Next</code>.</p>
<p><strong>Step 5 — Set Admin Password</strong></p>
<p>Change the default <code>pfsense</code> password to a strong password of your choosing. Record this password securely.</p>
<p>Click <code>Next</code>, then <code>Reload</code> to apply the configuration.</p>
<p>If the wizard completed successfully, pfSense is now configured with the correct hostname, DNS, WAN, and LAN settings. Continue to the section below to verify the interface settings and confirm that private network blocking is disabled on WAN.</p>
<p>&nbsp;</p>
<hr>
<h3>Configuring the Hostname and DNS</h3>
<p>If the Setup Wizard was skipped or the hostname needs to be verified, navigate to:</p>
<p><code>System</code> → <code>General Setup</code></p>
<p>Set the following fields:</p>
<ul>
<li><strong>Hostname:</strong> <code>fw01-ddc1</code></li>
<li><strong>Domain:</strong> <code>ddc1.local</code></li>
<li><strong>DNS Server 1:</strong> <code>8.8.8.8</code></li>
<li><strong>DNS Server 2:</strong> <code>4.4.4.4</code></li>
</ul>
<p>Scroll to the bottom of the page and click <code>Save</code>.</p>
<p>&nbsp;</p>
<hr>
<h3>Verifying and Saving the WAN Interface Configuration</h3>
<p>Navigate to:</p>
<p><code>Interfaces</code> → <code>WAN</code></p>
<p>This page controls the configuration for the WAN interface. Verify or set the following fields:</p>
<ul>
<li><strong>Enable:</strong> Checked (the checkbox at the top of the page must be ticked)</li>
<li><strong>Description:</strong> <code>WAN</code></li>
<li><strong>IPv4 Configuration Type:</strong> <code>Static IPv4</code></li>
<li><strong>IPv4 Address:</strong> <code>10.0.17.75</code> with a subnet of <code>/24</code></li>
<li><strong>IPv4 Upstream Gateway:</strong> <code>10.0.17.2 - WAN_GW</code> (if this gateway does not yet exist in the dropdown, click <code>Add a new gateway</code>, name it <code>WAN_GW</code>, enter <code>10.0.17.2</code>, and save)</li>
</ul>
<p>Scroll down to the section labelled <strong>Reserved Networks</strong>. This section contains two checkboxes:</p>
<ul>
<li><code>Block private networks and loopback addresses</code></li>
<li><code>Block bogon networks</code></li>
</ul>
<p>Both of these must be <strong>unchecked</strong> for this lab environment. By default, pfSense enables both of these blocks to protect against spoofed traffic on internet-facing WAN interfaces. However, because the WAN in this environment connects to a private upstream network using the <code>10.0.17.0/24</code> range (which falls within the RFC 1918 private address space), leaving these blocks enabled would cause pfSense to silently drop all inbound traffic on the WAN interface, preventing the firewall from routing anything.</p>
<p>Uncheck both boxes.</p>
<p>&nbsp;</p>
<blockquote>
<img width="978" height="316" alt="image" src="https://github.com/user-attachments/assets/05935248-9227-425a-ab26-d5a0a12c9293" />
</blockquote>
<p>&nbsp;</p>
<p>Scroll to the bottom of the page and click <code>Save</code>.</p>
<p>After saving, pfSense will display a yellow bar at the top of the screen with the message <code>The interface configuration has been changed. You must apply the changes.</code> Click <code>Apply Changes</code> to activate the new configuration.</p>
<p>&nbsp;</p>
<hr>
<h3>Verifying and Saving the LAN Interface Configuration</h3>
<p>Navigate to:</p>
<p><code>Interfaces</code> → <code>LAN</code></p>
<p>Verify or set the following fields:</p>
<ul>
<li><strong>Enable:</strong> Checked</li>
<li><strong>Description:</strong> <code>LAN</code></li>
<li><strong>IPv4 Configuration Type:</strong> <code>Static IPv4</code></li>
<li><strong>IPv4 Address:</strong> <code>172.16.1.2</code> with a subnet of <code>/24</code></li>
</ul>
<p>There is no gateway set on the LAN interface. LAN interfaces route outbound traffic through the firewall itself, not through a separate gateway.</p>
<p>Scroll to the bottom and click <code>Save</code>. If an <code>Apply Changes</code> prompt appears, click it.</p>
<p>&nbsp;</p>
<hr>
<h3>Configuring the Default Gateway</h3>
<p>Navigate to:</p>
<p><code>System</code> → <code>Routing</code> → <code>Gateways</code></p>
<p>Confirm that a gateway named <code>WAN_GW</code> (or similar) exists with the following values:</p>
<ul>
<li><strong>Interface:</strong> <code>WAN</code></li>
<li><strong>Gateway IP:</strong> <code>10.0.17.2</code></li>
<li><strong>Default Gateway:</strong> This column should show a star icon (★) or a checked box indicating this is the default gateway.</li>
</ul>
<p>If the gateway does not exist, click <code>Add</code> and enter:</p>
<ul>
<li><strong>Interface:</strong> <code>WAN</code></li>
<li><strong>Name:</strong> <code>WAN_GW</code></li>
<li><strong>Gateway:</strong> <code>10.0.17.2</code></li>
<li><strong>Description:</strong> <code>Upstream WAN Gateway</code></li>
</ul>
<p>Check the <code>Default Gateway</code> box.</p>
<p>Click <code>Save</code>, then click <code>Apply Changes</code>.</p>
<p>&nbsp;</p>
<hr>
<h3>Verifying the Basic LAN Firewall Rule</h3>
<p>pfSense automatically creates a default firewall rule on the LAN interface that allows all traffic from the LAN network to pass through the firewall and out to the WAN. This rule must be present for LAN clients to reach external destinations.</p>
<p>Navigate to:</p>
<p><code>Firewall</code> → <code>Rules</code> → <code>LAN</code></p>
<p>There should be at least one rule present with the following characteristics:</p>
<ul>
<li><strong>Action:</strong> <code>Pass</code></li>
<li><strong>Interface:</strong> <code>LAN</code></li>
<li><strong>Protocol:</strong> <code>Any</code></li>
<li><strong>Source:</strong> <code>LAN net</code> or <code>LAN subnets</code></li>
<li><strong>Destination:</strong> <code>Any</code></li>
</ul>
<p>If this rule is present, LAN clients are permitted to send traffic out to any destination through the WAN interface.</p>
<p>If the rule is missing, click <code>Add</code> (the upward arrow button to add a rule at the top of the list) and configure it as follows:</p>
<ul>
<li><strong>Action:</strong> <code>Pass</code></li>
<li><strong>Interface:</strong> <code>LAN</code></li>
<li><strong>Address Family:</strong> <code>IPv4</code></li>
<li><strong>Protocol:</strong> <code>Any</code></li>
<li><strong>Source:</strong> <code>LAN net</code></li>
<li><strong>Destination:</strong> <code>Any</code></li>
<li><strong>Description:</strong> <code>Default allow LAN to any</code></li>
</ul>
<p>Click <code>Save</code>, then click <code>Apply Changes</code>.</p>
<p>&nbsp;</p>
<blockquote>
<img width="961" height="250" alt="image" src="https://github.com/user-attachments/assets/b989e675-2dde-4ede-90a8-d8f09a4e01d5" />
</blockquote>
<p>&nbsp;</p>
<hr>
<h3>Verifying DNS Resolver Settings</h3>
<p>pfSense includes a built-in DNS resolver (Unbound) that handles DNS queries from LAN clients. By default, Unbound is enabled and listens on the LAN interface.</p>
<p>Navigate to:</p>
<p><code>Services</code> → <code>DNS Resolver</code></p>
<p>Confirm the following:</p>
<ul>
<li><strong>Enable DNS Resolver:</strong> Checked</li>
<li><strong>Listen Port:</strong> <code>53</code></li>
<li><strong>Network Interfaces:</strong> <code>LAN</code> (or <code>All</code> — either is acceptable for a basic setup)</li>
<li><strong>Outgoing Network Interfaces:</strong> <code>WAN</code> (or <code>All</code>)</li>
<li><strong>DNSSEC:</strong> Can be enabled or left disabled depending on your environment's requirements.</li>
</ul>
<p>Scroll to the bottom and click <code>Save</code> if any changes were made, then click <code>Apply Changes</code>.</p>
<p>&nbsp;</p>
<hr>
<h2>Part 4 — Testing and Validation</h2>
<p>This section verifies that every component configured in this guide is working correctly. All tests in this section are run from a client machine connected to the LAN network (<code>172.16.1.0/24</code>) unless otherwise stated.</p>
<h3>Confirming LAN Clients Can Reach the Web Interface</h3>
<p>From a client machine on the LAN, open a web browser and navigate to:</p>
<pre><code>https://172.16.1.2
</code></pre>
<p>The pfSense login page should load. If it does not load, pfSense is either not responding on the LAN interface or there is a connectivity problem between the client and pfSense. See the troubleshooting section for guidance.</p>
<p>A successful result is seeing the pfSense login prompt in the browser. Log in and verify the dashboard shows the correct hostname (<code>fw01-ddc1</code>), WAN IP (<code>10.0.17.75</code>), and LAN IP (<code>172.16.1.2</code>).</p>
<p>&nbsp;</p>
<h3>Testing Outbound Connectivity from a LAN Client</h3>
<p>From a Linux or Windows client on the LAN, test that traffic can pass through the firewall by pinging an external IP address. Use <code>8.8.8.8</code> (Google's public DNS server) as the target — it reliably responds to ICMP ping requests.</p>
<p>On a Linux client:</p>
<pre><code class="language-bash">ping -c 4 8.8.8.8
</code></pre>
<p>On a Windows client (Command Prompt or PowerShell):</p>
<pre><code>ping 8.8.8.8
</code></pre>
<p>Expected output on Linux:</p>
<pre><code>PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=117 time=12.4 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=117 time=11.8 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=117 time=12.1 ms
64 bytes from 8.8.8.8: icmp_seq=4 ttl=117 time=12.3 ms

--- 8.8.8.8 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
</code></pre>
<p>Four replies with <code>0% packet loss</code> confirms that traffic is successfully passing through pfSense from the LAN to the WAN and receiving responses.</p>
<p>&nbsp;</p>
<h3>Testing DNS Resolution from a LAN Client</h3>
<p>Pinging an external IP confirms routing is working, but does not confirm DNS is working. Test DNS resolution separately by attempting to resolve a hostname.</p>
<p>On a Linux client:</p>
<pre><code class="language-bash">nslookup google.com
</code></pre>
<p>Or using <code>dig</code> if available:</p>
<pre><code class="language-bash">dig google.com
</code></pre>
<p>On a Windows client:</p>
<pre><code>nslookup google.com
</code></pre>
<p>Expected output using <code>nslookup</code> on Linux:</p>
<pre><code>Server:         172.16.1.2
Address:        172.16.1.2#53

Non-authoritative answer:
Name:    google.com
Address: 142.250.80.46
</code></pre>
<p>The <code>Server</code> field should show <code>172.16.1.2</code> — the pfSense LAN address — confirming that the client is sending DNS queries to the pfSense DNS resolver, and that pfSense is successfully resolving them and returning an answer.</p>
<p>If the <code>Server</code> shows a different address, the client is not using pfSense as its DNS server. Check the client's DNS configuration or DHCP lease settings.</p>
<p>&nbsp;</p>
<h3>Verifying Traffic is Passing Through the Firewall</h3>
<p>A more complete connectivity test combines both DNS resolution and HTTP connectivity. From a Linux client, use <code>curl</code> to make an HTTP request to an external address:</p>
<pre><code class="language-bash">curl -I https://google.com
</code></pre>
<p>Expected output:</p>
<pre><code>HTTP/2 301
location: https://www.google.com/
content-type: text/html; charset=UTF-8
date: Mon, 06 Apr 2026 00:00:00 GMT
</code></pre>
<p>Receiving an <code>HTTP/2 301</code> or <code>HTTP/2 200</code> response confirms that the client successfully resolved the hostname using pfSense's DNS resolver, established a TCP connection through the firewall out to the WAN, and received a response from the external server. This is the most comprehensive single test of the full traffic path.</p>
<p>&nbsp;</p>
<h3>Verifying Private Networks Are Allowed on WAN</h3>
<p>To confirm that the <code>Block private networks</code> setting is correctly disabled on the WAN interface, navigate in the web interface to:</p>
<p><code>Interfaces</code> → <code>WAN</code></p>
<p>Scroll to the <code>Reserved Networks</code> section at the bottom of the page. Confirm that both checkboxes — <code>Block private networks and loopback addresses</code> and <code>Block bogon networks</code> — are unchecked.</p>
<p>As a functional confirmation, ping the upstream gateway from the pfSense console. From the pfSense console menu, select option <code>7</code> (Ping host) and enter:</p>
<pre><code>10.0.17.2
</code></pre>
<p>Expected output:</p>
<pre><code>PING 10.0.17.2 (10.0.17.2): 56 data bytes
64 bytes from 10.0.17.2: icmp_seq=0 ttl=64 time=0.8 ms
64 bytes from 10.0.17.2: icmp_seq=1 ttl=64 time=0.7 ms
</code></pre>
<p>A response from <code>10.0.17.2</code> confirms that the WAN interface can communicate with the upstream gateway. If there is no response, either the private network block is still enabled, the gateway address is incorrect, or there is a physical/virtual network connectivity problem between the WAN interface and the upstream device.</p>
<p>&nbsp;</p>
<blockquote>
<img width="961" height="637" alt="image" src="https://github.com/user-attachments/assets/f0da50a5-14d3-4ee0-be84-f432900d1caa" />
</blockquote>
<p>&nbsp;</p>
<hr>
<h2>Part 5 — Troubleshooting</h2>
<p>The notes below cover the most common failures encountered when setting up pfSense in a lab environment. Each entry describes the symptom, explains the most likely cause, and gives specific steps to resolve it.</p>
<hr>
<h3>No WAN Connectivity</h3>
<p><strong>Symptom:</strong> Pinging <code>8.8.8.8</code> from a LAN client times out. The pfSense dashboard shows the WAN interface as down, or the gateway status shows red.</p>
<p><strong>Cause and resolution:</strong></p>
<p>First, confirm the WAN interface has the correct IP assigned. From the pfSense console, the main menu should show:</p>
<pre><code>WAN (wan) -&gt; em0 -&gt; v4: 10.0.17.75/24
</code></pre>
<p>If the WAN address is missing or incorrect, return to the console and re-run option <code>2</code> to set the WAN IP.</p>
<p>Check that the gateway is configured and reachable. Navigate to <code>System</code> → <code>Routing</code> → <code>Gateways</code> and look at the <code>Monitor IP</code> column and the status indicator. If the gateway shows as <code>Offline</code>, pfSense cannot reach <code>10.0.17.2</code>.</p>
<p>From the pfSense console, use option <code>7</code> to ping the upstream gateway (<code>10.0.17.2</code>). If there is no response, the problem is physical or virtual network connectivity — the WAN interface may not be connected to the correct network segment in the hypervisor or switch.</p>
<p>If pinging the gateway works from the pfSense console but not from a LAN client, the problem is likely NAT or firewall rules rather than a routing problem. Check <code>Firewall</code> → <code>NAT</code> → <code>Outbound</code> to confirm that outbound NAT is enabled for the LAN subnet.</p>
<p>&nbsp;</p>
<h3>DNS Not Resolving</h3>
<p><strong>Symptom:</strong> Pinging <code>8.8.8.8</code> works, but pinging <code>google.com</code> or running <code>nslookup google.com</code> fails or returns no results.</p>
<p><strong>Cause and resolution:</strong></p>
<p>If pinging by IP works but hostname resolution fails, the problem is isolated to DNS.</p>
<p>First, verify the DNS resolver is running. Navigate to <code>Services</code> → <code>DNS Resolver</code> and confirm it is enabled. If it is disabled, enable it, save, and apply.</p>
<p>Confirm the client is pointing to pfSense for DNS. Run <code>nslookup google.com</code> on the client and check that the <code>Server</code> line shows <code>172.16.1.2</code>. If it shows a different address (such as an old DHCP-assigned DNS server), update the client's DNS settings to use <code>172.16.1.2</code>.</p>
<p>Check that pfSense itself can resolve names. From the pfSense console, select option <code>8</code> (Shell) and run:</p>
<pre><code>host google.com
</code></pre>
<p>If this fails, pfSense cannot reach the upstream DNS servers (<code>8.8.8.8</code> and <code>4.4.4.4</code>). Verify that the WAN interface has connectivity and that the DNS server addresses are correct under <code>System</code> → <code>General Setup</code>.</p>
<p>&nbsp;</p>
<h3>LAN Clients Cannot Access WAN</h3>
<p><strong>Symptom:</strong> LAN clients cannot reach any external address. The pfSense WAN interface appears up and the gateway is reachable, but traffic from the LAN does not make it through.</p>
<p><strong>Cause and resolution:</strong></p>
<p>Navigate to <code>Firewall</code> → <code>Rules</code> → <code>LAN</code>. Confirm that a <code>Pass</code> rule exists for <code>LAN net</code> to <code>Any</code>. If the rule is missing, create it as described in the LAN Firewall Rule section above.</p>
<p>Navigate to <code>Firewall</code> → <code>NAT</code> → <code>Outbound</code>. pfSense defaults to <code>Automatic Outbound NAT</code>, which automatically creates masquerade rules for all LAN traffic going out the WAN. If the outbound NAT mode has been changed to <code>Disabled</code> or <code>Manual</code>, traffic from the LAN will not be translated and the upstream network will drop it. Set the mode back to <code>Automatic</code> and click <code>Save</code>, then <code>Apply Changes</code>.</p>
<p>&nbsp;</p>
<h3>Misconfigured Gateway or Subnet</h3>
<p><strong>Symptom:</strong> pfSense can reach the LAN but cannot reach the upstream gateway, or clients in the LAN cannot reach each other.</p>
<p><strong>Cause and resolution:</strong></p>
<p>A subnet mismatch between the WAN interface and the upstream network is a common cause. Confirm that the WAN interface uses <code>/24</code> (not <code>/32</code> or another incorrect value). Navigate to <code>Interfaces</code> → <code>WAN</code> and verify the address is <code>10.0.17.75</code> with a subnet of <code>24</code>.</p>
<p>Confirm the gateway address <code>10.0.17.2</code> is on the same subnet as the WAN interface. The WAN is <code>10.0.17.75/24</code>, which covers <code>10.0.17.0</code> through <code>10.0.17.254</code>. The gateway <code>10.0.17.2</code> falls within this range, so this is correct. If your upstream gateway is on a different subnet, the gateway address and the WAN address must be updated to be consistent.</p>
<p>&nbsp;</p>
<h3>Web Interface Inaccessible</h3>
<p><strong>Symptom:</strong> Navigating to <code>https://172.16.1.2</code> in a browser produces a timeout or connection refused error.</p>
<p><strong>Cause and resolution:</strong></p>
<p>First, confirm the client machine is on the correct network. The client must have an IP address in the <code>172.16.1.0/24</code> range — for example, <code>172.16.1.100</code>. Run <code>ip addr</code> (Linux) or <code>ipconfig</code> (Windows) on the client to verify its IP address.</p>
<p>If the client does not have an IP address in the <code>172.16.1.0/24</code> range, it is either connected to the wrong network or has not received a DHCP lease. Check the physical or virtual network connection between the client and the LAN port of the pfSense machine.</p>
<p>If the client has a correct LAN IP, ping the pfSense LAN address:</p>
<pre><code class="language-bash">ping 172.16.1.2
</code></pre>
<p>If pings succeed but the browser still cannot connect, the webConfigurator service may have crashed. Return to the pfSense console and select option <code>11</code> (Restart webConfigurator). After a few seconds, retry the browser.</p>
<p>If the browser shows a <code>NET::ERR_CERT_AUTHORITY_INVALID</code> or equivalent TLS warning, this is expected — accept the warning and proceed. pfSense uses a self-signed certificate that browsers do not trust by default.</p>
<p>&nbsp;</p>
<h3>Private Network Block Still Blocking WAN Traffic</h3>
<p><strong>Symptom:</strong> WAN interface appears configured correctly with the right IP and gateway, but pfSense cannot reach the upstream gateway and no traffic passes through.</p>
<p><strong>Cause and resolution:</strong></p>
<p>This is the most common overlooked step when pfSense is deployed in a lab with a private WAN range. Navigate to <code>Interfaces</code> → <code>WAN</code>, scroll to the <code>Reserved Networks</code> section, and confirm both <code>Block private networks and loopback addresses</code> and <code>Block bogon networks</code> are unchecked. If either box is still checked, uncheck it, click <code>Save</code>, and click <code>Apply Changes</code>.</p>
<p>After unchecking and applying, return to the pfSense console and use option <code>7</code> to ping <code>10.0.17.2</code>. The gateway should now respond.</p>
<hr>
</body>
</html>