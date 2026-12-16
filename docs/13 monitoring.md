# Monitoring: Prometheus, Grafana and Alertmanager

## 1. Goal

Run Prometheus (collects numbers), Grafana (draws them), Alertmanager (receives alerts) and the exporters that feed Prometheus, in the namespace `monitoring`, installed from one Helm chart.

Grafana, Prometheus and Alertmanager each open at their own name on your home network only:
- `grafana.<DOMAIN>`
- `prometheus.<DOMAIN>`
- `alertmanager.<DOMAIN>`

Prometheus and Alertmanager have no login, which is why their routes attach to the internal Gateway only.

## 2. Why this chapter matters

This is the heaviest app in the guide, which is why it comes last. It is also the first one with **custom resource definitions** (CRDs): the chart adds ten new kinds of object, such as `Prometheus` and `ServiceMonitor`. 

Five things in this build differ from the other apps, and each has a reason:

- **The chart is `kube-prometheus-stack` `92.22.0`.** It installs the Prometheus Operator, which then creates Prometheus and Alertmanager from `Prometheus` and `Alertmanager` objects. The decision to pin this version is recorded in _Version compatibility and sources_.
- **The CRDs are large** (about 4.5 MB in total, the biggest file is 858 KB). Kubernetes refuses to store them with an ordinary `kubectl apply`, because the ordinary apply keeps a copy of the file in an annotation that is limited to 256 KB. So everything is applied with **server-side apply**, and the Argo CD Application sets `ServerSideApply=true`, as the `argocd` and `cert-manager` Applications do.
- **The chart declares support for Kubernetes `>=1.25.0-0`** (its `kubeVersion`), and the cluster runs 1.35. No statement was found that this chart was tested on 1.35, as _Version compatibility and sources_ says. If something fails, that is one thing to check.
- **The Pi's disk is the limit, not its memory.** In your earlier build of this stack, Prometheus restarted 80 times in about four days because the Pi's USB disk was saturated (`/proc/pressure/io` showed `some avg10=57%`). That note's own conclusion is **not confirmed**, but this build follows its response: the heavy API server rules are off, Prometheus evaluates every 60 seconds instead of 30, and step 1 and the checkpoint look at the disk's I/O pressure.
- **K3s differs from the chart's defaults.** The chart scrapes the scheduler, the controller manager, etcd and kube-proxy as if they were pods. On this cluster they are not, so those four are turned off, or they would show as down all the time.

## 3. Steps

### Step 1: Check the Pi has the room

The chart sets no limits of its own, so this build sets them. The memory numbers below are this guide's guesses. Add them up against what your Pi has free. 

Run in **[CP]**:

```bash
free -m

df -h /var

cat /proc/pressure/io

(cd /var/tmp && dd if=/dev/zero of=ddtest bs=4k count=2000 oflag=dsync 2>&1 | tail -1; rm -f ddtest)
```

Sample output, with Homepage and SearXNG running:

```
# free -m
               total        used        free      shared  buff/cache   available
Mem:            7937        2636         576          11        4928        5300
Swap:              0           0           0


# df -h /var
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda2       118G  8.5G  104G   8% /


# cat /proc/pressure/io
some avg10=0.00 avg60=0.00 avg300=0.06 total=516375077
full avg10=0.00 avg60=0.00 avg300=0.06 total=472649639


# (cd /var/tmp && dd if=/dev/zero of=ddtest bs=4k count=2000 oflag=dsync 2>&1 | tail -1; rm -f ddtest)
8192000 bytes (8.2 MB, 7.8 MiB) copied, 1.03035 s, 8.0 MB/s
kubeadmin@cp-01:~$ 
```

The limits in `values.yaml` add up to 2624 Mi in the worst case, and the requests to 736 Mi. Against 5232 MB available, that leaves room.

Step 8 measures what the stack really uses. 

The second command shows the disk. Prometheus keeps up to 4 GB of data in a folder on the Pi's disk, under `/var/openebs/local`, so `Avail` for `/var` should be well over 10 GB. If it is not, lower `retentionSize` and `storage` in step 3 before you go on.

The third command shows how much of the time tasks on the Pi wait for the disk: `some` and `full` are percentages over the last 10 seconds (`avg10`). Write both `avg10` values down as your baseline.

The last command writes 2000 blocks of 4 KB and forces each one to disk before the next, which is how a database log writes. The line it prints shows the time and speed.

### Step 2: Set your values

Set the variable once. If you open a new terminal, run this block again. 

Run in **[DEV]**:

```bash
DOMAIN=example.com
```

Replace `example.com` with your domain. 

Then check it is set. The command `:` does nothing, and `${NAME:?message}` stops with the message when `NAME` is empty or not set. Nothing is printed when it is set.

Run in **[DEV]**:

```bash
: "${DOMAIN:?DOMAIN is not set}"
```

### Step 3: Create the chart files

Same method as the other infrastructure folders. Copy each whole block, from `cat` to `EOF`.

Run in **[DEV]**:

```bash
mkdir -p infra/monitoring
```

```bash
cat > infra/monitoring/ns.yaml <<'EOF'
apiVersion: v1
kind: Namespace
metadata:
  name: monitoring
EOF
```

The values file lists only what differs from the chart's defaults. Read the comments: each says why the setting exists.

Run in **[DEV]**:

```bash
cat > infra/monitoring/values.yaml <<'EOF'
# kube-prometheus-stack 92.22.0: only what differs from the chart defaults.

# K3s runs the scheduler, the controller manager and etcd inside its own
# process, and this build turns kube-proxy off. The chart would scrape
# endpoints that do not exist and report them as down all the time.
kubeControllerManager:
  enabled: false
kubeScheduler:
  enabled: false
kubeProxy:
  enabled: false
kubeEtcd:
  enabled: false

# The long-window API server rules read a lot of data and overloaded
# Prometheus on the Pi in the earlier build. Switched off. Everything else
# in the default rules stays on.
defaultRules:
  rules:
    kubeApiserverAvailability: false
    kubeApiserverBurnrate: false
    kubeApiserverHistogram: false
    kubeApiserverSlos: false

# The admission webhook is switched off, and so is the operator's TLS: the
# operator's certificate comes from the webhook machinery, and with only one
# of them off the operator waits for a certificate that never arrives. This
# removes the Helm hook Jobs and the two webhook configurations. The cost: a
# broken rule object is no longer rejected when it is created.
prometheusOperator:
  admissionWebhooks:
    enabled: false
  tls:
    enabled: false
  resources:
    requests:
      memory: 64Mi
    limits:
      memory: 256Mi

# One-minute intervals halve the work and the writes to the disk. Prometheus
# keeps ten days of data, capped at 12 GB, on a disposable OpenEBS hostpath
# volume. A hostpath volume does not enforce its size, so retentionSize is
# the real limit. In the earlier build Prometheus used about 951 MiB, so the
# ceiling is 1024Mi.
prometheus:
  prometheusSpec:
    scrapeInterval: 60s
    evaluationInterval: 60s
    retention: 10d
    retentionSize: 12GB
    resources:
      requests:
        memory: 400Mi
      limits:
        memory: 1024Mi
    storageSpec:
      volumeClaimTemplate:
        spec:
          storageClassName: openebs-hostpath
          accessModes: ["ReadWriteOnce"]
          resources:
            requests:
              storage: 15Gi

alertmanager:
  alertmanagerSpec:
    resources:
      requests:
        memory: 32Mi
      limits:
        memory: 128Mi

# The Grafana login comes from a Secret made with kubectl (step 5), so the
# password is never in Git. Grafana keeps no volume: its dashboards come from
# the chart, so a restart loses only what you created by hand in the web page.
# Grafana 13.3.0, the version this chart installs, starts slowly on the Pi. On
# 23 Nov 2026 its first run was killed over and over by the chart's default
# liveness probe, which starts 60 seconds after the container and gives up
# after 10 failures, while the web server was not yet listening. The startup
# probe holds the other probes off for up to ten minutes. The chart also sets
# GOMEMLIMIT to 90% of the memory limit, and the container used 317 MB against
# the old limit of 384Mi, so the limit is raised to 768Mi. Which of the two
# changes fixes it was not established.
grafana:
  admin:
    existingSecret: grafana-admin
    userKey: admin-user
    passwordKey: admin-password
  resources:
    requests:
      memory: 128Mi
    limits:
      memory: 768Mi
  startupProbe:
    httpGet:
      path: /api/health
      port: grafana
    periodSeconds: 10
    failureThreshold: 60
  sidecar:
    resources:
      requests:
        memory: 32Mi
      limits:
        memory: 128Mi

kube-state-metrics:
  resources:
    requests:
      memory: 32Mi
    limits:
      memory: 128Mi

prometheus-node-exporter:
  resources:
    requests:
      memory: 16Mi
    limits:
      memory: 64Mi
EOF
```

Run in **[DEV]**:

```bash
cat > infra/monitoring/kustomization.yaml <<'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ns.yaml
  - httproutes.yaml

helmCharts:
  - name: kube-prometheus-stack
    repo: https://prometheus-community.github.io/helm-charts
    version: 92.22.0
    releaseName: monitoring
    namespace: monitoring
    includeCRDs: true
    skipTests: true
    valuesFile: values.yaml
EOF
```

The three routes, one file, one route per console. 

Each has the Gateway API defaults written in (`group`, `kind`, `weight`, `matches`), for the same reason as the Argo CD route: under server-side apply, a custom resource shows `OutOfSync` unless the defaults the API fills in are in the file (your earlier build saw all three stay `OutOfSync` until they were written in). 

The placeholder `<DOMAIN>` appears three times and is replaced from the variable.

Run in **[DEV]**:

```bash
cat > infra/monitoring/httproutes.yaml <<'EOF'
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: grafana
  namespace: monitoring
spec:
  parentRefs:
    - group: gateway.networking.k8s.io
      kind: Gateway
      name: gateway-internal
      namespace: gateway
      sectionName: https
  hostnames:
    - grafana.<DOMAIN>
  rules:
    - backendRefs:
        - group: ""
          kind: Service
          name: monitoring-grafana
          port: 80
          weight: 1
      matches:
        - path:
            type: PathPrefix
            value: /
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: prometheus
  namespace: monitoring
spec:
  parentRefs:
    - group: gateway.networking.k8s.io
      kind: Gateway
      name: gateway-internal
      namespace: gateway
      sectionName: https
  hostnames:
    - prometheus.<DOMAIN>
  rules:
    - backendRefs:
        - group: ""
          kind: Service
          name: monitoring-kube-prometheus-prometheus
          port: 9090
          weight: 1
      matches:
        - path:
            type: PathPrefix
            value: /
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: alertmanager
  namespace: monitoring
spec:
  parentRefs:
    - group: gateway.networking.k8s.io
      kind: Gateway
      name: gateway-internal
      namespace: gateway
      sectionName: https
  hostnames:
    - alertmanager.<DOMAIN>
  rules:
    - backendRefs:
        - group: ""
          kind: Service
          name: monitoring-kube-prometheus-alertmanager
          port: 9093
          weight: 1
      matches:
        - path:
            type: PathPrefix
            value: /
EOF
```

```bash
sed -i "s|<DOMAIN>|$DOMAIN|g" infra/monitoring/httproutes.yaml

grep -n "<" infra/monitoring/*.yaml

grep -n -E "(grafana|prometheus|alertmanager)\." infra/monitoring/httproutes.yaml
```

The first `grep` must print nothing.

The second must show three lines, each name followed by your full domain.

**What each file is, and where its content comes from.** The chart's own files were opened and read: `Chart.yaml`, `values.yaml` (6339 lines) and `README.md`, from the release asset `https://github.com/prometheus-community/helm-charts/releases/download/kube-prometheus-stack-92.22.0/kube-prometheus-stack-92.22.0.tgz`.

|File or setting|What it does|Where it comes from|
|---|---|---|
|`ns.yaml`|Creates the namespace `monitoring`|The `hello` app's `ns.yaml`, name changed|
|`kustomization.yaml`|Tells Kustomize to download the chart and render it with your values|The `cert-manager` and `argocd` kustomizations. The repository address is the chart README's line "Helm Repository". `version`, `releaseName`, `namespace` and `valuesFile` are the same fields those files use. `includeCRDs: true` and `skipTests: true` are Kustomize options, tested in the scratch render: without `includeCRDs` the ten CRDs are missing from the output, and without `skipTests` the output contains one Grafana test Pod. Two pages were opened on 26 Nov 2026: Kustomize's own example `chart.md` (shipped in its source), which shows `helmCharts` with `includeCRDs` and says `--enable-helm` exists so that you confirm Kustomize runs an external program; and Google's Config Sync page on rendering Helm through Kustomize, `https://docs.cloud.google.com/kubernetes-engine/config-sync/docs/concepts/kustomize`, which says `includeCRDs` is true or false and defaults to false, `valuesFile` is a local path or a URL, `releaseName` replaces `RELEASE_NAME`, and `namespace` sets `.Release.Namespace`. `skipTests` is in Kustomize's JSON schema as a true-or-false key with no description there: what it does rests on the scratch render|
|`kubeControllerManager`, `kubeScheduler`, `kubeProxy`, `kubeEtcd` with `enabled: false`|Stops the chart scraping components that are not pods here|The keys are in the chart's `values.yaml`. The reason (K3s runs them inside its own process) is stated by SUSE's introduction to K3s, `https://www.suse.com/c/rancher_blog/introduction-to-k3s` (opened 26 Nov 2026: the server process runs the Kubernetes API, controller and scheduler), and the K3s architecture page, `https://documentation.suse.com/en-us/cloudnative/k3s/latest/en/architecture.html` (opened 26 Nov 2026: a server node runs the control-plane and datastore components, managed by K3s). Neither page names these four exporters. In the scratch render, no alert rule for these four remains|
|`defaultRules.rules.kubeApiserverAvailability`, `kubeApiserverBurnrate`, `kubeApiserverHistogram`, `kubeApiserverSlos` set to `false`|Drops the long-window API server rules|The four keys are in `values.yaml` under `defaultRules.rules`. The reason is from your earlier build's notes: these rules read a lot of data and timed out while the disk was saturated. That cause is **not confirmed**. The scratch render with them off has none of the eight API server rule groups that the render with these four keys on has. The earlier notes also set `kubeScheduler: false` under the rules. In 92.22.0 the keys are named `kubeSchedulerAlerting` and `kubeSchedulerRecording`, and no scheduler, controller manager, etcd or proxy rule remains once those components are off, so this build does not set them|
|`scrapeInterval: 60s` and `evaluationInterval: 60s`|Half as many scrapes and rule runs, so half the work for the disk|Both keys are in `values.yaml` (default empty). Your earlier build used 60s as part of its response to the restart loop. The effect is not confirmed|
|`prometheusOperator.admissionWebhooks.enabled: false` and `prometheusOperator.tls.enabled: false`|No admission webhook and no operator TLS, so no Helm hook Jobs and no webhook configurations|Both keys are in `values.yaml` (`tls.enabled` defaults to `true`). Your earlier build used exactly this pair and ran it for four days. Its note says that turning off only one of them leaves the operator waiting for a certificate secret that never arrives. The scratch render with both off has 0 hooks, 0 Jobs, 0 Certificates, 0 Issuers and 0 webhook configurations, and the operator starts with `--web.enable-tls=false`. The cost is that a broken rule object is no longer rejected when it is created. Argo CD's hooks page, `https://argo-cd.readthedocs.io/en/release-3.0/user-guide/resource_hooks/`, was opened on 26 Nov 2026: hooks are manifests in the source repository annotated with `argocd.argoproj.io/hook`, they tend to be Pods or Jobs, and a hook with a fixed name is created only once unless a delete policy or `generateName` is used. That the hooks disappear with these two keys off rests on the scratch render|
|`prometheus.prometheusSpec.retention`, `retentionSize`, `resources`, `storageSpec`|How long Prometheus keeps data, where, and how much memory it may use|Keys in `values.yaml`. The scratch render shows them in the `Prometheus` object. `openebs-hostpath` is the class made in _Storage_. The sizes (ten days, 12 GB cap, 15Gi volume) and the memory ceiling of 1024Mi are from your earlier build, where Prometheus used about 951 MiB. A hostpath volume does not enforce its size, so `retentionSize` is the real limit|
|`grafana.admin.existingSecret`, `userKey`, `passwordKey`|Grafana reads its login from the Secret `grafana-admin`|Keys in the Grafana sub-chart's `values.yaml` (`admin-user` and `admin-password` are its default key names). The scratch render shows both variables reading from `grafana-admin`|
|`resources` for the operator, Alertmanager, Grafana and its two sidecars, kube-state-metrics and node-exporter|Memory limits, because the chart sets none|Keys in the chart. The scratch render shows every container with the limits above. The numbers are the ceilings from your earlier build, not measurements, except Grafana's, which was raised after the first run (see below). Step 8 measures them|
|`grafana.startupProbe`|Holds the liveness and readiness probes off until Grafana answers, for up to ten minutes|The key `startupProbe` is in the Grafana sub-chart's `values.yaml` (default empty). The scratch render shows it on the `grafana` container, with the chart's own liveness probe (delay 60 s, 10 failures) unchanged. That a startup probe delays the other probes is standard Kubernetes behaviour; the Kubernetes documentation on probes, `https://v1-36.docs.kubernetes.io/docs/concepts/workloads/pods/probes/`, was opened on 26 Nov 2026: it says that when a startup probe is set, liveness and readiness probes do not run until it succeeds, that a failing startup probe makes the kubelet kill the container, and that a container whose start can take longer than `initialDelaySeconds` plus `failureThreshold` times `periodSeconds` should have a startup probe on the liveness endpoint. Added after the first real run, where Grafana 13.3.0 was killed by the default liveness probe before it listened|
|`httproutes.yaml`|Attaches `grafana.<DOMAIN>`, `prometheus.<DOMAIN>` and `alertmanager.<DOMAIN>` to the internal Gateway|The Argo CD route, three times. Service names and ports are from the scratch render: `monitoring-grafana` 80, `monitoring-kube-prometheus-prometheus` 9090, `monitoring-kube-prometheus-alertmanager` 9093 (`http-web` on each). The same three names were used in your earlier build|

Prometheus and Alertmanager have no login, so all three routes attach to `gateway-internal` only. They open from your home network, not from the internet.

### Step 4: Render the folder and check it

The first render downloads the chart into `infra/monitoring/charts/`, which needs internet access and takes a minute.

Run in **[DEV]**:

```bash
kustomize build --enable-helm infra/monitoring > /tmp/monitoring.yaml

echo "exit code: $?"

for k in CustomResourceDefinition Deployment DaemonSet Prometheus Alertmanager PrometheusRule HTTPRoute Certificate Issuer ValidatingWebhookConfiguration MutatingWebhookConfiguration Job Pod; do echo "$k: $(grep -c "^kind: $k$" /tmp/monitoring.yaml)"; done

echo "hooks: $(grep -c "helm.sh/hook" /tmp/monitoring.yaml)"

git check-ignore -v infra/monitoring/charts/kube-prometheus-stack-92.22.0
```

Expected, from the scratch render:

```
exit code: 0
CustomResourceDefinition: 10
Deployment: 3
DaemonSet: 1
Prometheus: 1
Alertmanager: 1
PrometheusRule: 26
HTTPRoute: 3
Certificate: 0
Issuer: 0
ValidatingWebhookConfiguration: 0
MutatingWebhookConfiguration: 0
Job: 0
Pod: 0
hooks: 0
```

The last line must print the `.gitignore` rule that covers `charts/`, so the 4.5 MB chart is never committed.

`Job: 0`, `Pod: 0`, `hooks: 0` and no webhook configurations are the point of the webhook and `skipTests` settings.

### Step 5: Create the namespace and the Grafana login

The namespace must exist before the Secret. Argo CD adopts it later.

The password is 64 random characters, shown once by the last command. 

Run in **[DEV]**:

```bash
kubectl create namespace monitoring --dry-run=client -o yaml | kubectl apply -f -

kubectl create secret generic grafana-admin -n monitoring --from-literal=admin-user=admin --from-literal=admin-password="$(head -c 32 /dev/urandom | od -An -tx1 | tr -d ' \n')"

kubectl get secret grafana-admin -n monitoring
```

Expected: the Secret listed, type `Opaque`, `2` items. To read the password when you log in:

Run in **[DEV]**:

```bash
kubectl get secret grafana-admin -n monitoring -o jsonpath='{.data.admin-password}' | base64 -d; echo
```

Do not paste it anywhere. Like the other Secrets, this one is **not in Git**, so a rebuild means running this step again.

To use your own password instead, see step 9a after the first login.

### Step 6: Apply the CRDs first, by hand

The chart's custom objects (`Prometheus`, `ServiceMonitor`, and so on) cannot be created until their CRDs exist. So the CRDs go first. They are the ten files in the chart you downloaded in step 4. `--server-side` is required (see section 2).

Run in **[DEV]**:

```bash
kubectl apply --server-side -f infra/monitoring/charts/kube-prometheus-stack-92.22.0/kube-prometheus-stack/charts/crds/crds/

kubectl get crd | grep monitoring.coreos.com
```

Expected: ten lines ending `serverside-applied`, then ten CRDs. 

```
customresourcedefinition.apiextensions.k8s.io/alertmanagerconfigs.monitoring.coreos.com serverside-applied
customresourcedefinition.apiextensions.k8s.io/alertmanagers.monitoring.coreos.com serverside-applied
customresourcedefinition.apiextensions.k8s.io/podmonitors.monitoring.coreos.com serverside-applied
customresourcedefinition.apiextensions.k8s.io/probes.monitoring.coreos.com serverside-applied
customresourcedefinition.apiextensions.k8s.io/prometheusagents.monitoring.coreos.com serverside-applied
customresourcedefinition.apiextensions.k8s.io/prometheuses.monitoring.coreos.com serverside-applied
customresourcedefinition.apiextensions.k8s.io/prometheusrules.monitoring.coreos.com serverside-applied
customresourcedefinition.apiextensions.k8s.io/scrapeconfigs.monitoring.coreos.com serverside-applied
customresourcedefinition.apiextensions.k8s.io/servicemonitors.monitoring.coreos.com serverside-applied
customresourcedefinition.apiextensions.k8s.io/thanosrulers.monitoring.coreos.com serverside-applied
vscode ➜ /workspaces/k3s-gitops (main) $ kubectl get crd | grep monitoring.coreos.com
```

```
alertmanagerconfigs.monitoring.coreos.com        2026-12-15T23:36:04Z
alertmanagers.monitoring.coreos.com              2026-12-15T23:36:04Z
podmonitors.monitoring.coreos.com                2026-12-15T23:36:04Z
probes.monitoring.coreos.com                     2026-12-15T23:36:04Z
prometheusagents.monitoring.coreos.com           2026-12-15T23:36:05Z
prometheuses.monitoring.coreos.com               2026-12-15T23:36:05Z
prometheusrules.monitoring.coreos.com            2026-12-15T23:36:06Z
scrapeconfigs.monitoring.coreos.com              2026-12-15T23:36:06Z
servicemonitors.monitoring.coreos.com            2026-12-15T23:36:06Z
thanosrulers.monitoring.coreos.com               2026-12-15T23:36:07Z
vscode ➜ /workspaces/k3s-gitops (main) $ 
```

### Step 7: Apply the rest by hand

Run in **[DEV]**:

```bash
kustomize build --enable-helm infra/monitoring | kubectl apply --server-side -f -

kubectl get pods -n monitoring
```

Expected: the objects created, then these pods all `Running` within a few minutes: the Grafana pod (`3/3`), the operator, kube-state-metrics, one node-exporter, one Prometheus pod and one Alertmanager pod (each `2/2`). The Prometheus and Alertmanager pods are created by the operator, so they appear a little after the rest. 

Read `kubectl describe pod -n monitoring <pod>` only if one stays `Pending`.

```
NAME                                                 READY STATUS RESTARTS AGE
alertmanager-monitoring-kube-prometheus-alertmanager-0 2/2  Running  0  73s
monitoring-grafana-f489c898f-njg8r                     3/3  Running  0  98s
monitoring-kube-prometheus-operator-6c5b4799b5-g8wt5   1/1  Running  0  98s
monitoring-kube-state-metrics-94fb4f5f-z2p2p           1/1  Running  0  98s
monitoring-prometheus-node-exporter-7z8s9              1/1  Running  0  98s
prometheus-monitoring-kube-prometheus-prometheus-0     2/2  Running  0  72s
```

### Step 8: Measure what it uses

Run in **[CP]**:

```bash
sudo k3s crictl stats

free -m
```

Write down the memory of the `prometheus`, `grafana` and operator containers, and `available` from `free -m`. 

Compare with the limits. If any container is near its limit, raise that `limits.memory` in `values.yaml`.

Output, about 19 hours after the install (Grafana stable, Prometheus running):

```
grafana-sc-datasources        0.01      84.34MB
grafana-sc-dashboard          0.00      86.64MB
grafana                       0.80      651.5MB
kube-prometheus-stack         0.73      27.09MB
prometheus                    0.60      429.7MB
```

`free -m` showed 3745 MB available, down from 5287 MB before the install, so the stack costs about 1.5 GB.

Grafana alone uses about 650 MB, plus 170 MB in its two sidecars: much more than the 384Mi ceiling the chapter started with, which came from an older Grafana.

Prometheus used 430 MB against its 1024Mi limit.

**A figure to watch.** The disk's I/O pressure at that moment was low (`some avg10=0.26`, `full avg10=0.23`). But the counters `total=` in `/proc/pressure/io` only ever grow, and they show how long tasks have waited for the disk in total. 

https://kernel.org/doc/html/v6.7/accounting/psi.html, says the total absolute stall time is in microseconds, and the page for your kernel, 6.8, `https://docs.kernel.org/6.8/accounting/psi.html`, shows the same line format, where the `some` line is the share of time in which at least some tasks are stalled). 

Run it in **[CP]**:

```bash
a=$(awk '/^some/{sub("total=","",$5);print $5}' /proc/pressure/io); sleep 600; b=$(awk '/^some/{sub("total=","",$5);print $5}' /proc/pressure/io)

awk -v a=$a -v b=$b 'BEGIN{printf "some stall: %.2f%% of the last 600 seconds\n", (b-a)/6000000}'
```

It prints one number. A few tenths of a percent is quiet. Run it again after a few days.

### Step 9: Test the three consoles

Run in **[DEV]**:

```bash
INTERNAL_GATEWAY_IP=$(kubectl get gateway gateway-internal -n gateway -o jsonpath='{.status.addresses[0].value}')

for h in grafana prometheus alertmanager; do curl -sk -o /dev/null -w "$h http=%{http_code}\n" --resolve $h.$DOMAIN:443:$INTERNAL_GATEWAY_IP https://$h.$DOMAIN/; done
```

Expected: `grafana http=302`, `prometheus http=302` and `alertmanager http=200`

Then add DNS records that point `grafana.<DOMAIN>`, `prometheus.<DOMAIN>` and `alertmanager.<DOMAIN>` at the Gateway address, as you did for the other apps. If your DNS server already has them, there is nothing to add.

Open `https://grafana.<DOMAIN>`, accept the staging-certificate warning, and log in as `admin` with the password from step 5. 

Open a dashboard such as _Kubernetes / Compute Resources / Cluster_ and check it shows numbers. 

Open `https://prometheus.<DOMAIN>`, accept the staging-certificate warning.

Open `https://alertmanager.<DOMAIN>`, accept the staging-certificate warning.

The _Alertmanager / Overview_ dashboard shows one alert all the time. It is `Watchdog`, an alert that is meant to fire constantly so that you know alerting works.


### Step 9a: Change the Grafana password (optional)

Do this to replace the random password from step 5 with your own.

The password lives only in the Secret `grafana-admin`, so no file,
commit or Argo CD sync is needed. Grafana has no volume, so anything
you created by hand in its web page is lost when it restarts.

Run in **[DEV]**:

```bash
echo "New Grafana password:"; read -rs NEWPW

[ -n "$NEWPW" ] && kubectl create secret generic grafana-admin -n monitoring \
  --from-literal=admin-user=admin \
  --from-literal=admin-password="$NEWPW" \
  --dry-run=client -o yaml | kubectl replace -f -

unset NEWPW

kubectl rollout restart deployment/monitoring-grafana -n monitoring

kubectl rollout status deployment/monitoring-grafana -n monitoring --timeout=10m
```

`read -rs` hides what you type and keeps the password out of your shell history. Grafana starts slowly on the Pi, so the restart can take several minutes.

Then check the new password works. `curl` will prompt for it (`INTERNAL_GATEWAY_IP` and `DOMAIN` must still be set, as in step 9):

```bash
curl -sk -u admin -o /dev/null -w "http=%{http_code}\n" \
  --resolve grafana.$DOMAIN:443:$INTERNAL_GATEWAY_IP https://grafana.$DOMAIN/api/user
```

`http=200` means it worked, and `401` means the password wasn't accepted.

- **Anything created by hand in Grafana is lost** on restart, such as dashboards or extra users. The chart's dashboards come back.
- **On a rebuild,** step 5 generates a random password again. To use your own, run the `read` line first, then use `"$NEWPW"` in place of the random generator in step 5.
- **Change it through the Secret, not the Grafana web page.** A web-page change would be lost at the next restart and wouldn't match the Secret.

Open `https://grafana.<DOMAIN>`, accept the staging-certificate warning, and log in as `admin` with the password from step 5. 

### Step 10: Check that Prometheus can reach its targets

Run in **[DEV]**:

```bash
curl -sk --resolve prometheus.$DOMAIN:443:$INTERNAL_GATEWAY_IP https://prometheus.$DOMAIN/api/v1/targets | grep -o '"health":"[a-z]*"' | sort | uniq -c
```

Expected: a count of `"health":"up"`

### Step 11: Write the Application and hand it to Argo CD

Same pattern as the other folders: write the Application in full, ask the cluster what would change, commit and push, create it, read what differs, sync in the web page.

This one has no `automated` section (a person presses sync) and uses `ServerSideApply=true`.

Set the variable. 

Run in **[DEV]**:

```bash
GITHUB_USER=your-github-user

: "${GITHUB_USER:?GITHUB_USER is not set}"
```

Replace `your-github-user` with your GitHub user name first. 

Then run in **[DEV]**:

```bash
cat > infra/argocd/applications/monitoring.yaml <<'EOF'
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: monitoring
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/<GITHUB_USER>/k3s-gitops.git
    targetRevision: main
    path: infra/monitoring
  destination:
    server: https://kubernetes.default.svc
    namespace: monitoring
  syncPolicy:
    syncOptions:
      - ServerSideApply=true
EOF
```

```bash
sed -i "s|<GITHUB_USER>|$GITHUB_USER|g" infra/argocd/applications/monitoring.yaml

grep -n "<" infra/argocd/applications/monitoring.yaml

grep -n "repoURL" infra/argocd/applications/monitoring.yaml
```

The first `grep` must print nothing, and the second must show your user name. Now ask the cluster what a sync would change. Nothing should differ, because you applied the same files in step 7.

Run in **[DEV]**:

```bash
kustomize build --enable-helm infra/monitoring | kubectl diff --server-side -f - > /tmp/monitoring.diff; echo "diff exit code: $?"

wc -l /tmp/monitoring.diff
```

`diff exit code: 0` means no differences. Exit code `1` means differences were found: read `/tmp/monitoring.diff` before you go on.

Commit and push.

Run in **[DEV]**:

```bash
git add infra/monitoring infra/argocd/applications/monitoring.yaml

git status --short
```

Expected: five new files, `infra/monitoring/ns.yaml`, `values.yaml`, `kustomization.yaml`, `httproutes.yaml` and `infra/argocd/applications/monitoring.yaml`, and **no** `charts/` folder.

Run in **[DEV]**:

```bash
git status

git add "docs/13 monitoring.md"

git commit -m "Add monitoring document"

git push origin main

git status --short
```

The last command must print nothing. 

Create the Application.

Run in **[DEV]**:

```bash
kubectl apply -f infra/argocd/applications/monitoring.yaml

kubectl get applications -n argocd
```

Expected: `monitoring` listed. It may show `OutOfSync` and `Healthy`. Open it in the Argo CD web page, read what differs (an adoption normally differs by one line per object, the `argocd.argoproj.io/tracking-id` mark), then press **Sync**. 

In the sync panel, make sure **Server-Side Apply** is ticked.

Your earlier build's sync of the large CRDs failed with `Too long: may not be more than 262144 bytes` until the sync request itself carried server-side apply.

Whether the Application's `ServerSideApply=true` option alone is enough for a manual sync was not verified.

Check `monitoring` becomes `Synced` and `Healthy`. Argo CD's repo-server renders the chart with its own Helm, so a difference that your `kubectl diff` did not show is the first thing to read.

## 4. Checkpoint

- [ ] **[CP]** `free -m` showed enough room, `df -h /var` showed more than 10 GB available, and you wrote down both `avg10` values from `/proc/pressure/io` and the speed from the `dd` line as a baseline
- [ ] **[DEV]** `grep -n "<" infra/monitoring/*.yaml` printed nothing, and the three routes show your full domain
- [ ] **[DEV]** The render ended with exit code `0` and showed 10 CRDs, three routes, and no `Job`, `Pod`, `Certificate` or webhook configuration, with `hooks: 0`
- [ ] **[DEV]** `git check-ignore -v` shows the rule that ignores `charts/`
- [ ] **[DEV]** `kubectl get secret grafana-admin -n monitoring` lists the Secret, and `git status --short` shows no secret file
- [ ] **[DEV]** `kubectl get crd | grep monitoring.coreos.com` lists ten CRDs
- [ ] **[DEV]** Every pod in `monitoring` is `Running`: Grafana `3/3`, Prometheus `2/2`, Alertmanager `2/2`
- [ ] **[CP]** You wrote down the memory of the Prometheus, Grafana and operator containers, and the `available` figure
- [ ] **[DEV]** The three `curl` tests printed `302`, `302` and `200`, and a Grafana dashboard shows numbers
- [ ] **[DEV]** The targets check shows `up` targets, and you noted any that are `down`
- [ ] **[DEV]** `kubectl get applications -n argocd` lists `monitoring` as `Synced` and `Healthy` after the sync, and `git status --short` printed nothing after the push
- [ ] **[DEV]** A day later: `kubectl get pod -n monitoring prometheus-monitoring-kube-prometheus-prometheus-0` shows `0` or very few restarts, and **[CP]** `cat /proc/pressure/io` is close to your baseline. Your earlier build looked healthy at first and failed after four days, so check again after a few days as well

## 5. If it fails

|Symptom|Cause|Fix|
|---|---|---|
|`no matches for kind "Prometheus"` (or `ServiceMonitor`) when you apply|The CRDs do not exist yet|Do step 6 first, then step 7|
|`Too long: must have at most 262144 bytes`|An ordinary `kubectl apply` was used on a CRD|Use `--server-side`, as in steps 6 and 7|
|The operator pod stays `ContainerCreating`, and `describe` names a missing secret|`prometheusOperator.tls.enabled` is still `true` while the webhooks are off. The operator then waits for a certificate secret that never arrives (from your earlier build's notes)|Set both `admissionWebhooks.enabled` and `tls.enabled` to `false`, as in `values.yaml`, push, and sync|
|The Grafana pod shows `CreateContainerConfigError`|The Secret `grafana-admin` is missing, or in another namespace|Run step 5|
|The Grafana pod is `CrashLoopBackOff` (`2/3`), and `describe` shows `Liveness probe failed ... connection refused` and `Last State: Terminated`, exit code `143`|Real run, 23 Nov 2026, Grafana 13.3.0 with the memory limit at `384Mi`: the container was restarted 14 times in an hour. Its log showed a slow start (plugins, database and search-index set-up over more than a minute) and no "HTTP Server Listen" line. The container used 317 MB against `GOMEMLIMIT=345MiB`. Exit code 143 is a stop signal from the kubelet, not an out-of-memory kill. After the fix (768Mi limit and the startup probe, both confirmed live with `kubectl get deployment`), the new pod ran `3/3` with no restarts for 11 hours and used 651.5 MB, which the old `384Mi` ceiling could not hold. The cause is still **not established**: slow start against the default probe, the memory ceiling, or both|`grafana.startupProbe` and `limits.memory: 768Mi` in `values.yaml`, as in step 3. Commit and push the change, then press **Sync** on `monitoring` in the Argo CD web page (a hand-applied `kubectl apply` is refused once Argo CD owns the objects, see the next row). In the real run on 23 Nov 2026 the new settings reached the cluster when the degraded Grafana resource was selected in the Argo CD web page and synced with the **Replace** option ticked. A plain Sync was not tried, so whether Replace was needed is not known. Replace makes Argo CD use `kubectl replace` or `kubectl create` instead of `kubectl apply` (sync options page, below), so try a plain Sync first and use Replace only on the one stuck resource. Argo CD's sync options page was opened on 26 Nov 2026: it says `Replace=true` makes Argo CD use `kubectl replace` or `kubectl create` instead of `kubectl apply`, and that `Replace=true` takes precedence over `ServerSideApply=true`. The part read does not say what Replace does to an object's history. Read `kubectl logs -n monitoring deploy/monitoring-grafana -c grafana --previous --tail=30` to see where it stops. _The fix is reconstructed_|
|`kubectl apply --server-side` fails with `Apply failed with 5 conflicts: conflicts with "argocd-controller"`, naming fields such as `.spec.template.spec.hostIPC` or a `node-exporter` probe|Argo CD has already applied these objects and owns those fields. A hand apply that changes a field Argo CD owns is refused. Real output, 23 Nov 2026. The live Grafana Deployment still showed the old `384Mi` afterwards, so nothing had changed|Once the Application is synced, change things through Git: edit the file, commit, push, and press **Sync** in the web page. Do not add `--force-conflicts`: it takes the fields away from Argo CD, and the guide's rule is that Argo CD is changed only through Git and a sync|
|The Prometheus pod stays `Pending`|Its volume was not created|`kubectl get pvc -n monitoring` and `kubectl describe pvc -n monitoring`. Check `kubectl get storageclass` lists `openebs-hostpath`, and the disk has room|
|A container is `OOMKilled`|Its memory limit is too low|Raise that `limits.memory` in `values.yaml`, push, and sync|
|The Argo CD `repo-server` is `OOMKilled` or restarts while it renders this chart|The chart is large|`kubectl get pods -n argocd` and `kubectl describe pod -n argocd <repo-server pod>`. Raise the repo-server memory in `infra/argocd/values.yaml` through Git, never with `helm upgrade`|
|The Application shows `OutOfSync` on the `Prometheus` or `Alertmanager` object after a sync|The operator or the API fills in fields that are not in the file|Open the object's diff in the web page and read it. Write the filled-in fields into the chart's values only if they are real settings. _Reconstructed_|
|Several targets are `down`|A component is not reachable on this cluster|Note which targets. If it is one of the four turned off in `values.yaml`, check the setting rendered. Otherwise ask with the target's name|
|`http=404` or `http=503` from one of the `curl` tests|The route does not match, or the pod is not ready. A `503` for the first minute after the pods start is normal|`kubectl get httproute -n monitoring` and `kubectl get pods -n monitoring`. Wait for `READY` before you debug|
|Prometheus restarts every few minutes, or the `monitoring` Application flickers between `Degraded` and `Healthy`|The disk is saturated. In your earlier build, after about four days, Prometheus was killed by its liveness probe (exit code `137`, reason `Error`, not an out-of-memory kill) while `/proc/pressure/io` showed `some avg10=57%` and `full avg10=32%`. This cause was **not confirmed**|**[CP]** `cat /proc/pressure/io`, and in **[DEV]** `kubectl describe pod -n monitoring prometheus-monitoring-kube-prometheus-prometheus-0 \| grep -i -E "probe\|unhealthy\|killing"`. If the pressure stays high with this chapter's settings, the disk is the limit and no values change will fix it: use faster storage|
|The three routes stay `OutOfSync` after a sync|The API server fills in `group`, `kind`, `weight` and `matches`, and Argo CD compares the file with the live object|Write those fields into `httproutes.yaml`, as this chapter does|
|The browser says `ERR_NAME_NOT_RESOLVED`, while `curl` with `--resolve` works|The machine running the browser uses a different DNS server, or has an old line in its hosts file|Point it at your local DNS server, and remove stale hosts-file lines|
|The login fails|The password is read from the Secret when Grafana first starts|Read it again with the command in step 5. If you changed the Secret afterwards, restart Grafana: `kubectl rollout restart deployment/monitoring-grafana -n monitoring`|

**Next:** _Teardown and rebuild_, and the upgrade document.