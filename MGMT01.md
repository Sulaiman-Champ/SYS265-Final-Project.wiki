# Management box 1 - Build Guide

Function: Manage AD servers and structure using tools on the VM
---

## Phase 1 - Static IP Configuration

Using control panel to modify the ethernet interface and add an IP address, MGMT01 uses the following IP address properties
```
IP: 172.16.1.14
Subnet mask: 255.255.255.0
Default Gateway: 172.16.1.2
Preferred DNS server: 172.16.1.12
Alternate DNS server: 172.16.1.13
```

---
## Phase 2 - Domain Joining

<p>We joined the domain through the Windows GUI using the following steps:</p>
<ol>
  <li>Open <strong>Settings</strong></li>
  <li>Navigate to <strong>System &rarr; About</strong></li>
  <li>Click <strong>Domain or workgroup</strong></li>
  <li>Click <strong>Change</strong></li>
  <li>Select <strong>Domain</strong> and type: <code>degenerates.local</code></li>
  <li>Click <strong>OK</strong></li>
  <li>Enter domain credentials when prompted:
    <ul>
      <li>Username: <code>administrator</code></li>
      <li>Password: (domain admin password)</li>
    </ul>
  </li>
  <li>Click <strong>OK</strong> and restart the machine when prompted</li>
</ol>

<hr>

## Phase 3 - Tools on the box

Since Management 01 is a management box to manage other servers in the Active Directory environment, as such it needs specific features and roles to do so. This is a documentation of all on the machine.

Using the Remove Roles and Features wizard, we can see the tools installed on the box:

<img width="333" height="238" alt="{C16643ED-CC4F-4F8C-9139-6CA2A693225F}" src="https://github.com/user-attachments/assets/65d13399-9c7e-40e7-8c7c-71bf313064c1" />

> roles on the mgmt 01 box

<img width="509" height="419" alt="{C895429C-ADBB-4CB0-B5DC-AFFAA5537A92}" src="https://github.com/user-attachments/assets/6baa281d-8602-4c2e-9aef-14be1d8635a2" />
<img width="192" height="19" alt="{137F0FDC-1B7D-4C81-8804-CFD2C359916A}" src="https://github.com/user-attachments/assets/118b113e-1e9e-40f4-be73-a0043983f682" />

> features on the mgmt 01 box
