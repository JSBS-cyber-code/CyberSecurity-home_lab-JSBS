# 🎣 Lab 03: Phishing Email Header & Threat Intelligence Analysis

## 🎯 Objective
Conduct a static SOC triage investigation on a suspicious phishing email without executing any malicious links or payloads. This lab covers email header analysis (SPF, DKIM, DMARC verification), sender IP reputation lookup, and file hash analysis using open-source threat intelligence platforms.

---

## 🛠️ Tools & Threat Intelligence Platforms
* **Header Analysis:** MxToolbox Email Header Analyzer
* **IP Reputation & OSINT:** AbuseIPDB
* **Malware / Hash Analysis:** VirusTotal
* **Framework Mapping:** MITRE ATT&CK (`T1566` - Phishing)

---

## 🔍 Investigation Steps & Findings

### 1. Email Header Forensics (MxToolbox)
Analyzed the raw email headers of a suspicious message impersonating *"Microsoft Account Team"* (`Subject: URGENT: Unusual sign-in activity detected - Action Required`):
* **Originating IP Address:** `185.220.101.45` (`mail-alert-security.xyz`)
* **Authentication Checks:**
  * **SPF:** `FAIL` (Originating IP is not authorized to send on behalf of the claimed domain)
  * **DKIM:** `FAIL / NONE` (No valid cryptographic signature present)
  * **DMARC:** `FAIL` (Policy `p=REJECT` violated)
* **Header Anomaly (`From` vs. `Reply-To`):** The visible sender address (`support@microsoft-billing-verify.com`) mismatches the `Reply-To` address (`urgent-verify@attacker-dropzone.net`), a classic indicator of credential harvesting and social engineering.

*Print 1: Análise do cabeçalho no MxToolbox a mostrar falhas de SPF/DKIM/DMARC e o IP 185.220.101.45*
<img width="946" height="1677" alt="phishing_investigation -Toolbox-" src="https://github.com/user-attachments/assets/02498f0b-a9c5-425f-a76a-43766dc55f9a" />

---

### 2. Sender IP Reputation Lookup (AbuseIPDB)
Queried the originating mail server IP (`185.220.101.45`) on AbuseIPDB to assess historical malicious activity:
* **Findings:** Confirmed high abuse confidence score and multiple prior community reports for malicious network activity, validating that the infrastructure is untrusted and associated with threat actors.

*Print 2: Relatório de reputação do IP 185.220.101.45 no AbuseIPDB*
<img width="760" height="1808" alt="check reputacao de IP" src="https://github.com/user-attachments/assets/40b177b8-08f9-42b8-accb-500fd32606ec" />

---

### 3. Attachment Hash Verification (VirusTotal)
Extracted the SHA-256 hash of a simulated suspicious attachment (EICAR standard test signature) to check detection engines safely without executing the file:
* **SHA-256 Hash:** `275a021bbfb6489e54d471899f7db9d1663fc695ec2fe2a2c4538aabf651fd0f`
* **Findings:** Flagged as malicious across multiple antivirus vendors, confirming the presence of an unwanted/test payload.

*Print 3: Resultados de deteção do hash SHA-256 no VirusTotal*
<img width="953" height="1817" alt="analise de Hash -VirusTotal_1-" src="https://github.com/user-attachments/assets/d7b66dab-e22f-4c1e-bcb0-59c1d1c29cf9" />

...   ...   ...

<img width="947" height="1204" alt="analise de Hash -VirusTotal_2-" src="https://github.com/user-attachments/assets/2fe4988f-8cd2-46ee-9b15-3c4ea4ba9434" />

---

## 📊 Indicators of Compromise (IoCs) Summary

| Indicator Type | Value | Verdict |
| :--- | :--- | :--- |
| **Sender IP** | `185.220.101.45` | Malicious / High Abuse Score |
| **Sending Domain** | `mail-alert-security.xyz` | Spoofed / Unauthenticated |
| **Spoofed Domain** | `microsoft-billing-verify.com` | Impersonation / Lookalike |
| **Reply-To Address** | `urgent-verify@attacker-dropzone.net` | Malicious Dropzone |
| **File Hash (SHA-256)** | `275a021bbfb6489e54d471899f7db9d1663fc695ec2fe2a2c4538aabf651fd0f` | Flagged / Malicious Test Signature |

---

## 🛡️ Remediation & Containment Actions
1. **Email Gateway Block:** Block the sender IP (`185.220.101.45`) and associated domains (`mail-alert-security.xyz`, `microsoft-billing-verify.com`, `attacker-dropzone.net`) at the Secure Email Gateway (SEG).
2. **Mailbox Purge:** Search for and purge any other delivered emails matching the `Message-ID` or `Subject` across all employee inboxes.
3. **DMARC Enforcement:** Ensure organizational DMARC policies are set to `p=reject` to prevent external domain spoofing.
4. **User Awareness:** Notify the reporting user that the email was confirmed as a phishing attempt and reinforce reporting procedures.

