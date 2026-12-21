## 1. Goal

Add a second Raspberry Pi to the cluster as an **agent** (a worker). It runs pods, and it does not run the control plane or etcd. The control plane `cp-01` stays as it is.

Before you start, know what a worker does **not** fix:

- It adds CPU and memory. It does not add disk speed to `cp-01`.
- Pods that use `openebs-hostpath` volumes keep their data in a folder on the node where they first ran, so they stay tied to that node. This is general Kubernetes behaviour, **no page opened**. Prometheus uses such a volume here. So a worker only helps Prometheus if its data moves to a better disk, as the guide's monitoring decision says.
- The etcd snapshots and the Secrets backup from _Maintenance and backup_ do not change. A worker has no etcd.

## 2. What you need

- A second Pi prepared as in _Prepare the Raspberry Pis_: its own **unique hostname**, a fixed IP address, and the same OS settings. The Quick-Start page says every node needs a unique hostname, and gives `K3S_NODE_NAME` for machines that do not have one.
- The control plane's IP address and a way to log in to both Pis.
- The same K3s version as the control plane: `v1.35.10+k3s1`.

**Sources opened:**

|Page|Address|
|---|---|
|Quick-Start Guide (join an agent with `K3S_URL` and `K3S_TOKEN`; the token is in `node-token`)|`https://docs.k3s.io/quick-start`, also `https://documentation.suse.com/en-us/cloudnative/k3s/latest/en/quick-start.html`|
|k3s agent (options: `--server`, `--token`, `--node-ip`, `--node-name`; any option can be a key in the config file). **Excerpts only**|`https://documentation.suse.com/en-us/cloudnative/k3s/latest/en/cli/agent.html`|

## 3. Steps

### Step 1: Get the join token from the control plane

The Quick-Start page says the value for `K3S_TOKEN` is stored in `/var/lib/rancher/k3s/server/node-token` on the server. This is a **different file** from the `token` you backed up in _Maintenance and backup_.

Run in **[CP]**:

```bash
sudo cat /var/lib/rancher/k3s/server/node-token
```

It prints one line. Keep the terminal open: you copy it in step 2. **This token lets any machine join your cluster.** Do not paste it into a chat, a file in the repository, or a command line you type. Step 2 reads it without showing it.

### Step 2: Set the values on the worker

Log in to the **second** Pi. 

Run in **[WORKER]**:

```bash
read -rsp "Paste the join token, then press Enter: " K3S_TOKEN_VALUE; echo

CP_NODE_IP=192.168.30.20

WORKER_NODE_IP=192.168.30.21

: "${K3S_TOKEN_VALUE:?K3S_TOKEN_VALUE is not set}"

: "${CP_NODE_IP:?CP_NODE_IP is not set}"

: "${WORKER_NODE_IP:?WORKER_NODE_IP is not set}"
```

`read -rs` waits for you to paste the token and does not show it on the screen. **Copy the first line exactly as it is. Do not replace the words in quotes with the token, and do not type angle brackets.** The token is pasted **after** you press Enter, when the line is waiting for it. `192.168.30.20` is the control plane's example address from _Your values_. `192.168.30.21` is **an example chosen for this chapter**: use the fixed address of your second Pi. Check the three variables are not empty with:

Run in **[WORKER]**:

```bash
echo "server: $CP_NODE_IP   worker: $WORKER_NODE_IP   token length: ${#K3S_TOKEN_VALUE}"
```

The token length must be more than 0. It prints the length only, not the token.

### Step 3: Write the config file

As in _Install K3s and connect kubectl_, settings go in `/etc/rancher/k3s/config.yaml`. The agent page says every option can also be set in the config file. Only `node-ip` goes in the file here. The server address and the token go on the install command in step 4, exactly as the Quick-Start page shows.

Run in **[WORKER]**:

```bash
: "${WORKER_NODE_IP:?WORKER_NODE_IP is not set}"

sudo mkdir -p /etc/rancher/k3s

printf 'node-ip: %s\n' "$WORKER_NODE_IP" | sudo tee /etc/rancher/k3s/config.yaml
```

The first line stops the block if the variable is empty, because an empty value would write `node-ip:` with nothing after it. As in the control plane chapter, write an **IP address**, not a hostname. The control plane's file also holds `flannel-backend: none`, `disable-kube-proxy: true` and other keys. **This chapter does not copy them.** The agent page, as far as the excerpts show, lists no such options for an agent, so the documentation does not say whether an agent needs them. **Not established from documentation.**

### Step 4: Install the agent

Run in **[WORKER]**:

```bash
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION="v1.35.10+k3s1" K3S_URL="https://$CP_NODE_IP:6443" K3S_TOKEN="$K3S_TOKEN_VALUE" sh -
```

Setting `K3S_URL` makes the installer set up an agent instead of a server (Quick-Start page). `INSTALL_K3S_VERSION` pins the version, as for the control plane. Confirm `v1.35.10+k3s1` is still the version in use on `cp-01` (`kubectl get nodes`) before you run this. The token is in an environment variable, so it is not part of the text you typed.

Check the service. The agent service is not called `k3s`; its name was **not confirmed** in the pages opened, so the command lists both:

Run in **[WORKER]**:

```bash
systemctl is-active k3s-agent k3s
```

Output
```
active
inactive
```

So the agent service is called `k3s-agent`, and the `k3s` (server) service is inactive on the worker. If the agent is not active, read its log with `sudo journalctl -u k3s-agent --no-pager -n 30` and see _If it fails_.

Clear the screen and the saved token:

Run in **[WORKER]**:

```bash
unset K3S_TOKEN_VALUE

clear
```

On the control plane, `clear` the terminal where the token was shown.

### Step 5: Check from the dev container

Run in **[DEV]**:

```bash
kubectl get nodes -o wide
```

Real output, 25 Nov 2026, 45 seconds after the install:

```
NAME     STATUS     ROLES                AGE   VERSION         INTERNAL-IP     EXTERNAL-IP   OS-IMAGE             KERNEL-VERSION     CONTAINER-RUNTIME
cp-01    Ready      control-plane,etcd   9d    v1.35.10+k3s1   192.168.30.20   <none>        Ubuntu 24.04.5 LTS   6.8.0-1068-raspi   containerd://2.2.10-k3s1
wrk-01   NotReady   <none>               45s   v1.35.10+k3s1   192.168.30.21   <none>        Ubuntu 24.04.5 LTS   6.8.0-1068-raspi   containerd://2.2.10-k3s1
```

The worker (`wrk-01` here) appeared within a minute, with the same K3s version and its own address.

Its roles column is `<none>`: it has no `control-plane` and no `etcd` role.

It was `NotReady` at this point because Cilium was still starting on it (see step 6). That the worker could join also shows that it can reach `192.168.30.20:6443`. 

Output:
```
NAME     STATUS   ROLES                AGE     VERSION
cp-01    Ready    control-plane,etcd   9d      v1.35.10+k3s1
wrk-01   Ready    <none>               2m20s   v1.35.10+k3s1
```

### Step 6: Check that Cilium runs on the worker

Cilium runs one pod per node (general Kubernetes behaviour for this kind of pod, **no page opened**). 

Run in **[DEV]**:

```bash
kubectl -n kube-system get pods -o wide | grep -i cilium
```

Output: two pods are on the worker

```
cilium-envoy-9t2ns                   0/1     Running    0             56s   192.168.30.21   wrk-01   <none>           <none>
cilium-src44                         0/1     Init:2/5   0             56s   192.168.30.21   wrk-01   <none>           <none>
```

Each node has **two** pods: `cilium` and `cilium-envoy`. On the worker they took about 80 seconds to become `1/1` (the `cilium` pod went through `Init` first). The operator stays on `cp-01`. If a pod stays `Init` or `CrashLoopBackOff`, read its log.

Take the pod's name from the list above and 
run in **[DEV]**:

```bash
POD_NAME=cilium-example
: "${POD_NAME:?POD_NAME is not set}"
kubectl -n kube-system logs "$POD_NAME" --all-containers --tail=30
```

`cilium-example` is not a real name: replace it with the name of the Cilium pod on the worker. Paste the output.

**The API server address Cilium uses.** Cilium here replaces kube-proxy, and it is told where the API server is. If that address were `127.0.0.1` or `localhost`, it would be right only on the control plane, and a worker's Cilium pod could not reach the API server.

Run in **[DEV]**:

```bash
kubectl -n kube-system get ds cilium -o yaml | grep -A1 -E 'KUBERNETES_SERVICE_(HOST|PORT)'
```

Output: the three containers of the Cilium DaemonSet that set these variables all have `KUBERNETES_SERVICE_HOST` = `192.168.30.20` (the control plane's example address) and `KUBERNETES_SERVICE_PORT` = `"6443"`. So the address is the control plane's real IP, not `127.0.0.1`, and a worker on the same network can use it.

Whether the worker can **reach** that address on port 6443 was not tested yet.

To check that the worker has no kube-proxy rules, since the control plane was installed with `disable-kube-proxy`:

Run in **[WORKER]**:

```bash
sudo iptables-save | grep -c KUBE-SERVICES
```

Output:
`0`. This check is this chapter's own idea, based on what kube-proxy creates; it is **not from a page**. A number above 0 would mean something is still creating those rules. So with only `node-ip` in its config file, the worker did not create kube-proxy rules. **Why is not established**: it could be that the agent takes these settings from the server, but no page opened for this chapter says so.


Run in **[DEV]**:

```bash
git status

git add "docs/16 worker node.md"

git commit -m "Add worker node document"

git push origin main

git status --short
```


## 4. Checkpoint

- [ ] **[CP]** `kubectl get nodes` shows two nodes, both `Ready`
- [ ] **[WORKER]** `systemctl is-active k3s-agent` prints `active`
- [ ] **[DEV]** A Cilium pod runs on the worker
- [ ] **[DEV]** `kubectl get pods -A --no-headers | grep -v -E 'Running|Completed'` prints nothing
- [ ] `kubectl get applications -A` still shows every Application `Synced` and `Healthy`
- [ ] The token is not in a file, in the repository or in your shell (`unset` in step 4)

This chapter creates no repository files, so there is no commit step.

## 5. If it fails

|Symptom|Cause|Fix|
|---|---|---|
|The installer fails or the agent does not stay `active`|**Cause not established.** Not run yet|`sudo journalctl -u k3s-agent --no-pager -n 30` on the worker and paste it|
|`K3S_TOKEN_VALUE is not set` right after step 2's `read` line|The `read` line was changed before it was run. Real case, 25 Nov 2026: the quoted prompt was replaced by `<token>`, which a shell reads as a file redirection, so `read` never got a variable|Run the line exactly as written, press Enter, then paste the token at the empty prompt. Check no file called `K3S_TOKEN_VALUE` or `token` was left in your home folder: `ls ~/K3S_TOKEN_VALUE ~/token` (two `No such file` errors are what you want)|
|The worker never appears in `kubectl get nodes`|Wrong server address or token, or port 6443 blocked between the two Pis. **Not tested**|Check the values with `echo "$CP_NODE_IP"` (step 2 must still be in the same terminal), and that the Pi can reach the API server: `curl -k "https://$CP_NODE_IP:6443"`. Any answer, even an error message such as `Unauthorized`, means the port is open. **Expected behaviour, not tested**|
|The worker is `NotReady` for more than a few minutes|Cilium is not running on it (step 6)|Read the Cilium pod's log. Check that the worker can reach `192.168.30.20:6443`, the address Cilium uses (step 6)|
|Two nodes have the same name|Both Pis have the same hostname|Set a unique hostname, or pass `K3S_NODE_NAME` to the installer (Quick-Start page)|

**Next:** _Teardown and rebuild_