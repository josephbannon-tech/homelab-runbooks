# Restore Vaultwarden

**What is protected**: `db.sqlite3` (taken with SQLite's online backup and `integrity_check`, not a file copy), `attachments/`, `rsa_key.pem` (the server's signing key: with it, logged-in clients stay logged in), `config.json` if present, and `icon_cache/`. **Not**: nothing of value. The icon cache is derivable and goes in anyway, for the reason under Failure modes.
**Source**: NAS `backups/vaultwarden/vaultwarden-<stamp>.tar.gz`, 14 generations, nightly 02:55; heartbeat `name="vaultwarden-backup"`; in the off-site seed. **Last rehearsed**: 2026-12-04, twice on the live volume. First on throwaway entries with attachments, read back on a phone. Then on the real vault, a few hundred items, 88 s from scale-down to serving.

This is the one data store here whose loss is total and whose contents nobody can re-create. The rehearsal on throwaway data was a gate: no real password went in until it passed.

## What a restore cannot give back

The archive is ciphertext under the master password. The master password is in no backup. It and the two-step recovery code are on paper.

A vault that runs on the estate cannot be the only home of a secret needed to reach or rebuild the estate. The backup-encryption password, the account that owns the off-site storage and the VPN login each have a paper copy outside the vault, kept out of the house. Without that, restoring the vault needs a secret that is inside the vault.

## Before you start

- **Clients keep working with the server down.** Each one holds an encrypted copy and reads from it, provided the app's timeout action is Lock and not Log out. Proven with the Deployment at zero for 8 minutes: phone app closed, reopened, unlocked, an entry and a previously opened attachment read. What stops is saving, syncing and logging in on a new device.
- Operator-owned replicas are declared on the `Application`, so a scale-down sticks ([why](../backup-pattern/stateful-apps-on-argocd.md)). Confirm: `kubectl -n argocd get application vaultwarden -o jsonpath='{.spec.ignoreDifferences}'`.
- The archive is every password in ciphertext. Work in a `700` scratch directory and `shred -u` the copy at the end.

## Steps

1. If the server still runs and its data is worth having, take a fresh archive first:

   ```bash
   kubectl -n vaultwarden create job --from=cronjob/vaultwarden-backup vw-pre-restore
   kubectl -n vaultwarden logs job/vw-pre-restore -c dump
   ```

   Expected: one line with the archive name, size, and the user and item counts. Keep the counts for step 7.
2. Fetch the archive and record its checksum on both sides:

   ```bash
   scp nas:/mnt/.../backups/vaultwarden/vaultwarden-<stamp>.tar.gz . && sha256sum vaultwarden-<stamp>.tar.gz
   ssh nas sha256sum /mnt/.../backups/vaultwarden/vaultwarden-<stamp>.tar.gz
   ```

3. `kubectl -n vaultwarden scale deploy vaultwarden --replicas=0 && kubectl -n vaultwarden wait --for=delete pod -l app=vaultwarden --timeout=90s`.
4. Helper pod in the same namespace with the PVC at `/data`: the pinned Python image the backup job uses, `sleep 1800`, uid, gid and fsGroup 1000, read-only root filesystem, capabilities dropped. Any label except `app=vaultwarden`.
5. **Load the archive before deleting anything**, and checksum it in the same exec:

   ```bash
   kubectl -n vaultwarden exec <helper> -- mkdir -p /data/.restore
   kubectl -n vaultwarden exec -i <helper> -- sh -c 'cat > /data/.restore/a.tar.gz; sync; sha256sum /data/.restore/a.tar.gz' < vaultwarden-<stamp>.tar.gz
   ```

   Expected: the sum from step 2. If it differs, repeat. Nothing on the volume has changed yet, so stopping here costs nothing.
6. Empty the rest of the volume and unpack:

   ```bash
   find /data -mindepth 1 -not -path '/data/.restore' -not -path '/data/.restore/*' -delete
   cd /data && tar xzf .restore/a.tar.gz && rm -r .restore
   ```

7. Check the database before the server sees it:

   ```bash
   python3 -c "import sqlite3; c=sqlite3.connect('/data/db.sqlite3'); print(c.execute('pragma integrity_check').fetchone(), c.execute('select count(*) from users').fetchone(), c.execute('select count(*) from ciphers').fetchone(), c.execute('select count(*) from attachments').fetchone())"
   ```

   Expected: `ok` and the counts from step 1 or from the nightly job's log. `attachments/` holds one file per attachment row. `rsa_key.pem` is present.
8. Delete the helper, `scale --replicas=1`, `kubectl -n vaultwarden rollout status deploy/vaultwarden`.

## Verify

- `/alive` returns 200 through the HTTPS front, and `/api/config` reports `disableUserRegistration: true` (the restore did not reopen sign-up).
- On a client: sync by hand, read one entry, open one attachment. The phone app does not sync until asked, so an unsynced client proves nothing about the server.
- The client did not ask for a fresh login. That is `rsa_key.pem` doing its job.

## Rollback

- The archive from step 1 is the rollback. Run the same steps with it.
- If step 1 was skipped because the server was already gone, there is nothing to roll back to and nothing was lost by trying: steps 2 to 5 change no data.

## Why the steps are in this order

- **Load, verify, then delete.** The usual order (wipe, then copy in) has a window where the volume is empty and the only copy is in flight over `kubectl exec`, a path that has delivered truncated files with exit code 0 here. Staging inside the volume and checksumming first removes that window.
- **SQLite checked from the helper, not by starting the server.** A server that starts on a damaged database may write to it.
- **The restore runs as the server's uid.** No `chown` step, so no step to forget.

## Failure modes seen

- 2026-12-04: the morning after a bulk import, the server looked up a site icon for every entry at once. The LAN resolver rate-limits per client address and refused all DNS from the cluster node for 98 s; an alert then reported a household DNS outage that was not happening. A restore onto an empty volume would repeat it, so `icon_cache/` is in the archive. Server-side icon fetching was later turned off altogether, and the DNS alert got a second vantage point ([homelab-observability](https://github.com/josephbannon-tech/homelab-observability/blob/main/runbooks/alerts/pihole-dns-burn.md)).
- 2026-12-04: the server's built-in `backup` command writes its copy beside the live database, on the volume being protected. The job uses SQLite's online backup from a read-only mount in an init container instead.
- 2026-12-03, from the Radicale rehearsal and applied here from the start: `kubectl exec -i ... cat > file` can truncate with exit 0. See step 5.

## Not yet proven

- An attachment never opened on a device is not expected to be readable offline. Not tested.
- A restore with `rsa_key.pem` lost. Expected: every client must log in again; data unaffected.
