# Infrastructure Recovery: Disk Exhaustion on Wazuh Manager

## What happened
The Wazuh manager and indexer failed to start after a VM restart. `systemctl status` showed both services as `failed`.

## Diagnosis
- `journalctl -u wazuh-indexer` showed an old permissions error (`AccessDeniedException`), which turned out to be a red herring.
- `df -h /` confirmed the actual cause: the root filesystem was at **100% usage, 0 bytes available**.
- `/var/log/waagent.log` showed the Azure agent itself failing with `[Errno 28] No space left on device`, which also explained why password resets and remote commands from the Azure portal were silently failing, the agent had no disk space to apply them.

## Attempted fixes (that didn't work)
- Resized the OS disk from 30 GiB to 64 GiB in Azure.
- Restarted the VM, expecting Ubuntu to auto-expand the partition to use the new space.
- `lsblk` showed the disk was now 64G, but the partition (`sda1`) was still stuck at 29G, with 0 bytes free, so the partition could not be grown with no working space to do it in.

## Resolution
Rather than attempt a more invasive partition repair (attaching the disk to a second VM), I rebuilt a fresh VM with a properly sized disk (64 GB) and 8 GB RAM from the start, then reinstalled Wazuh.

## What I'd do differently in production
- Set up disk usage alerting before it reaches 100%, not after.
- Apply an index retention policy on the indexer so logs don't accumulate indefinitely.
- Size the initial disk generously for a service like Wazuh's indexer, which is disk-heavy by nature.

## Analyst takeaway
Infrastructure failures can masquerade as application errors. The indexer's own log pointed to a permissions issue, but the real cause was upstream: a full disk blocking every other operation, including the fixes I tried to apply. Confirming root cause with `df -h` before chasing the first error message saved significant time.
