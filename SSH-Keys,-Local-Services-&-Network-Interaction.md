#### 🧭 Objectives
- Authenticate using SSH keys.
- Interact with local daemons via TCP/SSL.
- Perform port scanning and key extraction.

#### 🧠 Skills Explored
- **SSH Key Authentication:** Using RSA private keys to log into remote systems.
- **Network Interaction:** Communicating with local ports using `nc` and `openssl s_client`.
- **Port Scanning:** Identifying open services within a specific range.
- **Handling RSA Private Keys:** Extracting and utilizing keys for login.

#### 🛠️ Tools Overview
- **Remote Access:** `ssh -i`.
- **Networking:** `nc`, `openssl`.
- **Discovery:** `nmap`.

#### 🔄 Steps to Remember _(Network & Key Authentication Flow)_
1. **Private Key Authentication** – Use identified private keys to bypass password prompts.
   - **Level 14**: Use the `sshkey.private` file to log in; the password can be confirmed later.
2. **Interact with Local Ports** – Send the current password to specific localhost ports to retrieve the next credential.
   - **Level 14 → 15**: Send the bandit14 password to `localhost:30000`.
3. **Handle Encrypted Connections** – Use SSL/TLS clients when standard netcat is insufficient.
   - **Level 15 → 16**: Send the bandit15 password to `localhost:30001` via SSL.
4. **Service Discovery & Extraction** – Scan ranges to find active services and extract sensitive data.
   - **Level 16 → 17**: Scan ports 31000–32000; send the password to open ports to extract an RSA private key from port 31790.
5. **Analyze File Differences** – Identify changes between files to uncover secrets.
   - **Level 17 → 18**: Use `diff` between `password.old` and `password.new` to find the password for `bandit18`.

---

### 📌 Levels Covered: 14, 15, 16, 17

---

### ✅ Summary

This guide covers the advanced networking and authentication skills required for **Levels 14 through 17**. It focuses on utilizing private keys for SSH access, interacting with network services via TCP and SSL, and performing port scans to locate hidden authentication keys.

---

> ← [Back to Home](Home) | [Next → OverTheWire - Bandit: SUID Binaries, Cron Jobs & Privilege Escalation](SUID-Binaries,-Cron-Jobs-&-Privilege-Escalation)