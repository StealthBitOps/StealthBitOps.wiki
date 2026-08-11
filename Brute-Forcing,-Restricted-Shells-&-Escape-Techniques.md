#### 🧭 Objectives
- Brute-force PINs over a single connection.
- Escape restricted shells, such as the "showtext" or uppercase-only shells.
- Use Git repositories to extract hidden data from history, tags, and commits.

#### 🧠 Skills Explored
- **Looping and Brute-forcing:** Sending all PINs in one stream and filtering with grep.
- **Git Forensics:** Analyzing Git history, reflog, and tags to find hidden information.
- **Shell Escaping:** Using editor tricks in `vi` or variable expansion like `$0` to bypass restrictions.

#### 🛠️ Tools Overview
- **Networking & Filtering:** `nc`, `grep`.
- **Git Management:** `git clone`, `git log`, `git reflog`, `git show`, `git fetch --tags`.
- **Text Editing:** `vi`.
- **Shell Manipulation:** Shell expansion and `$0`.

#### 🔄 Steps to Remember (Shell Escaping & Git Extraction Flow)
1. **Automate PIN Entry** – Send all PINs in one stream and filter for the "Correct" response using `grep`.
   - **Level 25**: Use the provided RSA key to SSH into bandit26; the password is confirmed via `/etc/bandit_pass/bandit26`.
2. **Bypass Restricted Shells** – Trigger interactive modes to escape to a functional shell.
   - **Level 26**: Shrink the terminal to trigger the "more" prompt, press `v` to open `vi`, and use `:set shell=/bin/bash` followed by `:shell` to escape.
3. **Analyze Git Repositories** – Clone repositories and inspect commits or logs for sensitive data.
   - **Level 27**: Clone the repository and read the `README` to get the password.
   - **Level 28**: Use `git log` and `git show <commit-hash>` to find passwords stored in previous commits.
4. **Uncover Hidden Git Data** – Use advanced Git commands to find deleted or tagged information.
   - **Level 29**: Use `git reflog` and `git show <hash>` to locate commits not visible in standard history.
   - **Level 30**: Use `git fetch --tags` and `git show <tagname>` to extract passwords stored in Git tags.
5. **Manipulate Repositories & Expansion** – Commit required files or use shell variables to bypass filters.
   - **Level 31**: Create `key.txt` with exact content, force-add it, and push to the remote.
   - **Level 32**: Use `$0` to expand to a standard shell and bypass uppercase-only shell restrictions.

---

### 📌 Levels Covered: 25, 26, 27, 28, 29, 30, 31, 32

---

### ✅ Summary

This guide covers advanced exploitation and forensics for **Levels 25 through 32**. It focuses on brute-forcing authenticated daemons, escaping highly restricted shell environments using terminal and variable tricks, and performing deep inspection of Git repositories to retrieve hidden or deleted credentials.

---

> ← [Back to Home](Home) | [Next → Vuln Hub: Metasploitable 2 - Pentest a Vulnerable Machine](Pentest-a-Vulnerable-Machine)