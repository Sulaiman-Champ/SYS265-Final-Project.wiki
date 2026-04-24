<h2>Final Version Requirements</h2>
<table border="1" cellpadding="6" cellspacing="0">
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
      <td>1</td>
      <td>Redundant AD - turn off DC1 or DC2, manage AD and login via W1+W2+MGMT1</td>
      <td>Logan</td>
      <td><a href="https://github.com/Sulaiman-Champ/SYS265-Final-Project/wiki/AD-DS-Setup---Redundancy">AD DS Setup & Redundancy Documentation</a></td>
      <td>Shut down DC1/DC2 one at a time, verify login still works</td>
      <td><a href="https://drive.google.com/file/d/1ZxvKFfakUpNtaJcm37ktRLtPfbHU_Fow/view?usp=sharing">Test Video</td>
      <td>Complete</td>
    </tr>
    <tr>
      <td>2</td>
      <td>DHCP1 and DHCP2 redundant - ipconfig /release and /renew from W1</td>
      <td>Milo</td>
      <td><a href="https://github.com/Sulaiman-Champ/SYS265-Final-Project/wiki/DHCP01-&-DHCP02-Docs">DHCP01 & DHCP02 Documentation</a></td>
      <td>Turn off DHCP1 or 2, run release/renew on W1</td>
      <td><a href="https://drive.google.com/file/d/14DcCgRtRrfxzTj7YeiISpjNi42AjXnWx/view?usp=sharing">Test Video</a></td>
      <td>Complete</td>
    </tr>
    <tr>
      <td>3</td>
      <td>MGMT2 Ansible controls entire domain except Windows WKS and FW</td>
      <td>Milo</td>
      <td><a href="https://github.com/Sulaiman-Champ/SYS265-Final-Project/wiki/MGMT02"> Mgmt02 Notes</a> </td>
      <td>Run interactive commands against all Linux nodes</td>
      <td><a href="https://drive.google.com/file/d/1UguEJv3Qd3Mt-Q_rJ0BmJjDWUuQG_8LJ/view?usp=sharing">Test Video</a></td>
      <td>Complete</td>
    </tr>
    <tr>
      <td>4</td>
      <td>Util provisioned with new app via MGMT2 and Ansible playbook</td>
      <td>Milo</td>
      <td><a href="https://github.com/Sulaiman-Champ/SYS265-Final-Project/tree/main/ansible/prometheus">Prometheus Scripts</a></td>
      <td>Run playbook, verify app installed on Util</td>
      <td><a href="https://drive.google.com/file/d/1Lw689RPzxR4qMmRnW6znAuAz0XhtNuo3/view?usp=sharing">Test Video</a></td>
      <td>Complete</td>
    </tr>
    <tr>
      <td>5</td>
      <td>All Windows systems and at least 1 Linux system joined to degenerates.local domain</td>
      <td>Milo, Logan, and Sulaiman</td>
      <td><a href="https://github.com/Sulaiman-Champ/SYS265-Final-Project/wiki/All-Windows-systems-and-at-least-1-Linux-system-joined-to-degenerates.local-domain">All Systems Joined to Domain</a></td>
      <td>Run Get-ADComputer -Filter * on DC1</td>
      <td><a href="https://drive.google.com/file/d/1DjdXn12VJFZFcRGaep1JOmk6GO35_nBr/view?usp=sharing">Test Video</td>
      <td>Complete</td>
    </tr>
    <tr>
      <td>6</td>
      <td>AD security group linux-admins can sudo to root on Linux system</td>
      <td>Sulaiman</td>
      <td><a href="https://github.com/Sulaiman-Champ/SYS265-Final-Project/wiki/Creating-an-AD-security-group-called-linux%E2%80%90admins">linux-admins Documentation</a></td>
      <td>Login as linux-admins member, run sudo su</td>
      <td><a href="https://drive.google.com/file/d/1IPdppCQXTiISUjAFDH0KN1nSgeUA5rM5/view?usp=drive_link">Test Video</a></td>
      <td>Complete</td>
    </tr>
    <tr>
      <td>7</td>
      <td>Docker installed with wiki/app of choice (NOT WordPress)</td>
      <td>Logan</td>
      <td><a href="https://github.com/Sulaiman-Champ/SYS265-Final-Project/wiki/Docker">Docker Documentation</td>
      <td>Browse to Docker app in browser</td>
      <td><a href="https://drive.google.com/file/d/1tJaXUYo1ak4WWoMEVqQ1cuM2ARmXnthY/view?usp=sharing">Test Video</td>
      <td>Complete</td>
    </tr>
    <tr>
      <td>8</td>
      <td>GPO - W1 and W2 can remote desktop between one another</td>
      <td>Sulaiman</td>
      <td><a href="https://github.com/Sulaiman-Champ/SYS265-Final-Project/wiki/Creating-a-Domain-Group-Policy-that-allows-W1---W2-to-remote-desktop-between-one-another">RDP GPO Documentation</a></td>
      <td>RDP from W1 to W2 and vice versa <code>mstsc /v:w02-ddc1</code> on W01-DDC1 & <code>mstsc /v:w01-ddc1</code> on W02-DDC1</td>
      <td><a href="https://drive.google.com/file/d/12QjveM0Jdui1FL1bdbe1WZnaLqTrFzuk/view?usp=drive_link">Test Video</a></td>
      <td>Complete</td>
    </tr>
    <tr>
      <td>9</td>
      <td>GPO - Corporate wallpaper applied to W1+W2+MGMT1</td>
      <td>Sulaiman</td>
      <td><a href="https://github.com/Sulaiman-Champ/SYS265-Final-Project/wiki/Creating-a-Domain-Group-Policy-that-applies-corporate-wallpaper-to-W1---W2---MGMT1">Corporate Wallpaper GPO Documentation</a></td>
      <td>Login and verify wallpaper on each machine</td>
      <td><a href="https://drive.google.com/file/d/1izOwJ5y1CcIA3WJueDVLZgE2_D3e4QSZ/view?usp=drive_link">Test Video</a></td>
      <td>Complete</td>
    </tr>
    <tr>
      <td>10</td>
      <td>GPO - W1 and W2 profiles and home directories moved to DFS share</td>
      <td>Logan</td>
      <td><a href="https://github.com/Sulaiman-Champ/SYS265-Final-Project/wiki/DFS-Shares">DFS Documentation</td>
      <td>Login as domain user, verify profile stored on DFS</td>
      <td><a href="https://drive.google.com/file/d/1VabrZ1syLwFjiI03tFiPc_t9sVA4F01n/view?usp=sharing">Test Video</td>
      <td>Complete</td>
    </tr>
    <tr>
      <td>11</td>
      <td>Ansible installs an apt-package</td>
      <td>Milo</td>
      <td><a href="https://github.com/Sulaiman-Champ/SYS265-Final-Project/blob/main/ansible/installs/apt_install.yml">Annotated Playbook</a></td>
      <td>Run playbook, verify package installed on Ubuntu system</td>
      <td><a href="https://drive.google.com/file/d/1b97PKj90eUg-nKmdJ_NR43t9hy0-mgSA/view?usp=sharing">Test Video</a></td>
      <td>Complete</td>
    </tr>
    <tr>
      <td>12</td>
      <td>Ansible installs a new YUM package</td>
      <td>Milo</td>
      <td><a href="https://github.com/Sulaiman-Champ/SYS265-Final-Project/wiki/Invalid-YUM-Request"> Explaination </a></td>
      <td>N/A</td>
      <td></td>
      <td>Invalid Request</td>
    </tr>
    <tr>
      <td>13</td>
      <td>Ansible adds a new Linux local user (SSH or password)</td>
      <td>Milo</td>
      <td><a href="https://github.com/Sulaiman-Champ/SYS265-Final-Project/blob/main/ansible/installs/add_user.yml">Annotated Playbook</a></td>
      <td>Run playbook, SSH into system as new user</td>
      <td><a href="https://drive.google.com/file/d/1y-U4-MY4O7gYGX6FFbqcAO7LYMqvtlWm/view?usp=sharing">Test Video</a></td>
      <td>Complete</td>
    </tr>
    <tr>
      <td>14</td>
      <td>Ansible adds a new Windows domain user</td>
      <td>Milo</td>
      <td><a href="https://github.com/Sulaiman-Champ/SYS265-Final-Project/blob/main/ansible/windows/dom_user.yml">Annotated Playbook</a></td>
      <td>Run the playbook and verify user in AD with Get-ADUser</td>
      <td><a href="https://drive.google.com/file/d/1rorVDLPweHijGB7gsr8uT349MujmcmEs/view?usp=sharing">Test Video</a></td>
      <td>Complete</td>
    </tr>
  </tbody>
</table>