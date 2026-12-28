# Task #1: Custom Detection Rule Mapped to MITRE ATT&CK

## Objective
Enrol a Windows agent and a Linux agent, simulate three distinct attack behaviours across both, document the built-in Wazuh alerts that detect each one, then author a custom detection rule (ID 100000+) mapped to a specific MITRE ATT&CK technique and prove it fires on simulated activity.

## Architecture
```
Kali (Linux agent) ──┐
                      ├──► Wazuh manager (rules) ──► indexer ──► dashboard
Windows (agent)   ────┘
```

## Environment
| Component | Details |
|---|---|
| Wazuh manager/indexer/dashboard | v4.14, Ubuntu 24.04, Azure VM (8 GB RAM, 64 GB disk) |
| Linux agent | Kali Linux, Wazuh agent |
| Windows agent | Windows 10/11 desktop, Wazuh agent + Sysmon |

## Part 1: Agent enrolment
Both agents were enrolled and confirmed **Active** under Agents management → Summary before any testing began. The Windows agent additionally required **Sysmon** (Microsoft's free process-logging tool) to be installed and wired into `ossec.conf` via an `eventchannel` localfile entry, since Wazuh does not inspect Windows process command lines without it.

## Part 2: Simulated activity and built-in detections

### 1. SSH brute force (Linux)
Simulated 12 failed SSH logins against a non-existent user, from the same source, in a short window:
```bash
sudo systemctl start ssh
for i in $(seq 1 12); do \
  sshpass -p wrongpass ssh -o PubkeyAuthentication=no hacker@127.0.0.1; \
  sleep 7; \
done
```

| Rule ID | Level | Description | MITRE |
|---|---|---|---|
| 5710 | 5 | Login attempt with a non-existent user | T1110 (family) |
| 5503 | 5 | PAM: user login failed | T1110 (family) |
| 5712 | 10 | Multiple authentication failures from the same source within 120 seconds | **T1110** |

Rule 5712 is a correlation rule: it did not fire on the first failed attempt, only once the threshold of repeated failures from one source was crossed, demonstrating frequency-based detection rather than single-event matching.

### 2. Unauthorized file modification — File Integrity Monitoring (Linux)
A test directory was placed under real-time FIM monitoring:
```xml
<directories check_all="yes" realtime="yes" report_changes="yes">/home/kali/secret</directories>
```
A file was created, modified, and deleted inside it:
```bash
echo "salary list" > /home/kali/secret/test.txt
echo "burglar was here" >> /home/kali/secret/test.txt
rm /home/kali/secret/test.txt
```

| Rule ID | Level | Description |
|---|---|---|
| 554 | 5 | File added to the monitored directory |
| 550 | 7 | File content/attributes changed (checksum mismatch) |
| 553 | 7 | File deleted from the monitored directory |

With `report_changes="yes"` enabled, rule 550's alert included a `syscheck.diff` field showing the exact line that was added, direct evidence of what changed, not just that a change occurred.

### 3. Suspicious process — encoded PowerShell (Windows)
A base64-encoded PowerShell command was executed to simulate an obfuscation technique commonly used to evade simple string-matching defences:
```powershell
& "$env:SystemRoot\System32\WindowsPowerShell\v1.0\powershell.exe" -EncodedCommand dwBoAG8AYQBtAGkA
```
(This decodes to the harmless command `whoami`.)

| Rule ID | Level | Description | MITRE |
|---|---|---|---|
| 92057 | 12 | Suspicious encoded PowerShell command line detected | **T1059.001** (Command and Scripting Interpreter: PowerShell) |

## Part 3: Custom detection rule

### Design
Rule 92057 is Wazuh's built-in detection for encoded PowerShell. The assignment's challenge was to author an original rule, not just rely on a stock one. The approach taken: build a **child rule** that triggers specifically on rule 92057's output, re-validates the command line against a stricter pattern, and raises the severity, a realistic SOC task (tuning/extending a vendor ruleset rather than replacing it).

```xml
<group name="local,windows,sysmon,">
  <rule id="100100" level="13">
    <if_sid>92057</if_sid>
    <field name="win.eventdata.commandLine" type="pcre2">(?i)\s-(e|ec|en|enc|encodedcommand)\s</field>
    <description>CUSTOM: Encoded PowerShell command run on $(win.system.computer)</description>
    <mitre>
      <id>T1059.001</id>
    </mitre>
  </rule>
</group>
```

**Rule logic, explained:**

| Element | Purpose |
|---|---|
| `id="100100"` | Custom rule ID space (100000+), required to avoid colliding with vendor rule IDs |
| `if_sid: 92057` | Only evaluated after the built-in rule has already matched, this rule narrows and escalates rather than duplicating detection logic |
| `field` (PCRE2 regex) | Case-insensitive match for any of PowerShell's encoded-command switch variants (`-e`, `-ec`, `-enc`, `-EncodedCommand`) inside the actual command line |
| `level="13"` | Deliberately raised above the parent rule's level 12, to surface this specific pattern as higher priority in triage queues |
| `$(win.system.computer)` | Dynamic field substitution, the hostname is filled in at alert time, so the description is specific to the machine that triggered it |
| `<mitre><id>T1059.001</id>` | Explicit technique mapping, required by the task and useful for any downstream MITRE-based reporting/dashboarding |

### Validation
The rule was validated for syntax before being loaded into production:
```bash
/var/ossec/bin/wazuh-analysisd -t && systemctl restart wazuh-manager
```

The same encoded PowerShell command was executed again, and the dashboard was queried:
```
rule.id:(100100 or 92057)
```

**Result:** rule **100100, level 13** fired correctly on the Windows agent, confirming the custom rule activates on live traffic and supersedes the generic 92057 alert in the event list.

## Full detection summary

| Test | Host | Rule ID | Level | MITRE Technique |
|---|---|---|---|---|
| Fake-user login attempt | Linux | 5710 | 5 | T1110 (family) |
| SSH brute force (correlated) | Linux | 5712 | 10 | T1110 |
| File added | Linux | 554 | 5 | T1565.001 (family) |
| File modified | Linux | 550 | 7 | T1565.001 (family) |
| File deleted | Linux | 553 | 7 | T1565.001 (family) |
| Encoded PowerShell (built-in) | Windows | 92057 | 12 | T1059.001 |
| Encoded PowerShell (custom rule) | Windows | **100100** | **13** | **T1059.001** |

## Troubleshooting encountered
- **Dashboard showed "not ready yet" on first login.** Root cause check via Azure's Run Command showed all three Wazuh services (`indexer`, `manager`, `dashboard`) as `inactive`. This was traced to running the health check on the wrong machine (the Kali agent instead of the Wazuh server itself); once run against the correct VM, all services were confirmed `active` with sufficient memory (8 GB) and disk (43 GB free).
- **`powershell.exe` not recognized.** PowerShell's short alias wasn't resolving in the shell context used; invoking it by full path (`$env:SystemRoot\System32\WindowsPowerShell\v1.0\powershell.exe`) resolved it.
- **Custom rule not firing on first test.** The manager had been restarted with the new rule loaded, but no new Sysmon event had occurred since the restart, Wazuh only evaluates new events against new rules, not historical ones. Re-triggering the encoded PowerShell command after confirming the rule syntax passed (`wazuh-analysisd -t`) produced the expected alert.
- **Unrelated vulnerability-detector alerts (23504, 23505) appeared during testing.** These were Windows Update-related CVE findings on the host itself, unrelated to the simulated attacker activity, and were filtered out of search results with `NOT rule.groups:vulnerability-detector` to keep the evidence focused.

## Analyst takeaways
- Built-in rules and custom rules are not mutually exclusive: a well-designed custom rule often **extends** an existing detection (via `if_sid`) rather than reimplementing it from scratch, this mirrors real SOC rule-tuning work far more than writing rules in isolation.
- MITRE ATT&CK mapping should be explicit and verifiable in the rule itself (`<mitre><id>`), not just asserted in documentation, since this is what lets a dashboard or SIEM summarise detections by technique/tactic automatically.
- Correlation-based rules (like 5712) prove that a single log line is rarely the full picture; volume and timing across multiple log lines from the same source is what separates a routine failure from an active attack.
- Validating rule syntax (`wazuh-analysisd -t`) before restarting the manager is a basic but important safety habit, a broken rule file can silently stop the manager from loading any custom rules at all.

## Reference
Task completed as part of a cybersecurity internship assignment (NCCS-NED): *Author a custom detection mapped to MITRE ATT&CK in Wazuh on Azure*.
