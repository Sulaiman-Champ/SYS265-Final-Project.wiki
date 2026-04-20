## Docker01 Configuration

The new VM on your system will be CLI Ubuntu, so new commands will be required to do things we have done previously

You will need to figure out how to:
* use netplan to configure a static IP address using /etc/neplan/00-installer-config.yaml
* update cloud.cfg to save the new hostname
* update hostname, host file

### Netplan:
1. ubuntu uses a yaml config file for IP routing, so by navigating to /etc/netplan/
2. when in the directory, run ls to view the name of the config file
3. use sudo vim to edit the file with yaml formatting to add configuration for the interface your VM has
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
4. Using sudo netplan apply you can lock in your configuration

### Hostname (cloud.cfg, hostname, host file)
1. Navigate to /etc/cloud 
2. Using sudo vim cloud.cfg edit the configuration file to preserve hostname
3. cd .. and ls
4. seeing the file hostname, sudo vim and change the one line in the file to docker01-logan
5. do the same for the hosts file

### Misc Configuration Pre Lab stuff
* DNS records
* Named sudo user
> same as rocky except different user groups, use ID on admin account to figure it out (sudo group 27)
* Disable remote root SSH

### Docker Install

#### Step 1 — Installing Docker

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

Add Docker repository to APT sources:
```bash
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
```

Verify installation source:
```bash
apt-cache policy docker-ce
```

Install Docker:
```bash
sudo apt install docker-ce
```

Check Docker status:
```bash
sudo systemctl status docker
```

#### Step 2 — Executing Docker Without Sudo (Optional)

Add your user to the docker group:
```bash
sudo usermod -aG docker ${USER}
```

Apply group membership (log out and back in, or run):
```bash
su - ${USER}
```

Verify group membership:
```bash
groups
```