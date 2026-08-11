---
#### 🧭 Objectives
- Learn SSH access, file reading, and handling unusual filenames.
- Understand hidden files, directories, and basic file discovery.
- Practise manual and automated enumeration techniques to uncover files by size, owner, or name.

#### 🧠 Skills Explored
- **Preparation:** Establishing remote connections to target systems.
  - `ssh banditX@bandit.labs.overthewire.org -p 2220`
- **Reading Files:** Mastering the ability to view standard file contents.
  - Command: `cat`
- **Filename Handling:** Escaping special characters and handling spaces.
  - Methods: `./-` _(for leading dashes)_, quoting _(for spaces)_.
- **Directory Enumeration:** Identifying all items within a directory, including hidden files.
  - Command: `ls -a`
- **Advanced Discovery:** Locating specific files across the system based on various attributes.
  - Command: `find`

#### 🛠️ Tools Overview
- **Remote Access:** `ssh`.
- **File Reading:** `cat`.
- **Listing:** `ls`.
- **Searching:** `find`.

#### 🔄 Steps to Remember _(File Discovery Flow)_
1. **Initial Access & Reading** – Establish a connection and read standard files.
   - **Level 0 → 1**: SSH into the server using `bandit0:bandit0`.
   - **Level 1 → 2**: Read the `readme` file to find the password for `bandit1`.
2. **Handle Unusual Filenames** – Use specific syntax to target files with dashes or spaces.
   - **Level 2 → 3**: Use `cat ./-` to read the password for `bandit2`.
   - **Level 3 → 4**: Use quotes to read `"--spaces in this filename--"` for `bandit3`.
3. **Reveal Hidden Content** – Check for directories and files that do not appear in standard listings.
   - **Level 4 → 5**: Locate the hidden file `...Hiding-From-You` using `ls -a` to find the password for `bandit4`.
4. **Targeted Search** – Use filters to find files by their specific properties.
   - **Level 5 → 6**: Find the file named `-file07` using `find` to retrieve the password for `bandit5`.
   - **Level 6 → 7**: Navigate to `/inhere/maybehere/.file2` to find the password for `bandit6`.

---

### 📌 Levels Covered: 0, 1, 2, 3, 4, 5, 6

---

### ✅ Summary

This guide covers the fundamental skills required for Levels 0 through 6 __. It focuses on navigating the Linux command line, specifically teaching users how to access remote systems, manipulate difficult filenames, and conduct thorough file discovery.

---

> ← [Back to Home](Home) | [Next → OverTheWire - Bandit: System Files, Metadata & Pattern Extraction](System-File-,-Metadata-&-Pattern-Extraction)