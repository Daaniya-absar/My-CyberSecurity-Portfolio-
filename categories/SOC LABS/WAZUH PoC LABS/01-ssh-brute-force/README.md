# Lab 1: SSH Brute-Force Detection with Wazuh

Simulating an SSH brute-force attack (MITRE ATT&CK T1110) with Hydra and detecting it in Wazuh.
## Goal
Simulate an SSH brute-force attack (MITRE ATT&CK T1110) and detect it in Wazuh.

## Setup
- Wazuh 4.14 (manager, indexer, dashboard) on an Ubuntu 24.04 Azure VM
- Wazuh agent 4.14.9 on a Kali Linux VM (VirtualBox)
- Attack tool: Hydra, run on Kali against its own SSH service

## Steps
```bash
sudo systemctl start ssh
printf "a1\na2\na3\na4\na5\na6\na7\na8\na9\na10\na11\na12\n" > ~/passwords2.txt
hydra -l kali -P ~/passwords2.txt ssh://127.0.0.1 -t 1
```

## Results
Hydra made 12 attempts and found no valid password.

| Rule ID | Level | Meaning |
|---|---|---|
| 5760 | 5 | SSH authentication failed |
| 5557 | 5 | Password check failed |
| 5503 | 5 | PAM login failed |
| 5758 | 8 | Maximum authentication attempts exceeded |
| 2502 | 10 | Password missed more than once |

An earlier run with 8 attempts showed the level 5 alerts. After the 12-attempt run, the level 8 and 10 alerts appeared.

## Problems I solved
- The agent still pointed to my old server's IP after an upgrade, so I corrected `ossec.conf`.
- The agent could not connect until I opened ports 1514 and 1515 in the Azure firewall.

## What I learned
One failed login can create several alerts from different components. Repeated failures raise higher-level alerts.
