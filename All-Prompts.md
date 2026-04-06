## This page will be used for citation. 
### Prompts were optimized with the use of ChatGPT, and pages were created with Claude

### DHCP Prompt

Create a step-by-step technical guide in Markdown for setting up a DHCP server on Ubuntu Server (minimal / core installation). The instructions must be extremely detailed and written for someone who may not already know the steps.
Environment requirements
Use the following exact system details:
* Hostname: dhcp01-ddc1
* Operating system: Ubuntu Server (core / minimal install, no GUI)
* Static IP address: 172.16.1.10
* Network to be served: 172.16.1.0/24
* DHCP scope: 172.16.1.100 – 172.16.1.150
Formatting requirements (must be followed exactly)
* The document title must use one # heading
* Section titles must use ##
* Sub-section headers must use ###
* All instructions must be written as normal text (no numbered steps unless absolutely necessary)
* Leave blank space after every important or non-obvious step
* The guide may include no more than 5 images, and space must be left for those images where appropriate
Content requirements (primary DHCP server)
The guide must include:
* Installing the DHCP server package
* Configuring a static IP (if not already configured)
* Editing the DHCP configuration file
* Setting the subnet configuration
* Setting the IP range from 172.16.1.100 to 172.16.1.150
* Setting gateway, DNS, and lease time values
* Enabling and starting the DHCP service
* Verifying the service is running correctly
Secondary DHCP server (redundancy / failover)
After the primary server instructions are complete, add a second section explaining how to configure a second DHCP server for redundancy.
Use the following system details for the second server:
* Hostname: dhcp02-ddc1
* Static IP address: 172.16.1.11
* Same subnet: 172.16.1.0/24
In this section:
* Clearly state which steps must be repeated exactly from the first server
* Clearly explain what must be different on the second server
* Include the correct configuration adjustments needed to support redundancy
* Explain the logic behind the differences (do not just list commands)
Testing and validation section
At the end of the document, include a Testing and Verification section that explains:
* How to test if the primary DHCP server is working
* How to test if redundancy is working
* How to verify that a client still receives an IP address when the primary server is turned off
* How to confirm the correct IP range is being assigned
Style requirements
* The writing style must be clear, technical, and beginner-friendly
* Avoid vague instructions (everything must be explicit)
* Do not skip steps
* Use accurate command examples that work on Ubuntu Server

### Management Prompt

Create a highly detailed technical guide in Markdown for setting up a management server on Ubuntu Server (minimal/core installation).
The guide must be written for a beginner and include all necessary steps explicitly, including full Netplan configuration.
System Overview
The management server has the following characteristics:
* OS: Ubuntu Server (core/minimal installation)
* Hostname: MGMT02-ddc1
* IP Address: 172.16.1.20/24
* DNS Servers: 172.16.1.12, 172.16.1.13
* Services:
   * SSH
   * Ansible
Configuration Requirements
* Ansible must be executed using a dedicated deployer account
* The deployer account is created via a script (leave a clearly labeled placeholder for this link)
* The deployer account must have passwordless sudo privileges
* SSH access must use key-based authentication
Include placeholders for the following scripts:
* Script to create the personal SSH key
* Script to push the public key to managed hosts
Required Content
* Include a clearly formatted configuration table summarizing:
   * Operating System
   * Hostname
   * IP Address
   * DNS Servers
   * Installed Services
* Provide full installation and configuration steps for:
   * Network configuration using Netplan
   * SSH setup and hardening (key-based authentication)
   * Ansible installation and basic configuration
   * User creation and privilege configuration
Testing and Validation
Include a dedicated section that verifies the setup is working correctly.
This section must include:
* Instructions to verify passwordless SSH access from the deployer account to at least one managed host
* A basic Ansible inventory example
* A command to run the Ansible ping module against all hosts
* Expected output examples showing successful connectivity
* Troubleshooting notes for common failures (e.g., permission denied, SSH key issues, sudo issues)
All testing steps must be clearly explained and executable by a beginner.
Formatting Requirements (Strict)
* The document must be fully optimized for GitHub Wikis using standard Markdown only
* Use exactly one # heading for the title
* Use ## for section headings
* Use ### for sub-sections
* Do not use numbered lists unless absolutely necessary
* Leave a blank line after every important or non-obvious step
* Do not include any comments inside code blocks
* Code blocks must contain only commands or configuration content
* Do not use HTML or collapsible sections
* Limit the guide to a maximum of 5 images and include placeholders where images should be inserted
Output Expectations
* The guide should be logically structured, easy to follow, and production-ready
* Avoid vague instructions—every step must be explicit and actionable
* Ensure consistency in formatting and terminology throughout the document

### Firewall Prompt:

Simular to prior guides: Create a highly detailed technical guide in Markdown for setting up a pfSense firewall.
The guide must be written for a beginner and include all necessary steps explicitly, from initial installation through full configuration using both the console and web interface.
System Overview
The firewall has the following configuration:
Hostname: fw01-ddc1
WAN IP Address: 10.0.17.75/24
LAN IP Address: 172.16.1.2/24
Upstream Gateway: 10.0.17.2
DNS Servers: 8.8.8.8, 4.4.4.4
Required Content
Include a clearly formatted configuration table summarizing:
Hostname
WAN IP Address
LAN IP Address
Upstream Gateway
DNS Servers
Provide full setup and configuration steps for:
Interface assignment (WAN and LAN)
Static IP configuration for WAN and LAN
Default gateway configuration
DNS configuration
Accessing the web interface from the LAN
Include detailed instructions for configuring the following in the web interface:
Enabling “Allow private networks” (disabling block of private/bogon networks on WAN due to lab environment requirements)
Verifying and saving interface configurations
Basic firewall rule verification (LAN to WAN allow rule)
Testing and Validation
Include a dedicated section to verify that the firewall is functioning correctly.
This section must include:
Steps to confirm LAN clients can reach the pfSense web interface
Instructions to test outbound connectivity from a LAN client (e.g., pinging an external IP such as 8.8.8.8)
Instructions to test DNS resolution from a LAN client
A method to verify that traffic is successfully passing through the firewall (e.g., using ping or curl from a client behind the firewall)
Verification that private IP ranges are allowed on the WAN interface as required for the lab environment
Expected output examples for successful tests
Troubleshooting guidance for common issues:
No WAN connectivity
DNS not resolving
LAN clients cannot access WAN
Misconfigured gateway or subnet
Web interface inaccessible
All testing steps must be clearly explained and executable by a beginner.
Formatting Requirements (Strict)
The document must be fully optimized for GitHub Wikis using standard Markdown only
Use exactly one # heading for the title
Use ## for section headings
Use ### for sub-sections
Do not use numbered lists unless absolutely necessary
Leave a blank line after every important or non-obvious step
Do not include any comments inside code blocks
Code blocks must contain only commands or configuration content
Do not use HTML or collapsible sections
Limit the guide to a maximum of 5 images and include placeholders where images should be inserted
Do not create a table of contents
Do not include any links or references containing the word “Claude”
Output Expectations
The guide must be logically structured, consistent, and production-ready
All steps must be explicit and avoid assumptions about prior knowledge
Ensure terminology is consistent throughout (WAN, LAN, gateway, etc.)
The final output should be ready to paste directly into a GitHub Wiki without modification