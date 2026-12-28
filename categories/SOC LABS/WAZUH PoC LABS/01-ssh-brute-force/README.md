# Lab 1: SSH Brute-Force Detection with Wazuh

## Objective
Simulate an SSH brute-force attack (MITRE ATT&CK **T1110**, Credential Access) against a monitored Linux host, and confirm that Wazuh detects both the individual failed logins and the overall pattern of repeated failures.

## Architecture
```
Attacker (Hydra) → SSH service (port 22) → auth logs
                                              ↓
                                        Wazuh agent
                                              ↓
                                    Wazuh manager (rules)
                                              ↓
                                   Wazuh indexer → dashboard
```

## Environment
| Component | Details |
|---|---|
| Wazuh manager/indexer/dashboard | v4.14, Ubuntu 24.04, Microsoft Azure VM (2 vCPU, 8 GB RAM, 64 GB disk) |
| Monitored host (agent) | Kali Linux, VirtualBox, Wazuh agent v4.14.9 |
| Attack tool | Hydra v9.7, run locally against the same host's own SSH service |

## Why this matters
Brute force is one of the most common initial-access techniques against internet-facing services. A SOC analyst needs to recognise the difference between a single failed login (often a typo) and a pattern of many failures (a likely attack), and know which account and source IP to investigate.

## Steps

**1. Confirm the target service is running and logging**
```bash
sudo systemctl start ssh
sudo journalctl -u ssh -n 5 --no-pager
```

**2. Build a small password list and attack**
```bash
printf "a1\na2\na3\na4\na5\na6\na7\na8\na9\na10\na11\na12\n" > ~/passwords2.txt
hydra -l kali -P ~/passwords2.txt ssh://127.0.0.1 -t 1
```
`-l kali` targets the user `kali`. `-P` gives the password list. `-t 1` sends attempts one at a time, since this produced a cleaner pattern for Wazuh's correlation rule than running them in parallel.

**3. Review the alerts in Wazuh**
Dashboard → Threat Hunting → search `agent.name : "kali-agent-01"`, sorted by time.

## Results

Hydra completed 12 attempts and found 0 valid passwords, as expected.

| Rule ID | Level | Description | What it means |
|---|---|---|---|
| 5760 | 5 | sshd: authentication failed | One failed SSH login |
| 5557 | 5 | unix_chkpwd: password check failed | Same failure, logged by the password-check component |
| 5503 | 5 | PAM: user login failed | Same failure, logged by Linux's login framework |
| 5758 | 8 | Maximum authentication attempts exceeded | Wazuh recognised repeated failures from one source |
| 2502 | 10 | User missed the password more than once | Higher-level correlation of the same pattern |

An earlier, smaller run (8 attempts, 4 in parallel) only produced the level-5 alerts. Increasing to 12 sequential attempts was what triggered the level-8 and level-10 correlation rules, showing that Wazuh's default brute-force thresholds need a certain volume and timing to fire.

## Troubleshooting encountered
- **Agent pointed at the wrong server.** After rebuilding the Wazuh server on a new IP, the Kali agent's `ossec.conf` still had the old address from a previous install. Fixed with:
  ```bash
  sudo sed -i 's/<old-ip>/<new-ip>/' /var/ossec/etc/ossec.conf
  sudo systemctl restart wazuh-agent
  ```
- **Agent connected locally but never appeared in the dashboard.** The agent log showed it was stuck at "Trying to connect to server," with no error. The cause was Azure's Network Security Group only allowing ports 22 and 443. Opening **1514** (events) and **1515** (enrollment) resolved it.

## Analyst takeaways
- A single failed login is not inherently suspicious; volume and pattern are what matter.
- Multiple rule IDs can fire for the same real-world event, from different log sources (sshd, PAM, password check). An analyst should expect this rather than treat each as a separate incident.
- Before escalating, always check whether any attempt after the failures **succeeded** (a different, higher-severity rule), since that changes the response completely.



## Reference
Wazuh Proof of Concept Guide: [Detecting a brute-force attack](https://documentation.wazuh.com/current/proof-of-concept-guide/detect-brute-force-attack.html)
