---
#### 🧭 Objectives
- Learn how to escalate privileges on compromised Linux systems through methodical analysis.
- Identify misconfigurations, weak permissions, and exploitable binaries.
- Practise manual and automated enumeration techniques to uncover escalation vectors.

#### 🧠 Skills Explored
- **Preparation:** Stabilising shells for better interaction.
  - `python3 -c 'import pty; pty.spawn("/bin/bash")'`
- **System Identification:** Gathering OS and Kernel details.
  - Commands: `hostname`, `uname -a`, `cat /proc/version`, `cat /etc/issue`
- **Process & Environment Analysis:** Identifying running services and path configurations.
  - Commands: `ps aux`, `env`, `echo $PATH`
- **User & Group Audit:** Reviewing user context and historical activity.
  - Commands: `id`, `whoami`, `history`
  - Files: `/etc/passwd`, `/etc/group`, `/etc/shadow`
- **Network Enumeration:** Discovering internal services and open ports.
  - Commands: `netstat -ano`, `netstat -plntu`
- **Permissions & Capabilities:** Finding SUID files and granular privileges.
  - Commands: `find / -perm -u=s -type f 2>/dev/null`, `getcap -r / 2>/dev/null`
- **Automated Tasks & NFS:** Analysing scheduled jobs and network shares.
  - Files: `/etc/crontab`, `/etc/exports`
- **Credential Recovery:** Exfiltrating and cracking password hashes.
  - Tools: `unshadow`, `john`, `base64`

#### 🛠️ Tools Overview
- **Enumeration:** `find`, `netstat`, `ps`, `id`, `getcap`, `ls -l`.
- **Automated Scripts:** `LinPEAS`, `LinEnum`, `Linux Exploit Suggester (LES)`, `Linux Smart Enumeration (LSE)`.
- **Exploitation & Cracking:** `GTFOBins` (reference), `gcc` (to compile `shell.c`), `John the Ripper`.
- **File Transfer:** `wget`, `curl`, `python3 -m http.server`.

#### 🔄 Steps to Remember (_Privilege Escalation Flow_)
1. **Initial Enumeration** – Gather system info and user context:
   - `hostname`, `uname -a`, `id`
2. **Check Permissions** – Look for writable files and SUID binaries:
   - `sudo -l`, `find / -type f -perm -04000 -ls 2>/dev/null`
3. **Explore Scheduled Tasks** – Identify exploitable cron jobs or path hijacks:
   - `cat /etc/crontab`, `ls -l /usr/local/bin`
4. **Use Known Exploits** – Reference `GTFOBins` and `suggesters`:
   - Abuse binaries like `base64` to read `/etc/shadow` or `find` to spawn shells.
   - Use `LD_PRELOAD` with a custom `shell.c` if permitted in sudoers.
5. **Escalate & Validate** – Gain root and confirm access:
   - `sudo find . -exec /bin/sh -p \; -quit`
   - Files to retrieve: `flag1.txt`, `flag2.txt`

---

### ✅ Summary

This room builds on previous exploitation skills by focusing on privilege escalation within Linux. 
Develop the ability to move from limited shell access to full system control, an essential step in real-world engagements.

---

> ← [Back to Home](Home) | [Next → TryHackMe Labs: DVWA – Hands-on SQL map](DVWA-Hands-on-SQL-map)