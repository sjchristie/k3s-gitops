## 1. Goal

Install K3s on the control plane with its built-in networking, kube-proxy, load balancer, ingress and storage turned off, and connect `kubectl` from the dev container. The node will show `NotReady`. That is expected until Cilium is installed in the next chapter.

## 2. Why this chapter matters

K3s ships with defaults that this build replaces on purpose:

|K3s default|Turned off with|Replaced by|
|---|---|---|
|Flannel (pod networking)|`flannel-backend: none`|Cilium|
|K3s network policy|`disable-network-policy`|Cilium|
|kube-proxy|`disable-kube-proxy`|Cilium|
|ServiceLB|`disable: servicelb`|Cilium load-balancer addresses|
|Traefik (ingress)|`disable: traefik`|Cilium Gateway API|
|Local storage|`disable: local-storage`|OpenEBS and NFS|
|Metrics server|`disable: metrics-server`|Monitoring|
|Cloud controller|`disable-cloud-controller`|Not needed on a Pi|

If you install K3s with a plain `curl ... | sh`, you get all of the defaults and they conflict with Cilium.

The flags go in a **config file**, not on the command line. K3s reads `/etc/rancher/k3s/config.yaml` every time it starts, so a later upgrade keeps them. Your original run used command-line flags.

## 3. Steps

### Before you start: set your values

The commands use variables, so you never type a placeholder inside a command. Set them (the examples are from _Your values_ in _Start here_; use yours). If you open a new terminal, run this block again. The `:` line stops with a message when a variable is empty.

Run in **[DEV]**:

```bash
CP_NODE_NAME=cp-01

CP_NODE_IP=192.168.30.20

: "${CP_NODE_NAME:?CP_NODE_NAME is not set}" "${CP_NODE_IP:?CP_NODE_IP is not set}"
```

Nothing is printed when both are set.

### Step 1: Remove an old K3s install (only if there is one)

Check whether the Pi already has K3s:

Run in **[DEV]**:

```bash
ssh "$CP_NODE_NAME" 'ls /usr/local/bin | grep -i k3s'
```

If it prints nothing, go to step 2. Otherwise remove it and reboot:

Run in **[DEV]**:

```bash
ssh -t "$CP_NODE_NAME" 'sudo /usr/local/bin/k3s-uninstall.sh'

ssh -t "$CP_NODE_NAME" 'sudo reboot'
```

After about a minute:

Run in **[DEV]**:

```bash
ssh "$CP_NODE_NAME" 'ls /usr/local/bin | grep -i k3s; systemctl is-active k3s'
```

You should see no K3s files and `inactive`.

### Step 2: Create the K3s config file

Log in to the control plane from the dev container with `ssh "$CP_NODE_NAME"`. Steps 2 to 4 run on the Pi. The Pi has its own terminal, so set the two values there too.

Run in **[CP]**:

```bash
ssh "$CP_NODE_NAME"
```

```bash
CP_NODE_NAME=cp-01

CP_NODE_IP=192.168.30.20

: "${CP_NODE_NAME:?CP_NODE_NAME is not set}" "${CP_NODE_IP:?CP_NODE_IP is not set}"
```

The config file belongs in `/etc/rancher/k3s`, which only root can write. So first write the file to `/tmp` with the placeholder, fill in your node address, and check that no placeholder is left.

Run in **[CP]**:

```bash
cat > /tmp/k3s-config.yaml <<'EOF'
node-ip: <CP_NODE_IP>
cluster-init: true
disable-network-policy: true
flannel-backend: none
disable-kube-proxy: true
disable-cloud-controller: true
disable:
  - traefik
  - servicelb
  - local-storage
  - metrics-server
EOF

sed -i "s|<CP_NODE_IP>|$CP_NODE_IP|" /tmp/k3s-config.yaml

grep -n "<" /tmp/k3s-config.yaml
```

The `grep` line must print nothing. Then copy the file into place as root and remove the scratch copy. `install -m 644` gives the file the same mode the earlier `tee` command gave it.

Run in **[CP]**:

```bash
sudo mkdir -p /etc/rancher/k3s

sudo install -m 644 -o root -g root /tmp/k3s-config.yaml /etc/rancher/k3s/config.yaml

rm /tmp/k3s-config.yaml
```

What each setting does:

- `node-ip`: the fixed address K3s binds to. Write an **IP address** such as `<CP_NODE_IP>`, not the hostname. In a real run, `node-ip: cp-01` made the install end with `Job for k3s.service failed`.
- `cluster-init: true`: starts K3s with an embedded etcd database, which is what lets you take etcd snapshots in _Maintenance and backup_ and before an upgrade. Without it, K3s uses SQLite and `k3s etcd-snapshot` does not work. Your original run did not use it.
- The other lines turn off the defaults listed in the table above.
- Later, every `k3s etcd-snapshot` command prints ten lines like `WARN Unknown flag --node-ip found in config.yaml, skipping`, one for each of these keys. Seen on 25 Nov 2026: the commands still worked. See _Maintenance and backup_.

**How this file was built.**

The file is not copied from anywhere. It is your verified install command with each flag rewritten as a key. The rules come from the K3s documentation page _Configuration Options_, section _Configuration File_:

- K3s reads `/etc/rancher/k3s/config.yaml` when it starts, however it was installed. The install script does not manage the contents of the file.
- A command-line flag maps to the YAML key with the same name, without the leading `--`.
- A flag you can repeat is written as a YAML list.
- A true-or-false flag is written as `true` or `false`.
- If you also pass the same option on the command line, the command line wins.

Applying those rules to your original flags:

|Your original flag|Line in the file|Rule used|
|---|---|---|
|`--node-ip <CP_NODE_IP>`|`node-ip: <CP_NODE_IP>`|Same name, value after a colon|
|`--flannel-backend=none`|`flannel-backend: none`|Same name. `none` is one of the listed values|
|`--disable-network-policy`|`disable-network-policy: true`|True-or-false flag|
|`--disable-kube-proxy`|`disable-kube-proxy: true`|True-or-false flag|
|`--disable-cloud-controller`|`disable-cloud-controller: true`|True-or-false flag|
|`--disable=local-storage,metrics-server,servicelb,traefik`|`disable:` then one `- name` line each|Repeatable flag becomes a list|
|none|`cluster-init: true`|Added by this guide, see the `cluster-init` line in the list above|

Web references. Each address is plain text so you can copy it:

|What it confirms|Page|
|---|---|
|The file location, the flag-to-key rules and the command line winning|K3s documentation, Configuration Options: `https://docs.k3s.io/zh/installation/configuration` (the address contains `zh` but the text is English), also `https://documentation.suse.com/cloudnative/k3s/latest/en/installation/configuration.html`|
|`flannel-backend` accepts `none`. `disable-kube-proxy`, `disable-network-policy` and `disable-cloud-controller` exist. `cluster-init` means "initialize a new cluster using embedded Etcd". Every option on the page can also be set in the config file|K3s documentation, k3s server: `https://documentation.suse.com/en-us/cloudnative/k3s/latest/en/cli/server.html`|
|`node-ip` is an agent option, and a server accepts every agent option because it runs an agent|The same k3s server page: `https://docs.k3s.io/zh/cli/server` says so. The agent options page, `https://docs.k3s.io/kr/cli/agent`, was **not opened** for this chapter. Its excerpts were read on 25 Nov 2026 for _Worker node_, and the `node-ip` statement was not re-checked there|
|The component names that `disable` accepts: `coredns`, `servicelb`, `traefik`, `local-storage`, `metrics-server`|An older copy of the server options: `https://docs.rancher.cn/docs/k3s/installation/install-options/server-config`. The current page sends you to its section _Using the --disable flag_, which was **not opened** for this chapter|
|With a single server and no `cluster-init`, K3s uses SQLite, and the `k3s etcd-snapshot` commands apply to embedded etcd only|An older copy of the backup page: `https://docs.rancher.cn/docs/k3s/backup-restore/_index`. The current backup page was **not opened** for this chapter. The current etcd-snapshot and Backup and Restore pages were opened on 25 Nov 2026 for _Maintenance and backup_, and the SQLite statement was not re-checked there|

_Appendix: Version compatibility and sources_ lists the guide's other references.

Check the file after you create it. The list items must start with two spaces and a hyphen. If you copy from a rendered page, some viewers turn the hyphens into bullet characters, and the file is then invalid. Run in **[CP]**:

```bash
cat /etc/rancher/k3s/config.yaml
```

Expected output: the file exactly as written above, with your node address. Real output, 16 Nov 2026, with the example address:

```
node-ip: 192.168.30.20
cluster-init: true
disable-network-policy: true
flannel-backend: none
disable-kube-proxy: true
disable-cloud-controller: true
disable:
  - traefik
  - servicelb
  - local-storage
  - metrics-server
```

Differences from your original command line:

- The `K3S_TOKEN` is not set. K3s generates its own token, and a worker reads it from the control plane when you add one.
- `K3S_KUBECONFIG_MODE=644` is not used. It makes the admin kubeconfig readable by every user on the Pi. You copy the file with `sudo` in step 4 instead.
- `flannel` is not in the `disable` list. It is not a bundled component, and `flannel-backend: none` is what turns it off. The install ran without it in the list.

### Step 3: Install K3s

Install with only the version on the command line:

Run in **[CP]**:

```bash
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION="v1.35.10+k3s1" sh -s - server
```

Confirm `v1.35.10+k3s1` is still the latest 1.35 release that is not a release candidate, on the K3s release notes page for 1.35, before you run this.

Check the service:

Run in **[CP]**:

```bash
sudo systemctl status k3s --no-pager
```

It should say `active (running)`. Real output, (the times and numbers will differ for you):

```
● k3s.service - Lightweight Kubernetes
     Loaded: loaded (/etc/systemd/system/k3s.service; enabled; preset: enabled)
     Active: active (running) since Mon 2026-11-16 10:07:45 AEST; 20s ago
```

If the installer instead ends with `Job for k3s.service failed`, read the log with `sudo journalctl -u k3s --no-pager -n 30` and see _If it fails_.

### Step 4: Use kubectl on the Pi

K3s includes `kubectl`. Give your user a copy of the admin kubeconfig:

Run in **[CP]**:

```bash
mkdir -p $HOME/.kube && sudo cp -i /etc/rancher/k3s/k3s.yaml $HOME/.kube/config

sudo chown $(id -u):$(id -g) $HOME/.kube/config && chmod 600 $HOME/.kube/config
```

Answer `y` if `cp` asks to overwrite an old config.

The `kubectl` on the Pi is a link to the K3s program, and with nothing else set it reads `/etc/rancher/k3s/k3s.yaml`, which only root can read. Tell it to use your copy instead:

Run in **[CP]**:

```bash
echo 'export KUBECONFIG=$HOME/.kube/config' >> ~/.bashrc

export KUBECONFIG=$HOME/.kube/config
```

Then check:

Run in **[CP]**:

```bash
kubectl get nodes
```

You should see `<CP_NODE_NAME>` as `NotReady`, with version `v1.35.10+k3s1`. This is expected, because no network plugin exists yet. Real output, 16 Nov 2026:

```
NAME    STATUS     ROLES                AGE    VERSION
cp-01   NotReady   control-plane,etcd   3m8s   v1.35.10+k3s1
```

The `etcd` role appears because of `cluster-init: true`. To see why the node is not ready:

Run in **[CP]**:

```bash
kubectl describe node "$CP_NODE_NAME" | grep -i -A3 "Ready"
```

The message says the container runtime network is not ready and the CNI plugin is not initialized. Real output, 16 Nov 2026 (the lines you need are these; the output starts a little earlier):

```
NetworkReady=false reason:NetworkPluginNotReady message:Network plugin returns error: cni plugin not initialized
Addresses:
  InternalIP:  192.168.30.20
  Hostname:    cp-01
```

### Step 5: Connect kubectl from the dev container

You work from the dev container, so it needs its own copy of the kubeconfig, pointing at the Pi's address instead of `127.0.0.1`:

Run in **[DEV]**:

```bash
ssh "$CP_NODE_NAME" 'cat ~/.kube/config' | sed "s/127.0.0.1/$CP_NODE_IP/" > ~/.kube/config

chmod 600 ~/.kube/config

kubectl get nodes
```

The command reads the file you made in step 4 and does not run `kubectl` on the Pi. Do not use `ssh <CP_NODE_NAME> 'kubectl config view --raw'` here. Over SSH, `kubectl` on the Pi does not see the `KUBECONFIG` setting from step 4 and fails with `permission denied`. Real output, 16 Nov 2026:

```
NAME    STATUS     ROLES                AGE   VERSION
cp-01   NotReady   control-plane,etcd   10m   v1.35.10+k3s1
```

`<CP_NODE_NAME>` should show as `NotReady`. This overwrites any existing `~/.kube/config` in the container. The file contains your cluster's admin credentials. It lives in the container's `k3s-kubeconfig` volume, outside your repository. Never copy it into the repository or paste it anywhere.

### Step 6: Look at the cluster (optional)

Run in **[DEV]**:

```bash
k9s
```

Type `:nodes` to see the node, `:pods` for pods, and `:q` to quit. The top of the screen shows `K8s Rev` with `v1.35.10+k3s1`. With Traefik, the load balancer, local storage and the metrics server turned off, the pod list holds one pod: `coredns` in `kube-system`, `0/1` and `Pending`, with no IP and no node. It stays that way until Cilium is installed. Real screen, 16 Nov 2026, with k9s `v0.51.0`.

## 4. Checkpoint

- [ ] **[CP]** `sudo systemctl is-active k3s` prints `active`
- [ ] **[CP]** `cat /etc/rancher/k3s/config.yaml` shows your `node-ip` and no `<...>` placeholders
- [ ] **[CP]** `kubectl get nodes` shows `<CP_NODE_NAME>` as `NotReady`, roles `control-plane,etcd`, version `v1.35.10+k3s1`
- [ ] **[DEV]** `kubectl get nodes` shows the same from the dev container
- [ ] **[DEV]** `kubectl get pods -A` lists one pod, `coredns` in `kube-system`, as `Pending`, and none is in `Error`. k9s shows the same
- [ ] **[CP]** `sudo ls /var/lib/rancher/k3s/server/db/etcd` prints `config`, `member` and `name`. Without `sudo` you get `Permission denied`, because the folder is readable only by root

## 5. If it fails

|Symptom|Cause|Fix|
|---|---|---|
|`kubectl get nodes` says the connection to `<CP_NODE_IP>:6443` was refused|K3s is not running, or the address in `~/.kube/config` is wrong|`ssh "$CP_NODE_NAME" 'sudo systemctl restart k3s'`, then check the `sed` result: `grep server ~/.kube/config`|
|The installer ends with `Job for k3s.service failed because the control process exited with error code`|`node-ip` in `config.yaml` is a hostname. In the real run it was `cp-01`. Changing it to the IP address was the only change before K3s started. The log message was not read|Put the Pi's IP address in `node-ip`, then `sudo systemctl restart k3s`. Check the reason with `sudo journalctl -u k3s --no-pager -n 30`|
|K3s fails to start|Swap on, or memory cgroups not enabled|Re-check _Prepare the Raspberry Pis_, then `sudo journalctl -u k3s --no-pager -n 50`|
|The node is `Ready` right after the install|K3s used its default Flannel networking|The config file was missing or had a typo when K3s first started. Uninstall (step 1), fix the file, and install again|
|`kubectl describe node` shows a message about the CNI plugin|Expected, because Cilium is not installed yet|Continue to the next chapter|
|`kubectl get pods -A` shows a Traefik or `local-path` pod|`disable` was not read|Check `config.yaml` is valid YAML and in `/etc/rancher/k3s/`, then reinstall|
|`ssh "$CP_NODE_NAME" 'kubectl config view --raw'` says `permission denied` for `/etc/rancher/k3s/k3s.yaml`|Over SSH, `kubectl` on the Pi does not read `~/.bashrc`, so `KUBECONFIG` is not set. Real error, 16 Nov 2026|Use `ssh "$CP_NODE_NAME" 'cat ~/.kube/config'` as in step 5|
|`kubectl get nodes` on the Pi says `permission denied` for `/etc/rancher/k3s/k3s.yaml`|`KUBECONFIG` is not set, so `kubectl` reads the root-only file. Real error, 16 Nov 2026|Run `export KUBECONFIG=$HOME/.kube/config`, and add it to `~/.bashrc` as in step 4|
|`cp: cannot stat` or permission errors in step 4|`k3s.yaml` is readable only by root|Use `sudo cp`, as in the step, then `chown`|
|`K3s etcd-snapshot` later says no etcd|K3s was installed without `cluster-init`|Reinstall with `cluster-init: true`, or ask how to migrate from SQLite. _Reconstructed_|

**Next:** _Cilium: networking, Gateway API and LoadBalancer IPs_