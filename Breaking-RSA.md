---
#### 🧭 Objectives
- Understand the structure and vulnerabilities of RSA encryption.
- Identify how proximity between prime factors (*p* and *q*) leads to exploitable weaknesses.
- Practise extracting cryptographic parameters from public keys.
- Apply Fermat’s Factorisation Method to recover private keys and gain system access.

#### 🧠 Skills Explored
- **Service Enumeration:** Using `nmap` and `gobuster` to identify attack surfaces and hidden assets.
- **Key Analysis:** Extracting the modulus (*n*) using `ssh-keygen` and `openssl`.
- **Cryptanalysis:** Implementing Fermat’s Factorisation Method to break RSA encryption when primes are poorly generated.
- **Key Reconstruction:** Using Python and `PyCryptodome` to programmatically build a functional private key file.

#### 🛠️ Tools Overview
- `nmap` & `gobuster` – For network scanning and directory discovery.
- `openssl` – For parsing public key files and extracting hex-encoded modulus data.
- `Python 3` – For executing factorisation scripts and automating the key-building process.
- `PyCryptodome` – A cryptographic library used to construct and export the final `.pem` private key.

#### 🔄 Steps to Remember (*RSA Attack Flow*)
1. **Reconnaissance** – Identify open services and locate the `id_rsa.pub` file within hidden web directories.
2. **Parameter Extraction** – Convert the public key modulus into a decimal format suitable for mathematical calculation.
3. **Factorisation** – Apply Fermat’s Factorisation Method to resolve the modulus (*n*) into its component primes (*p* and *q*).
4. **Environment Preparation** – Initialise a Python virtual environment to manage cryptographic dependencies securely.
5. **Private Key Recovery** – Calculate the private exponent (*d*) and generate a valid RSA private key file.
6. **Exploitation** – Apply appropriate file permissions (`chmod 600`) and authenticate via SSH to retrieve the flag.

---
### ✅ Summary
This walkthrough demonstrates the practical application of number theory in offensive security. By identifying an RSA implementation where prime factors are situated too close together, it is possible to bypass standard computational difficulty and recover private keys.

This methodology bridges the gap between web-based reconnaissance and advanced cryptanalysis, highlighting the critical importance of robust prime selection in secure key generation.

---
> ← [Back to Home](Home) | [Next → TryHackMe Labs: Crack the Hash](Crack-the-Hash) 