# Local Privilege Escalation & Post-Exploitation Analysis

## 1. Context & Objective
After establishing an initial Meterpreter session on the Windows 7 target (`192.168.198.132` / lab host in `192.168.198.0/24`) via the client-side `reverse_https` payload over port `443`, execution initially ran under the current user's context rather than full system authority[cite: 54, 57, 59]. In modern Windows environments, User Account Control (UAC) and privilege boundaries restrict standard or non-elevated sessions from modifying core system settings or accessing protected credential stores directly[cite: 59, 67].

The objective of this phase was to evaluate local privilege escalation (`BypassUAC` and `getsystem`) and compare system capabilities before and after elevation[cite: 59, 60, 61].

---

## 2. Privilege Escalation Workflow (`BypassUAC` & `getsystem`)

1. **Background Initial Session:** Moved the active user-level Meterpreter session to the background using `background`[cite: 59].
2. **Select UAC Bypass Module:** Loaded `exploit/windows/local/bypassuac` inside the Metasploit Framework[cite: 59].
3. **Configure Target Session & Listener:** Set `SESSION` to the active session ID and configured `LHOST` (`192.168.198.207`) to receive the elevated callback[cite: 59, 60].
4. **Execute & Obtain Elevated Session:** Ran `exploit` to trigger a UAC-bypass path (such as abusing auto-elevation behavior tied to trusted Windows executables/registry paths) and open a new Meterpreter session with elevated administrative context[cite: 59, 60, 67].
5. **Elevate to `SYSTEM`:** Executed `getsystem` inside the session to reach `NT AUTHORITY\SYSTEM`, verified via `getuid` and inspecting `C:\Windows\System32`[cite: 60].
6. **Credential Dump Verification:** Executed `run post/windows/gather/hashdump` to inspect local account hashes and password hints in the isolated lab environment[cite: 60].

---

## 3. Before vs. After Privilege Escalation

| Comparison Aspect | Before `BypassUAC` & Elevation | After `BypassUAC` & `getsystem` |
| :--- | :--- | :--- |
| **Identity (`getuid`)** | Standard / current user context | `NT AUTHORITY\SYSTEM` |
| **Control Level** | Restricted user space | Full system / kernel-level control context |
| **Memory & Process Access** | Restricted from privileged memory/injection | Capable of process/memory operations in elevated context |
| **`hashdump` Execution** | Fails (`Access Denied`) due to insufficient privileges | Succeeds in dumping local account hashes/hints |[cite: 59, 60, 61, 67]

---

## 4. Technical Takeaways & Defensive Controls
- **Auto-Elevation & Registry Trust:** Techniques such as `BypassUAC` highlight risks when trusted binaries or auto-elevation paths interact with user-writable registry locations (`HKCU`) or weak privilege separation[cite: 59, 67].
- **Protected Credential Stores:** Reading local password hashes (`SAM` / credential memory) requires elevated privileges (`SeDebugPrivilege` / `SYSTEM` access), which is why blocking privilege escalation prevents full local credential compromise[cite: 61, 67].
- **Mitigation:** Enforce the Principle of Least Privilege, restrict access to sensitive registry keys, keep Windows systems patched, and deploy Endpoint Detection and Response (EDR) monitoring for suspicious child processes, registry modifications, and memory/credential access[cite: 67, 70].
