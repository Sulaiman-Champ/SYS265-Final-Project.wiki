<h1>Corporate Wallpaper GPO for W01-DDC1, W02-DDC1, and MGMT01-DDC1</h1>

<p>This document covers the process of creating a Group Policy Object (GPO) that applies a corporate wallpaper to W01-DDC1, W02-DDC1, and MGMT01-DDC1.</p>

<h3>Environment</h3>

<table>
  <tr><th>Machine</th><th>IP</th><th>OS</th><th>Role</th></tr>
  <tr><td>MGMT01-DDC1</td><td>172.16.1.14</td><td>Windows Server 2022</td><td>Windows Management</td></tr>
  <tr><td>W01-DDC1</td><td>172.16.1.124</td><td>Windows 11 Pro</td><td>Workstation 1</td></tr>
  <tr><td>W02-DDC1</td><td>172.16.1.128</td><td>Windows 11 Pro</td><td>Workstation 2</td></tr>
</table>

<hr>

<h2>Step 1 — Download the Wallpaper Image on MGMT01</h2>

<p>We downloaded a wallpaper image from <strong>https://unsplash.com</strong> on MGMT01-DDC1 and saved it to the Desktop.</p>

<hr>

<h2>Step 2 — Create and Share the Corporate Wallpaper Folder on MGMT01</h2>

<p>We created a new folder on MGMT01 to host the wallpaper image and shared it so all domain machines could access it.</p>

<ol>
  <li>Opened <strong>File Explorer</strong> on MGMT01-DDC1</li>
  <li>Navigated to <strong>C:\</strong></li>
  <li>Right-clicked → <em>New → Folder</em> → named it <code>Corporate Wallpaper</code></li>
  <li>Right-clicked the folder → <strong>Properties → Sharing tab → Advanced Sharing</strong></li>
  <li>Checked <strong>Share this folder</strong> — share name auto-filled as <code>Corporate Wallpaper</code></li>
  <li>Clicked <strong>Permissions</strong> → confirmed <strong>Everyone</strong> has <strong>Read</strong> access → clicked OK</li>
  <li>Clicked <strong>Apply</strong> then <strong>OK</strong></li>
</ol>

<p>The output confirmed:</p>
<ul>
  <li>Folder created at <code>C:\Corporate Wallpaper</code> ✅</li>
  <li>Share name: Corporate Wallpaper ✅</li>
  <li>Everyone: Read permission ✅</li>
  <li>State: Shared ✅</li>
</ul>

<hr>

<h2>Step 3 — Copy and Rename the Wallpaper Image</h2>

<p>We copied the downloaded wallpaper image into <code>C:\Corporate Wallpaper</code> on MGMT01 and renamed it to simplify the GPO path.</p>

<ol>
  <li>Copied the downloaded image into <code>C:\Corporate Wallpaper\</code></li>
  <li>Right-clicked the image → <strong>Rename</strong> → renamed it to <code>wallpaper.jpg</code></li>
</ol>

<p>The network path for the image is:</p>

<pre><code>\\MGMT01-DDC1\Corporate Wallpaper\wallpaper.jpg</code></pre>

<hr>

<h2>Step 4 — Create and Link the GPO via GPMC on MGMT01</h2>

<p>We opened <strong>Server Manager → Tools → Group Policy Management</strong>, then:</p>
<ol>
  <li>Expanded <strong>Forest: degenerates.local → Domains → degenerates.local</strong></li>
  <li>Right-clicked <strong>degenerates.local</strong> → <em>Create a GPO in this domain, and Link it here...</em></li>
  <li>Named it: <code>Corporate Wallpaper</code></li>
  <li>Clicked <strong>OK</strong></li>
</ol>

<hr>

<h2>Step 5 — Configure Security Filtering</h2>

<p>We scoped the GPO to apply only to W01, W02, and MGMT01, and also added Domain Users so the user-based wallpaper setting would apply correctly.</p>

<ol>
  <li>Clicked the <strong>Corporate Wallpaper</strong> GPO → went to the <strong>Scope</strong> tab</li>
  <li>Under <strong>Security Filtering</strong>, removed <em>Authenticated Users</em></li>
  <li>Clicked <strong>Add...</strong> → clicked <strong>Object Types...</strong> → checked <strong>Computers</strong> → clicked OK</li>
  <li>Added <code>W01-DDC1</code>, <code>W02-DDC1</code>, and <code>MGMT01-DDC1</code></li>
  <li>Also added <code>Domain Users</code> — required because the wallpaper setting is under User Configuration</li>
  <li>Went to the <strong>Delegation</strong> tab → added <strong>Authenticated Users</strong> with <strong>Read</strong> permission</li>
  <li>Also added <strong>Domain Users</strong> with <strong>Read</strong> permission on the Delegation tab</li>
</ol>

<p>The output confirmed:</p>
<ul>
  <li>W01-DDC1 — Read from Security Filtering ✅</li>
  <li>W02-DDC1 — Read from Security Filtering ✅</li>
  <li>MGMT01-DDC1 — Read from Security Filtering ✅</li>
  <li>Domain Users — Read from Security Filtering ✅</li>
  <li>Authenticated Users — Read (Delegation) ✅</li>
  <li>Domain Users — Read (Delegation) ✅</li>
</ul>

<hr>

<h2>Step 6 — Edit the GPO: Configure Desktop Wallpaper</h2>

<p>We right-clicked <strong>Corporate Wallpaper</strong> → clicked <strong>Edit...</strong>, then navigated to:</p>

<p><code>User Configuration → Policies → Administrative Templates → Desktop → Desktop</code></p>

<p>We double-clicked <strong>Desktop Wallpaper</strong> and made the following changes:</p>
<ol>
  <li>Set to <strong>Enabled</strong></li>
  <li>Wallpaper Name: <code>\\MGMT01-DDC1\Corporate Wallpaper\wallpaper.jpg</code></li>
  <li>Wallpaper Style: <strong>Fill</strong></li>
  <li>Clicked <strong>OK</strong></li>
</ol>

<p>The output confirmed:</p>
<ul>
  <li>Desktop Wallpaper = Enabled ✅</li>
  <li>Wallpaper path set to network share ✅</li>
  <li>Wallpaper Style = Fill ✅</li>
</ul>

<hr>

<h2>Step 7 — Apply GPO on W01, W02, and MGMT01</h2>

<p>We ran the following on W01-DDC1, W02-DDC1, and MGMT01-DDC1:</p>

<pre><code>gpupdate /force</code></pre>

<p>Then logged off and logged back on each machine.</p>

<p>The output confirmed:</p>
<ul>
  <li>Computer Policy update has completed successfully ✅</li>
  <li>User Policy update has completed successfully ✅</li>
</ul>

<hr>

<h2>Result</h2>

<p>The corporate wallpaper was successfully applied to all three machines:</p>
<ul>
  <li>W01-DDC1 — corporate wallpaper applied ✅</li>
  <li>W02-DDC1 — corporate wallpaper applied ✅</li>
  <li>MGMT01-DDC1 — corporate wallpaper applied ✅</li>
</ul>

<p>The GPO <strong>Corporate Wallpaper</strong> is linked to degenerates.local and scoped to W01, W02, and MGMT01.

**Corporate Wallpaper on MGMT01-DDC1**
<img width="1920" height="1080" alt="{BD836873-04B3-4C7D-A6A1-107354D3DD00}" src="https://github.com/user-attachments/assets/146fdb53-1b91-47ff-bcbd-15b3b1d46a9e" />
**Corporate Wallpaper on W01-DDC1**
<img width="1920" height="1080" alt="{205460A1-6B29-4968-BCCE-95FBAC99CA79}" src="https://github.com/user-attachments/assets/db69995c-31ef-46ad-82cd-cd04687a004c" />
**Corporate Wallpaper on W02-DDC1**
<img width="1920" height="1080" alt="{404ED326-95B4-4259-A6D2-373D0D2AD8D7}" src="https://github.com/user-attachments/assets/d61d754d-28c4-4da5-ac10-3517fd1391fb" />
