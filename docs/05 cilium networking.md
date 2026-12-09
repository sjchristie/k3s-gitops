# Cilium: networking, Gateway API and LoadBalancer IPs

## 1. Goal

Install Cilium so it acts as the network plugin, replaces kube-proxy, serves the Gateway API and gives `LoadBalancer` services addresses on your LAN. At the end the node is `Ready` and a test service answers on an address from your pool.

## 2. Why this chapter matters

Cilium does four jobs here:

1. **Network plugin:** gives pods addresses and routes their traffic. Without it the node stays `NotReady`.
2. **kube-proxy replacement:** routes traffic to services inside the kernel. K3s has kube-proxy turned off.
3. **Gateway API controller:** receives web traffic for your apps.
4. **LoadBalancer addresses and L2 announcements:** hands out addresses from a pool you choose and answers ARP for them, so devices on your LAN can reach them.

Four things go wrong if you skip the details:

- The Gateway API CRDs (the definitions Kubernetes needs to understand a Gateway) must exist **before** Cilium starts. The operator only checks for them at startup.
- On a single node the operator must run **one** replica. The default is two, and the second can never start.
- The L2 policy must name your real network interface. On a Pi this is usually `eth0`, not the `enp1s0` in some examples.
- The pool must sit outside your router's DHCP range. If another device takes a pool address, services fail silently.

## 3. Steps

### Step 1: Check the node

On the control plane, check the pod range K3s gave the node, and that the Pi uses cgroup version 2:

Run in **[DEV]**:

```bash
CP_NODE_NAME=cp-01

: "${CP_NODE_NAME:?CP_NODE_NAME is not set}"

kubectl get nodes -o jsonpath='{.items[0].spec.podCIDR}{"\n"}'

ssh "$CP_NODE_NAME" 'mount | grep cgroup2'
```

The first command should print a range such as `10.42.0.0/24`.
The second should show `/sys/fs/cgroup` of type `cgroup2`. 

The values file used latter on in this document depends on both.

Output:
```
10.42.0.0/24
cgroup2 on /sys/fs/cgroup type cgroup2 (rw,nosuid,nodev,noexec,relatime,nsdelegate,memory_recursiveprot)
```

### Step 2: Install the Gateway API CRDs

Cilium 1.20.4 needs the Gateway API CRDs at version **v1.6.3**. 

https://docs.cilium.io/en/latest/network/servicemesh/gateway-api/gie/

The below CRDs from Gateway API v1.6.3 must be installed.

- GatewayClass
- Gateway
- HTTPRoute
- GRPCRoute
- BackendTLSPolicy
- ReferenceGrant
- TLSRoute

Run in **[DEV]**:

```bash
for crd in gatewayclasses gateways httproutes referencegrants grpcroutes backendtlspolicies tlsroutes; do
  kubectl apply --server-side -f https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/v1.6.3/config/crd/standard/gateway.networking.k8s.io_${crd}.yaml
done
```

Each line should end in `serverside-applied`.

```
customresourcedefinition.apiextensions.k8s.io/gatewayclasses.gateway.networking.k8s.io serverside-applied
customresourcedefinition.apiextensions.k8s.io/gateways.gateway.networking.k8s.io serverside-applied
customresourcedefinition.apiextensions.k8s.io/httproutes.gateway.networking.k8s.io serverside-applied
customresourcedefinition.apiextensions.k8s.io/referencegrants.gateway.networking.k8s.io serverside-applied
customresourcedefinition.apiextensions.k8s.io/grpcroutes.gateway.networking.k8s.io serverside-applied
customresourcedefinition.apiextensions.k8s.io/backendtlspolicies.gateway.networking.k8s.io serverside-applied
customresourcedefinition.apiextensions.k8s.io/tlsroutes.gateway.networking.k8s.io serverside-applied
```

Check:

Run in **[DEV]**:

```bash
kubectl get crd | grep gateway.networking
```

You should see seven CRDs (the dates will differ): `backendtlspolicies`, `gatewayclasses`, `gateways`, `grpcroutes`, `httproutes`, `referencegrants` and `tlsroutes`.

```
backendtlspolicies.gateway.networking.k8s.io   2026-12-09T00:32:19Z
gatewayclasses.gateway.networking.k8s.io       2026-12-09T00:32:17Z
gateways.gateway.networking.k8s.io             2026-12-09T00:32:17Z
grpcroutes.gateway.networking.k8s.io           2026-12-09T00:32:18Z
httproutes.gateway.networking.k8s.io           2026-12-09T00:32:18Z
referencegrants.gateway.networking.k8s.io      2026-12-09T00:32:18Z
tlsroutes.gateway.networking.k8s.io            2026-12-09T00:32:19Z
```

Confirm the version.

```bash
kubectl get crd -o jsonpath='{range .items[?(@.spec.group=="gateway.networking.k8s.io")]}{.metadata.name}{"\t"}{.metadata.annotations.gateway\.networking\.k8s\.io/bundle-version}{"\n"}{end}'
```

Output
```
backendtlspolicies.gateway.networking.k8s.io	v1.6.3
gatewayclasses.gateway.networking.k8s.io	v1.6.3
gateways.gateway.networking.k8s.io	v1.6.3
grpcroutes.gateway.networking.k8s.io	v1.6.3
httproutes.gateway.networking.k8s.io	v1.6.3
referencegrants.gateway.networking.k8s.io	v1.6.3
tlsroutes.gateway.networking.k8s.io	v1.6.3
```

The TCPRoute, UDPRoute and ListenerSet CRDs are optional. If they aren't installed, Cilium disables those features, so you can skip them unless you need them. The Cilium Gateway API Support documentation (`https://docs.cilium.io/en/stable/network/servicemesh/gateway-api/gateway-api/`) lists seven required CRDs at Gateway API v1.6.3: GatewayClass, Gateway, HTTPRoute, GRPCRoute, BackendTLSPolicy, ReferenceGrant and TLSRoute. It lists the three optional CRDs separately.


### Step 3: Create the Cilium values file

Copy the **whole** block, from the `cat` line down to the line that says `EOF`, and paste it into the terminal. 

Everything between those two lines is written into the file exactly as shown. 

There is no editor to open.

Run in **[DEV]**:

```bash
mkdir -p infra/cilium
cat > infra/cilium/values.yaml <<'EOF'
# API server address. kube-proxy is off, so Cilium needs this.
k8sServiceHost: <CP_NODE_IP>
k8sServicePort: 6443

# Replace kube-proxy
kubeProxyReplacement: true

# K3s runs cgroup v2 at /sys/fs/cgroup
cgroup:
  autoMount:
    enabled: false
  hostRoot: /sys/fs/cgroup

# Use the pod range K3s gave the node
ipam:
  mode: kubernetes

# One node: one operator replica
operator:
  replicas: 1

# L2 announcements make many API calls, so raise the limit
k8sClientRateLimit:
  qps: 100
  burst: 200

# LoadBalancer addresses on the LAN
l2announcements:
  enabled: true

# Gateway API
gatewayAPI:
  enabled: true
EOF
```

The file has one placeholder, `<CP_NODE_IP>`. Set the variable to your control plane's address (the example value is from _Your values_), replace the placeholder, then check that none is left.

Run in **[DEV]**:

```bash
CP_NODE_IP=192.168.30.20

sed -i "s/<CP_NODE_IP>/$CP_NODE_IP/" infra/cilium/values.yaml

grep -n "<" infra/cilium/values.yaml
```

The `sed` line replaces the placeholder in the file. The `grep` line must print nothing.

Below are the values used.

|Setting|Why|
|---|---|
|`k8sServiceHost`, `k8sServicePort`|With kube-proxy gone, Cilium cannot find the API server on its own|
|`kubeProxyReplacement: true`|Required by the Gateway API and L2 announcements|
|`cgroup.autoMount.enabled: false`, `hostRoot`|Uses the cgroup mount the Pi already has, instead of mounting a second one|
|`ipam.mode: kubernetes`|Pods use the range K3s assigned to the node (step 1). Cilium's own default is a separate pool|
|`operator.replicas: 1`|One node. Without it Cilium never finishes installing and the second operator pod sits `Pending`|
|`k8sClientRateLimit`|The starter repository's values file raises the limit for L2 announcements. The Cilium L2 documentation was not checked for this|
|`l2announcements.enabled`|Turns on ARP answers for LoadBalancer addresses|
|`gatewayAPI.enabled`|Turns on the Gateway controller|

The starter repository's file also sets other options that this build leaves at their defaults: debug logging, resource limits, Hubble relay and UI, `externalIPs`, the maglev load-balancing algorithm, Envoy capabilities and the ingress controller. 

Add them later only if you need them.

One to watch: the original run set `envoy.securityContext.capabilities.keepCapNetBindService: true` so Envoy could listen on ports 80 and 443. This build leaves it off, and nothing in this chapter tests it.

The Gateway chapter will show whether it is needed.

Hubble is on by default, but its relay and UI are off.

### Step 4: Check the values before you install

Helm silently ignores a key that does not exist, so the check is to render the chart and look for your values in the result. First add the repository and confirm the version exists:

Run in **[DEV]**:

```bash
helm repo add cilium https://helm.cilium.io/

helm repo update

helm search repo cilium/cilium --version 1.20.4
```

It should print one line with `cilium/cilium` and `1.20.4`. Real output, 16 Nov 2026:

```
NAME         	CHART VERSION	APP VERSION	DESCRIPTION                                       
cilium/cilium	1.20.4       	1.20.4     	eBPF-based Networking, Security, and Observability
```

Then render the chart and confirm your values reach the configuration. A value that is missing from the result is a name the chart did not know:

Run in **[DEV]**:

```bash
helm template cilium cilium/cilium --version 1.20.4 --namespace kube-system -f infra/cilium/values.yaml > /tmp/cilium-rendered.yaml

grep -E 'kube-proxy-replacement:|enable-l2-announcements:|enable-gateway-api:|^  ipam:' /tmp/cilium-rendered.yaml

grep -A1 KUBERNETES_SERVICE_HOST /tmp/cilium-rendered.yaml | head -4
```

You should see the first three as `"true"`, `ipam` as `"kubernetes"`, and your node address after `KUBERNETES_SERVICE_HOST`. Real output, 16 Nov 2026:

```
  enable-gateway-api: "true"
  kube-proxy-replacement: "true"
  ipam: "kubernetes"
  enable-l2-announcements: "true"
        - name: KUBERNETES_SERVICE_HOST
          value: "192.168.30.20"
--
        - name: KUBERNETES_SERVICE_HOST
```

### Step 5: Install Cilium

Run in **[DEV]**:

```bash
helm install cilium cilium/cilium \
  --version 1.20.4 \
  --namespace kube-system \
  -f infra/cilium/values.yaml
```

Output:

```
NAME: cilium
LAST DEPLOYED: Mon Nov 16 00:34:37 2026
NAMESPACE: kube-system
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
TEST SUITE: None
NOTES:
You have successfully installed Cilium with Hubble.

Your release version is 1.20.4.
```

Use `helm install` only for this first install. 

To change a setting later, edit the file and run 

```bash
helm upgrade cilium cilium/cilium --version 1.20.4 --namespace kube-system -f infra/cilium/values.yaml
```

### Step 6: Check that Cilium is running

Run in **[DEV]**:

```bash
kubectl -n kube-system rollout status ds/cilium --timeout=300s

kubectl -n kube-system get pods -l k8s-app=cilium

kubectl -n kube-system get pods | grep -E 'operator|envoy'

kubectl get nodes
```

Output:
```
daemon set "cilium" successfully rolled out
NAME           READY   STATUS    RESTARTS   AGE
cilium-nhsvw   1/1     Running   0          48s
cilium-envoy-6vmdd                 1/1     Running   0          55s
cilium-operator-74d6b646b5-qr9wn   1/1     Running   0          55s

NAME    STATUS   ROLES                AGE   VERSION
cp-01   Ready    control-plane,etcd   27m   v1.35.10+k3s1
```

The agent, Envoy and operator pods should be `Running`, with one operator pod, and `<CP_NODE_NAME>` should change from `NotReady` to `Ready`.

The pods take a minute or two to start. If a pod stays `Pending` for five to ten minutes, delete it and let it restart. This is safe: it does not delete data.

Check the agent's own report:

Run in **[DEV]**:

```bash
kubectl -n kube-system exec ds/cilium -c cilium-agent -- cilium-dbg status --brief
```

It prints `OK`.

```
OK
```

### Step 7: Restart CoreDNS

CoreDNS starts before the network plugin exists, and can answer `NXDOMAIN` for every cluster name until it is restarted. Restart it and test:

Run in **[DEV]**:

```bash
kubectl -n kube-system rollout restart deploy/coredns

kubectl -n kube-system rollout status deploy/coredns

kubectl run dnstest --rm -it --image=busybox:1.36 --restart=Never -- nslookup kubernetes.default.svc.cluster.local
```

`kubernetes.default.svc.cluster.local` should resolve to `10.43.0.1`.

Output:
```
deployment.apps/coredns restarted
deployment "coredns" successfully rolled out
Server:		10.43.0.10
Address:	10.43.0.10:53

Name:	kubernetes.default.svc.cluster.local
Address: 10.43.0.1

pod "dnstest" deleted from default namespace
```

Use the full name: the busybox `nslookup` handles search domains poorly, and a short name can give a false `NXDOMAIN`.

### Step 8: Create the address pool and the L2 policy

The pool is the block of spare LAN addresses Cilium may give to services. The policy says which network interface answers for them. 

Each block below creates one file. Copy it from the `cat` line to the line that says `EOF`.

Run in **[DEV]**:

```
mkdir -p infra/cilium-config
```

```bash
cat > infra/cilium-config/ip-pool.yaml <<'EOF'
apiVersion: cilium.io/v2
kind: CiliumLoadBalancerIPPool
metadata:
  name: lan-pool
spec:
  blocks:
    - start: "<POOL_START>"
      stop: "<POOL_END>"
EOF
```

Run in **[DEV]**:

```bash
cat > infra/cilium-config/l2-policy.yaml <<'EOF'
apiVersion: cilium.io/v2alpha1
kind: CiliumL2AnnouncementPolicy
metadata:
  name: lan-l2-policy
spec:
  interfaces:
    - "^<INTERFACE>$"
  loadBalancerIPs: true
EOF
```

The files have three placeholders: `<POOL_START>`, `<POOL_END>` and `<INTERFACE>`. 

Set the variables to your values (the examples are from _Your values_), replace the placeholders, then check that none is left.

The pool addresses must be unused and outside your router's DHCP range.

Run in **[DEV]**:

```bash
POOL_START=192.168.30.220

POOL_END=192.168.30.230

INTERFACE=eth0

sed -i -e "s/<POOL_START>/$POOL_START/" -e "s/<POOL_END>/$POOL_END/" infra/cilium-config/ip-pool.yaml

sed -i "s/<INTERFACE>/$INTERFACE/" infra/cilium-config/l2-policy.yaml

grep -n "<" infra/cilium-config/*.yaml
```

The `grep` line must print nothing. The policy has no service selector, so it applies to every `LoadBalancer` service. Both objects belong to the whole cluster, so they have no namespace.


Check the interface exists on the Pi, then apply:

Run in **[DEV]**:

```bash
: "${CP_NODE_NAME:?CP_NODE_NAME is not set}"

ssh "$CP_NODE_NAME" 'ip -o link show | cut -d: -f2'

kubectl apply -f infra/cilium-config/

kubectl get ciliumloadbalancerippools

kubectl get ciliuml2announcementpolicies
```

The pool should show as not disabled, with no conflict, and with one available address for each address in your range.

Output:
```
 lo
 eth0
 wlan0
 cilium_net@cilium_host
 cilium_host@cilium_net
 cilium_vxlan
 lxc_health@if7
 lxca73ef442b3ec@if11
 

ciliumloadbalancerippool.cilium.io/lan-pool created
ciliuml2announcementpolicy.cilium.io/lan-l2-policy created

NAME       DISABLED   CONFLICTING   IPS AVAILABLE   AGE
lan-pool   false      False         11              6s

NAME            AGE
lan-l2-policy   16s
```

### Step 9: Test a LoadBalancer address

Create a throwaway web server with a `LoadBalancer` service:

Run in **[DEV]**:

```bash
kubectl create deployment lbtest --image=nginx:alpine

kubectl expose deployment lbtest --port=80 --type=LoadBalancer

kubectl get svc lbtest -w
```

Wait until `EXTERNAL-IP` shows an address from your pool, then press Ctrl-C. 

Test it **from your workstation**, which is on the same LAN. 

Set `ADDRESS` to the `EXTERNAL-IP` you saw (the example is from the real run):

Run in **[HOST]**:

```bash
ADDRESS=192.168.30.220

curl -I http://$ADDRESS
```

You should get `HTTP/1.1 200 OK`.

```
NAME     TYPE           CLUSTER-IP     EXTERNAL-IP      PORT(S)        AGE
lbtest   LoadBalancer   10.43.51.218   192.168.30.220   80:31308/TCP   7s
```

```
HTTP/1.1 200 OK
Server: nginx/1.31.10
Date: Wed, 09 Dec 2026 01:07:05 GMT
Content-Type: text/html
Content-Length: 896
Last-Modified: Thu, 19 Nov 2026 19:39:05 GMT
Connection: keep-alive
ETag: "6aff5059-380"
Accept-Ranges: bytes
```

Then remove the test:

Run in **[DEV]**:

```bash
kubectl delete svc,deployment lbtest
```

Output:
```
service "lbtest" deleted from default namespace
deployment.apps "lbtest" deleted from default namespace
```

### Step 10: Reboot check

Reboot once to prove that everything survives:

Run in **[DEV]**:

```bash
: "${CP_NODE_NAME:?CP_NODE_NAME is not set}"

ssh -t "$CP_NODE_NAME" 'sudo reboot'
```

After about a minute:

Run in **[DEV]**:

```bash
kubectl get nodes

kubectl -n kube-system get pods

kubectl run dnstest --rm -it --image=busybox:1.36 --restart=Never -- nslookup kubernetes.default.svc.cluster.local
```

The node should be `Ready`, the Cilium pods `Running`, and the DNS test should resolve.

The node shows `Ready` straight away, but the pods take about a minute. 

Output:
from two runs of `kubectl -n kube-system get pods` a few seconds apart:

```
NAME                               READY   STATUS    RESTARTS     AGE
cilium-envoy-6vmdd                 0/1     Running   1 (9s ago)   16m
cilium-nhsvw                       0/1     Unknown   0            16m
cilium-operator-74d6b646b5-qr9wn   1/1     Running   1 (9s ago)   16m
coredns-54848b5599-jvc4m           0/1     Unknown   0            13m
```

```
NAME                               READY   STATUS    RESTARTS      AGE
cilium-envoy-6vmdd                 1/1     Running   1 (36s ago)   16m
cilium-nhsvw                       1/1     Running   1 (36s ago)   16m
cilium-operator-74d6b646b5-qr9wn   1/1     Running   1 (36s ago)   16m
```

`Unknown` and `0/1` in the first few seconds are normal. In the second listing no CoreDNS pod appeared.

If the test fails, repeat step 7.

### Step 11: Commit and push

Everything you wrote in this chapter is a plain file, so save it to Git. The Cilium chart itself is not in the repository: `helm install` downloaded it and nothing was written into a `charts/` folder here. Add only the two folders, then look at what Git is about to save.

Run in **[DEV]**:

```bash
git add infra/cilium infra/cilium-config

git status --short
```

You should see three new files and nothing else:

```
A  infra/cilium-config/ip-pool.yaml
A  infra/cilium-config/l2-policy.yaml
A  infra/cilium/values.yaml
```

_Reconstructed_: not yet run. If a file you did not expect is listed, stop and check it for secrets before you go on.

Run in **[DEV]**:

```bash
git commit -m "Add Cilium values, address pool and L2 policy"

git push origin main

git status --short
```

The last command must print nothing.

## 4. Checkpoint

- [ ] **[DEV]** `kubectl get crd | grep gateway.networking` lists the seven CRDs
- [ ] The render check in step 4 showed your values, and the `grep "<"` checks printed nothing
- [ ] **[DEV]** `kubectl get nodes` shows `<CP_NODE_NAME>` as `Ready`
- [ ] The Cilium agent and operator pods are `Running`, with one operator pod
- [ ] The DNS test resolves `kubernetes.default.svc.cluster.local` to `10.43.0.1`
- [ ] A test service received an address from the pool, and `curl` from your workstation returned `200 OK`
- [ ] After a reboot, the node is `Ready` and the DNS test still works
- [ ] **[DEV]** `kubectl get gatewayclass` shows `cilium` with `ACCEPTED True`. The operator creates it. A real run on Cilium `1.20.4` showed this
- [ ] **[DEV]** `git status --short` prints nothing after the push

## 5. If it fails

|Symptom|Cause|Fix|
|---|---|---|
|The operator log says "Required GatewayAPI resources are not found"|The CRDs were installed after Cilium, and the operator only checks at startup|Install the CRDs (step 2), then `kubectl -n kube-system rollout restart deployment/cilium-operator`|
|A second operator pod stays `Pending`|`operator.replicas` is not 1|Set it to 1 in the values file and run `helm upgrade`|
|The node stays `NotReady`|The agent is not running or cannot reach the API server|`kubectl -n kube-system logs ds/cilium -c cilium-agent \| tail -50`. Check `k8sServiceHost` is your node address|
|The agent log complains about the pod CIDR|The node has no pod range (step 1 printed nothing)|Use the Cilium default instead: remove `ipam.mode`, or ask for the cluster-pool setting. _Reconstructed_|
|A value is missing from the render in step 4|The key name is wrong or in the wrong place, and Helm ignored it|Look the name up in `helm show values cilium/cilium --version 1.20.4`, fix the file and render again|
|`kubectl apply` prints `Warning: cilium.io/v2alpha1 CiliumLoadBalancerIPPool is deprecated; use cilium.io/v2`|The pool API moved to `v2`. The object still applied. Real warning, 16 Nov 2026|Use `apiVersion: cilium.io/v2` for the pool|
|`kubectl apply` says no matches for kind `CiliumLoadBalancerIPPool` or `CiliumL2AnnouncementPolicy` in version `v2alpha1`|The API version changed in this Cilium release|`kubectl api-resources \| grep -i cilium` shows the version to use|
|The pool shows a conflict|The addresses overlap another pool or the wrong range|Fix the range in `ip-pool.yaml` and apply again|
|`EXTERNAL-IP` stays `<pending>`|The pool or the L2 policy is missing, or the interface name is wrong|`kubectl get ciliumloadbalancerippools`. Check `ip -o link show` on the Pi against the policy|
|`curl` to the address times out from your workstation|The address is not announced on your LAN, or you are on a different network segment|Confirm the workstation and the Pi share one LAN. Check the policy interface|
|A pool address answers when no service uses it|Another device on your LAN has that address|Pick a different range and update your router's DHCP range|
|Gateway requests time out later, without reaching the app|A netfilter module is missing on the Pi|Load the missing module (see _Prepare the Raspberry Pis_)|
|`NXDOMAIN` for cluster names|CoreDNS started before the network plugin|Step 7|
|`cannot re-use a name that is still in use` on install|Cilium is already installed|Use `helm upgrade`, or `helm uninstall cilium -n kube-system` and start again|

**Next:** _Storage: local OpenEBS and NFS_