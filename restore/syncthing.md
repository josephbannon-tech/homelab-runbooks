# Restore Syncthing

**What is protected**: `config/` (device identity: `cert.pem`, `key.pem`, `config.xml`; peers stay paired only if this comes back) and `vault/` (the replicated folder). **Not**: the index database (`index-v*`, rebuilt on start) and `.stversions` trash.
**Source**: NAS `backups/syncthing/syncthing-<stamp>.tar.gz`, 14 generations, nightly 02:40; heartbeat `name="syncthing-backup"`; in the off-site seed. **Last rehearsed**: 2026-11-29 on an isolated scratch pod (below): untar and chown 1 s, Syncthing serving in 2 s, same device ID as the live node, folder idle with 9 of 9 files. The swap onto the live volumes and a peer reconnecting have not been exercised.

## Before you start

- Other peers hold full replicas; this node is the always-on introducer and backup source. While it is down they sync among themselves.
- If the identity is **not** restored, every peer must re-pair; the vault still comes back from them.

## Steps

1. Fetch the archive; `tar -tzf` must list `config/cert.pem`, `config/key.pem`, `config/config.xml`, `vault/`.
2. `kubectl -n pim scale deploy syncthing --replicas=0`; wait for the pod to go.
3. Helper pod with PVCs `syncthing-config` at `/src/config` and `syncthing-vault` at `/src/vault`, root with `CHOWN`/`FOWNER`/`DAC_OVERRIDE`. Copy the archive in via `exec -i ... cat >`.
4. In the helper: `cd /src && tar -xzf /tmp/a.tar.gz -C /src && chown -R 1000:1000 /src/config /src/vault`.
5. Delete the helper; scale to 1; wait for Ready. The first start rebuilds the index (minutes for a large vault).

## Verify

- `curl -s http://<node>:30384/rest/noauth/health` → `{"status":"OK"}`.
- With the GUI credentials or API key: `GET /rest/system/status` shows the **same** device ID as before; `GET /rest/config/folders` lists `vault`; `GET /rest/config/options` still has `globalAnnounceEnabled`, `relaysEnabled`, `natEnabled` false.
- A peer reconnects without re-pairing.

## Rehearse without downtime

A restored Syncthing carries the live node's identity. Two nodes with one device ID on the same network is the thing to avoid, so the rehearsal instance runs with no network at all. The live pod is never touched.

1. Scratch pod in the same namespace: the same pinned image, `command: ["sleep","1200"]`, an `emptyDir` mounted where the app expects its data, root with `SYS_ADMIN` and `NET_ADMIN`. **No `app=syncthing` label**, or the Service selects it.
2. Copy the archive in via `exec -i ... cat >`; `tar -xzf` and `chown -R 1000:1000` as in the real steps.
3. Start it inside an empty network namespace: `unshare -n sh -c 'ip link set lo up; su-exec 1000:1000 syncthing serve --home=<config dir> --no-browser --no-upgrade'`. Prove the isolation first: a `wget` to any cluster address from inside that namespace must fail with "Network unreachable".
4. From the same namespace, with the API key from the restored `config.xml`: `GET /rest/system/status` shows the live device ID; `GET /rest/db/status?folder=vault` shows `state: idle`, `errors: 0` and `localFiles` equal to the file count in the archive; `GET /rest/system/connections` shows no peer connected.
5. Delete the pod.

Why `unshare` and not a NetworkPolicy: an empty network namespace cannot be misconfigured, and the proof of isolation is one failed `wget`. Correction, 2026-12-03: an earlier version of this page said the cluster's network-policy controller was disabled. It is not. Policies are enforced here (verified with a policy that admits one LAN host and one pod: other hosts and pods time out). The method stands; the reason given for it was wrong.

## Rollback

- Fresh PVCs give a new identity; re-pair peers. Nothing is lost that the peers hold.

## Failure modes seen

- 2026-11-29, expected and did not happen: the archive excludes the folder marker `.stfolder`, and a missing marker normally stops a folder ("folder marker missing"). With the index database also absent, Syncthing 2.1.5 recreated the marker on first start and the folder went idle. A restore that brings the index back needs the marker created by hand.
- 2026-09-30: first backup torn because `config.xml`/`key.pem` are `0600` uid 1000 and the ship container had no read capability. `DAC_READ_SEARCH` fixed it; the receiver rejected the torn archive as designed.
