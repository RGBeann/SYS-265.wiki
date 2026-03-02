# Software Deployment via GPO – Tech Journal

**Course:** SYS-255
**Environment:** AD01, MGMT01, WKS01
**Domain:** `bran.local`

---

# 1️⃣ Creating an OU via PowerShell

From **MGMT01**, I used PowerShell remoting to AD01.

```powershell
Enter-PSSession AD01
Import-Module ActiveDirectory

$domain = (Get-ADDomain).DistinguishedName

New-ADOrganizationalUnit -Name "Software Deploy" `
-Path $domain `
-ProtectedFromAccidentalDeletion $false
```

### Result

A new OU named **Software Deploy** was created under the domain root.

---

# 2️⃣ Moving Items to a New OU (PowerShell)

To move WKS01 and my user account:

```powershell
$targetOU = "OU=Software Deploy,$domain"

Get-ADUser -Identity "bran.james" |
Move-ADObject -TargetPath $targetOU

Get-ADComputer -Identity "WKS01-BRAN" |
Move-ADObject -TargetPath $targetOU
```

### Result

* User account moved successfully
* Computer object moved successfully

---

# 3️⃣ Deleting an OU via PowerShell

The Test OU could not initially be deleted due to protection settings.

### Step 1 – Identify the OU

```powershell
Get-ADOrganizationalUnit -Filter 'Name -like "Test*"' `
-SearchBase $domain |
Select Name, DistinguishedName
```

### Step 2 – Remove Protection

```powershell
Set-ADOrganizationalUnit `
-Identity "OU=Test OU,DC=bran,DC=local" `
-ProtectedFromAccidentalDeletion $false
```

### Step 3 – Delete OU

```powershell
Remove-ADOrganizationalUnit `
-Identity "OU=Test OU,DC=bran,DC=local" `
-Recursive -Confirm:$false
```

### Result

Test OU successfully deleted.

---

# 4️⃣ Deploying Software via GPO

## Step 1 – Create File Share

On MGMT01:

* Created folder: `C:\Software`
* Created SMB Share named: **Software**
* Placed `putty-installer.msi` inside
* Granted permissions to:

  * Domain Users
  * Domain Computers (critical for computer-based install)

UNC Path:

```
\\mgmt01-bran\Software\putty-installer.msi
```

---

## Step 2 – Create GPO

In **Group Policy Management**:

* Created GPO: `Deploy SW`
* Linked to **Software Deploy OU**

Path:

```
Computer Configuration
→ Policies
→ Software Settings
→ Software Installation
```

Added new package:

```
\\mgmt01-bran\Software\putty-installer.msi
```

Deployment type:

```
Assigned
```

---

# 5️⃣ Successful Troubleshooting Process

This lab required significant troubleshooting.

## 🔴 Issue #1 – Software Deployment Count = 0

Root Cause:
The MSI was originally added using a local path:

```
C:\Users\bran.james-adm\Downloads\putty-installer.msi
```

This prevented WKS01 from accessing the installer.

### Fix:

* Removed package
* Re-added using UNC path:

```
\\mgmt01-bran\Software\putty-installer.msi
```

---

## 🔴 Issue #2 – Share Access Denied

Root Cause:
Only Domain Users had permissions.
Software installs run under the **computer account (WKS01$)**.

### Fix:

Added:

```
Domain Computers
```

To BOTH:

* Share Permissions
* NTFS Security Permissions

---

## 🔴 Issue #3 – Event Log Not Appearing

PuTTY successfully installed, but filtering was incorrect.

Software deployment logs may appear in:

```
Windows Logs → Application
```

OR

```
Applications and Services Logs
→ Microsoft
→ Windows
→ GroupPolicy
→ Operational
```

Correct filtering was required to locate the install event.

---

# 6️⃣ Searching the Event Log Using PowerShell

## Search Application Log

```powershell
Get-EventLog -LogName Application `
-Source "Application Management Group Policy"
```

## Search Using Get-WinEvent

```powershell
Get-WinEvent -LogName Application |
Where-Object {$_.Message -like "*PuTTY*"} |
Select TimeCreated, ProviderName, Id, Message
```

## Search GroupPolicy Operational Log

```powershell
Get-WinEvent -LogName "Microsoft-Windows-GroupPolicy/Operational" |
Where-Object {$_.Message -like "*install*"} |
Select TimeCreated, Id, Message
```

---

# 7️⃣ Final Verification

On WKS01:

```powershell
Get-WmiObject -Class Win32_Product |
Where-Object {$_.Name -like "*PuTTY*"}
```

Result:

```
PuTTY release 0.83 (64-bit)
```

Event Viewer confirmed:

> “The install of application PuTTY release 0.83 (64-bit) from policy Deploy SW succeeded.”

---

# Key Lessons Learned

* GPO software deployment requires a UNC path
* Software installs run as the computer account
* Both Share AND NTFS permissions must allow Domain Computers
* Deployment Count = 0 indicates MSI was unreachable
* Event log filtering can hide valid events
* Software installs only occur during startup
