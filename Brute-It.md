---
#### 🧭 Objectives
- Learn how brute-force attacks work against web forms and system services.
- Crack SSH private key passphrases and system user hashes.
- Understand the importance of wordlist selection and protocol-specific syntax.

#### 🧠 Skills Explored
- Web directory enumeration and source code analysis to find usernames.
- Automating credential attacks using Hydra with `http-post-form`.
- RSA key manipulation and cracking using `ssh2john.py` and John the Ripper.
- Linux privilege escalation via `/etc/shadow` extraction and SHA-512 cracking.

#### 🛠️ Tools Overview
- `Nmap` & `Gobuster` – Network discovery and hidden directory identification.
- `Hydra` – High-speed login cracker for bypassing the web admin panel.
- `John the Ripper` – Cracking the SSH key passphrase and the root hash.
- `ssh2john.py` – Script used to convert RSA keys into a format John can process.

#### 🔄 Steps to Remember (_Brute-Force Flow_)
1. **Identify Target** – Perform Nmap scans and Gobuster searches to find entry points.
2. **Enumerate Credentials** – Inspect web source code to identify potential usernames (_e.g. `admin` or `john`_).
3. **Run Hydra** – Configure the `http-post-form` module with the target IP and wordlist.
4. **Exfiltrate & Convert** – Retrieve the SSH private key and convert it to a crackable hash.
5. **Access & Escalate** – Use cracked credentials to log in, then identify `sudo` misconfigurations.
6. **Root Acquisition** – Extract the root hash from `/etc/shadow` and crack it to gain full control.

---
### ✅ Summary
This room provides a practical demonstration of the "kill chain," moving from external web reconnaissance to full system compromise. 

By successfully chaining together web-form brute-forcing, SSH key cracking, and the exploitation of insecure `sudo` permissions, you gain hands-on experience in how weak authentication and misconfigured privileges can be leveraged to achieve root access.

---
> ← [Back to Home](Home) | [Next → TryHackMe Labs: WiFi Hacking 101](WiFi-Hacking-101) 