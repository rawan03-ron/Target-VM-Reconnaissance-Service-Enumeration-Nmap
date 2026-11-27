# 🔍 Offensive Reconnaissance & Service Enumeration Report (`Nmap & ARP-Scan`)

**Security Tester:** Rawan Semrin  
**Program:** NCSC — Masar Cybersecurity Training (Offensive Security & Network Reconnaissance)  
**Target Environment:** Imported `.vmdk` Virtual Machine (`192.168.145.132` — VMware NAT Subnet `192.168.145.0/24`)  
**Tooling Used:** `VMware Workstation` | `arp-scan` | `Nmap 7.95`  
**Classification:** `TLP:WHITE` — Educational & Offensive Security Portfolio Case Study  

---

## 1. Lab Deployment & Host Discovery Methodology

### 1.1 Virtual Machine Provisioning
* Imported the target `.vmdk` disk image into **VMware Workstation** on an isolated NAT network segment (`192.168.145.0/24`) alongside the **Kali Linux** attack platform (`192.168.145.130`).

<p align="center">
  <img src="images/01-vmware-target-vm-deployment.png" alt="Target Virtual Machine Imported in VMware Workstation" width="850" />
</p>

### 1.2 Active Host Discovery & MAC OUI Attribution (`arp-scan`)
Executed `sudo arp-scan -l` from Kali Linux to enumerate active Layer-2 hosts on the local NAT segment and positively identify the target virtual machine:

```bash
sudo arp-scan -l
```

* **Infrastructure Address Exclusion:** Filtered out reserved VMware NAT backbone addresses—`.1` (Host virtual adapter), `.2` (NAT Gateway/DNS), and `.254` (Virtual DHCP server).
* **MAC OUI Fingerprinting:** Isolated host **`192.168.145.132`** carrying MAC address **`00:0c:29:4b:a6:47`**, whose prefix (`00:0c:29`) maps to the registered Organizationally Unique Identifier (`OUI`) for **VMware, Inc.**, confirming the newly booted target VM.

<p align="center">
  <img src="images/02-arp-scan-host-discovery.png" alt="ARP-Scan Host Discovery and MAC OUI Identification" width="850" />
</p>
---

## 2. Service & Version Enumeration (`Nmap`)

Conducted active TCP service and version fingerprinting against `192.168.145.132` using `Nmap`:

```bash
sudo nmap -sV 192.168.145.132
```

### Discovered Open Ports & Services

| Port / Protocol | State | Service | Detected Software / Version |
| :---: | :---: | :--- | :--- |
| **`21/tcp`** | **Open** | `ftp` | `vsftpd 3.0.5` |
| **`139/tcp`** | **Open** | `netbios-ssn` | `Samba smbd 4` |
| **`445/tcp`** | **Open** | `netbios-ssn` (`microsoft-ds`) | `Samba smbd 4` |
| **`3389/tcp`** | **Open** | `ms-wbt-server` (`RDP`) | `Microsoft Terminal Service` |

<p align="center">
  <img src="images/03-nmap-service-enumeration.png" alt="Nmap Service and Version Enumeration Results" width="850" />
</p>

---

## 3. Attack Surface Analysis & Hardening Recommendations

| Exposed Service | Security Risk & Attack Vector | Recommended Remediation |
| :--- | :--- | :--- |
| **Port `21/tcp` (`vsftpd 3.0.5`)** | Cleartext file transfer protocol; misconfigured anonymous authentication (`anonymous_enable=YES`) or weak credentials allow unauthorized file read/write access and credential sniffing. | Disable Anonymous FTP login, enforce encrypted file transfers (`SFTP` over `SSH` or `FTPS`), and restrict access via host firewall ACLs. |
| **Ports `139/445/tcp` (`Samba smbd 4`)** | File-sharing services frequently targeted for unauthenticated share enumeration, null sessions, relay attacks, and legacy SMB remote code execution exploits. | Apply the latest Samba security patches, disable legacy `SMBv1`, enforce SMB packet signing, and restrict share permissions to authenticated users. |
| **Port `3389/tcp` (`RDP`)** | Remote graphical administration interface heavily targeted by automated credential stuffing, password spraying, and brute-force attacks. | Enforce strong password complexity, enable Network Level Authentication (`NLA`), require `MFA`, and place RDP behind a VPN or jump host. |
