<h1>Requirements Verification Traceability Matrix (RVTM)</h1>

<p><a href="/Sulaiman-Champ/SYS265-Final-Project/wiki/Home">← Home</a></p>

<h2>Milestone 1 Requirements</h2>

<table>
  <thead>
    <tr>
      <th>Req #</th>
      <th>Description</th>
      <th>Deployed By</th>
      <th>Documentation</th>
      <th>Test Procedure</th>
      <th>Test Video</th>
      <th>Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1.1</td>
      <td>Routing works - systems can talk to one another</td>
      <td></td>
      <td></td>
      <td>Ping between systems</td>
      <td></td>
      <td>In Progress</td>
    </tr>
    <tr>
      <td>1.2</td>
      <td>Routing works - systems can route to the internet</td>
      <td></td>
      <td></td>
      <td>Ping 8.8.8.8 from each system</td>
      <td></td>
      <td>In Progress</td>
    </tr>
    <tr>
      <td>1.3</td>
      <td>Domain users are created</td>
      <td></td>
      <td></td>
      <td>Run Get-ADUser -Filter * on DC1</td>
      <td></td>
      <td>In Progress</td>
    </tr>
    <tr>
      <td>1.4</td>
      <td>WKS1 and WKS2 are domain joined</td>
      <td></td>
      <td></td>
      <td>Run whoami /fqdn on W1 and W2</td>
      <td></td>
      <td>In Progress</td>
    </tr>
    <tr>
      <td>1.5</td>
      <td>Redundant ADDS - turn off DC1, domain services still work</td>
      <td></td>
      <td></td>
      <td>Shut down DC1, login via W1+W2+MGMT1</td>
      <td></td>
      <td>In Progress</td>
    </tr>
    <tr>
      <td>1.6</td>
      <td>Redundant ADDS - turn off DC2, domain services still work</td>
      <td></td>
      <td></td>
      <td>Shut down DC2, login via W1+W2+MGMT1</td>
      <td></td>
      <td>In Progress</td>
    </tr>
  </tbody>
</table>

<h2>Milestone 2 Requirements</h2>

<table>
  <thead>
    <tr>
      <th>Req #</th>
      <th>Description</th>
      <th>Deployed By</th>
      <th>Documentation</th>
      <th>Test Procedure</th>
      <th>Test Video</th>
      <th>Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>2.1</td>
      <td>Redundant DHCP - DHCP1 and DHCP2 provide services to LAN</td>
      <td></td>
      <td></td>
      <td>Check IP assignment from both servers</td>
      <td></td>
      <td>In Progress</td>
    </tr>
    <tr>
      <td>2.2</td>
      <td>Redundant DHCP - turn off DHCP1, W1 can still get IP</td>
      <td></td>
      <td></td>
      <td>Shut down DHCP1, run ipconfig /release and /renew on W1</td>
      <td></td>
      <td>In Progress</td>
    </tr>
    <tr>
      <td>2.3</td>
      <td>Redundant DHCP - turn off DHCP2, W1 can still get IP</td>
      <td></td>
      <td></td>
      <td>Shut down DHCP2, run ipconfig /release and /renew on W1</td>
      <td></td>
      <td>In Progress</td>
    </tr>
    <tr>
      <td>2.4</td>
      <td>Ansible controller (MGMT2) configured and controlling domain</td>
      <td></td>
      <td></td>
      <td>Run interactive Ansible command against all nodes</td>
      <td></td>
      <td>In Progress</td>
    </tr>
    <tr>
      <td>2.5</td>
      <td>Util is domain joined</td>
      <td></td>
      <td></td>
      <td>Run realm list on Util</td>
      <td></td>
      <td>In Progress</td>
    </tr>
    <tr>
      <td>2.6</td>
      <td>MGMT02 configured as Ansible controller</td>
      <td></td>
      <td></td>
      <td>Run ansible --version on MGMT2</td>
      <td></td>
      <td>In Progress</td>
    </tr>
  </tbody>
</table>

<h2>Final Project Requirements</h2>

<table>
  <thead>
    <tr>
      <th>Req #</th>
      <th>Description</th>
      <th>Deployed By</th>
      <th>Documentation</th>
      <th>Test Procedure</th>
      <th>Test Video</th>
      <th>Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>3.1</td>
      <td>Redundant AD - turn off DC1 or DC2, manage AD and login via W1+W2+MGMT1</td>
      <td></td>
      <td></td>
      <td>Shut down DC1/DC2 one at a time, verify login still works</td>
      <td></td>
      <td>In Progress</td>
    </tr>
    <tr>
      <td>3.2</td>
      <td>DHCP1 and DHCP2 redundant - ipconfig /release and /renew from W1</td>
      <td></td>
      <td></td>
      <td>Turn off DHCP1 or 2, run release/renew on W1</td>
      <td></td>
      <td>In Progress</td>
    </tr>
    <tr>
      <td>3.3</td>
      <td>MGMT2 Ansible controls entire domain except Windows WKS and FW</td>
      <td></td>
      <td></td>
      <td>Run interactive commands against all Linux nodes</td>
      <td></td>
      <td>In Progress</td>
    </tr>
    <tr>
      <td>3.4</td>
      <td>Util provisioned with new app via MGMT2 and Ansible playbook</td>
      <td></td>
      <td></td>
      <td>Run playbook, verify app installed on Util</td>
      <td></td>
      <td>In Progress</td>
    </tr>
    <tr>
      <td>3.5</td>
      <td>All Windows systems and at least 1 Linux system joined to groupname.local domain</td>
      <td></td>
      <td></td>
      <td>Run Get-ADComputer -Filter * on DC1</td>
      <td></td>
      <td>In Progress</td>
    </tr>
    <tr>
      <td>3.6</td>
      <td>AD security group linux-admins can sudo to root on Linux system</td>
      <td></td>
      <td></td>
      <td>Login as linux-admins member, run sudo su</td>
      <td></td>
      <td>In Progress</td>
    </tr>
    <tr>
      <td>3.7</td>
      <td>Docker installed with wiki/app of choice (NOT WordPress)</td>
      <td></td>
      <td></td>
      <td>Browse to Docker app in browser</td>
      <td></td>
      <td>In Progress</td>
    </tr>
    <tr>
      <td>3.8</td>
      <td>GPO - W1 and W2 can remote desktop between one another</td>
      <td></td>
      <td></td>
      <td>RDP from W1 to W2 and vice versa</td>
      <td></td>
      <td>In Progress</td>
    </tr>
    <tr>
      <td>3.9</td>
      <td>GPO - Corporate wallpaper applied to W1+W2+MGMT1</td>
      <td></td>
      <td></td>
      <td>Login and verify wallpaper on each machine</td>
      <td></td>
      <td>In Progress</td>
    </tr>
    <tr>
      <td>3.10</td>
      <td>GPO - W1 and W2 profiles and home directories moved to DFS share</td>
      <td></td>
      <td></td>
      <td>Login as domain user, verify profile stored on DFS</td>
      <td></td>
      <td>In Progress</td>
    </tr>
    <tr>
      <td>3.11</td>
      <td>Ansible installs an apt-package</td>
      <td></td>
      <td></td>
      <td>Run playbook, verify package installed on Ubuntu system</td>
      <td></td>
      <td>In Progress</td>
    </tr>
    <tr>
      <td>3.12</td>
      <td>Ansible installs a yum package</td>
      <td></td>
      <td></td>
      <td>Run playbook, verify package installed on RockyOS system</td>
      <td></td>
      <td>In Progress</td>
    </tr>
    <tr>
      <td>3.13</td>
      <td>Ansible adds a new Linux local user (SSH or password)</td>
      <td></td>
      <td></td>
      <td>Run playbook, SSH into system as new user</td>
      <td></td>
      <td>In Progress</td>
    </tr>
    <tr>
      <td>3.14</td>
      <td>Ansible adds a new Windows domain user</td>
      <td></td>
      <td></td>
      <td>Run playbook, verify user in AD with Get-ADUser</td>
      <td></td>
      <td>In Progress</td>
    </tr>
  </tbody>
</table>