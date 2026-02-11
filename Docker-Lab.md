### Docker01 Configuration



### Netplan (Static IP Setup)

1. Go to the netplan folder and identify the YAML config file:

```bash
cd /etc/netplan
ls
```

2. Edit the config file (example filename may vary):

```bash
sudo vim 00-installer-config.yaml
```

3. Add your network settings in proper YAML format (example):

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens18:
      dhcp4: false
      addresses:
        - 10.0.5.12/24
      nameservers:
        search: [bran.local]
        addresses: [10.0.5.5]
      routes:
        - to: default
          via: 10.0.5.2
```

4. Apply the configuration:

```bash
sudo netplan apply
```


---

### Hostname Persistence (cloud.cfg, hostname, hosts)

1. Edit cloud-init settings so your hostname doesn’t get overwritten:

```bash
cd /etc/cloud
sudo vim cloud.cfg
```

(Enable/preserve hostname per your environment.)
2. Update the system hostname:

```bash
sudo vim /etc/hostname
```

Set it to something like:

```
docker01-bran
```

3. Update the hosts file to match the new hostname:

```bash
sudo vim /etc/hosts

---

### Misc/Pre-lab Items

* Create/verify needed **DNS records**
* Make sure you have a **named sudo user**
* Disable **remote root SSH** access
  (Conceptually the same goals as Rocky, but Ubuntu groups may differ—use `id <username>` to confirm membership.)

---

## Docker Installation (SSH in from mgmt01)

### Step 1 — Install Docker Engine

1. Refresh packages:

```bash
sudo apt update
```

2. Install prerequisites:

```bash
sudo apt install -y apt-transport-https ca-certificates curl software-properties-common
```

3. Add Docker’s GPG key:

```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```

4. Add the Docker repo (example uses focal):

```bash
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
```

5. Confirm the repo source and install Docker:

```bash
apt-cache policy docker-ce
sudo apt install -y docker-ce
```

6. Check Docker service status:

```bash
sudo systemctl status docker
```


---

### Step 2 — Run Docker Without sudo (Optional)

1. Add your user to the docker group:

```bash
sudo usermod -aG docker ${USER}
```

2. Re-load your session (log out/in) or run:

```bash
su - ${USER}
```

3. Verify:

```bash
groups
```


---

## Install Docker Compose

After Docker is installed, download and enable docker-compose:

```bash
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
docker-compose --version
```


## Hello SYS-265 Test

This pulls an image, runs a one-line command, then removes the container:

```bash
docker run --rm archlinux /bin/echo "HELLO SYS-265."
```

---

## Dockerized WordPress (Compose Stack)

### Create a working directory

```bash
mkdir ~/wordpress
cd ~/wordpress
```

### Create `docker-compose.yml`

```bash
nano docker-compose.yml
```

Paste a compose file that defines a MySQL service and a WordPress service (with port mapping to host `8080`). Example structure:

* `db` service uses `mysql:5.7`, stores data in a volume, and sets DB credentials
* `wordpress` service depends on `db`, uses `wordpress:latest`, and maps `8080:80`

Then save/exit.

### Start the containers

```bash
docker-compose up -d
```

---

### Open the Port (Firewall)

Allow TCP 8080 and reload:

```bash
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
```

---

### Access WordPress

In a browser, go to:
`http://docker01-yourname:8080`
Finish setup using the WordPress web installer. 
---

### Reflection (Example Idea)

Docker makes it possible to launch complete services (like WordPress + database) extremely quickly compared to building a full stack with multiple VMs or installing/configuring multiple services manually on one server—once the compose file is written, the stack can be up in seconds. 
