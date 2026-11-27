# Lab Setup & Virtual Network Architecture

## 1. Purpose & Isolation Principles
To simulate realistic grey-box penetration testing scenarios safely and deterministically, all experiments were conducted inside an isolated **VMware Workstation** virtual environment. Network isolation was enforced to:
- Prevent attack traffic or scan noise from leaving the lab and affecting external or local physical hosts.
- Keep target systems within a controlled virtual subnet for repeatable testing.
- Maintain a clean baseline across server-side, kernel-side, and client-side attack scenarios[cite: 19, 22, 23].

---

## 2. Virtual Machines & Roles

| Machine Name | Role in Lab | Operating System | Default Credentials / Notes |
| :--- | :--- | :--- | :--- |
| **Kali Linux** | Offensive testing platform | Kali Linux (Debian-based VM) | `kali` / `kali` (Pre-built VMware image)[cite: 19, 21] |
| **Metasploitable 2** | Server-side target host | Linux (intentionally vulnerable lab VM) | `msfadmin` / `msfadmin` (CLI)[cite: 19, 21] |
| **Windows 7** | Endpoint / Kernel & Client-side target | Windows 7 x64 (installed from ISO) | Configured for lab testing; firewall toggled per scenario[cite: 19, 21, 54] |

---

## 3. Virtual Network Configuration (NAT)
All virtual machines were attached to the **VMware NAT** virtual network (`VMnet8`, DHCP enabled) to balance internal reachability with isolation:
- **Security Isolation:** Prevents direct exposure of virtual targets to external networks and keeps hostile test packets contained within the virtual lab.
- **Internal Subnet Communication:** Places the attacker and target VMs on the same virtual subnet (`192.168.198.0/24`) so discovery, scanning, and exploitation traffic route cleanly.
- **Controlled Outbound Access:** Allows the Kali Linux attacker VM to access outbound updates when needed without exposing vulnerable victim VMs directly to external networks[cite: 21, 22, 23].

---

## 4. Step-by-Step Setup & Hardening Notes per Scenario

### Hypervisor & NAT Setup
1. Install **VMware Workstation** and open **Edit → Virtual Network Editor**[cite: 20].
2. Configure the NAT adapter (`VMnet8`) with **DHCP** enabled over the virtual subnet[cite: 20].

### Attacker & Victim VMs
1. **Kali Linux:** Extract the pre-built archive, open the `.vmx` file in VMware, allocate CPU/RAM resources, and set the network adapter to **NAT**[cite: 21].
2. **Metasploitable 2:** Extract the pre-built VM archive, open `Metasploitable.vmx`, allocate modest RAM (e.g., `512 MB–1 GB`), and set the network adapter to **NAT**[cite: 21].
3. **Windows 7:** Create a new VM from the Windows 7 ISO (minimum `20 GB` disk, `2 GB` RAM in initial setup), complete installation, and set the network adapter to **NAT**. For baseline reachability and direct network exploit testing, Windows Firewall was disabled and automatic updates were kept off; for the client-side evasion test, Windows Firewall was re-enabled to evaluate inbound blocking versus outbound `HTTPS` (`443`) traffic[cite: 21, 54].

---

## 5. Post-Setup Connectivity Verification
After starting the virtual machines and confirming NAT assignment, connectivity was verified using `ping` from **Kali Linux** (`192.168.198.207`) toward both targets (`192.168.198.131` for **Metasploitable 2** and `192.168.198.132` for **Windows 7**), confirming `0%` packet loss and establishing the baseline network map prior to scanning[cite: 24, 27].
