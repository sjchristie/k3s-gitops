## 1. Goal

Be able to rebuild the cluster's state after a failure:

- Take and list **etcd snapshots** (the copy of everything the Kubernetes API knows).
- Keep a copy of a snapshot, and of the K3s token, **off the Pi**.
- Back up the **Secrets that are not in Git**.
- **Restore** a snapshot on the same Pi.

You need `cluster-init: true` in the K3s config file. The chapter _Install K3s and connect kubectl_ set it. Without it K3s uses SQLite and none of the `k3s etcd-snapshot` commands below work.

**Sources.** Both pages are the K3s documentation, "latest" version, as published by SUSE. Opened on 25 Nov 2026:

|Page|Address|
|---|---|
|k3s etcd-snapshot (snapshots, schedule, delete, restore, restore to new hosts, security)|`https://documentation.suse.com/en-us/cloudnative/k3s/latest/en/cli/etcd-snapshot.html`|
|Backup and Restore (the server token must be backed up)|`https://documentation.suse.com/en-us/cloudnative/k3s/latest/en/datastore/backup-restore.html`|

**Not opened:** the `secrets-encrypt` page, the `token` page, the upgrade and roll-back pages, and the S3 options (this guide does not use S3).

## 2. What a snapshot holds, and what it does not

|In a snapshot|Not in a snapshot|
|---|---|
|A complete copy of the etcd datastore, including the cluster CA certificates and private keys (etcd-snapshot page, section _Security_)|The Git repository. Argo CD reads it from GitHub|
|Every object the API holds: Applications, Deployments, HTTPRoutes, Certificates, **Secrets**. This list of kinds is general Kubernetes knowledge, **no page opened**|**The data inside volumes.** OpenEBS hostpath data stays on the Pi's disk, NFS data stays on the NAS. General Kubernetes knowledge, **no page opened**|
||Files on the Pi: `/etc/rancher/k3s/config.yaml` and `~/.bashrc`. Recreate them from the chapter _Install K3s and connect kubectl_|
||Files on your workstation: the tunnel `.json` files and `cert.pem`. The chapter _Cloudflare Tunnel_ made them. This chapter does not touch them|

Three facts from the documentation that shape the rest of the chapter:

1. K3s takes a snapshot at 00:00 and 12:00 system time and keeps 5, so you have about two and a half days of history (your listing in step 1 shows exactly that). They are saved on the Pi's own disk, which here is the same USB stick that holds everything else. **A snapshot on the failed disk is gone with it.** Step 4 copies one off the Pi.
2. Snapshots you take by hand are never deleted by K3s. You delete them yourself (step 3).
3. **A snapshot is as sensitive as a password file.** An attacker with the file can read all Kubernetes resources that are not encrypted, which includes every Secret. This guide does not turn on Secrets encryption, so its Secrets are not encrypted. With the file **and** the server token the attacker also gets the cluster's CA private keys. Keep both away from the repository, from chat, and from shared folders.

## 3. Steps

### Step 1: See the snapshots K3s already takes

Run in **[CP]**:

```bash
sudo k3s etcd-snapshot ls

sudo ls -l /var/lib/rancher/k3s/server/db/snapshots
```

The first command lists the snapshots K3s knows about. 

The second shows the files. 

The documentation gives `/var/lib/rancher/k3s/server/db/snapshots` as the default folder, and names scheduled snapshots `etcd-snapshot` followed by the node name and a timestamp.

If your Pi has run for less than 12 hours since the install, the list can be empty. Go to step 2.

Real output, (the `WARN` lines are explained below):

```
Name                           Location                                                                       Size     Created
etcd-snapshot-cp-01-1795356003 file:///var/lib/rancher/k3s/server/db/snapshots/etcd-snapshot-cp-01-1795356003 14979104 2026-11-23T00:00:03+10:00
etcd-snapshot-cp-01-1795399201 file:///var/lib/rancher/k3s/server/db/snapshots/etcd-snapshot-cp-01-1795399201 14979104 2026-11-23T12:00:01+10:00
etcd-snapshot-cp-01-1795442402 file:///var/lib/rancher/k3s/server/db/snapshots/etcd-snapshot-cp-01-1795442402 23654432 2026-11-24T00:00:02+10:00
etcd-snapshot-cp-01-1795485604 file:///var/lib/rancher/k3s/server/db/snapshots/etcd-snapshot-cp-01-1795485604 23654432 2026-11-24T12:00:04+10:00
etcd-snapshot-cp-01-1795528802 file:///var/lib/rancher/k3s/server/db/snapshots/etcd-snapshot-cp-01-1795528802 23654432 2026-11-25T00:00:02+10:00
```

and for the folder:

```
-rw------- 1 root root 14979104 Nov 23 00:00 etcd-snapshot-cp-01-1795356003
-rw------- 1 root root 14979104 Nov 23 12:00 etcd-snapshot-cp-01-1795399201
-rw------- 1 root root 23654432 Nov 24 00:00 etcd-snapshot-cp-01-1795442402
-rw------- 1 root root 23654432 Nov 24 12:00 etcd-snapshot-cp-01-1795485604
-rw------- 1 root root 23654432 Nov 25 00:00 etcd-snapshot-cp-01-1795528802
```

This matches the documentation: five scheduled snapshots, at 00:00 and 12:00 system time, in the default folder. The files belong to root and are readable by root only. Your sizes and numbers will differ.

**The `WARN` lines.** Every `k3s etcd-snapshot` command printed ten lines like `WARN[0000] Unknown flag --node-ip found in config.yaml, skipping`, one for each key in `/etc/rancher/k3s/config.yaml` (`node-ip`, `cluster-init`, `disable-network-policy`, `flannel-backend`, `disable-kube-proxy`, `disable-cloud-controller` and four `disable` entries).

The commands worked anyway, and the snapshot was saved. K3s itself still reads the file; the warnings came from the snapshot tool only.

**The cause is not established**: the pages opened for this chapter do not mention it. Ignore these lines, and do not change `config.yaml` because of them.

**Optional: hide the warnings.** To hide them, filter out the "Unknown flag" lines. When the output is piped, K3s prints each warning in the longer `level=warning` form, so the filter matches that:

```bash
sudo k3s etcd-snapshot ls 2>&1 | grep -v 'level=warning msg="Unknown flag'
```

Other warnings and errors still appear.

### Step 2: Take a snapshot now

Do this before any change you are not sure about. The `--name` option sets the first part of the name and is documented for `save`.

Run in **[CP]**:

```bash
sudo k3s etcd-snapshot save --name manual

sudo k3s etcd-snapshot ls
```

Real output,(without the `WARN` lines):

and the new line at the end of the list:

```
manual-cp-01-1795558548        file:///var/lib/rancher/k3s/server/db/snapshots/manual-cp-01-1795558548        23654432 2026-11-25T08:15:48+10:00
```

The name is `manual`, then the node name, then a timestamp. Your numbers will differ.

### Step 3: Delete old snapshots you took by hand

⚠️ STOP: DO NOT RUN THIS STEP NOW

It is for later clean-up. Go on to step 4 first: step 4 copies your `manual` snapshot off the Pi, and you should not delete a snapshot before a copy exists outside the Pi.

K3s removes only the scheduled snapshots when there are more than 5. Your `manual` ones stay until you remove them. List them (step 1), then delete by name. The names are shown by `ls`; this example deletes one snapshot:

Run in **[CP]**:

```bash
SNAP_NAME=manual-cp-01-1797557031

: "${SNAP_NAME:?SNAP_NAME is not set}"

sudo k3s etcd-snapshot delete "$SNAP_NAME"
```

`SNAP_NAME` above is an example name. If you run it unchanged it names a snapshot that does not exist, and the delete fails. Replace the value with a name from your own `ls` output first.

The documentation also has `k3s etcd-snapshot prune`, which deletes snapshots beyond a number you choose. Its examples use the default prefix `on-demand` and the scheduled prefix `etcd-snapshot`. Whether it works with the `manual` prefix used here was **not tried**, so this guide deletes by name.

### Step 4: Copy a snapshot and the token off the Pi

Two files are needed to restore on a new Pi: the snapshot and the server token, `/var/lib/rancher/k3s/server/token`. 

The Backup and Restore page says the snapshot is unusable without the token, because the token encrypts confidential data inside the datastore.

First, collect them in your home folder on the Pi.

The `sudo` is needed because the files belong to root. The snapshot files are owned by root with mode `-rw-------` (step 1), so the block copies with `sudo` and then hands the copies to your user.

Run in **[CP]**:

```bash
SNAP_DIR=/var/lib/rancher/k3s/server/db/snapshots

SNAP=$(sudo ls -t "$SNAP_DIR" | head -n 1)

: "${SNAP:?no snapshot found in $SNAP_DIR}"

echo "Newest snapshot: $SNAP"

mkdir -p ~/k3s-backup

sudo cp "$SNAP_DIR/$SNAP" ~/k3s-backup/

sudo cp /var/lib/rancher/k3s/server/token ~/k3s-backup/token

sudo chown -R "$(id -u):$(id -g)" ~/k3s-backup

chmod 700 ~/k3s-backup

chmod 600 ~/k3s-backup/*

ls -l ~/k3s-backup
```

What it does: `ls -t` sorts by time, `head -n 1` keeps the newest. The `: "${SNAP:?...}"` line stops with an error if the variable is empty. The last two `chmod` lines make the folder and its files readable by you only.

Real output, (the `ls -l` part; the owner name is replaced by `youruser`):

```
total 23108
-rw------- 1 youruser youruser 23654432 Nov 25 11:57 manual-cp-01-1795558548
-rw------- 1 youruser youruser      109 Nov 25 11:57 token
```

The first line of the block's output, `Newest snapshot: ...`, was not pasted, but the file name above is the `manual` snapshot from step 2. 

The token file is 109 bytes. Your sizes and times will differ.

Now pull the folder to the dev container:

Run in **[DEV]**:

```bash
CP_NODE_NAME=cp-01

: "${CP_NODE_NAME:?CP_NODE_NAME is not set}"

mkdir -p ~/k3s-backup

chmod 700 ~/k3s-backup

scp "$CP_NODE_NAME:k3s-backup/*" ~/k3s-backup/

chmod 600 ~/k3s-backup/*

ls -la ~/k3s-backup
```

`cp-01` is the example name from _Your values_. Use your own.

Real output, (inside the dev container):

```
manual-cp-01-1795558548                                                        100%   23MB 107.1MB/s   00:00
token                                                                          100%  109    86.6KB/s   00:00
total 23108
-rw------- 1 vscode vscode 23654432 Nov 25 01:58 manual-cp-01-1795558548
-rw------- 1 vscode vscode      109 Nov 25 01:58 token
```

The times differ from the Pi's listing because the container shows a different time zone.

**The dev container is not a safe home for these files.** `~/k3s-backup` lives inside the container, and a container rebuild deletes it. Get it out in two parts: first onto your computer (the host that runs the container), then into a place that is not your everyday folders.

**Part 1: from the container to the host.** `docker cp` copies a folder out of a running container. First find the container's name. 

Run in **[HOST]**:

```bash
docker ps --format '{{.Names}}'
```

Take the name of your dev container from the list and set it, then copy. `/home/vscode` is the home folder of the `vscode` user shown in the prompt. Check it in **[DEV]** with `echo ~` first; it should print `/home/vscode`. 

Run in **[HOST]**:

```bash
CONTAINER=example_container_name

: "${CONTAINER:?CONTAINER is not set}"

docker cp "$CONTAINER:/home/vscode/k3s-backup" "$HOME/k3s-backup"

chmod 700 "$HOME/k3s-backup"

chmod 600 "$HOME/k3s-backup"/*

ls -la "$HOME/k3s-backup"
```

`example_container_name` is not a real name: use the one from the list. 

Real output, (the owner name is replaced by `youruser`):

```
Successfully copied 23.7MB to /home/youruser/k3s-backup
total 23108
-rw------- 1 youruser youruser 23654432 Nov 25 12:04 manual-cp-01-1795558548
-rw------- 1 youruser youruser      109 Nov 25 12:04 token
```

The container's name was `k3s-gitops`. 

In the folder that **holds** `k3s-backup` (your home folder):

Run in **[HOST]**, 

```bash
cd "$HOME"

tar czf - k3s-backup | gpg --symmetric --cipher-algo AES256 -o "$HOME/k3s-backup.tar.gz.gpg"
```

What it does: `tar czf -` packs the folder into one compressed stream. `gpg --symmetric` encrypts it with a passphrase you type (it asks twice). 

`-o` names the output file. **Keep the passphrase somewhere other than the place that holds the file.** Without it the file cannot be opened.

Check that the file opens and holds both files. This asks for the passphrase again and prints a list; it extracts nothing:

Run in **[HOST]**:

```bash
gpg --decrypt "$HOME/k3s-backup.tar.gz.gpg" | tar tzvf -
```

Real output, (the owner name is replaced by `youruser`; the file modes are explained below):

```
gpg: AES256.CFB encrypted data
gpg: encrypted with 1 passphrase
drwxr-xr-x youruser/youruser   0 2026-11-25 12:13 k3s-backup/
-rwxr-xr-x youruser/youruser 23654432 2026-11-25 12:13 k3s-backup/manual-cp-01-1795558548
-rwxr-xr-x youruser/youruser      109 2026-11-25 12:13 k3s-backup/token
```

Your listing must show both files, with the snapshot at the size from step 1 and `token` size, before you go on. This checks sizes only, not the contents.

**A warning about file modes.** On the Pi and in the dev container the two files were `-rw-------`. In this listing they are `-rwxr-xr-x`, which means every user can read them. In this run the files had been copied onto a NAS share first, and files on that share show as `-rwxr-xr-x`. **The cause is not established.** The lesson is the same: do not put the folder itself on a share. Encrypt first, store the `.gpg` file, and delete the unencrypted folder.

Now copy `~/k3s-backup.tar.gz.gpg` to where you keep backups: an encrypted disk, a password manager that accepts a file this size (many do not), or your NAS. On the NAS, put the `.gpg` file only. Check the stored copy opens, from where it is stored (this example uses a folder called `backups` on the NAS; use your own place):

Run in **[HOST]**:

```bash
gpg --decrypt /mnt/docker-apps/backups/k3s-backup.tar.gz.gpg | tar tzvf -
```

Same three lines as before. Only then delete the unencrypted `k3s-backup` folder from every place it was copied to: your home folder on the computer, and the NAS if you put it there. Check with `ls -l` that you are deleting the right folder, because `rm -r` cannot be undone.

When you have a copy outside, remove the copy on the Pi (the original snapshot stays where K3s keeps it):

Run in **[CP]**:

```bash
rm -r ~/k3s-backup
```

### Step 5: Back up the Secrets that are not in Git

These Secrets were made with `kubectl` and are not in the repository, so neither Git nor Argo CD can bring them back. 

The guide's steps made four this way: the tunnel credentials, the Cloudflare token, `searxng-secret` and `grafana-admin`. A snapshot contains them, but restoring a snapshot replaces the whole cluster. A separate file per Secret lets you put one back, or put them into a **rebuilt** cluster that has no snapshot.

The block below finds each Secret by **name** in any namespace, and writes one YAML file per Secret.

It builds the YAML itself from four fields: name, namespace, type and data. It does that because `kubectl get secret -o yaml` also prints `uid`, `resourceVersion` and `creationTimestamp`, and a file that holds those cannot be used to create the Secret again. **Labels and annotations are not saved.** 

If one of your Secrets needs a label or an annotation to work, this block loses it. None of the four is known to need one, but this was **not checked**.

Look at the Secrets that exist first. 

Run in **[DEV]**:

```bash
kubectl get secrets -A --field-selector type!=helm.sh/release.v1
```

This lists every Secret except the records Helm keeps for each release. 

Real output: 26 Secrets. 

Four of them were made by hand with `kubectl`, and those are the ones to save:

|Namespace|Name|Keys|Made|
|---|---|---|---|
|`cert-manager`|`cloudflare-api-token`|1|By hand, with `kubectl`|
|`cloudflared`|`tunnel-credentials`|1|By hand, with `kubectl`|
|`searxng`|`searxng-secret`|1|By hand, with `kubectl`|
|`monitoring`|`grafana-admin`|2|By hand, with `kubectl`|

The other 22 are made by the programs themselves: 
- Argo CD (`argocd-secret` and others)
- cert-manager (the two `letsencrypt-*-account-key` Secrets
- `cert-manager-webhook-ca` and the TLS Secret `wildcard-tls`)
- Cilium (`cilium-ca`, `hubble-server-certs` and the `cilium-sync-secret-...` one)
- K3s (`k3s-serving` and the node password)
- Prometheus stack (the `alertmanager-...` and `prometheus-...` ones).

They come back when those programs start again, so they are **not** saved separately.

That is **general knowledge of how these programs work, not checked in documentation**; the four above are the Secrets that the guide's own steps made by hand.

If you made any other Secret with `kubectl`, add its name to the list below.

Run in **[DEV]**:

```bash
BACKUP_DIR=$HOME/k3s-secrets-backup

SECRET_NAMES="searxng-secret grafana-admin cloudflare-api-token tunnel-credentials"

: "${BACKUP_DIR:?BACKUP_DIR is not set}"

: "${SECRET_NAMES:?SECRET_NAMES is not set}"

TEMPLATE='apiVersion: v1{{"\n"}}kind: Secret{{"\n"}}metadata:{{"\n"}}  name: {{.metadata.name}}{{"\n"}}  namespace: {{.metadata.namespace}}{{"\n"}}{{with .type}}type: {{.}}{{"\n"}}{{end}}data:{{"\n"}}{{range $k,$v := .data}}  {{$k}}: {{$v}}{{"\n"}}{{end}}'

mkdir -p "$BACKUP_DIR"

chmod 700 "$BACKUP_DIR"

for NAME in $SECRET_NAMES; do
  NS=$(kubectl get secrets -A --field-selector "metadata.name=$NAME" -o jsonpath='{.items[0].metadata.namespace}')
  if [ -z "$NS" ]; then echo "NOT FOUND: $NAME"; continue; fi
  kubectl get secret "$NAME" -n "$NS" -o go-template="$TEMPLATE" > "$BACKUP_DIR/$NS.$NAME.yaml"
  chmod 600 "$BACKUP_DIR/$NS.$NAME.yaml"
  echo "saved $NS.$NAME.yaml"
done

ls -l "$BACKUP_DIR"
```

What it does, line by line:

- `SECRET_NAMES` is the list of Secret names. The loop runs once per name.
- `TEMPLATE` is the layout of the output file. `{{"\n"}}` is a line break, `{{range ...}}` writes one `key: value` line per entry in `data`. The values stay base64 encoded, exactly as Kubernetes stores them.
- The `kubectl get secrets -A --field-selector ...` line asks every namespace for a Secret with this name and keeps the namespace of the first one found.
- If the name is not found, it prints `NOT FOUND` and goes on to the next name. **Read the output**: a `NOT FOUND` means that Secret is **not** saved.
- Each file is named `namespace.name.yaml` and readable by you only.

Real output, from a first run with only the first two names:

```
saved searxng.searxng-secret.yaml
saved monitoring.grafana-admin.yaml
saved cert-manager.cloudflare-api-token.yaml
saved cloudflared.tunnel-credentials.yaml

-rw------- 1 vscode vscode 198 Nov 25 03:07 cert-manager.cloudflare-api-token.yaml
-rw------- 1 vscode vscode 366 Nov 25 03:07 cloudflared.tunnel-credentials.yaml
-rw------- 1 vscode vscode 233 Nov 25 03:07 monitoring.grafana-admin.yaml
-rw------- 1 vscode vscode 204 Nov 25 03:07 searxng.searxng-secret.yaml
```

If a name appears in two namespaces the block saves only the first; each of the four names above exists once in your listing.

These files hold passwords and tokens in a form that anyone can decode.

Treat the folder like the snapshot: copy it out of the container, encrypt it, and never put it into the repository or on a share as it is. 

The commands are the same as in step 4. 

Run in **[**[HOST]**:

```bash
docker cp "k3s-gitops:/home/vscode/k3s-secrets-backup" "$HOME/k3s-secrets-backup"

cd "$HOME"

tar czf - k3s-secrets-backup | gpg --symmetric --cipher-algo AES256 -o "$HOME/k3s-secrets-backup.tar.gz.gpg"
```

After the encrypted file was stored, listing it with

```bash
gpg --decrypt "$HOME/k3s-secrets-backup.tar.gz.gpg" | tar tzvf -
```

```
drwx------ youruser/youruser   0 2026-11-25 13:07 k3s-secrets-backup/
-rw------- youruser/youruser 198 2026-11-25 13:07 k3s-secrets-backup/cert-manager.cloudflare-api-token.yaml
-rw------- youruser/youruser 366 2026-11-25 13:07 k3s-secrets-backup/cloudflared.tunnel-credentials.yaml
-rw------- youruser/youruser 233 2026-11-25 13:07 k3s-secrets-backup/monitoring.grafana-admin.yaml
-rw------- youruser/youruser 204 2026-11-25 13:07 k3s-secrets-backup/searxng.searxng-secret.yaml
```

The four sizes are the same as in the `ls -al` above. The snapshot archive from step 4 was listed the same way from its stored place, with the snapshot and `token`.

After that the plain folders were deleted from the computer and the NAS.

### Step 6: Check the Secret backup without changing anything

A server-side dry run asks the cluster what applying the files would do, and changes nothing. 

Run in **[DEV]**:

```bash
BACKUP_DIR=$HOME/k3s-secrets-backup

kubectl apply --dry-run=server -f "$BACKUP_DIR"
```

Real output, 25 Nov 2026, with the two files saved so far:

```
Warning: resource secrets/grafana-admin is missing the kubectl.kubernetes.io/last-applied-configuration annotation which is required by kubectl apply. kubectl apply should only be used on resources created declaratively by either kubectl create --save-config or kubectl apply. The missing annotation will be patched automatically.
secret/grafana-admin configured (server dry run)
Warning: resource secrets/searxng-secret is missing the kubectl.kubernetes.io/last-applied-configuration annotation which is required by kubectl apply. kubectl apply should only be used on resources created declaratively by either kubectl create --save-config or kubectl apply. The missing annotation will be patched automatically.
secret/searxng-secret configured (server dry run)
```

One `configured (server dry run)` line per file means the file is accepted.

An error means the file is not usable.

The `Warning` lines are expected: these Secrets were made with `kubectl create` without `--save-config`, so a real apply adds that annotation to them. The warning text says so itself. 

Nothing is changed by the dry run. 

With all four files you get four `configured (server dry run)` lines.

`cloudflare-api-token` printed no `Warning` line, so it was made in a way that stored the annotation; the other three printed the warning.

To see how many entries each file holds, without printing any value:

Run in **[DEV]**:

```bash
BACKUP_DIR=$HOME/k3s-secrets-backup

for F in "$BACKUP_DIR"/*.yaml; do echo "$F: $(grep -c '^  [a-zA-Z0-9._-]*: ' "$F") lines with a value (includes the name and namespace lines)"; done
```

Each file has two lines for `name` and `namespace`, so a Secret with one key shows 3. Expect 4 for `grafana-admin` (two keys) and 3 for each of the other three, from the `DATA` column of your listing. The output holds no secret values.

Real output, for all four files:
```
/home/vscode/k3s-secrets-backup/cert-manager.cloudflare-api-token.yaml: 3 lines with a value (includes the name and namespace lines)
/home/vscode/k3s-secrets-backup/cloudflared.tunnel-credentials.yaml: 3 lines with a value (includes the name and namespace lines)
/home/vscode/k3s-secrets-backup/monitoring.grafana-admin.yaml: 4 lines with a value (includes the name and namespace lines)
/home/vscode/k3s-secrets-backup/searxng.searxng-secret.yaml: 3 lines with a value (includes the name and namespace lines)
```

### Step 7: Restore a snapshot on the same Pi

**This replaces everything the cluster knows with the state at the time of the snapshot.** Anything created after the snapshot, such as a Secret or a new Application, is gone. 

Volume data is not touched. 

Decide first which snapshot you want: 

Run in **[CP]**:

```bash
sudo k3s etcd-snapshot ls
```

The documentation lists what K3s does during a restore: it moves the current etcd files to `<data-dir>/server/db/etcd-old-<timestamp>/`, extracts the snapshot, starts etcd, and removes every other cluster member. With one server there are none.

The restore uses the same version or a newer one. Do not restore a snapshot from an older version that you could not have upgraded from directly (etcd-snapshot page).

Set the snapshot to restore. **`NAME_FROM_LS` is not a real name**: replace it with a name from `sudo k3s etcd-snapshot ls`. K3s is still running at this point, and the block only checks the file.

Run in **[CP]**:

```bash
SNAP_PATH=/var/lib/rancher/k3s/server/db/snapshots/NAME_FROM_LS

: "${SNAP_PATH:?SNAP_PATH is not set}"

sudo test -f "$SNAP_PATH" && echo "found: $SNAP_PATH" || echo "NOT FOUND: $SNAP_PATH"
```

It must print `found:`. 

If it prints `NOT FOUND:` or nothing, the path is wrong: fix it and run the block again. Do not go on.

The next block stops K3s and starts the restore **in one chain**. `&&` runs the next command only if the one before it succeeded, so if the snapshot file is missing, K3s is not stopped and nothing is reset.

Run in **[CP]**:

```bash
: "${SNAP_PATH:?SNAP_PATH is not set}" && sudo test -f "$SNAP_PATH" && sudo systemctl stop k3s && sudo k3s server --cluster-reset --cluster-reset-restore-path="$SNAP_PATH"
```

**Run both blocks in the same terminal session.** `SNAP_PATH` is lost when you log out of the Pi. 

The first command in the chain now stops with `SNAP_PATH is not set` if it is empty.

`--cluster-reset` makes this the only member of a new etcd cluster. `--cluster-reset-restore-path` names the snapshot.


Output
```
INFO[0007] etcd server stopped
```


Run in **[CP]**:

```bash
sudo systemctl start k3s

sudo systemctl is-active k3s

kubectl get nodes
```

Expected: `active`, and the node `Ready`. Then look at the Applications:

Run in **[CP]**:

```bash
kubectl get applications -A
```

Applications with automatic sync (`hello`, `homepage`, `searxng`) go back to what is in Git by themselves.

The infrastructure Applications use manual sync, so sync them yourself if one shows `OutOfSync`.

The documentation also notes a safety file, `/var/lib/rancher/k3s/server/db/reset-flag`, which K3s creates during a reset so that you cannot run two resets in a row. K3s deletes it when it starts normally.

### Step 8: Put back a Secret

If a restore went back to a time before a Secret was created, or you are rebuilding with no snapshot, apply the saved file. The namespace in the file must exist first.

Run in **[DEV]**:

```bash
BACKUP_DIR=$HOME/k3s-secrets-backup
kubectl apply -f "$BACKUP_DIR"
```

To put back one Secret, give `-f` that one file. If you get `namespaces "..." not found`, the namespace does not exist yet. Creating Namespaces and Applications in the right order belongs to the chapter on teardown and rebuild, and has not been tested here.

### If the Pi itself is gone

The documentation covers restoring to a **different** host. You need the snapshot **and** the token (step 4), and you pass the token to the restore. Install K3s again as in _Install K3s and connect kubectl_ (same `config.yaml`), stop it, copy the snapshot onto the new Pi, then:

Run in **[CP]**:

```bash
sudo systemctl stop k3s

SNAP_PATH=$HOME/k3s-backup/manual-cp-01-1764000000

TOKEN_FILE=$HOME/k3s-backup/token

: "${SNAP_PATH:?SNAP_PATH is not set}"

: "${TOKEN_FILE:?TOKEN_FILE is not set}"

sudo test -f "$SNAP_PATH" && sudo test -f "$TOKEN_FILE" && echo "both files found"

sudo k3s server --cluster-reset --cluster-reset-restore-path="$SNAP_PATH" --token="$(sudo cat "$TOKEN_FILE")"
```

The two paths are examples: use your own. Two warnings from the documentation: the node resources are inside the snapshot, so delete any old node that no longer exists afterwards (`kubectl delete node NAME`), and if the K3s config file sets a `token`, it must be the same value as the backed-up one or K3s will not start. This path was **not tried**, and whether a fresh install can be restored this way without other steps is **not stated** on the page.


Run in **[DEV]**:

```bash
git status

git add "docs/15 maintenance and backup.md"

git commit -m "Add maintenance and backup document"

git push origin main

git status --short
```

The last command must print nothing. 



## 4. Checkpoint

- [ ] **[CP]** `sudo k3s etcd-snapshot ls` lists at least one snapshot
- [ ] **[CP]** A snapshot named `manual-...` exists after step 2
- [ ] A copy of the snapshot **and** of `token` is outside the Pi, outside the repository and outside the container
- [ ] **[DEV]** `ls -l ~/k3s-secrets-backup` shows one file per Secret (four, if you added the other two names), mode `-rw-------`
- [ ] **[DEV]** `kubectl apply --dry-run=server -f ~/k3s-secrets-backup` ends every line in `(server dry run)`
- [ ] Nothing from `~/k3s-backup` or `~/k3s-secrets-backup` is in the repository: `git status --short` in the repository shows neither

This chapter creates no repository files, so there is no commit step.

## 5. If it fails

|Symptom|Cause|Fix|
|---|---|---|
|`k3s etcd-snapshot save` fails, or says nothing about etcd|K3s was installed without `cluster-init: true`|See the last row of _If it fails_ in _Install K3s and connect kubectl_|
|Ten `WARN ... Unknown flag ... found in config.yaml, skipping` lines before the output|Seen on every `k3s etcd-snapshot` command on 25 Nov 2026. The commands still worked. Cause not established|Ignore them|
|`ls` shows no scheduled snapshots|Less than 12 hours since K3s started, or scheduled snapshots are switched off (`etcd-disable-snapshots`, documented)|Wait, or take one with step 2. Check `/etc/rancher/k3s/config.yaml` for that key|
|Step 5 prints `NOT FOUND: NAME`|No Secret with that name, or a typo in `SECRET_NAMES`|Check the name against `kubectl get secrets -A`|
|Step 5 prints a `kubectl` error about `array index out of bounds`|The Secret does not exist. Reconstructed, not seen|Same as above|
|The restore command ends with an error and K3s does not start afterwards|**Cause not established**|Read the log: `sudo journalctl -u k3s --no-pager -n 50`, and paste it|
|The chain prints nothing and you get your prompt back, and K3s is still running|`SNAP_PATH` was empty or wrong, because it was pasted in a new login session, so `test -f` failed and the chain stopped before `systemctl stop`. Real run, 25 Nov 2026 (the older chain, without the `:?` check). Inferred from the output, which showed no error: after it the node was `Ready` and all 11 Applications `Synced` and `Healthy`|Set `SNAP_PATH` again in the same session and run the first block of step 7|
|`FATA ... start managed database: etcd: snapshot path does not exist: ...` and the command returns to the prompt|The path in `SNAP_PATH` is not a file. Real error, 25 Nov 2026, when an example name was used. K3s had been stopped first, so the cluster was down until `sudo systemctl start k3s`|Fix the path (step 7, first block). Start K3s again: `sudo systemctl start k3s`. The chain in step 7 now checks the file before it stops K3s. Real result, 25 Nov 2026, after the start and 30 seconds: `active`, the node `Ready`, no pod outside `Running` or `Completed`, and `/var/lib/rancher/k3s/server/db` held only `etcd` and `snapshots`, so no `etcd-old-...` folder and no `reset-flag` file: the failed attempt changed nothing|
|K3s does not start after a restore to a new host, and `config.yaml` has a `token` line|The token in the file differs from the backed-up token (documented)|Use the backed-up value|
|A second `--cluster-reset` is refused|`reset-flag` exists (documented). It is removed when K3s starts normally|Start K3s with `sudo systemctl start k3s`, then try again if you must|

**Next:** _Worker node_