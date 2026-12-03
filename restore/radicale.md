# Restore Radicale

**What is protected**: `/data/collections` (every calendar, task list and contact as `.ics`/`.vcf`, plus Radicale's per-collection cache). **Not**: nothing else exists; the htpasswd lives in a SealedSecret in Git.
**Source**: NAS `backups/radicale/radicale-<stamp>.tar.gz`, 14 generations, nightly 02:35; heartbeat `name="radicale-backup"`; in the off-site seed. **Last rehearsed**: 2026-12-03 on real data, in a scratch pod (below): 444 KB archive, 1,385 items, untar and chown to serving in 1 s, 13 of 13 collections equal to the live server by UID except the one event created after the backup. The swap onto the live volume was last done 2026-09-30 on test data.

## Before you start

- Phones keep syncing locally (DAVx5 / Tasks.org retry); a minute of 503s is invisible to them.
- Operator-owned replicas are declared on the `Application`.

## Steps

1. `scp nas:/mnt/.../backups/radicale/radicale-<stamp>.tar.gz /tmp/ && tar -tzf /tmp/radicale-<stamp>.tar.gz | head`.
2. `kubectl -n pim scale deploy radicale --replicas=0`; wait for the pod to go (select by the deployment, not `app=radicale`, which also matches completed backup Job pods).
3. Helper pod with PVC `radicale-data` at `/data`, running as root with `CHOWN`, `FOWNER`, `DAC_OVERRIDE` added. Copy the archive in via `exec -i ... cat >`.
4. In the helper:

   ```bash
   cd /data && tar -tzf /tmp/a.tar.gz >/dev/null && mv collections collections.pre-restore && tar -xzf /tmp/a.tar.gz -C /data && chown -R 2999:2999 /data/collections
   ```

   Radicale runs as uid 2999; the archive was written by root, so the `chown` is load-bearing.
5. Delete the helper; scale to 1; wait for Ready.

## Rehearse without downtime

A restored Radicale has no identity to clash with the live one, so the rehearsal instance only has to stay out of the Service.

1. Scratch pod in the same namespace: the same pinned image, the same config and users mounts as the Deployment, an `emptyDir` at `/data`. **No `app=radicale` label.** An init container (root, `CHOWN`/`FOWNER`/`DAC_OVERRIDE`) that waits for a marker file, so the archive can be put in place before Radicale starts.
2. Copy the archive into the init container and **compare its checksum inside the pod** with the NAS copy (see Failure modes).
3. `tar -xzf`, `chown -R 2999:2999`, create the marker. Radicale starts on the restored tree.
4. `kubectl port-forward` to the scratch pod. For every collection, fetch it from the restored instance and from the live one and compare the set of `UID`s. The only differences should be items written since the backup ran: that difference is the proof the restore is last night's state and not a view of the live volume.
5. Delete the pod.

## Verify

```bash
curl -s -u <user>:<pw> -X PROPFIND -H 'Depth: 1' http://<node>:30232/<user>/   # 207 with the collections
curl -s -u <user>:<pw> http://<node>:30232/<user>/<calendar>/<some>.ics | grep SUMMARY
```

Remove `collections.pre-restore` once satisfied.

## Rollback

- Scale down, swap `collections.pre-restore` back, `chown`, scale up.

## Failure modes seen

- 2026-12-03: `kubectl exec -i <pod> -- sh -c 'cat > /path/a.tar.gz' < a.tar.gz` delivered a truncated file three times running (32 to 196 KB of 444 KB) with exit code 0. With a second command after the `cat` in the same exec (`cat > f; sha256sum f`) the file arrived whole every time. Rule for every restore here: checksum the archive inside the pod before untarring it. `tar -tzf` caught it this time; a truncation that lands on a member boundary of an uncompressed tar would not be caught.

- 2026-09-30: `kubectl wait --for=delete -l app=radicale` waited 60 s on the completed backup Job's pod. Delete the Job first or select on the ReplicaSet.
