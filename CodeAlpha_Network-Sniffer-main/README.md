# 🕵️‍♂️ Advanced Network Sniffer (Python)
![WhatsApp Image 2026-01-27 at 12 18 38 AM](https://github.com/user-attachments/assets/5dcb8992-2013-427f-83a0-4c8298c918de)



## 📜 Description
This is a robust **Network Packet Sniffer** developed in Python using the `scapy` library. It captures real-time network traffic, identifies services (HTTP, SSH, DNS), tracks the **Geo-Location** of destination servers, and alerts you when **Suspicious Keywords** (like "password", "admin") are detected in the payload.

Designed for ethical hacking, network analysis, and educational purposes.

## ✨ Features
* **Real-time Packet Capture:** Sniffs TCP/UDP traffic live.
* **Protocol Identification:** Auto-detects HTTP, HTTPS, FTP, DNS, SSH, etc.
* **🌍 Geo-Location Tracking:** Identify the Country and City of the destination server.
* **🚨 Suspicious Keyword Alert:** Instant RED warning if unencrypted credentials are found.
* **📂 Dual Logging:**
    * Saves to `.pcap` for Wireshark analysis.
    * Saves to `.csv` for Excel/Spreadsheet reporting.
* **Cross-Platform:** Works on Linux, Windows, macOS, and Android (Rooted).

---

## 📸  Demo
![Untitled](https://github.com/user-attachments/assets/1574cac8-51b5-4df5-8192-7bcfd5636b33)

---

## 🛠️ Installation (A to Z Guide)

### 1️⃣ Linux (Kali Linux / Ubuntu) - *Recommended*
1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/danyalmohammedxai/CodeAlpha_Network-Sniffer.git
    ```
2.  **Install Dependencies:**
    ```bash
    sudo apt update
    sudo apt install python3-scapy python3-requests
    ```
3.  **Run the Tool:**
    ```bash
    sudo python3 sniffer.py
    ```

### 2️⃣ Windows
1.  **Install Python:** Download and install Python from [python.org](https://www.python.org/). (Check "Add Python to PATH").
2.  **Install Npcap:** Download and install [Npcap](https://npcap.com/) (Required for sniffing on Windows).
    * *Select "Install Npcap in WinPcap API-compatible Mode" during installation.*
3.  **Install Libraries:** Open CMD/PowerShell and run:
    ```bash
    pip install scapy requests
    ```
4.  **Run:** Open CMD as **Administrator** and run:
    ```bash
    python sniffer.py
    ```

### 3️⃣ macOS
1.  **Install Dependencies:**
    ```bash
    pip3 install scapy requests
    ```
2.  **Run with Sudo:**
    ```bash
    sudo python3 sniffer.py
    ```

### 4️⃣ Android Mobile (via Termux)
*Note: Full sniffing requires a **Rooted** device. Non-rooted devices may only see their own outgoing traffic.*

1.  **Open Termux** and update:
    ```bash
    pkg update && pkg upgrade
    pkg install python git root-repo
    pkg install tsu  # For root access
    ```
2.  **Clone & Install:**
    ```bash
    git clone https://github.com/danyalmohammedxai/CodeAlpha_Network-Sniffer.git
    cd CodeAlpha_Network-Sniffer
    pip install scapy requests
    ```
3.  **Run (Root Required):**
    ```bash
    sudo python sniffer.py
    # OR if sudo doesn't work use tsu:
    tsu
    python sniffer.py
    ```

---

## 📊 Output Files
* **`capture_log.csv`**: Contains Timestamp, Source, Destination, Protocol, and Payload data.
* **`traffic_analysis.pcap`**: Raw packet file compatible with Wireshark.

## ⚠️ Legal Disclaimer
**FOR EDUCATIONAL PURPOSES ONLY.**
This tool is intended to be used on networks you own or have permission to audit. Using this tool to intercept data on unauthorized networks is illegal and a violation of privacy laws. The author assumes no responsibility for misuse.

---

## 👤 Author
**Danyal Mohammed**
* GitHub: [danyalmohammedxai](https://github.com/danyalmohammedxai)
