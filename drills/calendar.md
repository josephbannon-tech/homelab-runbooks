# Drill calendar

Backups are rehearsed on a rotation, not when there is time. Each drill is logged with date, what was restored, from which archive, how long, and what was learned.

| Drill | Cadence | Next due | Last |
|---|---|---|---|
| Proxmox guest restore (rotate LXC / VM) | quarterly | 2027-03-08 | 2026-11-23, VM, 34 s, PASSED (2026-09-08, LXC, 31 s, PASSED) |
| Off-site seed restore from a non-runner host | quarterly, with the USB refresh | 2027-03 | 2026-11-29, both tags in full, 6.2 GiB, every file checksum-identical to source, PASSED (2026-08-30, PASSED) |
| Sealing-key recovery-unseal of every committed secret | after every monthly key renewal | first morning after the renewal (next about 2027-01-29) | 2026-12-30, five hours after the renewal: 9 keys in the cluster and 9 in the NAS backup copy, 16 of 16 secrets using only that copy, plus `sops -d` with the restored age key, PASSED (2026-12-03, 16 of 16; 2026-11-30, 14 of 14 with 8 keys; 2026-11-06; 2026-09-09, 7/7) |
| One stateful-service restore (rotate: Open WebUI, Radicale, Syncthing, Immich DB, Vaultwarden) | quarterly | 2027-03 | 2026-12-04, Vaultwarden, live volume, real data, 88 s, PASSED; 2026-12-03, Radicale on real data (1,385 items), scratch pod, UID sets equal to live except one event newer than the backup, PASSED (2026-11-29, Syncthing; 2026-09-30 / 10-01, the other three on near-empty data) |
| Rebuild one host from its written procedure alone (restored seed, scratch guest, a session with no other context) | yearly, smallest host first | 2027-01 | never run. Every restore above proves the data comes back; none proves the instructions are enough |
| Documentation accuracy audit | quarterly | 2027-02-23 | 2026-11-23, 17 docs, 193 claims corrected (2026-09-08, about 150) |

## Log format

```text
- YYYY-MM-DD: <drill>, <archive or snapshot>, <seconds>, PASSED|FAILED. Learned: <one line>. Follow-up: <TODO link or none>.
```
