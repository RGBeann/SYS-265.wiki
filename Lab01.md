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

<img width="598" height="275" alt="image" src="https://github.com/user-attachments/assets/74e68f87-83c4-4b6b-a5aa-9e319da067b0" />
<img width="585" height="274" alt="image" src="https://github.com/user-attachments/assets/0506f2ad-8359-4932-86a4-10c7e65fffdb" />

---

## Restart SNMP Service on fw01
- Apply configuration changes
- Restart SNMP daemon from pfSense services menu


---

## Configure nmon01
- Assign static IP: `10.0.5.11/24`
- Configure DNS server
- Add domain search suffix
- Set hostname
- Create named sudo user
- Disable root SSH login
- Manage via SSH from MGMT01

<img width="337" height="293" alt="image" src="https://github.com/user-attachments/assets/683f3b84-0caa-460f-9404-edcb4c7aa9e2" />

---

## Install SNMP Client on nmon01
- Install SNMP utilities package

Command:
```bash
sudo yum install net-snmp-utils
````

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

<img width="202" height="65" alt="image" src="https://github.com/user-attachments/assets/170184a2-2fb8-432b-8002-1ba1bfd97cfc" />



---

## Install SNMP Server on web01

* Install SNMP daemon and utilities

Command:

```bash
sudo yum install net-snmp net-snmp-utils
```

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

<img width="308" height="158" alt="image" src="https://github.com/user-attachments/assets/b38870c4-c86f-4da8-9bad-815e8b3874d2" />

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
<img width="485" height="142" alt="image" src="https://github.com/user-attachments/assets/c2747909-1e40-4d46-939b-26b34f81c3b6" />
---

## Deliverable 2 – Query web01 from nmon01

* Verify reverse DNS
* Query SNMP system values

Commands:

```bash
nslookup 10.0.5.200
snmpwalk -Os -c SYS265 -v2c web01-bran system
```


---

## Install SNMP Service on ad01

* Install SNMP Service feature
* Install SNMP WMI Provider

Tool:

* Server Manager (from MGMT01)

<img width="392" height="278" alt="image" src="https://github.com/user-attachments/assets/13141263-0470-4d1b-8a4c-10b9c34a30ea" />

---

## Enable Remote Management on ad01

* Identify firewall restriction error
* Enable required firewall rule group
* Allow Remote Event Log Management

Command:

```powershell
Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True
```


---

## Configure SNMP Security on ad01

* Add read-only community string
* Restrict SNMP queries to nmon01 only
* Disable access from other hosts

Settings:

* Community: `SYS265`
* Rights: READ ONLY
* Accepted hosts: nmon01

<img width="200" height="239" alt="image" src="https://github.com/user-attachments/assets/0ebb02da-ea3b-42ad-a16e-d2b642fde14e" />

---

## Restart SNMP Service on ad01

* Apply configuration changes
* Restart SNMP service

<img width="313" height="196" alt="image" src="https://github.com/user-attachments/assets/c5f80c3a-741a-4b2b-9ed2-ff7a12cb8a40" />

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


<img width="358" height="36" alt="image" src="https://github.com/user-attachments/assets/2b58b03b-47ec-4e6a-8ba3-349422ae6d8d" />
<img width="614" height="88" alt="image" src="https://github.com/user-attachments/assets/8e846df1-0bd5-46da-bd5a-0acc704e78c3" />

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

<img width="407" height="125" alt="image" src="https://github.com/user-attachments/assets/8bb7990a-cc84-4a19-9e3f-0ccd16bc9740" />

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

