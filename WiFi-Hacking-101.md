---
#### 🧭 Objectives
- Understand how wireless networks operate and how they can be exploited.
- Learn how to capture and crack WiFi handshakes.
- Explore tools and techniques used in wireless attacks.

#### 🧠 Skills Explored
- Wireless protocols and encryption types, including WEP, WPA, and WPA2.
- Capturing 4-way handshake packets for offline cracking.
- Using the `aircrack-ng` suite for network analysis and security testing.
- Identifying weak configurations, such as the obsolete WEP standard or weak passwords.

#### 🛠️ Tools Overview
- `airmon-ng` – enables monitor mode on a wireless adapter to observe traffic.
- `airodump-ng` – captures WiFi traffic and identifies the 4-way handshake.
- `aireplay-ng` – used for packet injection and deauthenticating clients.
- `aircrack-ng` – performs offline brute-force attacks and file conversions.
- `hashcat` – a high-performance recovery tool that utilises GPU power for faster cracking.
- `hcxpcapngtool` – converts capture files into the `.hc22000` format for modern `hashcat`.

#### 🔄 Steps to Remember (_WiFi Attack Flow_)

1. **Enable Monitor Mode**
   Prepare the wireless interface to "sniff" traffic without being associated with a specific access point.
   ```bash
   airmon-ng start <interface>
   ```
   * **`start`**: Initiates monitor mode.
   * **`<interface>`**: The name of your adapter (_e.g. wlan0_). Note: many systems rename this to `wlan0mon` after the command runs.

2. **Capture Handshake**
   Monitor the target network to capture the 4-way handshake broadcast when a client authenticates.
   ```bash
   airodump-ng --bssid <target_mac> --channel <channel_id> -w <output_name> <monitor_interface>
   ```
   * **`--bssid`**: Filters traffic to focus only on the target Access Point's MAC address.
   * **`--channel`**: Locks the card to a specific frequency to prevent data loss.
   * **`-w`**: Writes the packets to a file; the tool automatically appends `.cap`.

3. **Deauthenticate Client**
   Force a connected device to disconnect, prompting an automatic reconnection which reveals the 4-way handshake.
   ```bash
   aireplay-ng -0 <packet_count> -a <target_mac> <monitor_interface>
   ```
   * **`-0`**: Selects the Deauthentication attack mode.
   * **`<packet_count>`**: The number of bursts to send (_e.g. 5_); `0` would send them continuously.
   * **`-a`**: The BSSID (_MAC address_) of the target network.

4. **Cracking with Aircrack-ng (_CPU_)**
   The standard method for dictionary-based attacks using the system processor.
   ```bash
   aircrack-ng -b <target_mac> -w <path_to_wordlist> <capture_file.cap>
   ```
   * **`-b`**: Selects the specific target BSSID from within the capture file.
   * **`-w`**: The wordlist flag; provides the dictionary (_e.g. rockyou.txt_) for testing.

5. **Cracking with Hashcat (_GPU_)**
   Hashcat leverages GPU acceleration for significantly faster speeds when using massive wordlists.

   **Option A: Modern Method (_Mode 22000_)**
   Required for Hashcat version 7.x and newer.
   ```bash
   # Convert
   hcxpcapngtool -o <output_hash.hc22000> <capture_file.cap>
   
   # Attack
   hashcat -m 22000 <output_hash.hc22000> <path_to_wordlist>
   ```
   * **`-o`**: Specifies the output filename for the new hash.
   * **`-m 22000`**: Sets the hash type to the modern WPA/WPA2-PBKDF2 format.

   **Option B: Legacy Method (_Mode 2500_)**
   Used for older versions of Hashcat that require the `.hccapx` format.
   ```bash
   # Convert using aircrack-ng
   aircrack-ng -j <output_filename> <capture_file.cap>
   
   # Attack
   hashcat -m 2500 <output_filename.hccapx> <path_to_wordlist>
   ```
   * **`-j`**: Extracts the handshake and writes it to a `.hccapx` formatted file.
   * **`-m 2500`**: Sets the hash type to the legacy WPA/WPA2 format (_ .hccapx files _).

---
### ✅ Summary
This module builds on brute-force techniques by introducing wireless network attacks. 

By gaining practical experience with the `aircrack-ng` suite and `hashcat`, you will understand how to identify and exploit vulnerabilities in both personal and enterprise encryption standards. Understanding the difference between CPU-bound and GPU-accelerated cracking, as well as modern vs legacy hash modes, ensures comprehensive auditing capability across different hardware environments.

---
> ← [Back to Home](Home) | [Next → TryHackMe Labs: Linux Priv Esc](Linux-Priv-Esc) 