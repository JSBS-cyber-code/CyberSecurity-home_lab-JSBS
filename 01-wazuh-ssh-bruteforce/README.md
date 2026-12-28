# 🛡️ Lab 01: SSH Brute-Force Detection & Remediation with Wazuh SIEM

## 🎯 Objective
Simulate an SSH brute-force attack from a Kali Linux machine against a monitored Windows 10 endpoint, detect the malicious authentication attempts in Wazuh SIEM, investigate the Windows Security Event Logs, and apply firewall remediation rules.

---

## 🛠️ Lab Architecture & Environment
* **SIEM Server:** Ubuntu Server 24.04 + Wazuh 4.9 (`wzh-server`)
* **Monitored Endpoint (Victim):** Windows 10 + Wazuh Agent (`test_vtm-01` — `192.168.220.134`) + OpenSSH Server
* **Attacker Machine:** Kali Linux (`hydra` brute-force tool)
* **Virtualization:** VMware Workstation Pro (NAT Network)

__________*Print 1: Agente `test_vtm-01` ativo no painel do Wazuh*__________
<img width="1758" height="503" alt="Print 1, Wazuh_agente_w10" src="https://github.com/user-attachments/assets/334020f7-b7e0-4906-a04a-a19a4d61ee20" />

---

## 🔍 Investigation Steps

### 1. Attack Simulation (Kali Linux)
Executed a dictionary-based SSH brute-force attack targeting the Windows 10 OpenSSH service using Hydra:
```bash
hydra -l admin -P passwords.txt ssh://192.168.220.134 -t 4
```
__________*Print 2: Terminal do Kali Linux a executar o ataque Hydra*__________
<img width="984" height="559" alt="Print 2, Kali_hydra_brute_force" src="https://github.com/user-attachments/assets/d1912d37-82fd-4b88-bcfa-fbe447890cc3" />

### 2. Alert Detection & Triage in Wazuh
Wazuh detected **16 failed authentication events** in real time from the Windows endpoint:
* **Agent Name:** `test_vtm-01` (ID: `001`)
* **Wazuh Rule ID:** `60122` (*Logon Failure - Unknown user or bad password*)
* **Windows Event ID:** `4625` (*An account failed to log on*)
* **MITRE ATT&CK Mapping:** `T1110` (Brute Force)

__________*Print 3: Painel Threat Hunting / Events do Wazuh com os alertas e detalhes do Event ID 4625*__________
<img width="1766" height="923" alt="Print 3, Wazuh_alerts" src="https://github.com/user-attachments/assets/70811fbb-3293-4366-baf0-c2772e164241" />

---

## 🛡️ Remediation & Containment
To contain the threat and harden the Windows endpoint:
1. **Firewall Containment:** Created an inbound Windows Defender Firewall rule blocking all traffic from the attacker's IP address (`New-NetFirewallRule -DisplayName "Block Kali SSH BruteForce"`).
2. **Service Hardening Recommendations:** Enforce SSH key-based authentication (`PasswordAuthentication no` in `sshd_config`), restrict allowed users via `AllowUsers`, and implement account lockout policies.

__________*Print 4: Regra de bloqueio aplicada no PowerShell do Windows 10*__________
<img width="1087" height="491" alt="Print 4, Remediation_w10" src="https://github.com/user-attachments/assets/ae3a6335-8f8e-458e-8ecd-f1292d9af34a" />
