# Docker CMS — Build Guide
 
Ubuntu Server 22.04 CLI, no GUI. Host: `docker01-ddc1` (`172.16.1.5`) — Dockerized Grav CMS accessible at `http://172.16.1.5:8080`.
 
---
 
## Phase 1 — Static IP Configuration
 
Navigate to the netplan configuration directory and list the config file present:
 
```bash
cd /etc/netplan
ls
```
 
Open the config file with sudo vim and replace its contents with the following yaml, substituting `ens18` with your actual interface name if different:
 
```yaml
network:
    ethernets:
        ens18:
          dhcp4: false
          addresses:
              - 172.16.1.5/24
          routes:
            - to: default
              via: 172.16.1.2
          nameservers:
            addresses:
              - 172.16.1.12
              - 172.16.1.13
            search:
              - degenerates.local
```
 
Apply the configuration:
 
```bash
sudo netplan apply
```
 
Verify the address is applied and the gateway is reachable:
 
```bash
ip a
ping 172.16.1.2
```
 
---
 
## Phase 2 — Hostname Configuration
 
### cloud.cfg
 
Navigate to `/etc/cloud` and open `cloud.cfg` with sudo vim. Find the `preserve_hostname` line and set it to `true` so cloud-init does not reset the hostname on reboot:
 
```yaml
preserve_hostname: true
```
 
### Hostname and Hosts File
 
Set the system hostname:
 
```bash
sudo vim /etc/hostname
```
 
Replace the contents with:
 
```
docker01-ddc1
```
 
Open the hosts file and update the 127.0.1.1 line to match:
 
```bash
sudo vim /etc/hosts
```
 
```
127.0.0.1   localhost
127.0.1.1   docker01-ddc1
```
 
Reboot for all changes to take effect:
 
```bash
sudo reboot
```
 
After reboot, confirm the hostname is set correctly:
 
```bash
hostname
```
 
---
 
## Phase 3 — Miscellaneous Pre-Configuration
 
### DNS Records
 
Add an A record for `docker01-ddc1` pointing to `172.16.1.5` on DC01-DDC1:
 
```powershell
Add-DnsServerResourceRecordA -Name "docker01-ddc1" -ZoneName "degenerates.local" -IPv4Address "172.16.1.5"
```
 
Verify resolution from the domain:
 
```powershell
Resolve-DnsName docker01-ddc1.degenerates.local
```
 
### Named Sudo User
 
Check the sudo group ID on the Ubuntu host to confirm it is group 27:
 
```bash
id
getent group sudo
```
 
Create a named admin user and add them to the sudo group:
 
```bash
sudo useradd -m -G sudo -s /bin/bash <username>
sudo passwd <username>
```
 
Confirm group membership:
 
```bash
groups <username>
```
 
### Disable Remote Root SSH
 
Open the SSH daemon config:
 
```bash
sudo vim /etc/ssh/sshd_config
```
 
Set the following line:
 
```
PermitRootLogin no
```
 
Restart SSH to apply:
 
```bash
sudo systemctl restart ssh
```
 
---
 
## Phase 4 — Docker Installation
 
### Install Dependencies
 
Update existing packages:
 
```bash
sudo apt update
```
 
Install prerequisite packages:
 
```bash
sudo apt install apt-transport-https ca-certificates curl software-properties-common
```
 
Add Docker's official GPG key:
 
```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```
 
Add the Docker repository to APT sources:
 
```bash
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
```
 
Verify the installation source is set to the Docker repository:
 
```bash
apt-cache policy docker-ce
```
 
Install Docker:
 
```bash
sudo apt install docker-ce
```
 
Confirm Docker is running:
 
```bash
sudo systemctl status docker
```
 
<img width="1217" height="252" alt="{9F1375FD-0FD2-4AF0-B30B-E6B749394851}" src="https://github.com/user-attachments/assets/84de5edf-10e3-4362-b5af-8c072db817f1" />
 
### Run Docker Without Sudo
 
Add your user to the docker group:
 
```bash
sudo usermod -aG docker ${USER}
```
 
Apply the new group membership without logging out:
 
```bash
su - ${USER}
```
 
Confirm the docker group is present:
 
```bash
groups
```
 
---
 
## Phase 5 — Deploy Grav CMS
 
Pull the Grav image and start the container, binding port 8080 on the host to port 80 in the container with a persistent volume:
 
```bash
docker run -d -p 8080:80 -v grav_site:/var/www/html getgrav/grav
```
 
Confirm the container is running:
 
```bash
docker ps
```
 
<img width="1212" height="76" alt="{A4707269-5FAD-4DAB-8DBD-5342D1AD4C52}" src="https://github.com/user-attachments/assets/be26d498-4e73-4f8c-b175-731f1db6edbc" />
 
Grav is now accessible in a browser at:
 
```
http://172.16.1.5:8080
```
 
Navigate to the admin panel, create an admin account, and configure the homepage. The `home.md` page content can be placed at `user/pages/01.home/home.md` inside the container volume.
 
To copy a local markdown file into the running container:
 
```bash
docker cp home.md $(docker ps -q):/var/www/html/user/pages/01.home/home.md
```
 
<img width="1272" height="708" alt="{F2E9FD2D-F6E2-4E6E-A232-13D14BD46969}" src="https://github.com/user-attachments/assets/2fe0410c-88ef-4223-9f8f-3756310a116e" />
 
---
 
## RVTM — Requirement 7: Docker CMS
 
Install Docker and a wiki or application of choice on the Docker host. WordPress is not permitted.
 
### Test Procedure
 
From the Docker host, confirm Docker is installed and the container is running:
 
```bash
docker --version
systemctl status docker
docker ps
```
 
Confirm the image in use is not WordPress:
 
```bash
docker inspect $(docker ps -q) | grep Image
```
 
From W1, W2, or MGMT1, confirm the CMS is reachable in a browser at `http://172.16.1.5:8080`, or confirm from the command line:
 
```bash
curl -I http://172.16.1.5:8080
```
 
### Expected Results
 
| # | Test | Expected |
|---|---|---|
| 1 | `docker ps` on host | Grav container listed and Up |
| 2 | Browser access from W1 | Page loads at `http://172.16.1.5:8080` |
| 3 | Image is not WordPress | `docker inspect` confirms Grav image |
 