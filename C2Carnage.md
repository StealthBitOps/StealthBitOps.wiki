---
#### 🧭 Objectives
- Analyse a compromised workstation (_THM-CARNAGE-VM v1.4_).
- Map attacker infrastructure, specifically payload delivery domains and Command and Control (_C2_) servers.
- Document post-exploitation activity, including IP reconnaissance via APIs and Malspam generation.

#### 🧠 Skills Explored
- **Traffic Filtering:** Utilising Wireshark to isolate specific protocols, and destination ports.
- **Payload Inspection:** Identifying and examining file transfers (_e.g. ZIP archives_) within raw packet bytes.
- **TLS Analysis:** Leveraging Server Name Indication (_SNI_) to identify contacted domains within encrypted traffic.
- **C2 Identification:** Recognising Cobalt Strike communication patterns and beaconing intervals through conversation statistics.

#### 🛠️ Tools Overview
- **Wireshark:** Primary tool for packet inspection, stream reassembly, and network address resolution.
- **Packet Search (_Ctrl+F_):** Method for locating specific strings or file signatures within the pcap data.
- **Name Resolution:** Wireshark feature used to resolve external IP addresses to their respective hostnames for infrastructure mapping.

#### 🔄 Investigation Workflow
1. **Initial Infection Analysis** – Filter for `tcp.dstport == 80` to identify the first outbound HTTP connection. Search packet bytes for archive signatures (_e.g. "ZIP"_).
2. **Source Attribution** – Follow TCP streams to retrieve the `Host` header for the delivery domain and the `Server` header for backend environment details.
3. **Encrypted Domain Mapping** – Apply the filter `tls.handshake.type == 1` to examine Client Hello packets and identify domains contacted via HTTPS.
4. **C2 Infrastructure Mapping** – Identify Cobalt Strike servers by monitoring persistent TLS sessions or repeated connections to specific IPs.
5. **Reconnaissance & Data Exfiltration** – Use `dns contains api` to identify IP check activities and `http.request.method == POST` to isolate data transmitted to the C2.

---

### 📝 Technical Observations

**1. Initial Infection Sequence** – The investigation identifies the initial HTTP connection. Searching for archive signatures in the packet bytes isolates the delivery of the malicious payload from the hosting server.

**2. HTTPS Domain Identification** – As post-infection traffic utilises encryption, the **Server Name Indication (_SNI_)** field within the TLS handshake provides the hostnames for malicious domains that would otherwise be obscured.

**3. Cobalt Strike Infrastructure** – Cobalt Strike infrastructure is identified through specific port usage and repetitive beaconing behaviours. Analysing conversation statistics allows for the differentiation between standard web traffic and attacker-controlled servers.

---

### ✅ Summary
This analysis details the transition from an initial macro-based infection to an established Command and Control (_C2_) environment. Systematic filtering of the network capture identifies the malware source, the redundant domains utilised by the threat actor, and the specific beacons used to maintain persistence.

---

> ← [Back to Home](Home) | [Next → TryHackMe Labs: Cryptography Basics](Cryptography-Basics) 