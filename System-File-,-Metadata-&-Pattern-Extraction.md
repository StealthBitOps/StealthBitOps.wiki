#### 🧭 Objectives
- Explore system directories and package metadata.
- Extract meaningful data from noisy files.
- Decode encoded or compressed data.

#### 🧠 Skills Explored
- **Metadata Analysis:** Reading system package metadata.
  - Example: Accessing `/var/lib/dpkg/info/bandit7.password`.
- **Pattern Extraction:** Filtering and sorting data to find specific patterns.
  - Commands: `strings`, `grep`, `sort`, `uniq`.
- **Data Decoding:** Decoding standard obfuscation methods like base64 and ROT13.
  - Commands: `base64`, `tr`.
- **Binary Manipulation:** Reversing hexdumps to restore original file formats.
  - Command: `xxd`.
- **Archive Management:** Decompressing nested or layered archives.
  - Tools: `gzip`, `bzip2`, `tar`.

#### 🛠️ Tools Overview
- **Text Processing:** `strings`, `grep`, `sort`, `uniq`.
- **Transformation:** `base64`, `tr`, `xxd`.
- **Compression:** `gzip`, `bzip2`, `tar`.

#### 🔄 Steps to Remember _(Pattern Extraction & Decoding Flow)_
1. **Access System Metadata** – Check system-specific directories for stored credentials.
   - **Level 7 → 8**: Retrieve the password from `/var/lib/dpkg/info/bandit7.password`.
2. **Isolate Unique Data** – Use `sort | uniq -u` to find lines that appear only once in a noisy file.
   - **Level 8 → 9**: Find the unique password for `bandit8` within `data.txt`.
3. **Extract Readable Text** – Use `strings` to pull human-readable characters from binary files.
   - **Level 9 → 10**: Extract the password for `bandit9` from a binary `data.txt`.
4. **Decode Encoded Content** – Use `base64 -d` for encoded strings or `tr` for character rotations.
   - **Level 10 → 11**: Decode the base64 password for `bandit10`.
   - **Level 11 → 12**: Use ROT13 translation to find the password for `bandit11`.
5. **Reverse Hex & Decompress** – Restore files from hexdumps and extract nested archives layer by layer.
   - **Level 12 → 13**: Use `xxd -r` and decompression tools to find the password for `bandit12`.

---

### 📌 Levels Covered: 7, 8, 9, 10, 11, 12, 13

---

### ✅ Summary

This guide covers the technical skills required for **Levels 7 through 13**. It focuses on extracting data from system files and metadata, isolating unique patterns in noisy data, and mastering various decoding and multi-layer decompression techniques.

---

> ← [Back to Home](Home) | [Next → OverTheWire - Bandit: SSH Keys, Local Services & Network Interaction](SSH-Keys,-Local-Services-&-Network-Interaction)