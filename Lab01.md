# Tech Journal – Network Management Lab (SNMP)

---

## Lab Overview
- Configure SNMP services on fw01, web01, and ad01
- Configure nmon01 as a monitoring host
- Query SNMP system values from nmon01
- Capture SNMP traffic and analyze security implications

---

## Lab Topology
- fw01
  - Platform: pfSense
  - Role: Firewall with SNMP enabled
- web01
  - Platform: Linux
  - IP: 10.0.5.200/24
  - Role: SNMP server
- ad01
  - Platform: Windows Server
  - Role: SNMP service + AD
- nmon01
  - Platform: Linux
  - IP: 10.0.5.11/24
  - Role: SNMP monitoring client
- SNMP Version: v2c
- Community String: `SYS265`

---

## Prerequisites
- web01 configured with static IP and hostname
- Active Directory functional
- DNS name resolution working
- SSH access to Linux systems
- Administrative access to Windows systems

---

## Configure SNMP on fw01 (pfSense)
- Enable SNMP daemon
- Set polling port to 161
- Configure system location
- Configure system contact (user name)
- Set read community string
- Bind SNMP to LAN interface only
- Enable required SNMP modules

Settings:
- Community string: `SYS265`
- Interface binding: LAN
- Traps: disabled

📸 Screenshot:
- pfSense SNMP Daemon configuration page showing enabled settings

---

## Restart SNMP Service on fw01
- Apply configuration changes
- Restart SNMP daemon from pfSense services menu

📸 Screenshot:
- SNMP service restart confirmation

---

## Configure nmon01
- Assign static IP: `10.0.5.11/24`
- Configure DNS server
- Add domain search suffix
- Set hostname
- Create named sudo user
- Disable root SSH login
- Manage via SSH from MGMT01

📸 Screenshot:
- nmon01 network configuration / hostname

---

## Install SNMP Client on nmon01
- Install SNMP utilities package

Command:
```bash
sudo yum install net-snmp-utils
````

📸 Screenshot:

* Successful SNMP utilities installation

---

## Deliverable 1 – Query fw01 from nmon01

* Verify reverse DNS resolution
* Query SNMP system values

Commands:

```bash
nslookup 10.0.5.2
snmpwalk -Os -c SYS265 -v2c fw01-hermione system
```

Observed:

* sysDescr
* sysName
* sysLocation
* sysContact
* sysUpTime

📸 Screenshot:

* nslookup output
* snmpwalk output showing fw01 system values

---

## Install SNMP Server on web01

* Install SNMP daemon and utilities

Command:

```bash
sudo yum install net-snmp net-snmp-utils
```

📸 Screenshot:

* SNMP packages installed on web01

---

## Configure SNMP on web01

* Backup default snmpd.conf
* Replace with minimal configuration
* Configure read-only community
* Set system location and contact

Configuration:

```conf
agentAddress udp:161
rocommunity SYS265
syslocation Lab
syscontact root@localhost
```

📸 Screenshot:

* `/etc/snmp/snmpd.conf` with final configuration

---

## Enable and Verify SNMP on web01

* Start SNMP daemon
* Enable service at boot
* Allow SNMP through firewall

Commands:

```bash
sudo systemctl enable --now snmpd
sudo firewall-cmd --add-service=snmp --permanent
sudo firewall-cmd --reload
```

📸 Screenshot:

* snmpd service running
* firewall SNMP rule enabled

---

## Deliverable 2 – Query web01 from nmon01

* Verify reverse DNS
* Query SNMP system values

Commands:

```bash
nslookup 10.0.5.200
snmpwalk -Os -c SYS265 -v2c web01-bran system
```

📸 Screenshot:

* nslookup output
* snmpwalk output from web01

---

## Install SNMP Service on ad01

* Install SNMP Service feature
* Install SNMP WMI Provider

Tool:

* Server Manager (from MGMT01)

📸 Screenshot:

* Windows Features showing SNMP Service installed

---

## Enable Remote Management on ad01

* Identify firewall restriction error
* Enable required firewall rule group
* Allow Remote Event Log Management

Command:

```powershell
Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True
```

📸 Screenshot:

* PowerShell command enabling firewall rules

---

## Configure SNMP Security on ad01

* Add read-only community string
* Restrict SNMP queries to nmon01 only
* Disable access from other hosts

Settings:

* Community: `SYS265`
* Rights: READ ONLY
* Accepted hosts: nmon01

📸 Screenshot:

* SNMP Service Security Properties window

---

## Restart SNMP Service on ad01

* Apply configuration changes
* Restart SNMP service

📸 Screenshot:

* SNMP service restarted on ad01

---

## Query ad01 from nmon01

* Query full SNMP tree
* Count returned values
* Query system group

Commands:

```bash
snmpwalk -Os -c SYS265 -v2c ad01-hermione | wc -l
snmpwalk -Os -c SYS265 -v2c ad01-hermione system
```

Observed:

* 11,843 SNMP values returned

📸 Screenshot:

* SNMP line count
* SNMP system output

---

## Deliverable 4 – Capture SNMP Packets (nmon01 → web01)

* Identify primary interface on web01
* Capture SNMP traffic on port 161
* Dump packet payload in ASCII

Commands:

```bash
ip -br a
sudo tcpdump -i ens18 -n -c 10 port 161 -A
```

* Generate traffic from nmon01:

```bash
snmpwalk -Os -c SYS265 -v2c web01-bran system
```

Observed:

* Community string visible in ASCII:

```text
C="SYS265"
```

📸 Screenshot:

* tcpdump output showing clear-text community string

---

## Security Observations

* SNMPv2c transmits community strings in plaintext
* Packet capture exposes authentication data
* SNMPv2c acceptable only on trusted networks
* SNMPv3 recommended for encryption and authentication

---

## Conclusion

* SNMP successfully configured across all systems
* nmon01 able to query fw01, web01, and ad01
* tcpdump confirmed clear-text SNMP traffic
* Lab objectives and all deliverables completed

---

## Commands Summary

```bash
nslookup <IP>
snmpwalk -Os -c SYS265 -v2c <host> system
sudo tcpdump -i ens18 -n -c 10 port 161 -A
```

