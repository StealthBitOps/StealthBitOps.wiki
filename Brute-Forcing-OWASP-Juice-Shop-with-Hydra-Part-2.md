---
#### 🧭 Objectives
- Enumerate services and discover exposed files on a vulnerable web application.  
- Analyse HTTP requests to understand login flows.  
- Attempt brute‑force testing with Hydra against a JSON‑based login endpoint.  
- Validate credentials manually when Hydra fails.  
- Document tool limitations and lessons learned.

---

#### 🧠 Skills Explored
- **Service discovery and enumeration** with Nmap, WhatWeb, and Nikto.  
- **Backup file exposure analysis** (CWE‑530).  
- **HTTP request capture and analysis** with Burp Suite.  
- **Hydra usage and troubleshooting** for JSON‑based logins.  
- **Manual credential replay** with curl.  
- **Critical evaluation of tool limitations** and pivoting to alternatives.

---

#### 🛠️ Tools Overview
- `Nmap` → service discovery (SSH, HTTP).  
- `WhatWeb` / `Nikto` → fingerprinting and backup file enumeration.  
- `Burp Suite` → capturing login requests and responses.  
- `Hydra` → attempted brute‑force testing.  
- `curl` → manual replay and validation of credentials.  
- `Wordlists` → RockYou/test lists for Hydra.

---

#### 🔄 Steps to Remember

1. **Reconnaissance**
   - Nmap revealed open ports: **22 (SSH)** and **80 (HTTP)**.  
   - WhatWeb identified the target as **OWASP Juice Shop**.  
   - Nikto flagged numerous exposed backup and certificate files (`.tar`, `.tgz`, `.pem`, `.jks`, `.war`, `.egg`), all linked to **CWE‑530** (exposed backup files).

2. **Inspection of Login Flow**
   - Used Burp Suite to capture login attempts.  
   - Observed `POST /rest/user/login` with JSON body:  
     ```json
     {"email":"a","password":"a"}
     ```  
   - Failure response: `401 Unauthorized` with `"Invalid email or password."`.  
   - Confirmed this string could be used as Hydra’s failure marker.

3. **Hydra Attempts**
   - **Attempt 1**  
     ```bash
     hydra -l admin@juice-sh.op -P test.txt 10.10.155.41 http-post-form \
     '/rest/user/login:{"email":"^USER^","password":"^PASS^"}:Invalid email or password.'
     ```
     - **Result:**  
       ```
       [ERROR] the variables argument needs at least the strings ^USER^, ^PASS^...
       ```
     - **Cause:** Quoting/escaping issues; Hydra mis‑parsed the JSON.

   - **Attempt 2 (escaped colons)**  
     ```bash
     hydra -l admin@juice-sh.op -P test.txt 10.10.155.41 http-post-form \
     '/rest/user/login:{"email"\:"^USER^","password"\:"^PASS^"}:Invalid email or password.'
     ```
     - **Result:**  
       ```
       [ERROR] the target is using HTTP auth, not a web form, received HTTP error code 401.
       ```
     - **Cause:** Hydra defaulted to `application/x-www-form-urlencoded`, server rejected the request.

   - **Attempt 3 (adding header)**  
     ```bash
     hydra -l admin@juice-sh.op -p admin123 10.10.155.41 http-post-form \
     '/rest/user/login:{"email":"^USER^","password":"^PASS^"}:Invalid email or password.:H=Content-Type: application/json'
     ```
     - **Result:**  
       ```
       [ERROR] optional parameters must have the format X=value...
       ```
     - **Cause:** Hydra mis‑interpreted the header syntax when combined with JSON.

   - **Conclusion:** Hydra could not handle this JSON login flow reliably. All attempts failed with parsing errors or 401 responses.

4. **Manual Validation**
   - Used curl to replay the login with known credentials:  
     ```bash
     curl -i -s -X POST http://10.10.155.41/rest/user/login \
       -H "Content-Type: application/json" \
       -d '{"email":"admin@juice-sh.op","password":"admin123"}'
     ```
   - **Response:**  
     - `200 OK` with JWT token in JSON body.  
   - Verified identity by calling `/rest/user/whoami` with the returned token/cookie.

5. **Analysis**
   - Hydra failed due to **tool limitations** with JSON APIs.  
   - Burp and curl succeeded because they sent the request exactly as expected.  
   - Lesson: Hydra is best for form‑encoded logins; JSON APIs often require Burp Intruder, ffuf, or custom scripts.

6. **Reporting**
   - **Finding:** Exposed backup files and weak admin password.  
   - **Risk:** Attackers could retrieve sensitive data or brute‑force admin access.  
   - **Remediation:** Remove backup files from web root, enforce strong password policies, implement rate limiting and account lockout.

---

## ✅ Summary
This lab documented the full attack chain:  
- **Enumeration** revealed exposed backup files.  
- **Burp analysis** captured the login flow and failure string.  
- **Hydra attempts** failed due to JSON handling limitations.  
- **Manual replay** with curl confirmed valid credentials (`admin@juice-sh.op` / `admin123`).  

The exercise reinforced the importance of understanding tool limitations and pivoting when automation fails. Hydra could not be used successfully here, but Burp and curl validated the finding.

---
> ← [Back to Home](Home) | [Next → OverTheWire - Bandit: Basic Linux Navigation & File Handling](Basic-Linux-Navigation-&-File-Handling) 