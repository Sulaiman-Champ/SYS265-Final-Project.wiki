## This page will be used for citation. 
### Prompts were optimized with the use of ChatGPT, and pages were created with Claude

DHCP Page: 
<code>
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
</code>