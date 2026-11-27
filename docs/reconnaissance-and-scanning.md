# Reconnaissance, OS Fingerprinting & Port Scanning

## 1. Host Discovery & Traffic Analysis
Before targeting specific services or vulnerabilities, network discovery was performed from **Kali Linux** (`192.168.198.207`) across the virtual NAT subnet (`192.168.198.0/24`) using **Angry IP Scanner** while capturing packets on `eth0` in **Wireshark**.

Observed protocol behavior during host discovery:
- **ARP (Address Resolution Protocol):** Broadcast requests (`Who has ... Tell 192.168.198.207`) followed by unicast `ARP Reply` responses quickly mapped active hosts on the local virtual subnet, identifying **Metasploitable 2** (`192.168.198.131`) and **Windows 7** (`192.168.198.132`).
- **ICMP Echo Request / Reply:** Ping exchanges revealed initial Time-To-Live (`TTL`) indicators—`TTL=64` on responses from **Metasploitable 2** (typical of Linux) and `TTL=128` on responses from **Windows 7** (typical of Windows).
- **DNS (`PTR` queries):** Reverse DNS lookups attempted to resolve active IP addresses into hostnames for readability during enumeration[cite: 27, 28, 63].

---

## 2. Operating System Fingerprinting (Passive vs. Active)
Two complementary OS identification methods were applied and compared:

1. **Passive OS Fingerprinting (`p0f`):** Monitored network traffic on `eth0` (`p0f -i eth0`) without sending intrusive probe packets, inferring host characteristics such as a Linux `2.6.x` kernel signature on **Metasploitable 2** with minimal detection footprint[cite: 28, 29].
2. **Active OS Fingerprinting (`Nmap -O`):** Sent crafted TCP/UDP/ICMP probes against **Windows 7** (`192.168.198.132`) and matched responses against Nmap's OS fingerprint database to confirm a Microsoft Windows 7 / Server 2008 R2 family target and active ports (such as `135`, `139`, `445`, and RPC dynamic ports)[cite: 29, 30].

---

## 3. Port & Service Scanning Comparison
Service enumeration was performed on **Metasploitable 2** (`192.168.198.131`) using `Nmap -sV`, followed by targeted stealth scan experiments on port `21/tcp` (`FTP`) to evaluate packet behavior and visibility.

| Scan / Technique | Command Example | Observed Behavior & Detection Trade-off |
| :--- | :--- | :--- |
| **Version / Service Scan (`-sV`)** | `nmap -sV 192.168.198.131` | Identifies open ports and exact service banners/versions accurately, but generates noticeable traffic and handshakes that are easier to log or detect. |
| **Xmas Scan (`-sX`)** | `nmap -sX 192.168.198.131 -p 21` | Sends TCP packets with `FIN`, `PSH`, and `URG` flags set; per RFC 793 behavior on Linux/Unix-like stacks, open ports remain silent (no response) while closed ports return `RST`. |
| **FIN Scan (`-sF`)** | `nmap -sF 192.168.198.131 -p 21` | Sends `FIN`-only packets without a full TCP handshake; open ports do not reply while closed ports return `RST`, producing very low packet volume. |
| **ACK Scan (`-sA`)** | `nmap -sA 192.168.198.131 -p 21` | Sends `ACK` packets to map firewall rule filtering rather than port state directly; an `RST` response indicates the port is `unfiltered` on that path[cite: 30, 32, 34, 35, 36, 63]. |

---

## 4. Key Discovered Ports & Attack Surface (Metasploitable 2)

| Port / Proto | Service | Detected Version / Banner | Role in Lab Assessment |
| :--- | :--- | :--- | :--- |
| `21/tcp` | `ftp` | `vsftpd 2.3.4` | Backdoor vulnerability vector (`root` shell) |
| `23/tcp` | `telnet` | `Linux telnetd` | Plain-text authentication & brute-force target |
| `139/tcp` | `netbios-ssn` | `Samba smbd 3.X` | Username command execution (`usermap_script`) |
| `445/tcp` | `microsoft-ds` | `Samba smbd 3.X` | SMB file sharing & permissions context |
| `1524/tcp` | `bindshell` | `Metasploitable root shell` | Unauthenticated direct shell listener |
| `6667/tcp` | `irc` | `UnrealIRCd` | Remote code execution (`RCE`) backdoor vector[cite: 31, 37] |
