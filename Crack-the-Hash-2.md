---
#### 🧭 Objectives
- Master practical password-cracking skills, including identifying complex hash types and cracking various algorithms.
- Learn to build, source, and manage custom wordlists for highly targeted security assessments.
- Develop and apply mangling rules to transform existing wordlists into advanced password variants.
- Practise advanced techniques such as web scraping for wordlist generation and programmatic custom list building.

#### 🧠 Skills Explored
- **Hash Identification:** Determining specific algorithms and obtaining tool-specific format codes for unknown hashes.
- **Wordlist Management:** Efficiently fetching and managing massive wordlist archives from diverse online sources.
- **Rule-Based Cracking:** Creating and applying custom mutation rules (Border, Freak, Case, and more) to enhance dictionary attacks.
- **Custom Wordlist Generation:** Generating tailored wordlists based on specific patterns, web content, or themed data.

#### 🛠️ Tools Overview
- `Haiti` – Identifies hash types and provides corresponding format codes for `Hashcat` and `John the Ripper`.
- `John the Ripper` & `Hashcat` – The industry-standard tools for executing password-cracking tasks.
- `wordlistctl` – Searches, fetches, and manages over 6,300 wordlist archives.
- `SecLists` – A comprehensive collection of multiple types of lists used during security assessments.
- `Mentalist` – A graphical tool used to generate custom wordlists by applying complex mutation chains.
- `CeWL` – A custom wordlist generator that scrapes visible text from target webpages.
- `TTPassGen` – Programmatically crafts wordlists from scratch, such as numerical PINs or character combinations.
- `pnwgen` – A specialised tool for generating wordlists based on phone number patterns.
- `lyricsgenius` – Used to download song lyrics for creating themed wordlists based on musical artists.

#### 🔄 Steps to Remember (*Hash Cracking Flow*)
1. **Identification** – Use `Haiti` to identify the hash type and obtain the required format for your cracking tool of choice.
2. **Wordlist Sourcing** – Use `wordlistctl` to find or download appropriate dictionaries like `rockyou.txt`.
3. **Environment Setup** – Initialise Python virtual environments (`venv`) when installing specialised tools to maintain system integrity.
4. **Rule Configuration** – Edit `john-local.conf` to define custom mutation rules for dynamic cracking attempts.
5. **Custom Generation** – Use `CeWL` to scrape web data or `Mentalist` and `TTPassGen` to build lists when standard dictionaries fail.
6. **Execution** – Launch the cracking tool with the target hash, the selected wordlist, and the appropriate mutation rules applied.

---
### ✅ Summary
This walkthrough demonstrates a comprehensive approach to offensive password cracking, moving beyond basic dictionary attacks. By combining precise hash identification with dynamic mutation rules and custom wordlist generation, practitioners can significantly increase their success rates against complex, non-standard passwords.

This methodology bridges the gap between automated tools and manual cryptanalysis, highlighting that the effectiveness of any attack is driven by the quality of the underlying wordlists and the intelligence of the applied rules.

---
> ← [Back to Home](Home) | [Next → TryHackMe Labs: Brute It](Brute-It) 