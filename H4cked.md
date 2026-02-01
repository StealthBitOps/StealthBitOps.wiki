---
#### 🧭 Objectives
- Investigate a compromised web server and identify the specific attack vector.
- Apply forensic techniques to uncover malicious activity and lateral movement.
- Practise real-world incident response by reclaiming a compromised system.

#### 🧠 Skills Explorations
- Analysing brute-force attacks and credential theft.
- Identifying and hijacking web-based backdoors and reverse shells.
- Manual enumeration and privilege escalation via `sudo`.
- Persistence detection, including the identification of kernel-level rootkits.

#### 🛠️ Tools Overview
- `Nmap` & `Hydra` – For service discovery and authentication testing.
- `Netcat` – For establishing and managing reverse shell connections.
- `Python3` – For TTY shell stabilisation and interactive sessions.
- `FTP` – For file system interaction and payload deployment.

#### 🔄 Steps to Remember (_Incident Response Flow_)
1. **Initial Access** – Review logs to identify how the attacker breached the FTP service.
2. **Enumeration** – Map the file system to locate uploaded malicious scripts and backdoors.
3. **Payload Hijacking** – Modify the attacker's own tools to regain a foothold on the system.
4. **Privilege Escalation** – Escalate from a standard user to root to regain full control.
5. **Persistence Analysis** – Identify rootkits and secure the system against future breaches.

---
## ✅ Summary
This room shifts focus from simple scanning to active investigation, guiding you through a realistic breach and recovery scenario.

By replicating the attacker's methodology—from the initial brute-force entry to the deployment of the Reptile rootkit—it reinforces manual analysis and system recovery skills. This hands-on approach is essential for rounding out the expertise required for both offensive and defensive security roles.

---
> ← [Back to Home](Home) | [Next → TryHackMe Labs: C2Carnage](C2Carnage)