<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>RDP GPO for W01-DDC1 and W02-DDC1</title>
  <style>
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif;
      font-size: 16px;
      line-height: 1.6;
      color: #24292e;
      max-width: 900px;
      margin: 40px auto;
      padding: 0 20px;
    }
    h1 { font-size: 2em; border-bottom: 1px solid #eaecef; padding-bottom: 10px; margin-bottom: 16px; }
    h2 { font-size: 1.5em; border-bottom: 1px solid #eaecef; padding-bottom: 8px; margin-top: 40px; margin-bottom: 16px; }
    h3 { font-size: 1.2em; margin-top: 24px; margin-bottom: 12px; }
    p { margin: 0 0 16px; }
    hr { border: none; border-top: 1px solid #eaecef; margin: 32px 0; }
    code {
      background: #f6f8fa;
      border: 1px solid #e1e4e8;
      border-radius: 4px;
      padding: 2px 6px;
      font-family: "SFMono-Regular", Consolas, "Liberation Mono", Menlo, monospace;
      font-size: 0.9em;
    }
    pre {
      background: #f6f8fa;
      border: 1px solid #e1e4e8;
      border-radius: 6px;
      padding: 16px;
      overflow-x: auto;
      font-family: "SFMono-Regular", Consolas, "Liberation Mono", Menlo, monospace;
      font-size: 0.9em;
      line-height: 1.5;
      margin: 0 0 16px;
    }
    pre code { background: none; border: none; padding: 0; font-size: 1em; }
    ol, ul { margin: 0 0 16px; padding-left: 2em; }
    li { margin-bottom: 4px; }
    table { border-collapse: collapse; width: 100%; margin: 0 0 16px; }
    th { background: #f6f8fa; font-weight: 600; }
    th, td { border: 1px solid #e1e4e8; padding: 8px 14px; text-align: left; }
    tr:nth-child(even) td { background: #f6f8fa; }
    strong { font-weight: 600; }
    em { font-style: italic; }
  </style>
</head>
<body>

<h1>RDP GPO for W01-DDC1 and W02-DDC1</h1>

<p>This document covers the process of creating a Group Policy Object (GPO) that enables Remote Desktop Protocol (RDP) on workstations W01-DDC1 and W02-DDC1, and verifies bidirectional RDP connectivity between them.</p>

<h3>Environment</h3>

<table>
  <tr><th>Machine</th><th>IP</th><th>OS</th><th>Role</th></tr>
  <tr><td>DC01-DDC1</td><td>172.16.1.12</td><td>Windows Server 2022</td><td>Primary Domain Controller</td></tr>
  <tr><td>MGMT01-DDC1</td><td>172.16.1.14</td><td>Windows Server 2022</td><td>Windows Management</td></tr>
  <tr><td>W01-DDC1</td><td>172.16.1.124</td><td>Windows 11 Pro</td><td>Workstation 1</td></tr>
  <tr><td>W02-DDC1</td><td>172.16.1.128</td><td>Windows 11 Pro</td><td>Workstation 2</td></tr>
</table>

<hr>

<h2>Step 1 — Install GPMC on MGMT01</h2>

<p>Group Policy Management Console (GPMC) was not installed on MGMT01 by default. We installed it via PowerShell so it would appear in the Server Manager GUI.</p>

<p>On MGMT01-DDC1, we ran:</p>

<pre><code>Add-WindowsFeature GPMC</code></pre>

<p>The output confirmed:</p>
<ul>
  <li>Success: True ✅</li>
  <li>Restart Needed: No ✅</li>
  <li>Feature Result: Group Policy Management ✅</li>
</ul>

<hr>

<h2>Step 2 — Create and Link the GPO via GPMC on MGMT01</h2>

<p>We opened <strong>Server Manager → Tools → Group Policy Management</strong>, then:</p>
<ol>
  <li>Expanded <strong>Forest: degenerates.local → Domains → degenerates.local</strong></li>
  <li>Right-clicked <strong>degenerates.local</strong> → <em>Create a GPO in this domain, and Link it here...</em></li>
  <li>Named it: <code>RDP Workstations</code></li>
  <li>Clicked <strong>OK</strong></li>
</ol>

<hr>

<h2>Step 3 — Configure Security Filtering</h2>

<p>By default, GPOs apply to all Authenticated Users. We scoped this GPO to apply only to W01 and W02.</p>
<ol>
  <li>Clicked the <strong>RDP Workstations</strong> GPO → went to the <strong>Scope</strong> tab</li>
  <li>Under <strong>Security Filtering</strong>, selected <em>Authenticated Users</em> → clicked <strong>Remove</strong></li>
  <li>Clicked <strong>Add...</strong> → clicked <strong>Object Types...</strong> → checked <strong>Computers</strong> → clicked OK</li>
  <li>Typed <code>W01-DDC1</code> → clicked <strong>Check Names</strong> (it underlined when resolved) → clicked <strong>OK</strong></li>
  <li>Repeated to add <code>W02-DDC1</code></li>
  <li>Went to the <strong>Delegation</strong> tab → clicked <strong>Add...</strong> → typed <code>Authenticated Users</code> → set permission to <strong>Read</strong> → clicked OK</li>
</ol>

<p>The output confirmed:</p>
<ul>
  <li>W01-DDC1 added to Security Filtering ✅</li>
  <li>W02-DDC1 added to Security Filtering ✅</li>
  <li>Authenticated Users added with Read permission ✅</li>
</ul>

<hr>

<h2>Step 4 — Edit the GPO: Enable Remote Desktop</h2>

<p>We right-clicked <strong>RDP Workstations</strong> → clicked <strong>Edit...</strong>, then navigated to:</p>

<p><code>Computer Configuration → Policies → Administrative Templates → Windows Components → Remote Desktop Services → Remote Desktop Session Host → Connections</code></p>

<p>We double-clicked <strong>"Allow users to connect remotely by using Remote Desktop Services"</strong>, set it to <strong>Enabled</strong>, then clicked <strong>OK</strong>.</p>

<hr>

<h2>Step 5 — Edit the GPO: Disable NLA and Set RDP Security Layer</h2>

<p>NLA (Network Level Authentication) was causing authentication failures, so we had to navigate to:</p>

<p><code>Computer Configuration → Policies → Administrative Templates → Windows Components → Remote Desktop Services → Remote Desktop Session Host → Security</code></p>

<p>We made two changes:</p>
<ol>
  <li>Double-clicked <strong>"Require use of specific security layer for remote (RDP) connections"</strong> → set to <strong>Enabled</strong> → Security Layer: <strong>RDP</strong> → clicked OK</li>
  <li>Double-clicked <strong>"Require user authentication for remote connections by using Network Level Authentication"</strong> → set to <strong>Disabled</strong> → clicked OK</li>
</ol>

<p>The output confirmed:</p>
<ul>
  <li>Require use of specific security layer = Enabled (RDP) ✅</li>
  <li>Require user authentication (NLA) = Disabled ✅</li>
</ul>

<hr>

<h2>Step 6 — Edit the GPO: Add Inbound Firewall Rule for RDP</h2>

<p>Still in the GPO editor, we navigated to:</p>

<p><code>Computer Configuration → Policies → Windows Settings → Security Settings → Windows Defender Firewall with Advanced Security → Inbound Rules</code></p>

<p>We right-clicked <strong>Inbound Rules</strong> → <em>New Rule...</em>, then:</p>
<ol>
  <li>Selected <strong>Predefined</strong> → chose <strong>Remote Desktop</strong> → clicked <strong>Next</strong></li>
  <li>Left all three rules checked → clicked <strong>Next</strong></li>
  <li>Selected <strong>Allow the connection</strong> → clicked <strong>Finish</strong></li>
</ol>

<p>The output confirmed three rules were added:</p>
<ul>
  <li>Remote Desktop - User Mode (TCP-In) — Enabled, Allow ✅</li>
  <li>Remote Desktop - User Mode (UDP-In) — Enabled, Allow ✅</li>
  <li>Remote Desktop - Shadow (TCP-In) — Enabled, Allow ✅</li>
</ul>

<hr>

<h2>Step 7 — Fix Time Sync on W01 and W02</h2>

<p>Kerberos authentication requires all machines to be within 5 minutes of each other. W01 and W02 were 3 hours behind the domain controllers, which was causing all domain authentication to fail. This was the root cause of the RDP failures.</p>

<p>We ran the following on both W01-DDC1 and W02-DDC1:</p>

<pre><code>Set-TimeZone -Id "Eastern Standard Time"
w32tm /config /manualpeerlist:172.16.1.12 /syncfromflags:manual /reliable:yes /update; w32tm /resync /force
Get-Date</code></pre>

<p>The output confirmed:</p>
<ul>
  <li>W01 time synced and matched DC01 within 30 seconds ✅</li>
  <li>W02 time synced and matched DC01 within 30 seconds ✅</li>
</ul>

<hr>

<h2>Step 8 — Apply GPO on W01 and W02</h2>

<p>We ran the following on both W01-DDC1 and W02-DDC1:</p>

<pre><code>gpupdate /force</code></pre>

<p>The output confirmed:</p>
<ul>
  <li>Computer Policy update has completed successfully ✅</li>
  <li>User Policy update has completed successfully ✅</li>
</ul>

<hr>

<h2>Step 9 — Enable RDP at the Registry Level on W01 and W02</h2>

<p>The GPO Administrative Template setting does not directly write the <code>fDenyTSConnections</code> registry key. We set it manually on both machines along with enabling the firewall rules.</p>

<p>We ran the following on both W01-DDC1 and W02-DDC1:</p>

<pre><code>Set-ItemProperty -Path "HKLM:\System\CurrentControlSet\Control\Terminal Server" -Name "fDenyTSConnections" -Value 0
netsh advfirewall firewall set rule group="Remote Desktop" new enable=yes
Restart-Service TermService -Force</code></pre>

<p>The output confirmed:</p>
<ul>
  <li>fDenyTSConnections set to 0 ✅</li>
  <li>Firewall: Updated 3 rule(s) ✅</li>
  <li>TermService restarted successfully ✅</li>
</ul>

<hr>

<h2>Step 10 — Verify RDP Connectivity</h2>

<h3>W01 → W02</h3>

<p>On W01-DDC1, we ran:</p>

<pre><code>mstsc /v:w02-ddc1</code></pre>

<p>A certificate warning appeared: <em>"The identity of the remote computer cannot be verified. Do you want to connect anyway?"</em> — we clicked <strong>Yes</strong>.</p>

<p>W02's full Windows login screen appeared inside the RDP window with the title bar showing <strong>w02-ddc1</strong>. We logged in as <code>administrator@DEGENERATES</code>.</p>

<p>To verify we were truly on W02, we ran inside the RDP session:</p>

<pre><code>hostname
ipconfig</code></pre>

<p>The output confirmed:</p>
<ul>
  <li>hostname = w02-ddc1 ✅</li>
  <li>IPv4 Address = 172.16.1.128 ✅</li>
</ul>

<h3>W02 → W01</h3>

<p>From W02-DDC1, we ran:</p>

<pre><code>mstsc /v:w01-ddc1</code></pre>

<p>The same certificate warning appeared — we clicked <strong>Yes</strong>. W01's full Windows login screen appeared with the title bar showing <strong>w01-ddc1</strong>. We logged in as <code>administrator@DEGENERATES</code>.</p>

<p>The output confirmed:</p>
<ul>
  <li>RDP from W02 → W01 connected successfully ✅</li>
</ul>

<hr>

<h2>Result</h2>

<p>Bidirectional RDP connectivity between W01-DDC1 and W02-DDC1 was verified:</p>
<ul>
  <li>RDP from W01 → W02 works ✅</li>
  <li>RDP from W02 → W01 works ✅</li>
  <li>GPO <strong>RDP Workstations</strong> is linked to degenerates.local and scoped to W01 and W02 ✅</li>
  <li>Time sync between workstations and DC01 confirmed ✅</li>
</ul>

<p>Members of the domain can successfully RDP between W01-DDC1 and W02-DDC1. This satisfies requirement <strong>3.8</strong>.</p>

</body>
</html>

<img width="1458" height="392" alt="{54BD0CA8-06D2-4CA3-9151-8951574B6A51}" src="https://github.com/user-attachments/assets/9fbe6e77-0f52-499b-9714-6848ccba3b33" />
<img width="1458" height="385" alt="{77A65626-31A0-4087-B522-C11B00852138}" src="https://github.com/user-attachments/assets/7561a487-6547-4526-857a-aebe8a8181e9" />
