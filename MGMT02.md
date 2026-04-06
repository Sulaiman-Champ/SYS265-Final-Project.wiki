Create a step-by-step technical guide in Markdown for setting up a management server on Ubuntu Server (minimal / core installation). The instructions must be extremely detailed and written for someone who may not already know the steps. 
The management server has the following services installed:
Anisble
ssh
And they are configured in the following way:
Ansible is run through a deployer account created by a script linked below (make the spot available for the link) which has passwordless sudo and key based login to all the nodes, configured by the following scripts (link the personal key creator script and the pushing public key to the hosts script)

Make a basic configuration table includes the OS: Ubuntu Server core, Networking: 172.16.1.20/24, Hostname: MGMT02-ddc1, dns 172.16.1.12 172.16.1.13, services SSH and Ansible, 

Create the doc in the following format: