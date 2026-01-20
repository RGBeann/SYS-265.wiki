

# SYS265 Tech Journal 

**Lab00: Routing and Windows**
**Name:** Bran James
**Date:** 19/01/26
**Section:** `SYS-265-01`

---

## Step 1 — Lab Goal + Network Plan

* Build routed lab network using pfSense + Windows systems
* WAN: `10.0.17.0/24 (SYS265-WAN)`
* LAN: `10.0.5.0/24 (SYS265-LAN-first.lastname)`
* fw01 (pfSense):

  * WAN: `10.0.17.107/24`
  * LAN: `10.0.5.2/24`
* Systems:

  * ad01 (Server Core): `10.0.5.5`
  * mgmt01 (Server 2019 GUI): `10.0.5.10`
  * wks01 (Windows 10): `10.0.5.100`



---

## Step 2 — Assigned WAN IP

* Found WAN IP in SYS265 assignments sheet
* My WAN IP: `10.0.17.107`

---

## Step 3 — Configure fw01 (pfSense)

* VM networking:

  * Adapter 1 → `SYS265-01-WAN`
  * Adapter 2 → `SYS265-01-LAN-yourname`
* pfSense interface config:

  * WAN = `vmx0/em0` → `10.0.17.___/24`
  * WAN gateway = `10.0.17.2`
  * LAN = `vmx1/em1` → `10.0.5.2/24`
  * IPv6 = off
  * DHCP on LAN = off
* Web UI config from wks01:

  * Go to `https://10.0.5.2`
  * Login `admin / pfsense`
  * Wizard edits:

    * hostname: `fw01-yourfirstname`
    * domain: `yourfirstname.local`
    * DNS: `8.8.8.8`
    * uncheck **Block RFC1918 Private Networks**

<img width="407" height="462" alt="image" src="https://github.com/user-attachments/assets/799c84a5-8530-43cb-b02c-1b9a204dec30" />

---

## Step 4 — Configure wks01 (Windows 10)

* VM network = LAN port group (`SYS265-A-LAN-yourname`)
* Static IPv4:

  * IP: `10.0.5.100`
  * Mask: `255.255.255.0`
  * Gateway: `10.0.5.2`
  * DNS: `10.0.5.2`
* Hostname: `wks01-yourname`
* Connectivity test:

  * ping LAN gateway
  * ping google.com

<img width="742" height="392" alt="image" src="https://github.com/user-attachments/assets/3a8eeb46-3bea-4a80-97ac-b6ac64641ca0" />

---

## Step 5 — Configure ad01 (Server Core) + Install AD DS

* Network config (via `sconfig`):

  * IP: `10.0.5.5`
  * Mask: `255.255.255.0`
  * Gateway: `10.0.5.2`
  * DNS: `10.0.5.2`
* Rename: `ad01-bran`
* Install AD DS using PowerShell
* Create forest/domain:

  * Domain: `yourfirstname.local`
* Reboot + confirm Domain Admin login works


---

## Step 6 — Configure mgmt01 (Server 2019 GUI)

* Static IPv4:

  * IP: `10.0.5.10`
  * Mask: `255.255.255.0`
  * Gateway: `10.0.5.2`
  * DNS: `10.0.5.5` (AD01 DNS)
* Rename: `mgmt01-firstname`
* Join domain: `yourfirstname.local`
* Install RSAT tools:

  * AD DS Tools
  * DNS Tools
  * DHCP Tools
  * File Services Tools
* Add `ad01` into Server Manager managed servers list

---

## Topics to Learn More About + Research

### 1) RFC1918 Blocking (pfSense WAN)

* pfSense blocks private ranges on WAN by default
* SYS265 WAN uses private IPs → must disable RFC1918 block

### 2) DNS vs Default Gateway

* Gateway = routing out of subnet
* DNS = name resolution (google.com → IP)

### 3) AD DS Forest Creation on Server Core

* Server Core = PowerShell-based administration
* Forest/domain creation controls authentication + identity management

---

## Commands Used

### pfSense (Shell)

```sh
ping google.com
```

### Windows 10 (CMD)

```bat
ping 10.0.5.2
ping google.com
ipconfig /all
```

### Windows Server Core (PowerShell)

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName yourfirstname.local
```

---

