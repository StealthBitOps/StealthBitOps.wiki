---
#### 🧭 Objectives
- Understand how brute-force attacks work in a safe, ethical lab environment.
- Learn how to use Hydra to test login security using a custom wordlist.

---
#### 🧠 Skills Explored
- **HTTP request analysis and endpoint discovery**  
  Use browser DevTools to inspect login traffic, identify endpoints, payload formats, and failure messages—critical for crafting Hydra attack strings.

- **Wordlist slicing and command-line scripting**  
  Use tools like `sed` to extract targeted slices from large wordlists, improving efficiency and reducing noise during brute-force testing.

- **Ethical hacking methodology and tool usage**  
  Reinforce structured testing phases—reconnaissance, exploitation, and analysis—while respecting legal boundaries and safe lab practices.

---
#### 🛠️ Tools Overview
- `Hydra` for brute-force testing  
- `Browser DevTools` for inspecting network traffic  
- `sed` for slicing wordlists  
- OWASP Juice Shop (vulnerable web app for training)

---
#### 🔄 Steps to Remember
1. **Setup the Lab**
   - Deploy OWASP Juice Shop locally using Docker or Node.js, or host it via Heroku for remote access.
   - Ensure HTTPS is enabled if testing over port 443.

2. **Inspect the Login Flow**
   - Open browser DevTools → Network tab.
   - Attempt a login and capture the POST request to `/rest/user/login`.
   - Identify the failure response string: `"Invalid email or password."`

3. **Prepare the Wordlist**
   - Use `sed` to extract a slice of the RockYou wordlist:
     ```bash
     sed -n '85000,95000p' /usr/share/wordlists/rockyou.txt > rockyou-slice.txt
     ```

4. **Build the Hydra Command**
   - Format the JSON payload and escape characters properly:
     ```bash
     hydra -l admin@juice-sh.op -P rockyou-slice.txt \
       -s 443 -S -t 1 -w 3 -vV \
       crest-d9a35cb058f7.herokuapp.com \
       http-post-form '/rest/user/login:{"email"\:"^USER^","password"\:"^PASS^"}:Invalid email or password.'
     ```

   - 🔍 Explanation of key flags:
     - `-l admin@juice-sh.op` → Sets the fixed username to test.
     - `-P rockyou-slice.txt` → Specifies the password list Hydra will iterate through.
     - `-s 443` → Connects to port 443 (standard for HTTPS).
     - `-S` → Enables SSL/TLS for secure HTTPS requests.
     - `-t 1` → Uses 1 thread (slow but safe for fragile servers).
     - `-w 3` → Waits 3 seconds between retries if a connection fails.
     - `-vV` → Enables verbose output:
       - `-v`: Shows each attempt.
       - `-V`: Shows full request/response details.
     - `http-post-form` → Tells Hydra to use a POST request for login attempts.
     - `'/rest/user/login:{"email"\:"^USER^","password"\:"^PASS^"}:Invalid email or password.'` → Attack string:
       - `/rest/user/login`: Login endpoint.
       - JSON payload with placeholders `^USER^` and `^PASS^`.
       - `"Invalid email or password."`: Failure string Hydra looks for.

5. **Export the Output**
   - Save Hydra’s results to a file:
     ```bash
     hydra ... > hydra-output.txt
     ```
   - 🔍 Explanation:
     - `>` redirects **standard output (stdout)** to `hydra-output.txt`.
     - Hydra prints verbose logs and error messages to **standard error (stderr)**, so they still appear in the terminal.
     - ✅ To capture **everything**, use:
       ```bash
       hydra ... > hydra-output.txt 2>&1
       ```

6. **Review Results**
   - Open `hydra-output.txt` and search for successful login attempts.
   - Use findings to reflect on password strength and login security posture.

---
## ✅ Summary
A practical walkthrough of brute-force testing using Hydra and OWASP Juice Shop. This exercise reinforces ethical hacking principles, HTTP analysis, and the importance of targeted wordlists.

And the best part? Once Hydra was running, I could leave it chipping away at passwords while I got some sleep.

---
> ← [Back to Home](Home) | [[Next → Brute Forcing OWASP Juice Shop with Hydra Part 2](Brute-Forcing-OWASP-Juice-Shop-with-Hydra-Part-2) 