## 1. Goal

Install Argo CD on the cluster by hand with Helm, using a chart version you have checked against Kubernetes 1.35, and log in to its web page.

Then switch on the two settings Argo CD needs and reach its page through the internal Gateway.

At the end Argo CD is running and manages nothing yet.

## 2. Why this chapter matters

GitOps means the cluster copies what is in your Git repository. Argo CD is the part that does the copying. You install it once by hand. After the next chapter, _Argo CD: GitOps takes over_, changes to Argo CD itself go through Git, and you never run `helm upgrade` on it by hand.

Two version numbers appear, and they are not the same:

|Number|Where you see it|Pinned value|What it is|
|---|---|---|---|
|Chart version|`CHART VERSION` in `helm search repo`|`10.2.2`|The Helm package: its templates and its values keys. It is the number you give to `--version`|
|Argo CD version|`APP VERSION` in `helm search repo`, or `appVersion` in `helm show chart`|`v3.4.6` in the chart, overridden to `v3.4.15`|The Argo CD program that gets installed|

Chart numbers do not follow Argo CD numbers. A chart's `10.x` can install Argo CD `3.4` or `3.6`. Always read the `APP VERSION` column before you choose.

Why chart `10.2.2`:

- Argo CD's documentation lists 3.4 as tested on Kubernetes 1.32 to 1.35. The cluster runs 1.35.
- The chart's own `kubeVersion` is `>=1.25.0-0`, so it does not block 1.35.
- It is supported but not the newest, as with the other components. The newest chart on 18 Nov 2026 was `10.18.0`, which installs Argo CD `v3.6.1`. That leaves two minor versions to move through in the separate upgrade document.
- Argo CD patches its three newest minor versions. On 13 Dec 2026 those were 3.4, 3.5 and 3.6. Version 3.4 drops out when 3.7 is released.

Why the image tag is set to `v3.4.15`:

- The chart's default, `v3.4.6`, has known security flaws. The release of 24 Nov 2026 fixed seven of them in `3.4.15`, including one where an unauthenticated request can crash the API server.
- No 3.4 chart ships `3.4.15`, so the values file sets `global.image.tag`.
- `helm list` and `helm search repo` still show `v3.4.6`, because they read the chart's metadata. Check the pod images instead.
- Before you use this chapter again, look for a newer 3.4 patch.

The chart creates a Kubernetes `NetworkPolicy` for every component by default. Cilium enforces those on this cluster, and nothing else in the guide uses them. The values file below turns them off, so a blocked connection cannot be mistaken for an Argo CD fault. You can turn them back on later. _Reconstructed: the effect of leaving them on was not tested._

## 3. Steps

### Step 1: Choose and check the chart version

Add the Argo CD chart repository and refresh the lists:

Run in **[DEV]**:

```bash
helm repo add argo https://argoproj.github.io/argo-helm

helm repo update
```

```
Hang tight while we grab the latest from your chart repositories...
...Successfully got an update from the "argo" chart repository
...Successfully got an update from the "cilium" chart repository
Update Complete. ⎈Happy Helming!⎈
```

List the chart versions that install Argo CD 3.4. The list is sorted newest first, so the top row is the newest chart for that line:

Run in **[DEV]**:

```bash
helm search repo argo/argo-cd --versions | grep 'v3\.4\.' | head -5
```

Real output, 18 Nov 2026:

```
argo/argo-cd	10.2.2       	v3.4.6     	A Helm chart for Argo CD, a declarative, GitOps...
argo/argo-cd	10.2.1       	v3.4.5     	A Helm chart for Argo CD, a declarative, GitOps...
argo/argo-cd	10.2.0       	v3.4.5     	A Helm chart for Argo CD, a declarative, GitOps...
argo/argo-cd	10.1.4       	v3.4.5     	A Helm chart for Argo CD, a declarative, GitOps...
argo/argo-cd	10.1.3       	v3.4.5     	A Helm chart for Argo CD, a declarative, GitOps...
```

Confirm `10.2.2` is still the top row before you go on. Then read the chart's own header:

Run in **[DEV]**:

```bash
helm show chart argo/argo-cd --version 10.2.2 | grep -E '^(version|appVersion|kubeVersion):'
```

Output:

```
appVersion: v3.4.6
kubeVersion: '>=1.25.0-0'
version: 10.2.2
```

`appVersion` must be `v3.4.x` and `kubeVersion` must include 1.35.

To use a different Argo CD line, change `3.4` in the `grep` to the line you want, take the top row, and run `helm show chart` with that chart version. Also change the image tag in steps 2 and 7. Type the real number.

A command with `<CHART_VERSION>` left in it fails, because the shell reads the angle brackets as syntax.

### Step 2: Create the values file

You create files in the dev container, which is your working environment. The block below creates the file. Copy the **whole** block, from the `cat` line down to the line that says `EOF`, and paste it into the terminal. Everything between those two lines is written into the file exactly as shown. There is no editor to open.

Run in **[DEV]**:

```bash
mkdir -p infra/argocd
```

```bash
cat > infra/argocd/values.yaml <<'EOF'
# Argo CD Helm values: only what differs from the chart defaults.
global:
  image:
    # Security patch release. No 3.4 chart ships it.
    tag: v3.4.15
  networkPolicy:
    create: false
EOF
```

Check that the network policy key exists in this chart version. Helm ignores a key it does not know, so a typo would do nothing and print no error.

Run in **[DEV]**:

```bash
helm show values argo/argo-cd --version 10.2.2 | grep -n -A2 'networkPolicy:' | head -4
```

Output:

```
119:  networkPolicy:
120-    # -- Create NetworkPolicy objects for all components
121-    create: true
```

That is the `global` block, and its default is `true`. Check that the image tag takes effect.

Run in **[DEV]**:

```bash
helm template argocd argo/argo-cd --version 10.2.2 --namespace argocd -f infra/argocd/values.yaml | grep 'image: .*argoproj/argocd'
```

Every line it prints must end in `v3.4.15`. Check that no placeholder is left.

Run in **[DEV]**:

```bash
grep -n "<" infra/argocd/values.yaml
```

It must print nothing.

**Where this file comes from.**

|Setting|Where it comes from|Reference|
|---|---|---|
|`global.networkPolicy.create`|Read from the chart's own values on 18 Nov 2026. The chart's per-component `networkPolicy.create` keys follow the global one|`helm show values argo/argo-cd --version 10.2.2` (real output above)|
|`global.image.tag`|Sets the image tag for every Argo CD component|Argo CD security release of 24 Nov 2026: `https://computingforgeeks.com/argo-cd-3-6-3-security-release/` (a third-party write-up, read on 13 Dec 2026)|
|Chart version and Kubernetes support|Argo CD's table of tested Kubernetes versions lists 3.4 with 1.35. The chart header gives `kubeVersion`|Argo CD, Installation, Tested versions: `https://argo-cd.readthedocs.io/en/stable/operator-manual/installation/`. `helm show chart` (real output above)|

### Step 3: Install Argo CD

Install with the chart version on the command line:

Run in **[DEV]**:

```bash
helm install argocd argo/argo-cd --version 10.2.2 --namespace argocd --create-namespace -f infra/argocd/values.yaml
```

`argocd` is the release name. `--create-namespace` makes the `argocd` namespace. The first run pulls several images over your connection, so allow a few minutes.

Output:

```
NAME: argocd
LAST DEPLOYED: Tue Nov 17 23:29:08 2026
NAMESPACE: argocd
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
TEST SUITE: None
```

Helm then prints a `NOTES` block about the port-forward and the first password.

It also names the `configs.params."server.insecure"` key, which step 7 uses.

```
NOTES:
In order to access the server UI you have the following options:

1. kubectl port-forward service/argocd-server -n argocd 8080:443

    and then open the browser on http://localhost:8080 and accept the certificate

2. enable ingress in the values file `server.ingress.enabled` and either
      - Add the annotation for ssl passthrough: https://argo-cd.readthedocs.io/en/stable/operator-manual/ingress/#option-1-ssl-passthrough
      - Set the `configs.params."server.insecure"` in the values file and terminate SSL at your ingress: https://argo-cd.readthedocs.io/en/stable/operator-manual/ingress/#option-2-multiple-ingress-objects-and-hosts


After reaching the UI the first time you can login with username: admin and the random password generated during the installation. You can find the password by running:

kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d

(You should delete the initial secret afterwards as suggested by the Getting Started Guide: https://argo-cd.readthedocs.io/en/stable/getting_started/#4-login-using-the-cli)
```

### Step 4: Wait and check

Run in **[DEV]**:

```bash
kubectl wait --for=condition=Available deployment --all -n argocd --timeout=300s

kubectl rollout status statefulset/argocd-application-controller -n argocd --timeout=300s

kubectl get pods -n argocd

kubectl get networkpolicy -n argocd

kubectl get crd | grep argoproj.io

kubectl -n argocd get deploy argocd-server -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
```

Output of the first command:

```
deployment.apps/argocd-applicationset-controller condition met
deployment.apps/argocd-dex-server condition met
deployment.apps/argocd-notifications-controller condition met
deployment.apps/argocd-redis condition met
deployment.apps/argocd-repo-server condition met
deployment.apps/argocd-server condition met
```

Pods:

```
NAME                                               READY   STATUS    RESTARTS   AGE
argocd-application-controller-0                    1/1     Running   0          7m5s
argocd-applicationset-controller-958cbb657-gkspt   1/1     Running   0          7m6s
argocd-dex-server-5dc8db8965-x868t                 1/1     Running   0          7m6s
argocd-notifications-controller-84b67cd59c-92rb8   1/1     Running   0          7m5s
argocd-redis-557bb4bb-2mwg6                        1/1     Running   0          7m6s
argocd-repo-server-7bf9495ffc-cm6mm                1/1     Running   0          7m6s
argocd-server-5fb8b6457d-vj9dc                     1/1     Running   0          7m6s
```

CRDs:

```
applications.argoproj.io                         2026-12-12T22:47:50Z
applicationsets.argoproj.io                      2026-12-12T22:47:50Z
appprojects.argoproj.io                          2026-12-12T22:47:50Z
```

_The recorded outputs come from more than one run: the CRD dates do not match the install date in step 3. Replace them after your next run._

`get networkpolicy` should say `No resources found in argocd namespace.`, which shows the values file was read. The image should end in `argocd:v3.4.15`. If a `Completed` pod is listed, it is the one-off job that creates the Redis password.

### Step 5: Measure the memory

The Pi will also run Prometheus and Grafana later, so write down what Argo CD costs now.

Run in **[CP]**:

```bash
free -m

sudo k3s crictl stats
```

`kubectl top` does not work here, because the K3s config turns off the metrics server. Note the memory of the Argo CD containers. If the Pi runs short, the Dex and notifications components are the first ones you can turn off, after a key check as in step 2.

### Step 6: Log in

Argo CD makes a first password for the `admin` user and stores it in a Secret. Print it in the terminal and do not copy it anywhere else.

Run in **[DEV]**:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo
```

Forward the web page to your workstation. The dev container publishes port 8080, so use that port.

Run in **[DEV]**:

```bash
kubectl -n argocd port-forward --address 0.0.0.0 svc/argocd-server 8080:443
```

Leave it running. Open `https://localhost:8080` on your workstation.

The browser will warn about the certificate, because Argo CD made its own. That is expected, and step 10 replaces it with the Gateway.

Sign in as `admin` with the password you printed. The page shows no applications.

Change the password:

1. Click **User Info**
2. Click **Update Password**
3. Click **Save New Password**
4. Click **Log out**

Then stop the forward with Ctrl-C and delete the first-password Secret, which is no longer needed.

Run in **[DEV]**:

```bash
kubectl -n argocd delete secret argocd-initial-admin-secret
```

Output:

```
secret "argocd-initial-admin-secret" deleted from argocd namespace
```

Never paste the password into notes, chat or screenshots.

### Step 7: Add two settings to the values file

This replaces the whole file with the version below. It still holds the settings from step 2, with two new ones added.

Run in **[DEV]**:

```bash
cat > infra/argocd/values.yaml <<'EOF'
# Argo CD Helm values: only what differs from the chart defaults.
global:
  image:
    # Security patch release. No 3.4 chart ships it.
    tag: v3.4.15
  networkPolicy:
    create: false

configs:
  cm:
    # Let Kustomize render Helm charts: the infra folders use helmCharts.
    kustomize.buildOptions: --enable-helm
  params:
    # TLS ends at the Gateway, so the Argo CD server speaks plain HTTP.
    server.insecure: true
EOF
```

Check that no placeholder is left.

Run in **[DEV]**:

```bash
grep -n "<" infra/argocd/values.yaml
```

It must print nothing.

- `kustomize.buildOptions` is a setting in Argo CD's `argocd-cm` ConfigMap. The chart copies everything under `configs.cm` into that ConfigMap.
- `server.insecure` makes the Argo CD server listen without TLS. The install's own notes name it as `configs.params."server.insecure"` (real output, step 3).

**Where these settings come from.**

|Setting|Where it comes from|Reference|
|---|---|---|
|`configs.params."server.insecure"`|Named in the `NOTES` that Helm printed at install, as the way to end TLS at your own ingress|Real output, step 3. Argo CD, Ingress configuration: `https://argo-cd.readthedocs.io/en/stable/operator-manual/ingress/` (linked from the notes; the copies for versions 2.9 and 2.12 were opened on 26 Nov 2026: the API server serves gRPC and HTTP/HTTPS on one port, and when TLS ends at the ingress controller it should run with TLS disabled, by setting `server.insecure: "true"` in the `argocd-cmd-params-cm` ConfigMap or by adding `--insecure`)|
|`kustomize.buildOptions`|Argo CD's Kustomize page lists it as a key of the `argocd-cm` ConfigMap|`https://argo-cd.readthedocs.io/en/stable/user-guide/kustomize/` (opened 26 Nov 2026: build options for `kustomize build` go in the `kustomize.buildOptions` key of `argocd-cm`, rendering Helm charts through Kustomize needs `--enable-helm` there, and Argo CD may need a restart after that key changes)|

### Step 8: Check the render, then apply it

Helm ignores a key it does not understand, so first look at what the chart would produce. This changes nothing on the cluster.

Run in **[DEV]**:

```bash
helm template argocd argo/argo-cd --version 10.2.2 --namespace argocd -f infra/argocd/values.yaml | grep -n -E 'kustomize.buildOptions|server.insecure'
```

Output (your line numbers may differ):

```
158:  kustomize.buildOptions: --enable-helm
291:  server.insecure: "true"
32717:                key: server.insecure
```

The first two lines are the two settings in their ConfigMaps. The third is the server Deployment reading the `server.insecure` key. If one of the first two is missing, check the indentation and the spelling.

Now apply it. This is the one time you run `helm upgrade` on Argo CD. These two settings must be on before Argo CD can take over its own install. After the next chapter, _Argo CD: GitOps takes over_, changes to Argo CD go through Git, and you never run `helm upgrade` on it again.

Run in **[DEV]**:

```bash
helm upgrade argocd argo/argo-cd --version 10.2.2 --namespace argocd -f infra/argocd/values.yaml

kubectl -n argocd rollout restart deployment argocd-server argocd-repo-server

kubectl -n argocd rollout status deployment argocd-server --timeout=120s

kubectl -n argocd rollout status deployment argocd-repo-server --timeout=120s

kubectl -n argocd get cm argocd-cmd-params-cm -o jsonpath='{.data.server\.insecure}{"\n"}'

kubectl -n argocd get cm argocd-cm -o jsonpath='{.data.kustomize\.buildOptions}{"\n"}'
```

The restart makes sure both pods read the new settings.

The last two commands should print `true` and `--enable-helm`.

Output:
```
Release "argocd" has been upgraded. Happy Helming!
NAME: argocd
LAST DEPLOYED: 
NAMESPACE: argocd
STATUS: deployed
REVISION: 2
DESCRIPTION: Upgrade complete
TEST SUITE: None
deployment.apps/argocd-server restarted
deployment.apps/argocd-repo-server restarted
deployment "argocd-server" successfully rolled out
deployment "argocd-repo-server" successfully rolled out
true
--enable-helm
```

Helm prints the same `NOTES` as at install, including a port-forward to port 443. Ignore that line, because the notes are fixed text.

From now on the web page is plain HTTP. If you forward it by hand, use `svc/argocd-server 8080:80` and open `http://localhost:8080`.

### Step 9: Check the Helm and Kustomize versions

The repo-server renders your charts, so write down the versions it carries.

Run in **[DEV]**:

```bash
kubectl -n argocd exec deploy/argocd-repo-server -c repo-server -- helm version --short

kubectl -n argocd exec deploy/argocd-repo-server -c repo-server -- kustomize version
```

Argo CD 3.4 is expected to carry Helm 3. If Helm shows `v4`, Kustomize must be `v5.8.1` or newer.

### Step 10: Create the internal route

Check the listener the route will attach to.

Run in **[DEV]**:

```bash
kubectl get gateway gateway-internal -n gateway -o jsonpath='{.spec.listeners[0].name}{" "}{.spec.listeners[0].allowedRoutes.namespaces.from}{"\n"}'
```

It should print `https All`

Create the route file.

Run in **[DEV]**:

```bash
cat > infra/argocd/httproute.yaml <<'EOF'
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: argocd
  namespace: argocd
spec:
  parentRefs:
    - name: gateway-internal
      namespace: gateway
      sectionName: https
  hostnames:
    - argocd.<DOMAIN>
  rules:
    - backendRefs:
        - name: argocd-server
          port: 80
EOF
```

This is the `hello` route with another name, namespace, hostname and backend. It attaches to the **internal** Gateway only, so Argo CD stays off the internet and out of the tunnel's config.

The file has one placeholder, `<DOMAIN>`. **Change `example.com` below to your own domain** (from _Your values_) before you run the block.

Run in **[DEV]**:

```bash
DOMAIN=example.com

sed -i "s|<DOMAIN>|$DOMAIN|" infra/argocd/httproute.yaml

grep -n "<" infra/argocd/httproute.yaml
```

The last command cannot tell if you left the example in.

It must print nothing. Apply the route and read its status.

Run in **[DEV]**:

```bash
kubectl apply -f infra/argocd/httproute.yaml

kubectl describe httproute argocd -n argocd | sed -n '/Status:/,$p'
```

Output (trimmed to the lines that matter:)

```
httproute.gateway.networking.k8s.io/argocd created
Status:
  Parents:
    Conditions:
      Message:               Accepted HTTPRoute
      Reason:                Accepted
      Status:                True
      Type:                  Accepted
      Message:               Service reference is valid
      Reason:                ResolvedRefs
      Status:                True
      Type:                  ResolvedRefs
    Controller Name:         io.cilium/gateway-controller
    Parent Ref:
      Name:          gateway-internal
      Namespace:     gateway
      Section Name:  https
```

### Step 11: Test through the Gateway

Test the Gateway first, before DNS. Set `DOMAIN` and `IP` to your own values (from _Your values_). The ones shown are examples.

Run in **[DEV]**:

```bash
DOMAIN=example.com

IP=<replace with the internal IP from the Pool>

curl -sk -o /dev/null -w "http=%{http_code}\n" --resolve argocd.$DOMAIN:443:$IP https://argocd.$DOMAIN
```

Expected: `http=200`. The `-k` is there because the certificate is still the staging one.

Then open `https://argocd.<DOMAIN>` in your browser and sign in as `admin` with your new password. 

The version under the logo should be `v3.4.6`. 

The browser marks the page "Not secure", which is expected until the production certificate is switched on at the end of the guide.

### Step 12: Commit and push

Run in **[DEV]**:

```bash
git status --short -uall

git add infra/argocd "docs/10 Argo CD install and first login.md"

git commit -m "Add Argo CD Helm values, settings and internal route"

git push origin main

git status --short
```

The first `git status` should list `infra/argocd/values.yaml`, `infra/argocd/httproute.yaml` and, if you changed it, this chapter's document. The last must print nothing.

**Next:** _Argo CD: GitOps takes over_.

## 4. Checkpoint

- [ ] **[DEV]** `helm show chart argo/argo-cd --version 10.2.2` shows `appVersion: v3.4.6` and a `kubeVersion` that includes 1.35
- [ ] **[DEV]** `kubectl get pods -n argocd` shows no pod in `Pending`, `Error` or `CrashLoopBackOff`
- [ ] **[DEV]** `kubectl get networkpolicy -n argocd` shows none
- [ ] **[DEV]** `kubectl get crd | grep argoproj.io` shows three CRDs
- [ ] **[DEV]** The `argocd-server` image ends in `argocd:v3.4.15`
- [ ] **[DEV]** `kubectl -n argocd get secret argocd-initial-admin-secret` says `NotFound`
- [ ] **[CP]** You have written down the memory used by the Argo CD containers
- [ ] **[DEV]** `argocd-cm` shows `kustomize.buildOptions` as `--enable-helm`, and `argocd-cmd-params-cm` shows `server.insecure` as `true`
- [ ] **[DEV]** You have written down the Helm and Kustomize versions inside the repo-server pod
- [ ] **[DEV]** `kubectl describe httproute argocd -n argocd` shows `Accepted True` and `ResolvedRefs True`
- [ ] **[DEV]** The `curl` test against the internal Gateway prints `http=200`
- [ ] You can sign in at `https://argocd.<DOMAIN>` with your new password
- [ ] **[DEV]** After step 12, `git status --short` prints nothing and the commit is pushed

## 5. If it fails

|Symptom|Cause|Fix|
|---|---|---|
|`bash: syntax error near unexpected token` when you run `helm show chart ... --version <CHART_VERSION>`|The placeholder was typed literally, so the shell read `<` and `>` as redirection. Real error, 18 Nov 2026|Replace the placeholder with the real chart version, or set a variable first|
|`command not found: helm`|The command ran on the host. Helm is installed only in the dev container. Real error, 18 Nov 2026|Run it in the dev container. Check with `test -f /.dockerenv && echo CONTAINER \| echo HOST`|
|`helm search repo` shows no `argo/argo-cd`|The repository was not added, or not refreshed|Run the two commands in step 1|
|`helm install` says `cannot re-use a name that is still in use`|A release called `argocd` already exists, for example from a failed attempt|`helm list -n argocd`. If it is a failed first try, `helm uninstall argocd -n argocd`, then install again|
|`get networkpolicy -n argocd` lists policies|The values file was not read. The `-f` was left out, or the key is misspelled|Check the file with step 2. Before Argo CD manages itself, uninstall the release and install again with `-f`|
|The image ends in `v3.4.6`|`global.image.tag` is missing, misspelled or was not applied|Check the file with step 2, then run the `helm upgrade` line in step 8|
|A pod stays `Pending`|Not enough memory, or the pod is still starting|`kubectl describe pod <name> -n argocd`, and `free -m` on the Pi|
|A pod shows `ImagePullBackOff`|The image cannot be downloaded|`kubectl describe pod <name> -n argocd` and read the event. Check the Pi can reach the internet and that DNS works|
|The application controller restarts again and again|The Pi is out of memory|`free -m` and `sudo k3s crictl stats` on the Pi. Turn off Dex or notifications after a key check|
|`kubectl exec ... helm version` says the executable was not found|The binary is not on the path used by `exec`|`kubectl -n argocd exec deploy/argocd-repo-server -c repo-server -- ls /usr/local/bin`, and use the name you see|
|The `helm template` check in step 8 prints nothing|The key is misspelled, or sits under the wrong block|Compare with step 7. `kustomize.buildOptions` goes under `configs.cm`, and `server.insecure` under `configs.params`|
|`server.insecure` is still empty or `false` after the upgrade|The values file was not read, or the pods were not restarted|Check the `-f` in the command, then run the `rollout restart` line again|
|The old port-forward to port 443 now resets the connection|The server now speaks plain HTTP|Forward `svc/argocd-server 8080:80` and open `http://localhost:8080`|
|`describe httproute argocd` does not say `Accepted True`|The listener name does not match `sectionName`, or the Gateway does not allow routes from other namespaces|Run the check at the start of step 10 and compare the name|
|The `curl` test prints `http=404` or `http=503`|The route is not attached, or the backend name or port is wrong|`kubectl get svc argocd-server -n argocd`, and compare the name and port 80 with the route|
|The `curl` test prints `http=000`|`DOMAIN` or `IP` is wrong, or the Gateway address is wrong|Print them with `echo $DOMAIN $IP`, and check the address with `kubectl get svc -n gateway`|
|The port-forward says `unable to listen on port 8080`|Another forward uses the port, for example the Hubble one|Stop the other forward, or use a different port and publish it in the dev container|
|The browser cannot connect to `https://localhost:8080` in step 6|The forward is not running, or you used `http`|Start the forward again. Use `https`|
|Sign-in fails with the first password|The password was copied with a stray character, or you already changed it and deleted the Secret|Print it again with step 6 if the Secret exists. If it was deleted, ask for the reset steps. _Reconstructed_|