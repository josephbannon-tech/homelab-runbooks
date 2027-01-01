# After a TrueNAS update

**What is protected**: the boot pool, twice over. A boot-disk image of the NAS VM taken minutes before the update, and the previous boot environment, which the updater leaves in place. **What is not**: anything hand-placed in `/etc` on the old environment. The update does not carry it forward and this page redeploys it.
**Source**: TrueNAS SCALE running as a Proxmox VM with passthrough data disks. **Last run**: 2027-01-01, 25.10.7 to 25.10.10 (a minor update), install about 2 minutes with the NAS serving, about 80 s down for the reboot, monitoring dark for about 3 minutes. The rollback path has not been exercised.

## Before you start

- Down: SMB and NFS for the length of one reboot. Every client of the NAS stalls and should reconnect by itself. Pick a moment with no media streams and no ingest in flight.
- Read the release notes for the target version. A jump between trains is a major upgrade: the checks below still apply, but budget more downtime.
- Take a fresh boot-disk image of the NAS VM, to storage on the hypervisor itself, and verify it:

  ```bash
  vzdump <vmid> --storage <host-local-storage> --mode snapshot --compress zstd
  zstd -dc <archive>.vma.zst | vma verify -
  ```

  Expected: exit 0. Never write this dump to storage the NAS itself exports: the backup stalls the VM that is serving the backup's own target, and both hang.
- Confirm last night's config-database export exists (cron jobs, shares, users, rsync tasks). That export plus `zpool import` is the rebuild path if the boot disk is lost outright.
- `zpool status -x` on the NAS: `all pools are healthy`. Do not update on top of a degraded pool or a running resilver.
- Keep the canonical copies of every bespoke systemd unit within reach, outside the NAS boot pool. You will need them in step 4 of Verify.

## Steps

The update runs in two phases: install, then reboot. Each is its own command.

1. See what the updater offers:

   ```bash
   ssh nas midclt call update.status
   ```

   Expected: the target version and its train.
2. Install into a new boot environment. The NAS keeps serving:

   ```bash
   ssh nas "midclt call -j update.run '{\"train\": \"<train>\", \"version\": \"<version>\", \"reboot\": false}'"
   ```

   Expected: `-j` waits for the job and prints its result. About 2 minutes for a minor update.
3. Confirm the new environment is the one that will boot:

   ```bash
   ssh nas midclt call boot.environment.query
   ```

   Expected: the new version has `"activated": true`; the running one still has `"active": true`. The previous version stays in the list and is the rollback.
4. Check again that nothing is streaming or ingesting, then reboot:

   ```bash
   ssh nas 'midclt call system.reboot "update to <version>"'
   ```

   Expected: SSH drops, and the NAS answers again in one to two minutes.

### Why install and reboot separately

`reboot: true` does both in one job. Splitting them buys three things.

- The install is the long step and it is harmless to users. The reboot is the short step and it is the only one that hurts. Separated, the outage is one reboot long and starts when you choose.
- A failed install costs nothing. The job reports the error over a session that is still up, and the NAS carries on in the old environment.
- There is a checkpoint between the two. Step 3 shows what the next boot will load before anything is committed.

## Verify

Run these in order after the NAS is back. Steps 1 to 3 prove the NAS; step 4 restores the monitoring that steps 5 and 7 rely on.

1. Version and pools:

   ```bash
   ssh nas 'cat /etc/version; zpool status -x'
   ```

   Expected: the new version, `all pools are healthy`.
2. Services and exports:

   ```bash
   ssh nas 'midclt call service.query; showmount -e localhost'
   ```

   Expected: `cifs`, `nfs` and `ssh` in state `RUNNING`; the same export list as before the update.
3. Scheduled work:

   ```bash
   ssh nas 'midclt call cronjob.query; midclt call rsynctask.query'
   ```

   Expected: the same ids as before, all enabled. These live in the config database and carry over.
4. Redeploy the monitoring units. Both are gone from `/etc/systemd/system/` after every update:

   ```bash
   scp node_exporter.service promtail.service nas:/etc/systemd/system/
   ssh nas 'systemctl daemon-reload && systemctl enable --now node_exporter promtail && systemctl is-active node_exporter promtail'
   ```

   Expected: `active` twice. The binaries, the Promtail config and the textfile directory sit on a data pool and were never touched.
5. Textfile metrics. Within 5 minutes every file in the collector directory has a new modification time, and the collector reports no parse errors:

   ```bash
   ssh nas 'ls -l --time-style=+%H:%M /mnt/<pool>/.../node_exporter/textfile_collector/; curl -s localhost:9100/metrics | grep ^node_textfile_scrape_error'
   ```

   Expected: every time is after the boot, `node_textfile_scrape_error 0`. A file that stays old means its cron job did not come back.
6. Clients reconnect without help. On each consumer: the mount is present and a read or write succeeds (`findmnt -t cifs,nfs4` plus a file operation), the hypervisor's NAS-backed storage shows `active` in `pvesm status`, and pods with NFS volumes are still `Running` with an unchanged restart count. A mount that lists as connected and reads nothing is a wedged client session: remount the client, leave the NAS alone.
7. Prometheus: `up{hostname="<NAS>"}` is 1 again. The fast-burn alert on the NAS availability SLI ([NasErrorBudgetBurnFast](https://github.com/josephbannon-tech/homelab-observability/blob/main/runbooks/alerts/nas-burn.md)) fires for the outage and clears by itself as the window moves on. A planned reboot spends error budget like any other, and the alert clearing unaided shows the SLI recovered.

## Rollback

1. Re-activate the previous environment and reboot:

   ```bash
   ssh nas "midclt call boot.environment.activate '{\"id\": \"<previous-version>\"}'"
   ssh nas 'midclt call system.reboot "roll back to <previous-version>"'
   ```

2. Run Verify again. The old environment still holds the units it had, so step 4 should find them in place.
3. If the NAS will not boot at all, pick the previous environment from the boot menu on the VM console. If the boot pool is damaged, restore the image from Before you start ([restore/proxmox-guest-from-vzdump.md](../restore/proxmox-guest-from-vzdump.md)) and re-attach the passthrough disks.

The rollback holds only while the pools stay at their old feature level. `zpool upgrade` enables feature flags the older release may be unable to import, and there is no downgrade. Leave the pools alone until the new version has run long enough that you would never go back, and keep the old environment until then. It costs a few GB on the boot disk.

## Failure modes seen

- 2027-01-01. **Symptom:** after a minor update the NAS served files normally but had no host metrics and shipped no logs; the scrape target was down for about 3 minutes and the fast-burn alert fired. **Root cause:** the two bespoke units (`node_exporter.service`, `promtail.service`) were gone from `/etc/systemd/system/`. The runbook of the day said only major upgrades remove them. Every update, whatever its size, boots a new environment with a fresh `/etc`; the data pools, `/root` and the config database are all that carry over. **Fix:** canonical copies of both unit files kept in version control beside the other deployed scripts, and redeploying them is a numbered step here after every update. Anything registered through the TrueNAS API survives; anything written into the OS by hand does not.
