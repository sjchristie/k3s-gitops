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
|Argo CD version|`APP VERSION` in `helm search repo`, or `appVersion` in `helm show chart`|`v3.4.6`|The Argo CD program the chart installs|

Chart numbers do not follow Argo CD numbers. A chart's `10.x` can install Argo CD `3.4` or `3.6`. Always read the `APP VERSION` column before you choose.

Why chart `10.2.2` (Argo CD `v3.4.6`):

- Argo CD's documentation lists 3.4 as tested on Kubernetes 1.32 to 1.35. The cluster runs 1.35.
- The chart's own `kubeVersion` is `>=1.25.0-0`, so it does not block 1.35.
- It is supported but not the newest, as with the other components. The newest chart on 18 Nov 2026 was `10.18.0`, which installs Argo CD `v3.6.1`. That leaves two minor versions to move through in the separate upgrade document.
- Argo CD supports its three newest minor versions. On 12 Oct 2026 those were 3.3, 3.4 and 3.5. Version 3.6 has appeared since, so 3.4 should still be supported. _Not rechecked after 3.6 appeared._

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

output:
```
appVersion: v3.4.6
kubeVersion: '>=1.25.0-0'
version: 10.2.2
```

`appVersion` must be `v3.4.x` and `kubeVersion` must include 1.25.

To use a different Argo CD line, change `3.4` in the `grep` to the line you want, take the top row, and run `helm show chart` with that chart version. Type the real number.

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
  networkPolicy:
    create: false
EOF
```

Check that the key exists in this chart version. Helm ignores a key it does not know, so a typo would do nothing and print no error.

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

That is the `global` block, and its default is `true`. Check that no placeholder is left.

Run in **[DEV]**:

```bash
grep -n "<" infra/argocd/values.yaml
```

It must print nothing.

**Where this file comes from.**

|File|Where it comes from|Reference|
|---|---|---|
|`values.yaml`|One key, `global.networkPolicy.create`, read from the chart's own values on 18 Nov 2026. The chart's per-component `networkPolicy.create` keys follow the global one|`helm show values argo/argo-cd --version 10.2.2` (real output above). Chart source: `https://github.com/argoproj/argo-helm/tree/main/charts/argo-cd` (its `values.yaml` on the main branch, `https://raw.githubusercontent.com/argoproj/argo-helm/main/charts/argo-cd/values.yaml`, was opened on 26 Nov 2026 and shows `global.networkPolicy.create` as `false`, described as creating NetworkPolicy objects for all components; that file is for the newest chart, not `10.2.2`)|
|Chart version and Kubernetes support|Argo CD's table of tested Kubernetes versions lists 3.4 with 1.35. The chart header gives `kubeVersion`|Argo CD, Installation, Tested versions: `https://argo-cd.readthedocs.io/en/stable/operator-manual/installation/` (read in search results). `helm show chart` (real output above)|
|Support window for Argo CD versions|The three newest minor versions get patches|`https://endoflife.date/argo-cd` (a snapshot dated 12 Oct 2026, read in search results)|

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

It also names the `configs.params."server.insecure"` key, which the next part uses.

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

Output:
```
deployment.apps/argocd-applicationset-controller condition met
deployment.apps/argocd-dex-server condition met
deployment.apps/argocd-notifications-controller condition met
deployment.apps/argocd-redis condition met
deployment.apps/argocd-repo-server condition met
deployment.apps/argocd-server condition met
```

Output:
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

```
applications.argoproj.io                         2026-12-12T22:47:50Z
applicationsets.argoproj.io                      2026-12-12T22:47:50Z
appprojects.argoproj.io                          2026-12-12T22:47:50Z
```

The `Completed` pod is a one-off job that creates the Redis password. The empty `networkpolicy` list shows the values file was read.

### Step 5: Measure the memory

The Pi will also run Prometheus and Grafana later, so write down what Argo CD costs now. 

Run in **[CP]**:

```bash
free -m

sudo k3s crictl stats
```

`kubectl top` does not work here, because the K3s config turns off the metrics server. Note the memory of the Argo CD containers. If the Pi runs short, the Dex and notifications components are the first ones you can turn off, after a key check as in step 2.

### Step 6: Log in

Argo CD makes a first password for the `admin` user and stores it in a Secret. Print it sudoing the terminal and do not copy it anywhere else.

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

The browser will warn about the certificate, because Argo CD made its own. That is expected, and the next part replaces it with the Gateway. 

Sign in as `admin` with the password you printed. The page shows no applications. 

Change the password:
1. **User Info**
2. Click **Update Password**
3. Click Save New Password
4. Click Log out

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

### Step 7: Commit the values file

Run in **[DEV]**:

```bash
git status

git add infra/argocd/values.yaml "docs/10 Argo CD install and first login.md"

git commit -m "Add Argo CD Helm values"

git push origin main
```

Output:
```
[main 305ae59] Add Argo CD Helm values
 2 files changed, 4 insertions(+)
 rename .devcontainer/{post-create.sh => post-create} (100%)
 create mode 100644 infra/argocd/values.yaml
   f9d34e4..305ae59  main -> main
```

### Step 8: Check that the rest of the repository is in Git

Argo CD reads only from Git. Everything you built by hand in earlier chapters (`infra/` and `apps/`) must be committed and pushed before Argo CD can adopt it. In the real run, `git status` showed `apps/` and `infra/` as untracked, and `.devcontainer/devcontainer.json` as modified.

Look at what is waiting, and at what `git add` would include, without adding anything. Run in **[DEV]**:

```bash
git status --short

git diff .devcontainer/devcontainer.json

git add -n apps infra
```

Fix the dev container file, and keep the chart copies out of Git. 

Run in **[DEV]**:

```bash
git add .devcontainer/devcontainer.json
git commit -m "Point postCreateCommand at post-create"
printf '\ninfra/**/charts/\n' >> .gitignore
git add .gitignore
git commit -m "Ignore downloaded Helm charts"
git add -n apps infra | wc -l
```

The last command must print `29`. The files stay on disk, so local builds still work. If the number is different, read the list again before you go on.

Then commit the rest by area and push:

Run in **[DEV]**:

```bash
git add infra/cilium infra/cilium-config
git commit -m "Add Cilium values and address pool"
git add infra/storage
git commit -m "Add storage manifests"
git add infra/cert-manager infra/cert-manager-config
git commit -m "Add cert-manager manifests"
git add infra/gateway apps/hello
git commit -m "Add Gateways and the hello app"
git add infra/cloudflared
git commit -m "Add the Cloudflare tunnel manifests"
git push origin main
git status --short
```

`git status --short` must print nothing. If the repository is public, these files show your real domain, your Let's Encrypt email address in the ClusterIssuers, the tunnel ID and your private LAN addresses.

Real output, 18 Nov 2026: the `wc -l` count printed `29`. The five area commits were `b8571a2`, `98668fb`, `639342a`, `eeb08fd` and `83aa483`, with 3, 5, 6, 11 and 4 files. The push printed `305ae59..83aa483 main -> main`, and `git status --short` printed nothing.

### Step 9: Read the Kustomize and Helm versions inside Argo CD

Argo CD carries its own copies of Helm and Kustomize in the repo-server pod, and uses them to render what is in Git. Your `infra/` folders use `helmCharts` in a `kustomization.yaml`, so Argo CD must run Kustomize with Helm switched on. Read what it has.

Run in **[DEV]**:

```bash
kubectl -n argocd exec deploy/argocd-repo-server -c repo-server -- helm version --short
kubectl -n argocd exec deploy/argocd-repo-server -c repo-server -- kustomize version
```

Write both versions down. Argo CD ships and tests that pair together, so the guide uses it and runs no extra container for this. The one pairing to avoid is Kustomize older than `v5.8.1` with Helm 4, which fails (see _Appendix: Version compatibility and sources_). If you see that pairing, stop and report it.

Real output, 18 Nov 2026:

```
v3.19.4+g7cfb6e4
v5.8.1
```

Argo CD `v3.4.6` carries Helm `v3.19.4` and Kustomize `v5.8.1`. That is Helm 3, so the pairing to avoid does not apply, and the Kustomize version is the same as the standalone one in the dev container. The dev container has Helm 4.3.1, so a render you make in the dev container uses a different major Helm version from the one Argo CD uses. Keep that in mind if Argo CD shows a difference from what you applied by hand.

### Step 10: Add two settings to the values file

This replaces the whole file with the version below. It still holds the first setting from step 2, with the two new ones added.

Run in **[DEV]**:

```bash
cat > infra/argocd/values.yaml <<'EOF'
# Argo CD Helm values: only what differs from the chart defaults.
global:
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

Check that no placeholder is left. Run in **[DEV]**:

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

### Step 11: Check the render, then apply it

Helm ignores a key it does not understand, so first look at what the chart would produce. This changes nothing on the cluster. Run in **[DEV]**:

```bash
helm template argocd argo/argo-cd --version 10.2.2 --namespace argocd -f infra/argocd/values.yaml | grep -n -E 'kustomize.buildOptions|server.insecure'
```

Output:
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

The restart makes sure both pods read the new settings. The last two commands should print `true` and `--enable-helm`.

Output:
```
Release "argocd" has been upgraded. Happy Helming!
NAME: argocd
LAST DEPLOYED: Tue Nov 17 23:59:54 2026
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

Helm prints the same `NOTES` as at install, including a port-forward to port 443. Ignore that line, because the notes are fixed text. From now on the web page is plain HTTP. If you forward it by hand, use `svc/argocd-server 8080:80` and open `http://localhost:8080`.

### Step 12: Create the internal route

Check the listener the route will attach to.

Run in **[DEV]**:

```bash
kubectl get gateway gateway-internal -n gateway -o jsonpath='{.spec.listeners[0].name}{" "}{.spec.listeners[0].allowedRoutes.namespaces.from}{"\n"}'
```

It should print `https All`, and it did (real output, 18 Nov 2026). Create the route file.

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

This is the `hello` route with another name, namespace, hostname and backend. It attaches to the **internal** Gateway only, so Argo CD stays off the internet and out of the tunnel's config. The file has one placeholder, `<DOMAIN>`. Set the variable to your domain (the example is from _Your values_), replace the placeholder, then check that none is left.

Run in **[DEV]**:

```bash
DOMAIN=example.com
sed -i "s|<DOMAIN>|$DOMAIN|" infra/argocd/httproute.yaml
grep -n "<" infra/argocd/httproute.yaml
```

It must print nothing. Apply the route and read its status.

Run in **[DEV]**:

```bash
kubectl apply -f infra/argocd/httproute.yaml
kubectl describe httproute argocd -n argocd | sed -n '/Status:/,$p'
```

Real output, 18 Nov 2026, trimmed to the lines that matter:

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

### Step 13: Test through the Gateway

Test the Gateway first, before DNS. Set `DOMAIN` and `IP` to your values (the examples are from _Your values_).

Run in **[DEV]**:

```bash
DOMAIN=example.com
IP=192.168.30.220
curl -sk -o /dev/null -w "http=%{http_code}\n" --resolve argocd.$DOMAIN:443:$IP https://argocd.$DOMAIN
```

Expected: `http=200`. The `-k` is there because the certificate is still the staging one. In the real run this `curl` was not run. The browser did the same test: it opened the Argo CD page at its `argocd.<DOMAIN>` name through the internal Gateway, and showed `v3.4.6` under the logo (real screen, 18 Nov 2026). The browser marked the page "Not secure", which is expected until the production certificate is switched on at the end of the guide. To open the page in a browser before the DNS chapter, add a line `<INTERNAL_GATEWAY_IP> argocd.<DOMAIN>` to the hosts file on your workstation, the first method in _Planning and accounts_. In the real run the local DNS server already answered the name, so no hosts line was needed.

### Step 14: Commit and push

Run in **[DEV]**:

```bash
git status --short
git add infra/argocd
git commit -m "Add Argo CD settings and internal route"
git push origin main
git status --short
```

The first `git status` should list only the two files in `infra/argocd`, and the last must print nothing.

Output:

```
 M infra/argocd/values.yaml
?? infra/argocd/httproute.yaml
[main 8e091e8] Add Argo CD settings and internal route
 2 files changed, 24 insertions(+)
 create mode 100644 infra/argocd/httproute.yaml
   83aa483..8e091e8  main -> main
```

**Next:** _Argo CD: GitOps takes over_.

## 4. Checkpoint

- [ ] **[DEV]** `helm show chart argo/argo-cd --version 10.2.2` shows `appVersion: v3.4.6` and a `kubeVersion` that includes 1.35
- [ ] **[DEV]** `kubectl get pods -n argocd` shows every pod `Running`, with none in `Error` or `CrashLoopBackOff`
- [ ] **[DEV]** `kubectl get networkpolicy -n argocd` shows none
- [ ] **[DEV]** `kubectl get crd | grep argoproj.io` shows three CRDs
- [ ] **[DEV]** The `argocd-server` image ends in `argocd:v3.4.6`
- [ ] `https://localhost:8080` shows the Argo CD login page, and you can sign in with your new password
- [ ] **[DEV]** `kubectl -n argocd get secret argocd-initial-admin-secret` says `NotFound`
- [ ] **[CP]** You have written down the memory used by the Argo CD containers
- [ ] **[DEV]** `git status` shows nothing untracked in `infra/` or `apps/`, and the last commit is pushed
- [ ] **[DEV]** You have written down the Helm and Kustomize versions inside the repo-server pod, and they are not Kustomize older than `v5.8.1` with Helm 4
- [ ] **[DEV]** `argocd-cm` shows `kustomize.buildOptions` as `--enable-helm`, and `argocd-cmd-params-cm` shows `server.insecure` as `true`
- [ ] **[DEV]** `kubectl describe httproute argocd -n argocd` shows `Accepted True` and `ResolvedRefs True`
- [ ] **[DEV]** The `curl` test against the internal Gateway prints `http=200`
- [ ] **[DEV]** `git status --short` prints nothing after step 14

## 5. If it fails

|Symptom|Cause|Fix|
|---|---|---|
|`bash: syntax error near unexpected token` when you run `helm show chart ... --version <CHART_VERSION>`|The placeholder was typed literally, so the shell read `<` and `>` as redirection. Real error, 18 Nov 2026|Replace the placeholder with the real chart version, or set a variable first|
|`command not found: helm`|The command ran on the host. Helm is installed only in the dev container. Real error, 18 Nov 2026|Run it in the dev container. Check with `test -f /.dockerenv && echo CONTAINER \| echo HOST`|
|`helm search repo` shows no `argo/argo-cd`|The repository was not added, or not refreshed|Run the two commands in step 1|
|`helm install` says `cannot re-use a name that is still in use`|A release called `argocd` already exists, for example from a failed attempt|`helm list -n argocd`. If it is a failed first try, `helm uninstall argocd -n argocd`, then install again|
|`get networkpolicy -n argocd` lists policies|The values file was not read. The `-f` was left out, or the key is misspelled|Check the file with step 2. Before Argo CD manages itself, uninstall the release and install again with `-f`|
|A pod stays `Pending`|Not enough memory, or the pod is still starting|`kubectl describe pod <name> -n argocd`, and `free -m` on the Pi|
|A pod shows `ImagePullBackOff`|The image cannot be downloaded|`kubectl describe pod <name> -n argocd` and read the event. Check the Pi can reach the internet and that DNS works|
|The application controller restarts again and again|The Pi is out of memory|`free -m` and `sudo k3s crictl stats` on the Pi. Turn off Dex or notifications after a key check|
|`kubectl exec ... helm version` says the executable was not found|The binary is not on the path used by `exec`|`kubectl -n argocd exec deploy/argocd-repo-server -c repo-server -- ls /usr/local/bin`, and use the name you see|
|The `helm template` check prints nothing|The key is misspelled, or sits under the wrong block|Compare with step 10. `kustomize.buildOptions` goes under `configs.cm`, and `server.insecure` under `configs.params`|
|`server.insecure` is still empty or `false` after the upgrade|The values file was not read, or the pods were not restarted|Check the `-f` in the command, then run the `rollout restart` line again|
|The old port-forward to port 443 now resets the connection|The server now speaks plain HTTP|Forward `svc/argocd-server 8080:80` and open `http://localhost:8080`|
|`describe httproute argocd` does not say `Accepted True`|The listener name does not match `sectionName`, or the Gateway does not allow routes from other namespaces|Run the check at the start of step 12 and compare the name|
|The `curl` test prints `http=404` or `http=503`|The route is not attached, or the backend name or port is wrong|`kubectl get svc argocd-server -n argocd`, and compare the name and port 80 with the route|
|The `curl` test prints `http=000`|A placeholder was left in `DOMAIN` or `IP`, or the Gateway address is wrong|Print them with `echo $DOMAIN $IP`, and check the address with `kubectl get svc -n gateway`|
|The port-forward says `unable to listen on port 8080`|Another forward uses the port, for example the Hubble one|Stop the other forward, or use a different port and publish it in the dev container|
|The browser cannot connect to `https://localhost:8080`|The forward is not running, or you used `http`|Start the forward again. Use `https`|
|Sign-in fails with the first password|The password was copied with a stray character, or you already changed it and deleted the Secret|Print it again with step 6 if the Secret exists. If it was deleted, ask for the reset steps. _Reconstructed_|