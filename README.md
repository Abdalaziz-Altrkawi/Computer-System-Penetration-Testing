# Computer-System-Penetration-Testing
End-to-end grey-box penetration testing simulation across Linux servers and Windows hosts, covering enumeration, exploitation, privilege escalation, and defensive remediation.


# 🛡️ Computer System Penetration Testing — Virtual Lab Simulation

An end-to-end **Grey-Box Penetration Testing** academic and practical lab project simulating multi-tier cyberattacks across **Server-Side**, **Kernel-Side**, and **Client-Side** vectors within an isolated **VMware Workstation** network.

---

## 🎯 Lab Architecture & Scope

- **Offensive Platform:** Kali Linux (`192.168.198.207`)
- **Server Target:** Metasploitable 2 (`Linux`, `192.168.198.131`)
- **Endpoint Target:** Windows 7 x64 (`192.168.198.132`)
- **Network Isolation:** VMware NAT virtual network (`192.168.198.0/24`) to prevent external traffic leakage

---

## 🔍 Phases & Technical Highlights

### 1. Reconnaissance, OS Fingerprinting & Packet Analysis
- Active host discovery via **Angry IP Scanner** and traffic inspection via **Wireshark** (`ARP`, `ICMP` with `TTL=64` for Linux vs. `TTL=128` for Windows, and `DNS` PTR queries).
- Passive OS fingerprinting (`p0f`) and active OS/service detection (`Nmap -O`, `Nmap -sV`).
- Stealth vs. noisy port scanning analysis on port `21` (`-sX` Xmas Scan, `-sF` FIN Scan, `-sA` ACK Scan) and packet behavior evaluation.

### 2. Server-Side Exploitation (Metasploitable 2)
- **Port 21 (`vsftpd 2.3.4`):** Exploited backdoor mechanism to obtain root access (`uid=0(root)`).
- **Port 6667 (`UnrealIRCd`):** Exploited remote code execution vulnerability and inspected system/process state (`uname -a`, `ps aux`).
- **Port 139 (`Samba`):** Exploited username command execution (`usermap_script`) and examined `/etc/shadow` access impact.
- **Port 1524 (`Bindshell`):** Demonstrated direct unauthenticated shell exposure via `Netcat`.
- **Port 23 (`Telnet`):** Executed dictionary brute-force attacks with **Hydra** and analyzed plain-text small-packet traffic in **Wireshark**.

### 3. Kernel-Side & Client-Side Exploitation (Windows 7)
- **Kernel-Side (`MS17-010` / `CVE-2017-0143` - EternalBlue):** Verified vulnerability using Nmap NSE (`--script vuln`) and simulated SMBv1 kernel memory corruption to achieve `NT AUTHORITY\SYSTEM` when inbound SMB is reachable.
- **Client-Side (`msfvenom` + Social Engineering):** Generated a Windows `reverse_https` payload over port `443` and delivered it via **Apache2** to evaluate outbound encrypted traffic behavior when host firewall rules block direct inbound exploits.

### 4. Post-Exploitation & Privilege Escalation
- Evaluated privilege differences between standard user context and elevated/SYSTEM context.
- Demonstrated **UAC Bypass** and `getsystem` escalation followed by local credential hash extraction (`hashdump`) and memory/privilege analysis.

---

## 📊 Summary Matrix of Attack Vectors

| Vector / Technique | Target | Primary Port | Initial / Escalated Access | Detection / Operational Notes |
| :--- | :--- | :--- | :--- | :--- |
| `vsftpd 2.3.4` Backdoor | Metasploitable 2 | `21/tcp` | `root` | Immediate root shell via backdoor trigger |
| `UnrealIRCd` RCE | Metasploitable 2 | `6667/tcp` | `root` / service user | Remote command execution & reverse shell |
| `Samba` Usermap | Metasploitable 2 | `139/tcp` | `root` | Command injection via unsanitized input |
| `Bindshell` | Metasploitable 2 | `1524/tcp` | `root` | Unauthenticated direct shell exposure |
| `Telnet` Brute Force | Metasploitable 2 | `23/tcp` | `msfadmin` (user) | High traffic volume; plain-text protocol; no lockout |
| `EternalBlue` (`MS17-010`) | Windows 7 | `445/tcp` | `NT AUTHORITY\SYSTEM` | Kernel-level SMBv1 exploit; blocked by active firewall |
| `msfvenom` Reverse HTTPS | Windows 7 | `443/tcp` | User → `SYSTEM` (via UAC/escalation) | Relies on user interaction; blends with outbound HTTPS |

---

## 🛡️ Key Defensive Recommendations

- **Patch & Vulnerability Management:** Promptly patch critical vulnerabilities (such as `MS17-010`) and retire end-of-life/vulnerable software.
- **Protocol Hardening:** Replace insecure plain-text protocols (`Telnet`, unencrypted `FTP`) with encrypted alternatives (`SSH`, `SFTP`).
- **Authentication & Access Controls:** Enforce account lockout policies, MFA, least privilege, and strict permissions on sensitive registry/system paths.
- **Defense-in-Depth & Monitoring:** Combine network segmentation and firewalling with host **EDR**, behavioral traffic monitoring, and regular security awareness training.

---

## 📂 Repository Structure

- `docs/` — Detailed technical walkthroughs across lab setup, reconnaissance, exploitation, and defense.
- `evidence/` — Organized lab screenshots and packet/terminal captures.
- `report/` — Academic project documentation.

---

## ⚠️ Disclaimer

> **Authorized Lab & Educational Use Only:** All testing and analysis documented in this repository were conducted strictly inside a self-contained, isolated virtual lab environment for educational and defensive security purposes.
