# Network Protocol Analysis & Security Audit Tool 🛡️

A comprehensive network security project focused on capturing live traffic, analyzing core protocols (TCP, DNS, HTTP), and identifying malicious patterns using Wireshark and Python (Scapy).

## 📌 Project Overview
The goal of this project is to bridge the gap between manual network forensics and automated threat detection. It includes a detailed analysis report and a custom Python-based sniffer to detect malformed packets and reconnaissance scans.

## 🚀 Features
* **Protocol Validation:** Deep dive into TCP 3-way handshakes and DNS resolution.
* **Anomaly Detection:** Automated flagging of "Christmas Tree" scans and malformed IP headers.
* **Traffic Forensics:** Extraction of plaintext data from HTTP streams.
* **Packet Crafting:** Custom scripts to test IDS/IPS resilience by generating "fuzzed" traffic.

## 🛠️ Tech Stack
* **Analysis:** Wireshark
* **Automation:** Python 3.x
* **Library:** Scapy (Packet manipulation)
* **Environment:** Linux/Windows/macOS (with Npcap/Libpcap)

## 📊 Analysis Results

### 1. TCP Handshake Analysis
We verified the standard connection sequence to ensure network reliability.


### 2. Security Anomalies Detected
| Threat | Indicator | Wireshark View |
| :--- | :--- | :--- |
| **Malformed Packet** | Header/Payload Mismatch | Black/Red Highlighting |
| **Xmas Scan** | FIN, PSH, URG flags set | Expert Info Warning |
| **Plaintext Leak** | Port 80 HTTP Traffic | Readable Packet Bytes |



## 💻 Usage

### Prerequisites
```bash
pip install scapy
