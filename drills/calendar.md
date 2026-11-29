# Drill calendar

Backups are rehearsed on a rotation, not when there is time. Each drill is logged with date, what was restored, from which archive, how long, and what was learned.

| Drill | Cadence | Next due | Last |
|---|---|---|---|
| Proxmox guest restore (rotate LXC / VM) | quarterly | 2027-03-08 | 2026-11-23, VM, 34 s, PASSED (2026-09-08, LXC, 31 s, PASSED) |
| Off-site seed restore from a non-runner host | quarterly, with the USB refresh | 2027-03 | 2026-11-29, both tags in full, 6.2 GiB, every file checksum-identical to source, PASSED (2026-08-30, PASSED) |
| Sealing-key recovery-unseal of every committed secret | after every monthly key renewal | first morning after the renewal | 2026-09-09, 7/7 |
| One stateful-service restore (rotate: Open WebUI, Radicale, Syncthing, Immich DB) | quarterly | 2027-03 | 2026-11-29, Syncthing, isolated scratch pod, PASSED (2026-09-30 / 10-01, the other three) |
| Documentation accuracy audit | quarterly | 2027-02-23 | 2026-11-23, 17 docs, 193 claims corrected (2026-09-08, about 150) |

## Log format

```text
- YYYY-MM-DD: <drill>, <archive or snapshot>, <seconds>, PASSED|FAILED. Learned: <one line>. Follow-up: <TODO link or none>.
```
