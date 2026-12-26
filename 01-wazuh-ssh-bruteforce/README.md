# 🛡️ Lab 01: SSH Brute-Force Detection & Remediation with Wazuh SIEM

## 🎯 Objective
Simulate an SSH brute-force attack against a Linux server, detect the malicious activity using Wazuh SIEM, analyze the generated security alerts, and apply remediation measures.

---

## 🛠️ Lab Environment
* **SIEM Server:** Ubuntu Server + Wazuh Manager
* **Target Machine (Victim):** Ubuntu Linux + Wazuh Agent
* **Attacker Machine:** Kali Linux (Hydra / SSH client)
* **Virtualization:** VMware Workstation Pro

---

## 🔍 Investigation Steps

### 1. Attack Simulation
*(Explicação breve do comando executado no Kali Linux para testar várias passwords por SSH)*
```bash
# Exemplo de comando usado no teste:
hydra -l user -P rockyou.txt ssh://<IP_DA_VITIMA>
```

### 2. Alert Detection in Wazuh
*(Cola aqui uma captura de ecrã do painel do Wazuh a mostrar os alertas de falha de autenticação)*
* **Attacker IP:** `192.168.x.x`
* **MITRE ATT&CK Technique:** `T1110 - Brute Force`
* **Rule ID / Description:** `5710 / 5712 - SSHD brute force trying to get access to the system`

### 3. Log Analysis
*(Cola aqui um excerto do log `/var/log/auth.log` que confirma as tentativas falhadas)*

---

## 🛡️ Remediation & Hardening
To mitigate this threat in a production environment, the following actions were taken:
1. **Disabled Password Authentication:** Edited `/etc/ssh/sshd_config` (`PasswordAuthentication no`) to enforce SSH key-based authentication.
2. **Restricted Root Login:** Set `PermitRootLogin no`.
3. **Active Response / Firewall:** Blocked the attacker's IP address using UFW / Wazuh Active Response.
