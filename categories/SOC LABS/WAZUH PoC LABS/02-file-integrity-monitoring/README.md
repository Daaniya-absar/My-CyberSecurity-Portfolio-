# Lab 2: File Integrity Monitoring (Real-Time vs Scheduled)

## Objective
Configure Wazuh's File Integrity Monitoring (FIM) module to detect file creation, modification and deletion, and compare detection speed between real-time and scheduled scanning.

## Architecture
```
File change → Wazuh agent (syscheck) → Wazuh manager (rules 550/553/554) → indexer → dashboard
```

## Environment
| Component | Details |
|---|---|
| Wazuh manager | v4.14, Ubuntu 24.04, Azure VM |
| Agent | Kali Linux, Wazuh agent v4.14.9 |

## Why this matters
Attackers and malware frequently modify system files to maintain persistence or cover their tracks. FIM is a standard control required by compliance frameworks such as PCI DSS 11.5. Understanding the trade-off between real-time and scheduled monitoring is a practical SOC decision: real-time is faster but more resource-intensive, so it's usually reserved for sensitive locations.

## Configuration
Two test folders were created, one monitored in real-time, one on a shortened polling schedule:

```xml
<syscheck>
  <frequency>120</frequency>
  <directories realtime="yes">/etc/fim-realtime-test</directories>
  <directories>/etc/fim-polling-test</directories>
</syscheck>
```

`<frequency>120</frequency>` was lowered from the 12-hour default to 120 seconds, only for this test, so the comparison could be observed in minutes rather than hours.

## Steps

**1. Create the baseline files**
```bash
sudo mkdir -p /etc/fim-realtime-test /etc/fim-polling-test
sudo bash -c 'echo "baseline file" > /etc/fim-realtime-test/testfile.txt'
sudo bash -c 'echo "baseline file" > /etc/fim-polling-test/testfile.txt'
```

**2. Wait for the initial scan to finish**, confirmed in the agent log:
```
wazuh-syscheckd: INFO: (6009): File integrity monitoring scan ended.
wazuh-syscheckd: INFO: (6012): Real-time file integrity monitoring started.
```

**3. Modify both files at the same time**, embedding the exact change time inside the file content itself, so the "change happened at" timestamp is known precisely:
```bash
echo "modified at $(date)" | sudo tee -a /etc/fim-realtime-test/testfile.txt
echo "modified at $(date)" | sudo tee -a /etc/fim-polling-test/testfile.txt
```

**4. Find the alert timestamps**, Dashboard → Threat Hunting → search `rule.groups : "syscheck"`.

## Results

| File | Change made at | Alert fired at |
|---|---|---|
| `/etc/fim-realtime-test/testfile.txt` | 11:22:31 | 21:31:54 |
| `/etc/fim-polling-test/testfile.txt` | 11:22:31 | 21:33:17 |

(Note: the two timestamp sets use different clock references from the terminal and dashboard; what matters is the **gap between them**.)

**Detection delay difference: approximately 82 seconds**, consistent with the 120-second polling interval, since the file change landed partway through a polling cycle and had to wait for the next scheduled scan.

Both changes triggered the same rule:

| Rule ID | Level | Description |
|---|---|---|
| 550 | 7 | Integrity checksum changed |

## Analyst takeaways
- Real-time monitoring (via inotify) detects changes almost immediately; scheduled polling can lag by up to the full scan interval.
- The same rule fires regardless of mode; only the timing differs. An analyst reviewing an FIM alert should check the monitoring mode to understand how much time may have already passed since the actual change.
- In production, real-time mode is reserved for small, sensitive directories (`/etc`, SSH config, web roots) because it has a higher resource cost than scheduled scanning across an entire filesystem.
- A file change alert alone does not indicate whether the change was authorized. In a real environment, this would be cross-checked against change tickets, login logs and who-data (the user and process that made the change).

## Reference
Wazuh Proof of Concept Guide: [File Integrity Monitoring](https://documentation.wazuh.com/current/proof-of-concept-guide/poc-file-integrity-monitoring.html)
