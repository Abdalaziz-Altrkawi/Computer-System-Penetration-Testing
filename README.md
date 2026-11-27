# Computer-System-Penetration-Testing
End-to-end grey-box penetration testing simulation across Linux servers and Windows hosts, covering enumeration, exploitation, privilege escalation, and defensive remediation.


# 🛡️ Computer System Penetration Testing — Enterprise Lab Simulation

## 📌 Project Overview
A comprehensive **Grey-Box Penetration Testing** engagement conducted within an isolated multi-host virtualized enterprise environment (VMware). The objective was to evaluate the security posture of Linux servers and Windows workstations, identify misconfigurations and exploitable vulnerabilities, demonstrate post-exploitation impact, and provide actionable remediation strategies.

---

## 🎯 Scope & Lab Architecture
- **Assessment Type:** Grey-Box Penetration Testing
- **Target Environment:** Isolated Virtual Network (Linux Servers & Windows Hosts)
- **Methodology:** PTES (Penetration Testing Execution Standard) & MITRE ATT&CK Framework

### Attack Lifecycle Covered:
1. **Reconnaissance & Enumeration:** Network discovery, service versioning, and attack surface mapping.
2. **Vulnerability Analysis:** Identifying weak credentials, outdated services, and system misconfigurations.
3. **Exploitation:** Gaining initial footholds across server-side, kernel-side, and client-side vectors.
4. **Post-Exploitation & Privilege Escalation:** Credential dumping, local privilege escalation (Linux/Windows), and persistence analysis.
5. **Reporting & Remediation:** Risk scoring (CVSS), MITRE ATT&CK mapping, and step-by-step hardening guides.

---

## 🛠️ Tools & Technologies Used
- **Reconnaissance & Scanning:** `Nmap`, `Gobuster`, `ffuf`
- **Exploitation & Post-Exploitation:** `Metasploit Framework`, `SearchSploit`, custom `Python` & `PowerShell` scripts
- **Traffic & Protocol Analysis:** `Wireshark`
- **Environment:** `Kali Linux`, `Windows`, `Linux Server`, `VMware`

---

## 📊 Key Findings Summary (Sample Matrix)

| ID | Vulnerability / Finding | Target OS | Severity | MITRE ATT&CK Technique | Remediation Summary |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **F-01** | Privilege Escalation via Misconfigured Permissions / Service | Linux | **Critical** | `T1068` / `T1548` | Enforce least privilege & restrict sudoers/SUID binaries |
| **F-02** | Cleartext / Weak Credential Exposure & Dumping | Windows | **High** | `T1003` (OS Credential Dumping) | Enable Credential Guard & enforce strong password policies |
| **F-03** | Unpatched Network Service / Client-Side Vector | Linux / Win | **High** | `T1190` / `T1203` | Apply vendor security patches & disable legacy protocols |

---

## 📂 Repository Structure
- 📄 `Technical_Report/` — Full step-by-step technical walkthrough, PoCs, and remediation steps.
- 📄 `Scripts_and_Payloads/` — Automation scripts and sanitized proof-of-concept payloads used during testing.
- 🖼️ `Evidence_Screenshots/` — Visual proof of enumeration, initial access, and privilege escalation.
- 🗺️ `MITRE_ATTACK_Mapping.md` — Mapping of executed attack paths to defensive countermeasures.

---

## ⚠️ Disclaimer
> **Educational & Authorized Lab Use Only:** All testing, payloads, and techniques documented in this repository were executed strictly within an isolated, self-hosted virtual lab environment for academic and defensive research purposes.
