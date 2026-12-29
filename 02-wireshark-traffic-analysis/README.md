# 🔍 Lab 02: Suspicious Network Traffic & Packet Analysis with Wireshark

## 🎯 Objective
Capture, filter, and analyze malicious network traffic in real time using Wireshark on a Windows 10 endpoint. This lab covers two common SOC investigation scenarios: detecting network reconnaissance (TCP SYN port scanning) and identifying cleartext credential transmission over unencrypted HTTP.

---

## 🛠️ Lab Architecture & Environment
* **Monitored Endpoint (Capture Host):** Windows 10 + Wireshark + Npcap (`192.168.220.134`)
* **Attacker Machine:** Kali Linux (`192.168.220.135`) — `nmap` & `curl`
* **Virtualization:** VMware Workstation Pro (NAT Network)

---

## 🔍 Investigation Scenarios

### Scenario A: Network Reconnaissance / Port Scan Detection (MITRE ATT&CK T1046)
1. **Traffic Generation:** Executed a stealth TCP SYN scan from the Kali Linux machine targeting common service ports (`21, 22, 80, 443, 445, 3389`) on the Windows 10 host:
   ```bash
   sudo nmap -sS -p 21,22,80,443,445,3389 192.168.220.134
   ```
2. **Wireshark Analysis & Display Filter:**
   Applied the following display filter to isolate unsolicited connection requests (`SYN` packets without `ACK`):
   ```text
   tcp.flags.syn == 1 && tcp.flags.ack == 0 && ip.dst == 192.168.220.134
   ```
3. **Findings:** Observed rapid, sequential `[SYN]` probes originating from `192.168.220.135` across multiple destination ports within milliseconds—a clear indicator of automated port scanning (**T1046 - Network Service Discovery**).

*Print 1: Captura do Wireshark com o filtro de pacotes SYN do Nmap*
<img width="1604" height="921" alt="print port_scan Nmap" src="https://github.com/user-attachments/assets/408bf84a-dc8f-4bdc-ad0e-1be1867f4e78" />

---

### Scenario B: Cleartext Credential Interception over HTTP (MITRE ATT&CK T1040)
1. **Traffic Generation:** Started a temporary HTTP listener on port `8080` on the Windows 10 host and simulated an unencrypted login request from Kali Linux:
   ```bash
   curl -d "username=admin&password=SuperSecretPassword2026" -X POST http://192.168.220
   ```
2. **Wireshark Analysis & Stream Reconstruction:**
   Filtered for HTTP `POST` requests using:
   ```text
   http.request.method == "POST"
   ```
   Used **Follow > HTTP Stream** on the captured packet to reconstruct the full application-layer payload, exposing the credentials (`username=admin&password=SuperSecretPassword2026`) in plaintext (**T1040 - Network Sniffing / Cleartext Transmission**).

*Print 2: Janela "Follow HTTP Stream" do Wireshark a mostrar as credenciais em texto limpo*
<img width="1604" height="922" alt="print intercept_credentials HTTP" src="https://github.com/user-attachments/assets/5f3d36b6-0c86-4382-bd2f-7d5374af92fe" />

---

## 🛡️ Remediation & Security Recommendations
1. **Enforce Encryption in Transit:** Deprecate plain HTTP services and enforce **HTTPS (TLS 1.2/1.3)** across all internal and external web applications to prevent credential sniffing.
2. **Network Segmentation & Firewalling:** Restrict unnecessary open ports on endpoints using host-based firewall rules and implement Intrusion Detection/Prevention Systems (IDS/IPS) to alert on or block anomalous SYN scan rates.
3. **Cleanup:** Removed the temporary inbound firewall rule (`Allow HTTP 8080 Lab`) on the Windows 10 host after completing the analysis.
