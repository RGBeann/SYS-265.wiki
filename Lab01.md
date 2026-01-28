


# Tech Journal – Network Management Lab (SNMP Packet Capture)

## Overview
- Configure SNMP services
- Query SNMP data from nmon01
- Capture SNMP traffic on web01
- Demonstrate clear-text SNMP community string

---

## Environment
- nmon01
  - Role: SNMP client
- web01
  - Role: Linux SNMP server
- ad01
  - Role: Windows SNMP service
- SNMP version: v2c
- Community string: `SYS265`
- Network: `10.0.5.0/24`

---

## Objective (Deliverable 4)
- Capture SNMP packets on web01
- Listen on primary interface
- Filter port 161 (SNMP)
- Dump packet contents in ASCII
- Show community string in clear text

---

## Step 1 – Identify Primary Interface (web01)
- Determine active network interface
- Confirm assigned IP address

Command:
```bash
ip -br a
````

Result:

* Interface: `ens18`
* IP: `10.0.5.200/24`

<img width="324" height="41" alt="image" src="https://github.com/user-attachments/assets/29da28fe-2fd5-4542-8812-9c339a57830d" />

---

## Step 2 – Start tcpdump on web01

* Listen on primary interface
* Capture SNMP traffic
* Limit capture to 10 packets
* Display ASCII payload

Command:

```bash
sudo tcpdump -i ens18 -n -c 10 port 161 -A
```

Flags:

* `-i ens18` → interface
* `port 161` → SNMP
* `-c 10` → packet limit
* `-A` → ASCII output
* `-n` → disable DNS resolution

Expected:

* tcpdump listening on `ens18`

<img width="421" height="95" alt="image" src="https://github.com/user-attachments/assets/72f34d9b-a9f2-401d-a434-40e709a0ed3a" />

---

## Step 3 – Generate SNMP Traffic (nmon01)

* Query SNMP system values on web01
* Trigger SNMP GetRequest / GetResponse packets

Command:

```bash
snmpwalk -Os -c SYS265 -v2c web01-bran system
```

---

## Step 4 – Capture and Inspect SNMP Packets

* Observe tcpdump output
* Review ASCII packet payload
* Identify SNMP community string

Observed:

* Community string visible as:

```text
C="SYS265"
```

* SNMPv2c traffic unencrypted
* Community string transmitted in clear text



---

## Security Implications

* SNMPv1/v2c uses plaintext authentication
* Community string acts as shared secret
* Vulnerable to packet capture
* Should be restricted to trusted networks
* SNMPv3 recommended for secure environments

---

## Conclusion

* SNMP traffic successfully captured on web01
* Clear-text community string confirmed via tcpdump
* Deliverable 4 requirements met
* Demonstrates inherent security weakness of SNMPv2c

---

## Commands Used

```bash
ip -br a
sudo tcpdump -i ens18 -n -c 10 port 161 -A
snmpwalk -Os -c SYS265 -v2c web01-bran system
```


```
