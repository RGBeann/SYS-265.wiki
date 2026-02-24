
---

# 🔧 Automation with Ansible Lab – GitHub Wiki Documentation

*(SYS Admin Lab – Controller, Linux & Windows Automation)*

## 📌 Lab Overview

This lab demonstrates automation of a heterogeneous environment using Ansible on Ubuntu to manage both Linux and Windows hosts (controller, ansible1, ansible2, mgmt01, and wks01) as required in the Automation with Ansible assignment .

Environment Network:

* controller: 10.0.5.90
* ansible1: 10.0.5.91
* ansible2: 10.0.5.92
* mgmt01: 10.0.5.10
* wks01: 10.0.5.152

---

# 🖥️ 1. Installing Ansible on the Controller (Ubuntu)

## Step 1: Update system

```bash
sudo apt update
sudo apt upgrade -y
```

## Step 2: Install required packages

(From the lab instructions page 3)

```bash
sudo apt install ansible sshpass python3-paramiko -y
```

## Step 3: Verify installation

```bash
ansible --version
```

---

# 👤 2. Linux Host Preparation (Controller, ansible1, ansible2)

## Step 1: Create deployer user (on all Linux machines)

```bash
sudo adduser deployer
sudo usermod -aG sudo deployer
```

## Step 2: Allow passwordless sudo

Create sudoers file:

```bash
sudo nano /etc/sudoers.d/sys265
```

Add:

```bash
deployer ALL=(ALL) NOPASSWD: ALL
```

---

# 🔑 3. SSH Key Authentication Setup (Passwordless SSH)

## Step 1: Switch to deployer on controller

```bash
sudo su - deployer
```

## Step 2: Generate SSH key

```bash
ssh-keygen -t rsa
```

## Step 3: Copy key to Linux hosts

```bash
ssh-copy-id deployer@ansible1-bran
ssh-copy-id deployer@ansible2-bran
```

## Step 4: Test passwordless SSH

```bash
ssh deployer@ansible1-bran
ssh deployer@ansible2-bran
```

---

# 📁 4. Ansible Directory Structure

Created on controller:

```bash
mkdir -p ~/ansible/roles
cd ~/ansible
nano inventory.txt
```

---

# 📋 5. Inventory File Configuration

### inventory.txt

```ini
ansible1-bran

[webmin]
ansible2-bran

[windows]
mgmt01-bran ansible_user=bran.james-adm@bran.local ansible_password=YOURPASSWORD
wks01-bran ansible_user=champuser ansible_password=YOURPASSWORD

[windows:vars]
ansible_connection=ssh
ansible_shell_type=powershell
ansible_shell_executable=powershell.exe
ansible_ssh_common_args='-o StrictHostKeyChecking=no'
```

This follows the lab requirement to:

> “add a new group called windows with mgmt01-yourname as the host… and include the variables associated with that group [windows:vars]” 

---

# 🪟 6. Preparing Windows Hosts (mgmt01 & wks01)

## Step 1: Install OpenSSH Server (PowerShell as Admin)

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
```

## Step 2: Set PowerShell as Default SSH Shell

```powershell
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```

(Required per Windows automation section of the lab PDF) 

---

# 🔐 7. Accept SSH Host Keys (Fix sshpass Error)

```bash
ssh-keyscan -H mgmt01-bran wks01-bran >> ~/.ssh/known_hosts
```

OR manually:

```bash
ssh bran.james-adm@mgmt01-bran
ssh champuser@wks01-bran
```

---

# 📡 8. Testing Connectivity (Required Deliverables)

## Ping Windows hosts with Ansible

```bash
ansible windows -i inventory.txt -m win_ping
```

Expected success output:

```
"ping": "pong"
```

(This satisfies Deliverable 10 & 11 in the lab) 

---

# 📦 9. Windows Software Deployment Playbook (win_chocolatey)

## Create playbook file

```bash
nano roles/windows_software.yml
```

### windows_software.yml

```yaml
---
- name: Install software on Windows hosts
  hosts: windows
  gather_facts: false

  tasks:
    - name: Ensure Chocolatey is installed
      win_chocolatey:
        name: chocolatey
        state: present

    - name: Install Notepad++
      win_chocolatey:
        name: notepadplusplus
        state: present
```

(Uses win_chocolatey module as specified in the lab software deployment section) 

---

# ▶️ 10. Running the Playbook

```bash
ansible-playbook -i inventory.txt roles/windows_software.yml
```

---

# 🧾 11. Verifying Installed Packages (Deliverable 13)

SSH into mgmt01:

```bash
ssh bran.james-adm@mgmt01-bran
```

Then run:

```powershell
choco list
```

Notepad++ should appear in the installed packages list.

---

# 📎 12. Files Uploaded to GitHub Repo

Include:

* inventory.txt
* roles/windows_software.yml
* ansible.cfg (if used)
* screenshots of deliverables

Recommended repo structure:

```
ansible-lab/
│
├── inventory.txt
├── ansible.cfg
├── roles/
│   ├── webmin.yml
│   └── windows_software.yml
└── README.md
```

---



