## 1. Goal

Hand your repository to Argo CD. The folders you built by hand in the earlier chapters become Argo CD Applications, one at a time, and Argo CD manages itself. At the end eight Applications are `Synced` and `Healthy`: `argocd`, `cert-manager`, `cert-manager-config`, `cloudflared`, `csi-driver-nfs`, `gateway`, `openebs`, and `hello`, which the ApplicationSet `apps` makes. From then on a change to an app is a commit, and a change to the infrastructure is a commit followed by a sync you press yourself.

## 2. Why this chapter matters

GitOps means the cluster copies what is in your Git repository, and Argo CD is the part that does the copying. In _Argo CD: install and first login_ Argo CD was only installed. Here it takes over. You never run `helm upgrade` on Argo CD again, and you stop changing objects by hand with `kubectl apply`.

Every handover follows the same pattern, so a failure is easy to locate: write the Application in full, ask the cluster what it would change (a dry run), commit and push, create the Application, read what it says differs, sync in the web page, then check. The first handover is `hello`, the app with the least at risk. Then Argo CD adopts itself, then the infrastructure folders, then the apps through an ApplicationSet.

Two styles of sync are used on purpose:

|What|Sync|Why|
|---|---|---|
|Infrastructure: Argo CD, cert-manager, the Gateway, the tunnel, storage|Manual, no pruning|Networking, certificates and storage are risky, so a person presses sync|
|Apps: one folder each under `apps/`|Automatic, self-heal on, pruning off|A new folder becomes an Application by itself, and a change made by hand is put back|

Some things stay outside Argo CD, by decision: Cilium and its address pool, the Gateway API definitions, and the Secrets you made with `kubectl`.

## 3. Steps

### Step 1: Write the first Application

An Application tells Argo CD where in Git to look and where in the cluster to apply it. You write it by hand, and you start with `hello`, the app you already proved. Leaving out `syncPolicy` means nothing changes until you press sync.

Each block below creates one file. Copy the **whole** block, from the `cat` line down to the line that says `EOF`, and paste it into the terminal. Everything between those two lines is written into the file exactly as shown. There is no editor to open.

Run in **[DEV]**:

```bash
mkdir -p infra/argocd/applications
```

```bash
cat > infra/argocd/applications/hello.yaml <<'EOF'
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: hello
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/<GITHUB_USER>/k3s-gitops.git
    targetRevision: main
    path: apps/hello
  destination:
    server: https://kubernetes.default.svc
    namespace: hello
EOF
```

The file has one placeholder, `<GITHUB_USER>`. Set the variable to your GitHub username (the example is from _Your values_), replace the placeholder, then check that none is left. 

Run in **[DEV]**:

```bash
GITHUB_USER=your-github-user

sed -i "s|<GITHUB_USER>|$GITHUB_USER|" infra/argocd/applications/hello.yaml

grep -n "<" infra/argocd/applications/hello.yaml

unset GITHUB_USER
```

It must print nothing.

- `repoURL` is your public repository, so Argo CD needs no credentials.
- `path` is the folder with the `kustomization.yaml` you applied by hand in an earlier chapter.
- `destination.server` is the cluster Argo CD runs in.
- The Application has no cleanup finalizer, so deleting it later leaves the `hello` objects in place.

**Where this file comes from.**

|File|Where it comes from|Reference|
|---|---|---|
|`hello.yaml`|Argo CD's declarative form of an Application: a source (repository, revision, path) and a destination (cluster, namespace). No `syncPolicy` means manual sync|Argo CD, Declarative Setup: `https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/` (opened 26 Nov 2026: an Application must be installed in the Argo CD namespace, it is defined by a `source` (repository, revision, path) and a `destination` (cluster, namespace), a Helm repository source uses `chart` instead of `path`, and without the `resources-finalizer.argocd.argoproj.io` finalizer deleting an Application does not delete what it manages. The part read does not state that no `syncPolicy` means manual sync. The AWS guide to Argo CD on EKS, `https://docs.aws.amazon.com/eks/latest/userguide/argocd-create-application.html`, was also opened and calls manual sync the default. In the real run the Application did wait for a manual sync)|

### Step 2: Create the Application

Applying it only tells Argo CD what to watch. It changes nothing in the `hello` namespace.

Run in **[DEV]**:

```bash
kubectl apply -f infra/argocd/applications/hello.yaml

kubectl get applications -n argocd
```

Real output, 18 Nov 2026:

```
application.argoproj.io/hello created
NAME    SYNC STATUS   HEALTH STATUS
hello   OutOfSync     Healthy
```

`OutOfSync` is expected here. The objects already exist, but Argo CD does not track them yet, and the next step shows why it says so.

### Step 3: Look at it in the web page

Open `https://argocd.<DOMAIN>` and sign in. 

Click the `hello` tile. You should see the Namespace, Service, Deployment and both routes in the tree. 

Click **DIFF** button to see what Argo CD thinks differs from Git. It should show no difference, or only fields the cluster fills in by itself. Read it before you go on.

Real screens output:
The `hello` tile showed `Healthy` and `OutOfSync`, and the tree showed five objects, all `OutOfSync`: the Namespace, the Service, the Deployment and the two routes.

In the diff, the Namespace, the Service, the Deployment and the `hello` route each differed by one new line, `argocd.argoproj.io/tracking-id`, for example `hello:/Namespace:hello/hello`. That is the mark Argo CD adds when it takes over an object, so this is what an adoption should look like.

The `hello-public` route's diff was not read.

### Step 4: Sync, which is the adoption

In the web page, choose **SYNC**, then **SYNCHRONIZE**. Argo CD applies what is in Git and marks each object as one it manages. 

This will then display APP HEALTH as Healthy and SYNC STATUS as Synced

Then check from the terminal. 

Run in **[DEV]**:

```bash
kubectl get applications -n argocd


kubectl get service hello -n hello -o jsonpath='{.metadata.annotations.argocd\.argoproj\.io/tracking-id}{"\n"}'

DOMAIN=example.com

IP=192.168.30.220

curl -sk -o /dev/null -w "http=%{http_code}\n" --resolve hello.$DOMAIN:443:$IP https://hello.$DOMAIN
```

Set `DOMAIN` and `IP` to your values first (the examples are from _Your values_).

Output:
```
NAME    SYNC STATUS   HEALTH STATUS
hello   Synced        Healthy

hello:/Service:hello/hello

http=200
```

The web page showed `Sync OK` and `Synced` to `main` at commit `96c4ea3`, with the app `Healthy`. 

Argo CD applied the same objects, so the app should keep answering during a sync.

### Step 5: Prove Git is the source of truth

Make the cluster differ from Git, and watch Argo CD notice. First check the Deployment's name.

Run in **[DEV]**:

```bash
kubectl get deploy -n hello
```

The commands below use the name `hello`. Use the name printed here if it is different.

Run in **[DEV]**:

```bash
kubectl scale deploy/hello -n hello --replicas=2

kubectl get applications -n argocd
```

The application should now be `OutOfSync`, and the Deployment is marked in the web page.

Argo CD does not undo it by itself, because you have not turned on self-heal.

In the browser 
Press **SYNC**, then **SYNCHRONIZE**, and check again.

Run in **[DEV]**:

```bash
kubectl get deploy -n hello

kubectl get applications -n argocd
```

The replica count goes back to the number in Git, and the application is `Synced`.

If the application stayed `Synced` after the scale, the Deployment in Git has no `replicas` line, so there was nothing to differ from. 

Skip this step.

Real output, 18 Nov 2026. The sync was pressed in the web page between the second and third commands:

```
NAME    READY   UP-TO-DATE   AVAILABLE   AGE
hello   1/1     1            1           19h
deployment.apps/hello scaled

NAME    SYNC STATUS   HEALTH STATUS
hello   OutOfSync     Healthy

NAME    READY   UP-TO-DATE   AVAILABLE   AGE
hello   1/1     1            1           19h

NAME    SYNC STATUS   HEALTH STATUS
hello   Synced        Healthy
```

After the scale, the Application read `OutOfSync`. After the sync, the Deployment was back at one replica and the Application read `Synced`. 

The web page showed `Sync OK`. The Deployment's replica count right after the scale was not captured.

### Step 6: Commit and push

Run in **[DEV]**:

```bash
git status --short

git add infra/argocd/applications

git commit -m "Add the hello Application"

git push origin main

git status --short
```

The first `git status` should list only the new `applications` folder, and the last must print nothing.

The last `git status --short` printed nothing.

### Step 7: Turn `infra/argocd` into a Kustomize folder

The other infrastructure folders hold a `kustomization.yaml` that pulls a Helm chart with `helmCharts` and reads a `values.yaml`.

Argo CD gets the same shape. The chart, the version and the values are the ones you installed by hand in step 3 of _Argo CD: install and first login_, so the rendered objects should match what is running.

Run in **[DEV]**:

```bash
cat > infra/argocd/ns.yaml <<'EOF'
apiVersion: v1
kind: Namespace
metadata:
  name: argocd
EOF
```

Run in **[DEV]**:

```bash
cat > infra/argocd/kustomization.yaml <<'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ns.yaml
  - httproute.yaml

helmCharts:
  - name: argo-cd
    repo: https://argoproj.github.io/argo-helm
    version: 10.2.2
    releaseName: argocd
    namespace: argocd
    valuesFile: values.yaml
EOF
```

Check that no placeholder is left in the folder. Run in **[DEV]**:

```bash
grep -n "<" infra/argocd/*.yaml
```

It must print nothing.

- `resources` lists the namespace and the route you applied by hand. A file that is not listed is ignored without a warning.
- `releaseName` and `namespace` are what you gave to `helm install`, so the rendered names match the running ones.
- The `applications` folder is not listed, so the Argo CD Application does not manage the Application files.

**Where these files come from.**

|File|Where it comes from|Reference|
|---|---|---|
|`kustomization.yaml`|The same shape as `infra/cert-manager/kustomization.yaml`: one namespace file, and one `helmCharts` entry with the repository, the chart version, the release name, the namespace and the values file. The chart name, repository and version come from step 1 of _Argo CD: install and first login_|Real output of `cat infra/cert-manager/kustomization.yaml`, 18 Nov 2026. Kustomize, `helmCharts`: `https://kubectl.docs.kubernetes.io/references/kustomize/kustomization/helmcharts/` (**not opened**). The page one level up, `https://kubectl.docs.kubernetes.io/references/kustomize/kustomization/`, was opened on 26 Nov 2026 and lists `helmCharts` as the Helm chart inflation generator. The field meanings are given on Google's Config Sync page on Helm through Kustomize, `https://docs.cloud.google.com/kubernetes-engine/config-sync/docs/concepts/kustomize` (a third-party page, opened 26 Nov 2026): `name`, `repo`, `version`, `releaseName`, `namespace`, `valuesFile` and `includeCRDs`. The real render of 18 Nov 2026 is the check|
|`ns.yaml`|A plain Kubernetes `Namespace`, like `infra/cert-manager/ns.yaml`|Real output of the same `cat`|

### Step 8: Render it in the dev container

Check that the folder builds, before Argo CD tries it. 

Run in **[DEV]**:

```bash
kustomize version

kustomize build --enable-helm infra/argocd > /tmp/argocd-render.yaml && echo "build ok"
```

The version should be `v5.8.1`. The second command must print `build ok`. 

If it prints an error instead, stop here, because the file it wrote is empty, and any check on it would give a false answer. 

When it passes, run in **[DEV]**:

```bash
grep -c '^kind: CustomResourceDefinition' /tmp/argocd-render.yaml

grep -n -E '^kind: (Namespace|HTTPRoute)$' /tmp/argocd-render.yaml
```

Expected:
`3` custom resource definitions, and one line each for the `Namespace` and the `HTTPRoute`.

The build downloads the chart into `infra/argocd/charts/`, which your `.gitignore` keeps out of Git. 

Use `kustomize build`, never `kubectl kustomize`, as in earlier chapters. 

This render uses your Helm 4.3.1, and Argo CD will use its own Helm 3.19.4.

Output"
(`ls infra/argocd` listed `applications`, `httproute.yaml`, `kustomization.yaml`, `ns.yaml` and `values.yaml`, and the placeholder check in step 7 printed nothing):

```
v5.8.1
build ok
3
2:kind: Namespace
33800:kind: HTTPRoute
```

Two more checks show that your values reached the render, and which objects the chart marks as one-off jobs.

Run in **[DEV]**:

```bash
grep -n -E 'kustomize.buildOptions|server.insecure' /tmp/argocd-render.yaml

grep -n 'helm.sh/hook' /tmp/argocd-render.yaml
```

Real output, 18 Nov 2026:

```
31358:  kustomize.buildOptions: --enable-helm
31489:  server.insecure: "true"
32935:              key: server.insecure


30635:    helm.sh/hook: pre-install,pre-upgrade
30636:    helm.sh/hook-delete-policy: before-hook-creation
30909:    helm.sh/hook: pre-install,pre-upgrade
30910:    helm.sh/hook-delete-policy: before-hook-creation
31224:    helm.sh/hook: pre-install,pre-upgrade
31225:    helm.sh/hook-delete-policy: before-hook-creation
33742:    helm.sh/hook: pre-install,pre-upgrade
33743:    helm.sh/hook-delete-policy: before-hook-creation
```

Your two settings are in the render, the same three lines as in step 11 of _Argo CD: install and first login_. 

Four objects in the chart are marked as Helm hooks that run before an install or upgrade. They are most likely the Redis set-up job and the account, role and binding it needs, but the output does not say which.

Argo CD runs such hooks before the rest of a sync, and `before-hook-creation` means it deletes an existing one and creates it again.

### Step 9: Write the Application for Argo CD

Run in **[DEV]**:

```bash
cat > infra/argocd/applications/argocd.yaml <<'EOF'
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: argocd
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/<GITHUB_USER>/k3s-gitops.git
    targetRevision: main
    path: infra/argocd
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    syncOptions:
      - ServerSideApply=true
EOF
```

The file has one placeholder, `<GITHUB_USER>`. Set the variable to your GitHub username (the example is from _Your values_), replace the placeholder, then check that none is left.

Run in **[DEV]**:

```bash
GITHUB_USER=your-github-user

sed -i "s|<GITHUB_USER>|$GITHUB_USER|" infra/argocd/applications/argocd.yaml

grep -n "<" infra/argocd/applications/argocd.yaml
```

It must print nothing.

- This is `hello.yaml` with a new name and path, and one addition.
- `ServerSideApply=true` is required because Argo CD's own definitions are too large for the ordinary kind of apply. The 3.3 upgrade notes say Argo CD needs it when it manages itself.
- There is still no `automated` setting, so you press sync by hand.

**Where this file comes from.**

|File|Where it comes from|Reference|
|---|---|---|
|`argocd.yaml`|The `hello` Application, plus one sync option. `ServerSideApply=true` is listed under sync options|Argo CD, Upgrading from 3.2 to 3.3: `https://argo-cd.readthedocs.io/en/stable/operator-manual/upgrading/3.2-3.3/` (read in search results). Argo CD, Sync Options: `https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/` (opened 26 Nov 2026: `ServerSideApply=true` makes Argo CD apply with `kubectl apply --server-side`, which the page offers for patching objects that Argo CD does not fully manage, and `Replace=true` takes precedence over it)|

### Step 10: Commit and push

Argo CD reads Git, so the folder must be pushed before the Application can use it. 

Run in **[DEV]**:

```bash
git status --short

git add infra/argocd

git commit -m "Turn infra/argocd into a Kustomize folder and add its Application"

git push origin main

git status --short
```

The first `git status` should list three new files: `kustomization.yaml`, `ns.yaml` and `applications/argocd.yaml`. 

It must not list `infra/argocd/charts/`. 

The last must print nothing.

The last `git status --short` printed nothing.

### Step 11: Create the Application and read the diff

Create it. Nothing changes in the cluster yet.


Run in **[DEV]**:

```bash
helm list -n argocd

kubectl get pods -n argocd
```

Output, Seven pods were `Running` with no restarts.

Then create the Application.
Run in **[DEV]**:

```bash
kubectl apply -f infra/argocd/applications/argocd.yaml

kubectl get applications -n argocd
```

Output:
```
application.argoproj.io/argocd created
NAME     SYNC STATUS   HEALTH STATUS
argocd   OutOfSync     Healthy
hello    Synced        Healthy
```

Open `https://argocd.<DOMAIN>`, click the `argocd` tile, and open **APP DIFF**.

As with `hello`, each object should differ by the new `argocd.argoproj.io/tracking-id` line and nothing else. The four hook objects from step 8 are not part of the diff. Argo CD runs them only during a sync.

For a quick count before you read the diff, list each object with its status. 

Run in **[DEV]**:

```bash
kubectl get application argocd -n argocd -o jsonpath='{range .status.resources[*]}{.kind}{" "}{.name}{" "}{.status}{"\n"}{end}'
```

Each line is a kind, a name and a status. Most should read `OutOfSync`, because of the tracking line. In the web page, tick **Compact diff** so that unchanged lines are hidden.

Output:
54 lines. 48 objects read `OutOfSync`. The three custom resource definitions read `Synced`. Three lines have no status: the ServiceAccount, Role and RoleBinding named `argocd-redis-secret-init`, which are hook objects from step 8. The fourth hook is the Job itself, which is not in the list. The two Secrets, the six Deployments and the StatefulSet are all `OutOfSync`. That is expected because of the tracking line, but those are the objects whose diff must be read before you sync.

The web page diff is long, so ask the cluster as well what a sync would change. This is a dry run: nothing is applied, and Secret values are hidden in the output.

Run in **[DEV]**:

```bash
kubectl diff -f /tmp/argocd-render.yaml --server-side --force-conflicts > /tmp/argocd-diff.txt; echo "exit: $?"

grep '^diff ' /tmp/argocd-diff.txt
```

The exit code is `0` when nothing differs, `1` when something does, and more than `1` for an error. 

Argo CD adds the tracking line, not `kubectl`, so a clean result shows no differences or only a few. 

The Redis set-up Job may show as new, because it does not exist now. Each `diff` line names one object that would change.

To read one of them, copy its name from the list and run, for example, `sed -n '/Secret.argocd.argocd-secret/,/^diff /p' /tmp/argocd-diff.txt`. 

Change the name in the pattern to the object you want.

Real output the exit code was `1`, and only two objects were listed:

```
diff -u -N .../batch.v1.Job.argocd.argocd-redis-secret-init ...
diff -u -N .../gateway.networking.k8s.io.v1.HTTPRoute.argocd.argocd ...
```

The Job is new, because it does not exist now.

For the route, the only changed line was the `kubectl.kubernetes.io/last-applied-configuration` annotation, which loses its empty `"annotations":{}` part.

The hostname, the Gateway and the backend were identical. That annotation is a note that `kubectl apply` keeps, so the difference is harmless. No Secret, Deployment or StatefulSet was listed, so a sync would not change an image, a replica count, a setting or a Secret.

**Stop here if the diff shows more than that.** In particular, stop if it shows a changed image, replica count, ConfigMap setting, or the contents of a Secret.

Paste what you see, and do not sync. A self-managed Argo CD that applies the wrong thing can lock you out of its own web page.

If that happens, the way back is in the last row of _If it fails_.

### Step 12: Sync, and check that nothing broke

In the web page, choose **SYNC**. Leave **PRUNE** unticked.

The Application already carries the Server-Side Apply option.

Choose **SYNCHRONIZE**. The page may blink while Argo CD applies its own objects. 

Then check from the terminal.

Run in **[DEV]**:

```bash
kubectl get applications -n argocd

kubectl get pods -n argocd

kubectl get cm argocd-cm -n argocd -o jsonpath='{.metadata.annotations.argocd\.argoproj\.io/tracking-id}{"\n"}'

kubectl get cm argocd-cm -n argocd -o jsonpath='{.data.kustomize\.buildOptions}{"\n"}'

kubectl get cm argocd-cmd-params-cm -n argocd -o jsonpath='{.data.server\.insecure}{"\n"}'
```

Expected: `argocd` and `hello` both `Synced` and `Healthy`; every pod `Running` with no new restarts; a tracking value that starts with `argocd:` and ends with `/argocd-cm`; and your two settings still read `--enable-helm` and `true`. 

Reload `https://argocd.<DOMAIN>` to see that the page still opens.

Real output: the web page showed `Sync OK` to commit `8bb19e1`, and the Redis set-up Job ran and showed `Completed`. All seven pods were `Running` with no restarts. `argocd-cm` carried the tracking value `argocd:/ConfigMap:argocd/argocd-cm`, and the settings still read `--enable-helm` and `true`. One object stayed out of line: the `argocd` Application read `OutOfSync` after the sync, and a forced refresh did not change it.

```
NAME     SYNC STATUS   HEALTH STATUS
argocd   OutOfSync     Healthy
hello    Synced        Healthy
HTTPRoute argocd
```

The last line is the only object reported as `OutOfSync`. The other 53 matched Git. The sync result for the route said `Synced ... serverside-applied`, and the route works.

**The route stays `OutOfSync`.** The live route had every line of your file, and it also had fields the Gateway API fills in by itself: `group` and `kind` on the Gateway and on the backend, `weight: 1`, and a `matches` block for the path `/`. 

Your file did not write them.

The probable cause is this. `ServerSideApply` leaves no `last-applied-configuration` note on the object, so Argo CD compares your file with the live object directly, and for a custom resource it replaces a whole list at once.

The two `hello` routes use the ordinary apply, which keeps the note, so they compare correctly. 

The fix is to write those defaults into the file. This replaces the whole file with the version below.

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
    - group: gateway.networking.k8s.io
      kind: Gateway
      name: gateway-internal
      namespace: gateway
      sectionName: https
  hostnames:
    - argocd.<DOMAIN>
  rules:
    - backendRefs:
        - group: ""
          kind: Service
          name: argocd-server
          port: 80
          weight: 1
      matches:
        - path:
            type: PathPrefix
            value: /
EOF
```

The file has one placeholder, `<DOMAIN>`. Set the variable to your domain (the example is from _Your values_), replace the placeholder, then check that none is left and that the folder still builds. Run in **[DEV]**:

```bash
DOMAIN=example.com

sed -i "s|<DOMAIN>|$DOMAIN|" infra/argocd/httproute.yaml

grep -n "<" infra/argocd/httproute.yaml

kustomize build --enable-helm infra/argocd > /tmp/argocd-render.yaml && echo "build ok"
```

The `grep` must print nothing, and the build must print `build ok`. 

Commit and push, then ask Argo CD to compare again.

Run in **[DEV]**:

```bash
git add infra/argocd/httproute.yaml

git commit -m "Write the Gateway API defaults into the Argo CD route"

git push origin main

kubectl annotate application argocd -n argocd argocd.argoproj.io/refresh=hard --overwrite

sleep 15

kubectl get applications -n argocd
```

Both Applications should read `Synced`. A new commit with the same objects needs no sync.

Real output. The first placeholder check printed `14: - argocd.<DOMAIN>`, so the hostname line still held the placeholder. It was fixed, the check printed nothing, and the build printed `build ok`. The commit was `86d8f6f`, pushed as `8bb19e1..86d8f6f`. 

After the refresh:

```
NAME     SYNC STATUS   HEALTH STATUS
argocd   Synced        Healthy
hello    Synced        Healthy
```

The web page showed both tiles as `Healthy` and `Synced`. The `argocd` tile's last sync was still the same, so no new sync was needed.

### Step 13: Retire the Helm release record

Helm still keeps a record of the install you made in step 3 of _Argo CD: install and first login_.

Argo CD now manages these objects, and the record only invites a later `helm upgrade`, which you must never run on Argo CD again.

Remove the record. This deletes Helm's own Secrets and leaves every Argo CD object in place. Never use `helm uninstall` here, because it would delete Argo CD.

Run in **[DEV]**:

```bash
helm list -n argocd

kubectl -n argocd get secret -l owner=helm,name=argocd

kubectl -n argocd delete secret -l owner=helm,name=argocd

helm list -n argocd

kubectl get applications -n argocd
```

Expected: `helm list` first shows the `argocd` release, the `get secret` command lists its record Secrets, and after the delete `helm list` is empty. 

The Applications stay `Synced` and `Healthy`.

Real output: `helm list` showed `argocd` at revision `2`. The record Secrets were `sh.helm.release.v1.argocd.v1` and `sh.helm.release.v1.argocd.v2`, and both were deleted. `helm list` then printed only its header. `argocd` and `hello` stayed `Synced` and `Healthy`, and all seven pods stayed `Running` with no restarts.

### What stays outside Argo CD

Cilium itself and the folder `infra/cilium-config` (the address pool and the layer 2 policy) stay outside Argo CD, and you apply them by hand. A wrong sync of the address pool could drop the addresses of the Gateways. 

The Argo CD page and every app would then lose their LAN addresses, and Argo CD would not be reachable to fix it. 

The Gateway API definitions you installed from the Cilium documentation, and the Secrets you made with `kubectl`, are not in Git either.

#### The procedure for the other infrastructure folders

Each remaining folder is adopted the way `hello` and Argo CD were, one at a time, with a hand-written Application and manual sync:

1. Write the Application file in `infra/argocd/applications/`.
2. Render the folder and ask the cluster what an apply would change (a dry run).
3. Commit and push.
4. Create the Application and read what Argo CD says differs. If the dry run was clean, reading the diff in the web page is optional.
5. Sync, and check that nothing broke.

Start with cert-manager, because its folder is the one you have already seen. 

The other folders follow the same five steps: the two storage folders, `infra/cert-manager-config`, `infra/gateway` and `infra/cloudflared`.

### Step 14: Write the Application for cert-manager

Run in **[DEV]**:

```bash
cat > infra/argocd/applications/cert-manager.yaml <<'EOF'
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: cert-manager
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/<GITHUB_USER>/k3s-gitops.git
    targetRevision: main
    path: infra/cert-manager
  destination:
    server: https://kubernetes.default.svc
    namespace: cert-manager
  syncPolicy:
    syncOptions:
      - ServerSideApply=true
EOF
```

The file has one placeholder, `<GITHUB_USER>`. Set the variable to your GitHub username (the example is from _Your values_), replace the placeholder, then check that none is left. Run in **[DEV]**:

```bash
GITHUB_USER=your-github-user

sed -i "s|<GITHUB_USER>|$GITHUB_USER|" infra/argocd/applications/cert-manager.yaml

grep -n "<" infra/argocd/applications/cert-manager.yaml
```

It must print nothing.

- This is the `argocd` Application with a new name, path and namespace. The namespace is the one in `infra/cert-manager/kustomization.yaml`.
- `ServerSideApply=true` is there because cert-manager's custom resource definitions are large, and the ordinary apply stores a copy of the whole object in a note that has a size limit. _Probable, not confirmed for this version._
- There is still no `automated` setting, so you press sync by hand.

### Step 15: Render the folder and ask the cluster what would change

This is a dry run. Nothing is applied. 

Run in **[DEV]**:

```bash
kustomize build --enable-helm infra/cert-manager > /tmp/cert-manager-render.yaml && echo "build ok"
```

If it prints `build ok`, 

run in **[DEV]**:

```bash
kubectl diff -f /tmp/cert-manager-render.yaml --server-side --force-conflicts > /tmp/cert-manager-diff.txt; echo "exit: $?"

grep '^diff ' /tmp/cert-manager-diff.txt

grep -c 'helm.sh/hook:' /tmp/cert-manager-render.yaml
```

Expected: an exit code of `0` or `1`, and a short list of `diff` lines, or none. 

Objects the chart marks as hooks, such as a start-up check job, may show as new, because they do not exist now. The last command counts the hook annotations. 

To read one object's change, run `sed -n '/Deployment.cert-manager.cert-manager-webhook/,/^diff /p' /tmp/cert-manager-diff.txt`, and change the name in the pattern to the object you want.

If the list holds a Deployment, a CRD or a webhook, paste it before you go on.

Real output: the placeholder check printed nothing, the build printed `build ok`, and the dry run printed `exit: 0` with no `diff` lines. The hook count was `4`. So the rendered folder matches what is running exactly, hook objects included, which fits cert-manager having been applied from the same render by hand.

### Step 16: Commit and push

Run in **[DEV]**:

```bash
git add infra/argocd/applications/cert-manager.yaml

git commit -m "Add the cert-manager Application"

git push origin main

git status --short
```

The last command must print nothing.

### Step 17: Create the Application and read what it says

Run in **[DEV]**:

```bash
kubectl apply -f infra/argocd/applications/cert-manager.yaml

kubectl get applications -n argocd

kubectl get application cert-manager -n argocd -o jsonpath='{range .status.resources[*]}{.kind}{" "}{.name}{" "}{.status}{"\n"}{end}'
```

Expected: `cert-manager` as `OutOfSync` and `Healthy`, and a list of objects that are mostly `OutOfSync` because of the tracking line.

If the dry run in step 15 was clean, as it was here, reading **DIFF** in the web page is optional. Otherwise open the `cert-manager` tile and read **DIFF** for anything beyond that line, as you did for Argo CD. **Stop if it shows a changed image, a changed setting, or a webhook or definition change you cannot explain.**

Real output: the Application was created and read `OutOfSync` and `Healthy`. The list had 51 lines. 41 objects read `OutOfSync`. The six cert-manager definitions read `Synced`. Four lines had no status: the start-up check ServiceAccount, Job, Role and RoleBinding, which are the four hook objects counted in step 15.

### Step 18: Sync, and check that nothing broke

In the web page, choose **SYNC**, leave **PRUNE** unticked, and choose **SYNCHRONIZE**. 

Then check. 

Run in **[DEV]**:

```bash
kubectl get applications -n argocd

kubectl get pods -n cert-manager

kubectl get clusterissuer

kubectl get certificate -A
```

Expected: `cert-manager` as `Synced` and `Healthy`, every pod in `cert-manager` `Running`, the two ClusterIssuers still `Ready`, and the wildcard certificate in the `gateway` namespace still `Ready`. A sync of the controller must not disturb the certificate that the Gateways use.

Output: 

```
NAME           SYNC STATUS   HEALTH STATUS
argocd         Synced        Healthy
cert-manager   Synced        Healthy
hello          Synced        Healthy

NAME                                      READY   STATUS    RESTARTS   AGE
cert-manager-7d94d4488f-5clkk             1/1     Running   0          47h
cert-manager-cainjector-c8785f548-8j254   1/1     Running   0          47h
cert-manager-webhook-68877cb8f5-8djhc     1/1     Running   0          47h

NAME                  READY   AGE
letsencrypt-prod      True    47h
letsencrypt-staging   True    47h

NAMESPACE   NAME           READY   SECRET         AGE
gateway     wildcard-tls   True    wildcard-tls   43h
```

The three pods did not restart, and both ClusterIssuers and the wildcard certificate stayed `Ready`.

### Step 19: Check how the custom resources were applied

Argo CD compares a custom resource correctly only if the live object carries the `last-applied-configuration` note that the ordinary `kubectl apply` leaves.

Check one object from each folder that holds custom resources.

Run in **[DEV]**:

```bash
kubectl get clusterissuer letsencrypt-staging -o jsonpath='{.metadata.annotations.kubectl\.kubernetes\.io/last-applied-configuration}' | head -c 80; echo

kubectl get gateway gateway-internal -n gateway -o jsonpath='{.metadata.annotations.kubectl\.kubernetes\.io/last-applied-configuration}' | head -c 80; echo
```

Each should print the start of some JSON. A blank line means the object was applied another way, and its defaults must be written into the file, as in step 12. Real output, 19 Nov 2026:

```
{"apiVersion":"cert-manager.io/v1","kind":"ClusterIssuer","metadata":{"annotatio
{"apiVersion":"gateway.networking.k8s.io/v1","kind":"Gateway","metadata":{"annot
```

So these Applications use the ordinary apply, with no `ServerSideApply` line.

### Step 20: Write the five Application files

Each infrastructure folder gets its own Application. An Application is a small file that tells Argo CD two things: where in Git to look, and where in the cluster to apply what it finds there.

The five files below are the same in every line except three: the Application's `name`, the folder in Git (`path`) and the `namespace`. Each one is written out in full, so you can copy it.

In every file, put your own GitHub username in place of `<GITHUB_USER>`.

Three lines are the same in all five and are worth knowing:

- `repoURL` and `targetRevision` point at your public repository and the `main` branch, so Argo CD needs no password.
- `destination.server` is the cluster Argo CD itself runs in.
- There is no `syncPolicy`, so Argo CD only compares until you press sync. There is no `ServerSideApply` option either, because step 19 shows these objects carry the ordinary apply's note.

**1. `cert-manager-config.yaml`** holds the two ClusterIssuers, staging and production, which tell cert-manager how to ask Let's Encrypt for certificates. They are cluster-wide, so the namespace here changes nothing and only names the cert-manager namespace for tidiness. Run in **[DEV]**:

```bash
cat > infra/argocd/applications/cert-manager-config.yaml <<'EOF'
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: cert-manager-config
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/<GITHUB_USER>/k3s-gitops.git
    targetRevision: main
    path: infra/cert-manager-config
  destination:
    server: https://kubernetes.default.svc
    namespace: cert-manager
EOF
```

**2. `gateway.yaml`** holds the two Gateways, internal and external, and the wildcard Certificate that gives them HTTPS.

Run in **[DEV]**:

```bash
cat > infra/argocd/applications/gateway.yaml <<'EOF'
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: gateway
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/<GITHUB_USER>/k3s-gitops.git
    targetRevision: main
    path: infra/gateway
  destination:
    server: https://kubernetes.default.svc
    namespace: gateway
EOF
```

**3. `cloudflared.yaml`** holds the Cloudflare Tunnel: its namespace, its configuration and the Deployment that runs it. Your tunnel credentials Secret is not in Git, so it is not part of this Application.

Run in **[DEV]**:

```bash
cat > infra/argocd/applications/cloudflared.yaml <<'EOF'
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: cloudflared
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/<GITHUB_USER>/k3s-gitops.git
    targetRevision: main
    path: infra/cloudflared
  destination:
    server: https://kubernetes.default.svc
    namespace: cloudflared
EOF
```

**4. `openebs.yaml`** holds OpenEBS, the local storage that gives you the hostpath storage class. The namespace is the one in that folder's `kustomization.yaml`.

Run in **[DEV]**:

```bash
cat > infra/argocd/applications/openebs.yaml <<'EOF'
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: openebs
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/<GITHUB_USER>/k3s-gitops.git
    targetRevision: main
    path: infra/storage/openebs
  destination:
    server: https://kubernetes.default.svc
    namespace: openebs
EOF
```

**5. `csi-driver-nfs.yaml`** holds the NFS driver and the `nfs-csi` storage class that stores data on your NAS. That chart installs into `kube-system`, as its `kustomization.yaml` says.

Run in **[DEV]**:

```bash
cat > infra/argocd/applications/csi-driver-nfs.yaml <<'EOF'
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: csi-driver-nfs
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/<GITHUB_USER>/k3s-gitops.git
    targetRevision: main
    path: infra/storage/csi-driver-nfs
  destination:
    server: https://kubernetes.default.svc
    namespace: kube-system
EOF
```

The five files have one placeholder each, `<GITHUB_USER>`. Set the variable to your GitHub username (the example is from _Your values_), replace the placeholder in every file in the folder, then check that none is left. Run in **[DEV]**:

```bash
GITHUB_USER=your-github-user

sed -i "s|<GITHUB_USER>|$GITHUB_USER|" infra/argocd/applications/*.yaml

grep -n "<" infra/argocd/applications/*.yaml
```

The `grep` line must print nothing. Then check that each file has its own three values and is not a copy of another. Run in **[DEV]**:

```bash
grep -nE '^  name:|^    path:|^    namespace:' infra/argocd/applications/{cert-manager-config,gateway,cloudflared,openebs,csi-driver-nfs}.yaml
```

Each file must print three lines, matching its row below. No two files may show the same `name`:

|File|`name`|`path`|`namespace`|
|---|---|---|---|
|`cert-manager-config.yaml`|`cert-manager-config`|`infra/cert-manager-config`|`cert-manager`|
|`gateway.yaml`|`gateway`|`infra/gateway`|`gateway`|
|`cloudflared.yaml`|`cloudflared`|`infra/cloudflared`|`cloudflared`|
|`openebs.yaml`|`openebs`|`infra/storage/openebs`|`openebs`|
|`csi-driver-nfs.yaml`|`csi-driver-nfs`|`infra/storage/csi-driver-nfs`|`kube-system`|


**Where these files come from.**

|File|Where it comes from|Reference|
|---|---|---|
|The five Application files|The `cert-manager` Application from step 14, without the Server-Side Apply option. The `path` of each is the folder you built by hand in an earlier chapter. The namespaces come from each folder's own `kustomization.yaml`|Real output of `cat infra/storage/openebs/kustomization.yaml infra/storage/csi-driver-nfs/kustomization.yaml`, 19 Nov 2026: namespaces `openebs` and `kube-system`. Argo CD, Declarative Setup: `https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/` (opened 26 Nov 2026: an Application has a `source` and a `destination`, and must be installed in the Argo CD namespace)|

### Step 21: Render each folder and ask the cluster what would change

Before Argo CD touches anything, ask the cluster what would change if each folder were applied. 

This is a dry run, and it applies nothing. 

For each of the five folders, the command below does three things:

- `kustomize build` turns the folder into one file of finished objects, in `/tmp`.
- `kubectl diff` asks the cluster what applying that file would change. It uses the plain form, which matches the ordinary apply.
- `grep '^diff '` lists the objects that would change. No lines means nothing would.

Run in **[DEV]**:

```bash
for d in cert-manager-config gateway cloudflared storage/openebs storage/csi-driver-nfs; do
  n=$(basename $d)
  kustomize build --enable-helm infra/$d > /tmp/$n-render.yaml && echo "$n: build ok"
  kubectl diff -f /tmp/$n-render.yaml > /tmp/$n-diff.txt; echo "$n: exit $?"
  grep '^diff ' /tmp/$n-diff.txt
done
```

Expected for every folder: `build ok`, `exit 0` and no `diff` lines. The exit code is `0` when nothing would change, `1` when something would, and higher for an error.

A folder with differences needs them read before its sync.

Output: all five folders printed `build ok` and `exit 0`, with no `diff` lines.

The two storage charts must not both create the same snapshot definitions, or two Applications would fight over one object. Check the two renders, and count the hooks. 

Run in **[DEV]**:

```bash
grep -h -E '^  name: .*snapshot.storage.k8s.io' /tmp/openebs-render.yaml /tmp/csi-driver-nfs-render.yaml | sort | uniq -c

grep -c 'helm.sh/hook:' /tmp/openebs-render.yaml /tmp/csi-driver-nfs-render.yaml
```

The first command lists the snapshot definitions found in either render, with a count. No name may show a count of `2`.

The second counts the Helm hook objects in each render. If a name shows `2`, stop and report it.

Real output: each of the three names, `volumesnapshotclasses`, `volumesnapshotcontents` and `volumesnapshots`, showed a count of `1`, so only one of the two charts creates them. Both hook counts were `0`.

### Step 22: Commit and push

Run in **[DEV]**:

```bash
git status --short

git add infra/argocd/applications

git commit -m "Add the Applications for the other infrastructure folders"

git push origin main

git status --short
```

The first `git status` should list the five new files, and the last must print nothing.


### Step 23: Create the Applications and sync them one at a time

Create all five Applications. The loop applies each of the five files you wrote in step 20. 

This only tells Argo CD what to watch, and nothing changes in the cluster yet.

Run in **[DEV]**:

```bash
for f in cert-manager-config gateway cloudflared openebs csi-driver-nfs; do kubectl apply -f infra/argocd/applications/$f.yaml; done
kubectl get applications -n argocd
```

Expected: five different names, each `created` the first time:

```
application.argoproj.io/cert-manager-config created
application.argoproj.io/gateway created
application.argoproj.io/cloudflared created
application.argoproj.io/openebs created
application.argoproj.io/csi-driver-nfs created
```

If a name repeats, or shows `unchanged`, stop and go to the first row of _If it fails_. Then every new Application reads `OutOfSync` and `Healthy`.

**What `OutOfSync` means here.** Argo CD has found each folder in Git and the matching objects in the cluster, but it has not yet marked them as its own. 

The dry runs in step 21 showed that nothing else differs.

A sync therefore changes only one thing: it adds a tracking line to each existing object, so that Argo CD knows it manages it. It does not restart anything, change an image, or touch a Secret. 

Do not tick **PRUNE**, which deletes objects that are not in Git, and do not tick **FORCE**, which replaces objects. Because every dry run was clean, a sync changes only the tracking line. 

In the web page, sync them one at a time in this order, leaving **PRUNE** unticked:
- `cert-manager-config`
- `gateway`
- `cloudflared`
- `openebs`
- `csi-driver-nfs`

After each one, check that it reads `Synced` and `Healthy` before you start the next.

**Why this order.** In this step every object already exists, so a sync only adds the tracking line, and any order would work.

The order follows the dependencies: cert-manager first, then the issuers that need it, then the Gateways and certificate that use those issuers, then the tunnel that connects to the Gateway, then storage.

It is also the order a rebuild needs. 

On an empty cluster, syncing out of order fails with an error such as `no matches for kind "ClusterIssuer"`, because the definitions do not exist yet. 

Argo CD checks this before it applies anything, so nothing is left half-done. 

Sync the missing piece first, then press sync again. 

Run in **[DEV]**:

```bash
kubectl get applications -n argocd
```

When all are done, check what the folders manage. 

Run in **[DEV]**:

```bash
kubectl get clusterissuer

kubectl get certificate -A

kubectl get gateway -n gateway

kubectl get pods -n cloudflared

kubectl get pods -n openebs

kubectl get storageclass

cloudflared tunnel list
```

Expected: both ClusterIssuers `Ready`, the wildcard certificate `Ready`, both Gateways `PROGRAMMED True`, the tunnel pod `Running` with its four connections, the OpenEBS pods `Running`, and your OpenEBS and NFS storage classes still listed. 

Then check that the apps still answer. Set `DOMAIN` and `IP` to your values first (the examples are from _Your values_). 

Run in **[DEV]**:

```bash
DOMAIN=example.com

IP=192.168.30.220

curl -sk -o /dev/null -w "hello=%{http_code}\n" --resolve hello.$DOMAIN:443:$IP https://hello.$DOMAIN

curl -sk -o /dev/null -w "argocd=%{http_code}\n" --resolve argocd.$DOMAIN:443:$IP https://argocd.$DOMAIN
```

Expected: `hello=200` and `argocd=200`. 

Open `https://demo.<DOMAIN>` on a phone on mobile data to check the public path.


### The ApplicationSet for the apps

Until now you wrote one Application by hand for each folder. The apps are different: you will add more of them over time, and each one needs the same Application. An **ApplicationSet** writes those Applications for you. It looks in the `apps` folder in Git, and creates one Application for every folder it finds there. When you add a folder and push, an Application appears by itself, and Argo CD applies it. This is the "GitOps takes over" part: Git decides what runs.

Apps also get a different sync setting from the infrastructure. The infrastructure folders sync only when you press sync, because a mistake there can cut off the network or the certificates. Apps sync by themselves, and they undo changes made by hand (`selfHeal`). They never delete anything (`prune: false`), because a wrong folder in Git must not be able to remove a working app.

### Step 24: Write the ApplicationSet

Run in **[DEV]**:

```bash
mkdir -p infra/argocd/applicationsets
cat > infra/argocd/applicationsets/apps.yaml <<'EOF'
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: apps
  namespace: argocd
spec:
  goTemplate: true
  goTemplateOptions: ["missingkey=error"]
  syncPolicy:
    preserveResourcesOnDeletion: true
  generators:
    - git:
        repoURL: https://github.com/<GITHUB_USER>/k3s-gitops.git
        revision: main
        directories:
          - path: apps/*
  template:
    metadata:
      name: '{{.path.basename}}'
    spec:
      project: default
      source:
        repoURL: https://github.com/<GITHUB_USER>/k3s-gitops.git
        targetRevision: main
        path: '{{.path.path}}'
      destination:
        server: https://kubernetes.default.svc
        namespace: '{{.path.basename}}'
      syncPolicy:
        automated:
          prune: false
          selfHeal: true
EOF
```

The file has the placeholder `<GITHUB_USER>` in two places. 

Set the variable to your GitHub username (the example is from _Your values_), replace both, then check that none is left.

Run in **[DEV]**:

```bash
GITHUB_USER=your-github-user

sed -i "s|<GITHUB_USER>|$GITHUB_USER|g" infra/argocd/applicationsets/apps.yaml

grep -n "<" infra/argocd/applicationsets/apps.yaml
```

It must print nothing. Here is what each part does:

- `generators` with `git` and `directories` tells Argo CD to look at your repository on the `main` branch, and to make one Application for each folder matching `apps/*`. Today that is `apps/hello`.
- `template` is the Application it makes for each folder. `{{.path.basename}}` is the folder's name, such as `hello`, and `{{.path.path}}` is its full path, such as `apps/hello`. So the `hello` folder becomes an Application called `hello` that applies `apps/hello` into the namespace `hello`.
- `automated` with `selfHeal: true` makes the app sync itself and undo changes made by hand. `prune: false` means it never deletes anything.
- `preserveResourcesOnDeletion: true` means that deleting the ApplicationSet, or an app folder in Git, leaves the running objects in place.
- `goTemplate` and `missingkey=error` make a mistake in a name stop with an error, instead of producing an empty value.

**Where this file comes from.**

|File|Where it comes from|Reference|
|---|---|---|
|`apps.yaml`|The standard ApplicationSet with a Git directory generator. The template is the `hello` Application from step 1, with the name, path and namespace taken from the folder name. The sync settings follow the guide's decision: automatic sync and self-heal for apps, and no pruning|Argo CD, ApplicationSet, Git generator: `https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators-Git/` (opened 26 Nov 2026: the directory generator makes one Application for each matching directory, `{{.path.basename}}` is the last part of the path and `{{.path.path}}` the whole path, directories that start with a dot are skipped, and a directory added later is picked up by the controller. The page's own example puts `CreateNamespace=true` in the sync options, while this guide creates the namespace from each folder's `ns.yaml`)|

### Step 25: Check the file against the cluster, without creating it

This asks the cluster whether it accepts the file. A dry run creates nothing.

Run in **[DEV]**:

```bash
kubectl apply --dry-run=server -f infra/argocd/applicationsets/apps.yaml
```

Expected: `applicationset.argoproj.io/apps created (server dry run)`. An error here means a mistake in the file.

### Step 26: Commit and push

The ApplicationSet will make the `hello` Application from now on, so the hand-written file for it is no longer needed. Remove it from Git, and add the new folder. The running `hello` Application is not touched by this.

Run in **[DEV]**:

```bash
git rm infra/argocd/applications/hello.yaml

git add infra/argocd/applicationsets

git commit -m "Add the ApplicationSet for the apps and remove the hand-written hello Application"

git push origin main

git status --short
```

The last command must print nothing.


### Step 27: Hand `hello` over to the ApplicationSet

Two Applications cannot have the same name, so the hand-written `hello` must go before the ApplicationSet makes its own.

Check two things first. The ApplicationSet makes an Application for every folder in `apps`, so you must know which folders it will find. And deleting an Application does not delete the objects it manages, as long as it carries no cleanup finalizer.

Run in **[DEV]**:

```bash
ls apps

kubectl get application hello -n argocd -o jsonpath='{.metadata.finalizers}{"\n"}'
```

`ls` must list only `hello`, and the second command must print an empty line. If either differs, stop. Then delete the hand-written Application, check that the objects are still there, and create the ApplicationSet.

Run in **[DEV]**:

```bash
kubectl delete application hello -n argocd

kubectl get deploy,svc,httproute -n hello

kubectl apply -f infra/argocd/applicationsets/apps.yaml

sleep 15

kubectl get applicationsets -n argocd

kubectl get applications -n argocd
```

Expected: the Deployment, the Service and the two routes are still listed, the ApplicationSet `apps` exists, and an Application `hello` is back, `Synced` and `Healthy`. It is the same `hello`, but now made by the ApplicationSet.

### Step 28: Check the handover

Run in **[DEV]**:

```bash
kubectl get application hello -n argocd -o jsonpath='{.metadata.ownerReferences[0].kind}{"\n"}'

kubectl get service hello -n hello -o jsonpath='{.metadata.annotations.argocd\.argoproj\.io/tracking-id}{"\n"}'

DOMAIN=example.com

IP=192.168.30.220

curl -sk -o /dev/null -w "hello=%{http_code}\n" --resolve hello.$DOMAIN:443:$IP https://hello.$DOMAIN
```

Set `DOMAIN` and `IP` to your values first (the examples are from _Your values_). Expected: `ApplicationSet`, the same tracking value as before (`hello:/Service:hello/hello`), and `hello=200`.


### Step 29: Prove that apps sync and heal by themselves

In step 5 you changed the Deployment by hand and then pressed sync. Do the same now, and do not press anything. 
Run in **[DEV]**:

```bash
kubectl scale deploy/hello -n hello --replicas=2

sleep 30

kubectl get deploy hello -n hello

kubectl get applications -n argocd
```

Expected: the Deployment is back at `1/1`, and every Application is `Synced`. Argo CD saw the change and undid it, because `selfHeal` is on.

From now on, a change to an app only lasts if you make it in Git.


### Step 30: Commit and push

Run in **[DEV]**:

```bash
git status --short

git add "docs/11 Argo CD GitOps takes over.md"

git commit -m "Add the Argo CD document"

git push origin main

git status --short
```




## 4. Checkpoint

- [ ] **[DEV]** `kubectl get applications -n argocd` shows `hello` as `Synced` and `Healthy`
- [ ] **[DEV]** The `hello` Service carries a tracking value that starts with `hello:`
- [ ] **[DEV]** The `curl` test against `hello.<DOMAIN>` prints `http=200`
- [ ] After step 5, a change made by hand shows as `OutOfSync`, and a sync puts it back
- [ ] **[DEV]** `git status --short` prints nothing after step 6
- [ ] **[DEV]** `kustomize build --enable-helm infra/argocd` exits with `0` and renders three custom resource definitions
- [ ] The `argocd` Application's diff showed only tracking lines before you synced
- [ ] **[DEV]** `kubectl get applications -n argocd` shows `argocd` and `hello` as `Synced` and `Healthy`
- [ ] **[DEV]** Every Argo CD pod is `Running`, `argocd-cm` has a tracking value, and your two settings are still on
- [ ] **[DEV]** `helm list -n argocd` prints nothing, and Argo CD is still running
- [ ] **[DEV]** `git status --short` prints nothing after step 10
- [ ] **[DEV]** `kubectl get applications -n argocd` shows `cert-manager` as `Synced` and `Healthy`, and the ClusterIssuers and the wildcard certificate are still `Ready`
- [ ] **[DEV]** Every dry run in step 21 printed `exit 0` with no `diff` lines, and no snapshot definition is rendered by both storage folders
- [ ] **[DEV]** `kubectl get applications -n argocd` shows `argocd`, `hello`, `cert-manager`, `cert-manager-config`, `gateway`, `cloudflared`, `openebs` and `csi-driver-nfs` as `Synced` and `Healthy`
- [ ] The `hello` and `argocd` tests print `200`, and `demo.<DOMAIN>` loads on mobile data
- [ ] **[DEV]** `kubectl get applicationsets -n argocd` shows `apps`, and `hello` is an Application owned by it, `Synced` and `Healthy`
- [ ] **[DEV]** A Deployment scaled by hand returns to its count in Git without a sync
- [ ] **[DEV]** `git status --short` prints nothing after step 22

## 5. If it fails

|Symptom|Cause|Fix|
|---|---|---|
|The dry run in step 25 says it cannot find the kind `ApplicationSet`|The ApplicationSet definition is missing from the cluster|`kubectl get crd applicationsets.argoproj.io`. It was in the list of three in step 4 of _Argo CD: install and first login_|
|After step 27, no `hello` Application comes back|The ApplicationSet could not read the repository, or its folder pattern matches nothing|`kubectl describe applicationset apps -n argocd` and read the conditions. Check `repoURL`, `revision` and that `apps/hello` is pushed to `main`|
|The `hello` objects are gone after deleting the Application|The Application had a cleanup finalizer, and the check before the delete was skipped|Apply the objects again with `kubectl apply -k apps/hello`. The ApplicationSet then adopts them|
|The Deployment in step 29 stays at two replicas|`automated` is missing from the template, or the Application is not the one made by the ApplicationSet|Wait a minute and check again. Run `kubectl get application hello -n argocd -o jsonpath='{.spec.syncPolicy}'` and look for `automated`|
|A public name such as `demo.<DOMAIN>` gives `ERR_NAME_NOT_RESOLVED` on every device, including a phone on mobile data|There is no DNS record for it in Cloudflare. Real case, 19 Nov 2026, after old records were cleaned up. The tunnel and the Gateway are not the cause|Open the DNS page for your domain in Cloudflare and look for the name. To create it again, run `cloudflared tunnel route dns` with your tunnel's name and the full public name, as in step 7 of the tunnel chapter|
|`kubectl apply` prints the same Application name for several files, and `kubectl get applications` shows fewer Applications than files|The files were copied from the first one without changing `name`, `path` and `namespace`, so they all describe the same Application. Real error, 19 Nov 2026|Run the name, path and namespace check in step 20, correct each file to its own row in the table, apply the files again, then commit|
|`kubectl apply` for the Application says the resource type is not known|The Argo CD CRDs are missing|`kubectl get crd \| grep argoproj.io` should list three|
|The Application shows `Unknown` or a `ComparisonError`|Argo CD cannot read the repository or the path|`kubectl describe application hello -n argocd` and read the message. Check `repoURL`, `targetRevision` and `path`, and that the repository is public and pushed|
|The Application shows `OutOfSync` after step 4|A field differs between Git and the cluster|Open **APP DIFF** in the web page and read the lines that differ|
|The tracking value in step 4 is empty|Argo CD tracks by label in this setup, not by annotation|Run `kubectl get service hello -n hello --show-labels` and look for `app.kubernetes.io/instance=hello`|
|The `hello` objects vanished after deleting the Application|A cleanup finalizer was added to it|Apply the objects again with `kubectl apply -k apps/hello`|
|`Error: unable to find one of 'kustomization.yaml', 'kustomization.yml' or 'Kustomization' in directory`|Step 7 has not been done, or the file is misspelled or in the wrong folder. Real error, 18 Nov 2026|`ls infra/argocd` should list `kustomization.yaml` and `ns.yaml`. Create them as in step 7|
|`kustomize: command not found`|The standalone Kustomize is not in the dev container. The `post-create` script installs it, but a container built earlier does not have it|Run the `kustomize` block of `post-create` by hand, or rebuild the dev container. Do not use `kubectl kustomize`|
|The `kustomize build` in step 8 fails on the chart download|No access to the chart repository, or the chart name or version is wrong|Compare the `helmCharts` block with step 1 of _Argo CD: install and first login_, and check you can reach `https://argoproj.github.io/argo-helm`|
|`git status` lists `infra/argocd/charts/`|The ignore rule for downloaded charts is missing|Check that `.gitignore` has `infra/**/charts/`, as in step 8 of _Argo CD: install and first login_|
|The `argocd` Application shows `ComparisonError`|Argo CD cannot render the folder, for example a chart download failure or a misspelled name|`kubectl describe application argocd -n argocd` and read the message. Run the same build in step 8|
|One object stays `OutOfSync` after the sync, and it is a custom resource such as an `HTTPRoute`|The live object has default values that your file does not write, and the Application uses Server-Side Apply. Real case, 18 Nov 2026: the `argocd` route|Write the defaults into the file, as shown at the end of step 12|
|The sync fails with a message about conflicts, or about a field owned by another manager|Helm applied these objects, and the new apply clashes with its fields|Stop, and paste the message. Do not tick **Force**, because it replaces objects, including the definitions|
|The `argocd-redis-secret-init` job fails during the sync|The chart runs this job before each sync, and it could not finish|`kubectl -n argocd logs job/argocd-redis-secret-init` and paste the end of it|
|The web page stops answering after the sync|A pod restarted, or the route or a setting was changed|`kubectl get pods -n argocd`. Use a port-forward to port 80, as in step 11 of _Argo CD: install and first login_, to reach the page and read the Application's events|
|You need to undo the adoption|The sync changed something you did not expect, and the Helm record is not yet deleted|Before step 13 you can run `helm rollback argocd -n argocd`. After step 13, install again with `helm install` as in step 3 of _Argo CD: install and first login_, using your values file|