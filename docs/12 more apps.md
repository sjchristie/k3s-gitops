# More apps

## 1. Goal

Install a dashboard, Homepage, with no command that applies anything to the cluster. You add one folder to `apps/`, push it, and the ApplicationSet from the Argo CD chapters turns the folder into an Application by itself. 

At the end `https://homepage.<DOMAIN>` opens from a computer on your home network and lists your apps.

The plan once listed an `nginx` app. The `hello` app already is nginx, so that app is dropped. The second app is SearXNG, a private search page, which also needs one Secret.

## 2. Why this chapter matters

This is the payoff of GitOps. The ApplicationSet watches `apps/*`. A new folder becomes an Application with automatic sync and self-heal, and pruning off. You do not run `kubectl apply`. The commit is the install.

Homepage is private: its route attaches only to `gateway-internal`, so it is reachable from your LAN and never from the internet.

## 3. Steps

### Before you start: set your values

Set the two variables once (the examples are from _Your values_). If you open a new terminal, run this block again.

Run in **[DEV]**:

```bash
DOMAIN=example.com

INTERNAL_GATEWAY_IP=192.168.30.220
```

### Part 1: Homepage

### Step 1: Create the files

Each block below creates one file. Copy the **whole** block, from the `cat` line down to the line that says `EOF`, and paste it into the terminal. Everything between those two lines is written into the file exactly as shown. There is no editor to open.

**Why `cat`?** It is only a way to put text into a file from the terminal. It has no meaning for Kubernetes. If you prefer an editor, create the same file in any editor and paste the same text. The text is what matters, and the next section explains it.

The folder name is the app's name. The ApplicationSet uses it as the Application name and as the namespace, so `apps/homepage` becomes the Application `homepage` in the namespace `homepage`.

Run in **[DEV]**:

```bash
mkdir -p apps/homepage
```

```bash
cat > apps/homepage/ns.yaml <<'EOF'
apiVersion: v1
kind: Namespace
metadata:
  name: homepage
EOF
```

Homepage reads three settings files: `settings.yaml`, `services.yaml` and `bookmarks.yaml`. These are small starter versions. You can change them later by editing the files and pushing. What every line means is explained after step 1.

Run in **[DEV]**:

```bash
cat > apps/homepage/settings.yaml <<'EOF'
title: Pi cluster
theme: dark
color: slate
EOF
```

Run in **[DEV]**:

```bash
cat > apps/homepage/services.yaml <<'EOF'
- Cluster:
    - Argo CD:
        href: https://argocd.<DOMAIN>
        description: GitOps
    - Hello:
        href: https://hello.<DOMAIN>
        description: Test app
EOF
```

The file has the placeholder `<DOMAIN>` twice. Replace both, then check that none is left. Run in **[DEV]**:

```bash
sed -i "s|<DOMAIN>|$DOMAIN|g" apps/homepage/services.yaml

grep -n "<" apps/homepage/services.yaml
```

The `grep` line must print nothing.

Run in **[DEV]**:

```bash
cat > apps/homepage/bookmarks.yaml <<'EOF'
- Guides:
    - Argo CD documentation:
        - abbr: AC
          href: https://argo-cd.readthedocs.io/
    - Homepage documentation:
        - abbr: HP
          href: https://gethomepage.dev/
EOF
```

The Deployment runs one Homepage container. `HOMEPAGE_ALLOWED_HOSTS` is required (the Installation page says so). The three settings files are mounted from a ConfigMap that Kustomize builds. After the files are created, the section _How these files were built_ explains every part of them.

Run in **[DEV]**:

```bash
cat > apps/homepage/deployment.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: homepage
spec:
  replicas: 1
  selector:
    matchLabels:
      app: homepage
  template:
    metadata:
      labels:
        app: homepage
    spec:
      containers:
        - name: homepage
          image: ghcr.io/gethomepage/homepage:v1.5.0
          ports:
            - containerPort: 3000
          env:
            - name: HOMEPAGE_ALLOWED_HOSTS
              value: homepage.<DOMAIN>
          resources:
            requests:
              cpu: 25m
              memory: 96Mi
            limits:
              memory: 256Mi
          volumeMounts:
            - name: config
              mountPath: /app/config/settings.yaml
              subPath: settings.yaml
            - name: config
              mountPath: /app/config/services.yaml
              subPath: services.yaml
            - name: config
              mountPath: /app/config/bookmarks.yaml
              subPath: bookmarks.yaml
      volumes:
        - name: config
          configMap:
            name: homepage-config
EOF
```

The file has one placeholder, `<DOMAIN>`. Replace it, then check that none is left. Run in **[DEV]**:

```bash
sed -i "s|<DOMAIN>|$DOMAIN|g" apps/homepage/deployment.yaml

grep -n "<" apps/homepage/deployment.yaml
```

The `grep` line must print nothing.

Run in **[DEV]**:

```bash
cat > apps/homepage/service.yaml <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: homepage
spec:
  selector:
    app: homepage
  ports:
    - port: 80
      targetPort: 3000
EOF
```

The route attaches to the **internal** Gateway only. It is the `hello` route with a different name, host name and backend.

Run in **[DEV]**:

```bash
cat > apps/homepage/httproute.yaml <<'EOF'
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: homepage
spec:
  parentRefs:
    - name: gateway-internal
      namespace: gateway
      sectionName: https
  hostnames:
    - homepage.<DOMAIN>
  rules:
    - backendRefs:
        - name: homepage
          port: 80
EOF
```

The file has one placeholder, `<DOMAIN>`. Replace it, then check that none is left. 

Run in **[DEV]**:

```bash
sed -i "s|<DOMAIN>|$DOMAIN|g" apps/homepage/httproute.yaml

grep -n "<" apps/homepage/httproute.yaml
```

The `grep` line must print nothing.

Run in **[DEV]**:

```bash
cat > apps/homepage/kustomization.yaml <<'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: homepage

resources:
  - ns.yaml
  - deployment.yaml
  - service.yaml
  - httproute.yaml

configMapGenerator:
  - name: homepage-config
    files:
      - settings.yaml
      - services.yaml
      - bookmarks.yaml
EOF
```

Kustomize adds a short hash to the ConfigMap's name and updates the Deployment to match, so **a change to a settings file restarts the pod by itself**.

**How these files were built, file by file.** Nothing here is invented. Four pages of Homepage's own documentation were opened and read on 22 November 2026, and each file below says which one it follows:

- Settings: `https://gethomepage.dev/configs/settings/`
- Services: `https://gethomepage.dev/configs/services/`
- Bookmarks: `https://gethomepage.dev/configs/bookmarks/`
- Installation, with the variable `HOMEPAGE_ALLOWED_HOSTS`: `https://gethomepage.dev/installation/`
- Kubernetes installation (the official example manifests): `https://gethomepage.dev/installation/k8s/`

The values you see (the title, the colours, the names of the groups and links) are this guide's choices. The keys and the structure are the documentation's.

**`settings.yaml`** holds options for the whole dashboard. Three keys are used, all from the Settings page:

|Line|What it does|Documentation says|
|---|---|---|
|`title: Pi cluster`|The title of the page|Section _Title_: "You can customize the title of the page"|
|`theme: dark`|Fixes the theme and removes the light/dark switch|Section _Theme_: `theme: dark # or light`|
|`color: slate`|Fixes the colour palette and removes the palette switch|Section _Color Palette_: `slate` is in the list of supported colours|

The page lists many more options (background image, layout, language, and so on). None is needed here, so each keeps its default.

**`services.yaml`** holds the boxes of links on the dashboard. The Services page defines the structure:

- A **group** is a top-level list entry: `- Cluster:` (section _Groups_). Here there is one group, called `Cluster`.
- A **service** is a list entry inside a group: `- Argo CD:` (section _Services_). It is indented under its group.
- `href:` is the address the box opens. `description:` is the short text under the name (section _Descriptions_).

The names `argocd.<DOMAIN>` and `hello.<DOMAIN>` are the private names from _Planning and accounts_. That is why the file has a placeholder: the real name is your domain.

**`bookmarks.yaml`** holds the small link buttons. The Bookmarks page says it works like Services, with groups and lists, but with one difference that matters: each bookmark is itself a **list** (`- abbr: AC` with `href:` under it), which is why this file has one more dash than `services.yaml`. `abbr` is a two-letter label, and when there is no description the dashboard shows the host name of the link. This is the shape of the Bookmarks page's own example.

**`deployment.yaml`** is a Kubernetes Deployment. Homepage's _Kubernetes installation_ page gives an official example, and this file follows it where it matters and leaves out what this build does not need:

|Part of this file|Where it comes from|
|---|---|
|`image: ghcr.io/gethomepage/homepage:v1.5.0`|The image name is the official example's. The example uses `latest`. This build pins the tag `v1.5.0`, so the app changes only when you change it in Git. The tag is verified: the pod pulled it and ran on 21 Nov 2026|
|`containerPort: 3000`|The official example's Service and container port|
|`HOMEPAGE_ALLOWED_HOSTS`|The Installation page: since v1.0 this variable is **required** to open Homepage by any address other than `localhost`. The value is a comma-separated list with no spaces, and the page says to use the host exactly as it appears in the Homepage logs. This build lists one name, `homepage.<DOMAIN>`|
|`volumeMounts` with `subPath`, and the `volumes` entry that names a ConfigMap|The official example mounts each file into `/app/config` this way. This build mounts only the three files it uses. Verified: the dashboard showed the title, both groups and the bookmarks on 21 Nov 2026|
|`resources`|This guide's own guess, not from the documentation. Measure it, as in part 2|
|`replicas`, `selector`, `matchLabels`, `labels: app: homepage`|The shape of the `hello` Deployment from _Gateway and your first app_|

Left out on purpose, so you know it exists: the official example also creates a ServiceAccount, a ClusterRole and a ClusterRoleBinding (these let Homepage read cluster information for its Kubernetes widgets, which this build does not use), a liveness probe on `/api/healthcheck`, a `securityContext` that runs the container as user 1000, and a `logs` folder. None of these is needed for a page of links. They were not added and not tested.

One more fact from the Installation page: from v2.0 Homepage can ask for a password or an OIDC login, and the page recommends putting Homepage behind a reverse proxy or VPN for public use. This build uses v1.5.0 and its route attaches only to `gateway-internal`, so it is reachable from your home network only.

**`service.yaml`** gives the pod a stable address inside the cluster. The official example's Service uses port 3000. This build uses port 80 in and 3000 out, like the `hello` Service, so every app in the guide is reached on the same port.

**`ns.yaml`, `httproute.yaml`, `kustomization.yaml`** are the `hello` app's files with the names changed. The route attaches to `gateway-internal` through its `https` listener, as in _Gateway and your first app_. 

`kustomization.yaml` also builds a ConfigMap (a bundle of small files) from the three settings files, with Kustomize's `configMapGenerator`, as the tunnel's config was built in _Cloudflare Tunnel_. Pages opened on 26 Nov 2026 for these fields: Kubernetes Namespaces (a namespace gives a scope for names), the Kustomize `kustomization` reference (`resources`, `namespace`, `configMapGenerator`), and the Kubernetes page on Kustomize (a generated ConfigMap gets a hash of its contents in its name, so a change makes a new ConfigMap). 

The HTTPRoute fields are the `hello` route's, covered in _Gateway and your first app_.

### Step 2: Render the folder and check it

First check that no placeholder is left in any file of the folder. Then render the folder to a scratch file and look at the lines that matter. The render shows what Argo CD will apply, before anything reaches the cluster. The `grep` picks out the image, the allowed host and the route's host name.

Run in **[DEV]**:

```bash
grep -n "<" apps/homepage/*.yaml

kustomize build apps/homepage > /tmp/homepage.yaml

echo "exit code: $?"

grep -n -E "image:|HOMEPAGE_ALLOWED_HOSTS|homepage\.$DOMAIN|name: homepage-config" /tmp/homepage.yaml
```

Expected: the first `grep` prints nothing, then `exit code: 0`, the image, your host name twice (the Deployment's allowed host and the route), and the ConfigMap name with a hash after it. 

Output, with the real domain replaced by the example value:

```
exit code: 0
30:  name: homepage-config-dtc2c6t8b5
62:        - name: HOMEPAGE_ALLOWED_HOSTS
63:          value: homepage.example.com
64:        image: ghcr.io/gethomepage/homepage:v1.5.0
86:          name: homepage-config-dtc2c6t8b5
96:  - homepage.example.com
```

The hash after `homepage-config-` will differ for you.

### Step 3: Commit and push

This is the install. Add the folder and look at what Git is about to save.

Run in **[DEV]**:

```bash
git add apps/homepage

git status --short
```

You should see eight new files and nothing else.

```
A  apps/homepage/bookmarks.yaml
A  apps/homepage/deployment.yaml
A  apps/homepage/httproute.yaml
A  apps/homepage/kustomization.yaml
A  apps/homepage/ns.yaml
A  apps/homepage/service.yaml
A  apps/homepage/services.yaml
A  apps/homepage/settings.yaml
```

The files contain your domain name. If the repository is public, it is visible.

Run in **[DEV]**:

```bash
git commit -m "Add Homepage dashboard"

git push origin main

git status --short
```

The last command must print nothing. If `git push` stops at `Username for 'https://github.com':`, Git has no sign-in in this container. 

See the first row of _If it fails_.

### Step 4: Watch Argo CD install it

The ApplicationSet checks Git about every three minutes. Within that time a new Application called `homepage` appears and syncs by itself. To see it sooner, open the Argo CD page and press **Refresh** on the `apps` ApplicationSet's Applications, or just wait. 

Run in **[DEV]**:

```bash
kubectl get applications -n argocd

kubectl get pods -n homepage

kubectl get httproute -n homepage
```

Expected: `homepage` listed as `Synced` and `Healthy`, one pod `1/1 Running` (the first start can take a minute while the image downloads), and the route `homepage` with the host name you chose. Real output, 21 Nov 2026, with the real domain replaced by the example value:

```
NAME                  SYNC STATUS   HEALTH STATUS
argocd                Synced        Healthy
cert-manager          Synced        Healthy
cert-manager-config   Synced        Healthy
cloudflared           Synced        Healthy
csi-driver-nfs        Synced        Healthy
gateway               Synced        Healthy
hello                 Synced        Healthy
homepage              Synced        Healthy
openebs               Synced        Healthy
```

```
NAME                        READY   STATUS    RESTARTS   AGE
homepage-5b7ffb9886-vqqpr   1/1     Running   0          39s
```

```
NAME       HOSTNAMES                  AGE
homepage   ["homepage.example.com"]   46s
```

The ApplicationSet created the Application by itself, nine Applications in all. The pod name will differ for you.

### Step 5: Test it

Test the Gateway directly first. `--resolve` points `curl` straight at the Gateway, so no DNS record is needed. Run in **[DEV]**:

```bash
curl -sk -o /dev/null -w "http=%{http_code}\n" --resolve homepage.$DOMAIN:443:$INTERNAL_GATEWAY_IP https://homepage.$DOMAIN
```

Expected: `http=200`.

Then make the name work in a browser. Your computer must resolve `homepage.<DOMAIN>` to the internal Gateway address. 

In your local DNS server (or router, or hosts file) add a record that points `homepage.<DOMAIN>` at your `<INTERNAL_GATEWAY_IP>`.

_DNS and troubleshooting_ explains the options.

Open `https://homepage.<DOMAIN>`. Your browser will warn about the certificate (it shows **Not secure**), because it is still the Let's Encrypt **staging** certificate. Accept the warning for now.

Real result, the dashboard opened with the title bar and three small resource meters at the top (CPU, free memory, free disk), a **Cluster** group with `Argo CD` and `Hello`, and a **Guides** group with the two bookmarks.

### Part 2: SearXNG

SearXNG is a search page that asks many search engines for you and shows one list of results. It is private here: its route attaches only to `gateway-internal`. It needs one Secret (a signing key), and a secret never goes into Git, so this part has one command that touches the cluster, and it creates only that Secret.

**How this part was built.** Every setting below comes from SearXNG's own documentation, and the table in step 8 says which page. Two pages were opened and read for this part:

- Container installation: `https://docs.searxng.org/admin/installation-docker`
- The `server:` settings: `https://docs.searxng.org/admin/settings/settings_server.html`

What the pages state, and what this part uses:

- The image is published at `docker.io/searxng/searxng` and mirrored at `ghcr.io/searxng/searxng`. The page says Docker Hub limits pulls that are not logged in, and points to the GHCR mirror. This guide uses the GHCR mirror.
- The container listens on port `8080` (the page's examples map `8080` inside the container to a port outside).
- Environment variables that start with `SEARXNG_` set options of the `server:` and `general:` sections. The `server:` page lists these: `SEARXNG_BASE_URL` (the address where SearXNG is reached, used to build correct links), `SEARXNG_SECRET` (used for cryptography), `SEARXNG_LIMITER` (rate limiting, which needs a Valkey database) and `SEARXNG_IMAGE_PROXY` (SearXNG fetches result images for you, so your browser does not contact the image hosts; the page notes it uses memory).
- Because these variables exist, **this build needs no `settings.yml` file and no ConfigMap**. Fewer files means fewer places to be wrong.
- The page lists two folders to keep: `/etc/searxng` (configuration) and `/var/cache/searxng` (persistent data, with `faviconcache.db` as its example). This build keeps neither. Configuration comes from variables. Whether the pod runs fine without the cache folder is proven by the Checkpoint, not by the documentation.

Not taken from SearXNG's documentation, and therefore this guide's own choices: the readiness probe path `/` (the front page), the memory numbers, and the Kubernetes field names, which follow the `hello` and Homepage Deployments.

### Step 6: Choose the image tag

SearXNG publishes dated tags, not version numbers. The container page shows tags in the form `2025.8.1-3d96414` (year, month, day, a dash and a short code). 

Open `https://github.com/searxng/searxng/pkgs/container/searxng`, choose the newest tag in that form, and check that its list of platforms includes `linux/arm64`, which the Pi needs.

Do not use `latest`: a pinned tag means the app changes only when you change it in Git.

Set the tag. If you opened a new terminal, run the first block of this chapter again as well, because it sets `DOMAIN`.

Run in **[DEV]**:

```bash
SEARXNG_TAG=2026.10.17-abc1234
```

The value above is an example of the form only. Use the real tag you chose.

### Step 7: Create the namespace and the Secret

SearXNG needs a secret key. You make a random one and store it in a Secret with `kubectl`, as you did for the tunnel credentials. The namespace must exist before the Secret, so create it now. Argo CD adopts it later, when it applies `ns.yaml`.

The key command reads 32 random bytes from the system and prints them as 64 hexadecimal characters, the same form that `openssl rand -hex 32` gives. It does not need `openssl`.

Run in **[DEV]**:

```bash
kubectl create namespace searxng --dry-run=client -o yaml | kubectl apply -f -

kubectl create secret generic searxng-secret -n searxng --from-literal=secret-key="$(head -c 32 /dev/urandom | od -An -tx1 | tr -d ' \n')"

kubectl get secret searxng-secret -n searxng
```

Expected: the Secret listed with type `Opaque` and `1` item. The key is never printed. Do not write it down or paste it anywhere. This Secret is **not in Git**, so a rebuild means running this step again.

### Step 8: Create the files

Same method as Homepage: copy each whole block, from `cat` to `EOF`, and paste it. The two files with placeholders are filled in by `sed`, followed by a `grep` that must print nothing.

Run in **[DEV]**:

```bash
mkdir -p apps/searxng
cat > apps/searxng/ns.yaml <<'EOF'
apiVersion: v1
kind: Namespace
metadata:
  name: searxng
EOF
```

The Deployment has two placeholders, `<SEARXNG_TAG>` and `<DOMAIN>`. The `SEARXNG_SECRET` variable does not hold the key. It points at the Secret from step 7 (`secretKeyRef`), so the key is read from the cluster and never appears in a file.

Run in **[DEV]**:

```bash
cat > apps/searxng/deployment.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: searxng
spec:
  replicas: 1
  selector:
    matchLabels:
      app: searxng
  template:
    metadata:
      labels:
        app: searxng
    spec:
      containers:
        - name: searxng
          image: ghcr.io/searxng/searxng:<SEARXNG_TAG>
          ports:
            - containerPort: 8080
          env:
            - name: SEARXNG_BASE_URL
              value: https://searxng.<DOMAIN>/
            - name: SEARXNG_LIMITER
              value: "false"
            - name: SEARXNG_IMAGE_PROXY
              value: "true"
            - name: SEARXNG_SECRET
              valueFrom:
                secretKeyRef:
                  name: searxng-secret
                  key: secret-key
          readinessProbe:
            httpGet:
              path: /
              port: 8080
            initialDelaySeconds: 10
            periodSeconds: 10
          resources:
            requests:
              cpu: 50m
              memory: 128Mi
            limits:
              memory: 512Mi
EOF
```


```bash
sed -i "s|<DOMAIN>|$DOMAIN|g; s|<SEARXNG_TAG>|$SEARXNG_TAG|g" apps/searxng/deployment.yaml

grep -n "<" apps/searxng/deployment.yaml
```

Run in **[DEV]**:

```bash
cat > apps/searxng/service.yaml <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: searxng
spec:
  selector:
    app: searxng
  ports:
    - port: 80
      targetPort: 8080
EOF
```

Run in **[DEV]**:

```bash
cat > apps/searxng/httproute.yaml <<'EOF'
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: searxng
spec:
  parentRefs:
    - name: gateway-internal
      namespace: gateway
      sectionName: https
  hostnames:
    - searxng.<DOMAIN>
  rules:
    - backendRefs:
        - name: searxng
          port: 80
EOF
sed -i "s|<DOMAIN>|$DOMAIN|g" apps/searxng/httproute.yaml
grep -n "<" apps/searxng/httproute.yaml
```

Run in **[DEV]**:

```bash
cat > apps/searxng/kustomization.yaml <<'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: searxng

resources:
  - ns.yaml
  - deployment.yaml
  - service.yaml
  - httproute.yaml
EOF
```

**What each file is, and where its content comes from.**

|File|What it does|Where the content comes from|
|---|---|---|
|`ns.yaml`|Creates the namespace `searxng`|The `hello` app's `ns.yaml` with the name changed|
|`deployment.yaml`|Tells Kubernetes to run one SearXNG container|Image name, GHCR mirror, dated tag form and port `8080`: container installation page. The four `SEARXNG_` variables: `server:` settings page. The shape (replicas, labels, `env`, `secretKeyRef`, `readinessProbe`, `resources`) is the `hello` and Homepage Deployments. Kubernetes reference for these fields: `https://kubernetes.io/docs/concepts/workloads/controllers/deployment/` (opened 26 Nov 2026: it says `.spec.replicas` sets how many Pods run, `.spec.selector` is how the ReplicaSet finds the Pods it manages, the selector and the Pod template's labels must both be given and must match, and a rollout starts only when `.spec.template` changes). The probe path and the memory numbers are this guide's guesses|
|`service.yaml`|Gives the pod a stable address inside the cluster: port 80 in, port 8080 out|The Homepage Service with the port changed|
|`httproute.yaml`|Attaches `searxng.<DOMAIN>` to the internal Gateway and sends its traffic to the Service|The Homepage route with the names changed|
|`kustomization.yaml`|Lists the files and sets the namespace on all of them|The Homepage `kustomization.yaml` without the ConfigMap section, because there is no settings file|

### Step 9: Add SearXNG to Homepage

One more entry in the **Cluster** group of Homepage's links. The new lines go at the end of the file, with the same indentation as the entries above them.

Run in **[DEV]**:

```bash
cat >> apps/homepage/services.yaml <<'EOF'
    - SearXNG:
        href: https://searxng.<DOMAIN>
        description: Private search
EOF
```

```bash
sed -i "s|<DOMAIN>|$DOMAIN|g" apps/homepage/services.yaml

grep -n "<" apps/homepage/services.yaml apps/searxng/*.yaml
```


The `grep` line must print nothing. Homepage's ConfigMap gets a new hash, so its pod restarts by itself after the push. The old ConfigMap is left behind, and the `homepage` Application may show `OutOfSync` for a while. That is expected: see the note at the end of this chapter.

### Step 10: Render the folder and check it

Run in **[DEV]**:

```bash
kustomize build apps/searxng > /tmp/searxng.yaml

echo "exit code: $?"

grep -n -E "image:|SEARXNG_|searxng\.$DOMAIN" /tmp/searxng.yaml
```

Expected: `exit code: 0`, your image tag, the four `SEARXNG_` variables and your host name. Output from a scratch folder with the example domain and an example tag (not from the cluster, so the line numbers may differ for you):

```
exit code: 0
35:        - name: SEARXNG_BASE_URL
36:          value: https://searxng.example.com/
37:        - name: SEARXNG_LIMITER
39:        - name: SEARXNG_IMAGE_PROXY
41:        - name: SEARXNG_SECRET
46:        image: ghcr.io/searxng/searxng:2026.10.17-abc1234
70:  - searxng.example.com
```

### Step 11: Commit and push

Run in **[DEV]**:

```bash
git add apps/searxng apps/homepage

git status --short
```

Expected: five new files in `apps/searxng` and `apps/homepage/services.yaml` modified. Nothing else.

Run in **[DEV]**:

```bash
git commit -m "Add SearXNG, link it from Homepage"

git push origin main

git status --short
```

The last command must print nothing.

### Step 12: Watch it install and test it

Wait up to three minutes for the Application, as in step 4. Run in **[DEV]**:

```bash
kubectl get applications -n argocd

kubectl get pods -n searxng

kubectl get httproute -n searxng
```

Expected: `searxng` as `Synced` and `Healthy`, one pod `1/1 Running` (the first image download takes a minute), and the route with your host name.

If the pod is not ready, read `kubectl logs -n searxng deploy/searxng` before you change anything.

Test the Gateway, then a real search. Run in **[DEV]**:

```bash
curl -sk -o /dev/null -w "http=%{http_code}\n" --resolve searxng.$DOMAIN:443:$INTERNAL_GATEWAY_IP https://searxng.$DOMAIN

curl -sk -o /dev/null -w "search http=%{http_code}\n" --resolve searxng.$DOMAIN:443:$INTERNAL_GATEWAY_IP "https://searxng.$DOMAIN/search?q=raspberry+pi"
```

Expected: `http=200` and `search http=200`. 

Then add a DNS record that points `searxng.<DOMAIN>` at `<INTERNAL_GATEWAY_IP>`, as you did for Homepage, open `https://searxng.<DOMAIN>`, accept the staging-certificate warning and search for something.

Last, measure what it really uses, so the memory numbers in the Deployment stop being guesses. `kubectl top` does not work here (the metrics server is off), so use the same command as the Hubble appendix.

Run in **[CP]**:

```bash
sudo k3s crictl stats
```

Write down the memory of the `searxng` container. If it is close to the limit of `512Mi`, raise `limits.memory` in `deployment.yaml` and push.


Run in **[DEV]**:

```bash
git add "docs/12 more apps.md"

git commit -m "Added aaplications document"

git push origin main

git status --short
```


## 4. Checkpoint

- [ ] **[DEV]** `grep -n "<" apps/homepage/*.yaml` printed nothing
- [ ] **[DEV]** The render in step 2 ended with exit code `0` and showed your host name
- [ ] **[DEV]** `git status --short` printed nothing after the push
- [ ] **[DEV]** `kubectl get applications -n argocd` lists `homepage` as `Synced` and `Healthy`
- [ ] **[DEV]** The `curl` test printed `http=200`
- [ ] `https://homepage.<DOMAIN>` opens in a browser on your home network and shows your two links
- [ ] **[DEV]** `kubectl get secret searxng-secret -n searxng` lists the Secret, and `git status --short` shows no secret file
- [ ] **[DEV]** `kustomize build apps/searxng` ended with exit code `0`, and `grep -n "<" apps/searxng/*.yaml` printed nothing
- [ ] **[DEV]** `kubectl get applications -n argocd` lists `searxng` as `Synced` and `Healthy`, and the pod is `1/1 Running`
- [ ] **[DEV]** both `curl` tests in step 12 printed `http=200`
- [ ] `https://searxng.<DOMAIN>` opens, a search returns results, and Homepage now shows a SearXNG link
- [ ] **[CP]** You wrote down the memory of the `searxng` container from `sudo k3s crictl stats`

## 5. If it fails

|Symptom|Cause|Fix|
|---|---|---|
|`git push` stops at `Username for 'https://github.com':`, and `ssh -T git@github.com` says `Permission denied (publickey)`|Git in the container has no sign-in. Real error, 21 Nov 2026, after the dev container was rebuilt: the global Git settings (name, email, credential helper) live outside the saved volumes and were lost|Run `gh auth login`, choose GitHub.com and HTTPS, and sign in. Then run `gh auth setup-git`, so Git uses that sign-in. Set the name and email again, for example `git config --global user.name "Your Name"` and `git config --global user.email "you@example.com"`, with your own values. If a commit already has the wrong author, run `git commit --amend --reset-author --no-edit`. Then `git push`|
|The pod shows `ImagePullBackOff` or `ErrImagePull`|The tag in `deployment.yaml` does not exist on the registry, or has no `arm64` image. `v1.5.0` worked on 21 Nov 2026|`kubectl describe pod -n homepage` shows the reason. Put another tag in `deployment.yaml` and push. The Homepage releases page lists the tags|
|The page shows a host validation error, or the pod log mentions it|The host name in `HOMEPAGE_ALLOWED_HOSTS` is not exactly the name in the address bar|`kubectl logs -n homepage deploy/homepage`. Put the name exactly as the log prints it into `deployment.yaml` and push|
|No `homepage` Application appears|Argo CD has not checked Git yet, or the folder is not on `main`|Wait three minutes. Check `git log --oneline origin/main -1` shows your commit. `kubectl get applicationset -n argocd`|
|`curl` prints `http=404`|The route is not attached to the Gateway, or its host name is wrong|`kubectl describe httproute homepage -n homepage`, and read the `Accepted` line|
|The pod is `OOMKilled`|The memory limit of `256Mi` is too low|Raise `limits.memory` in `deployment.yaml` and push|
|The Application shows `OutOfSync`|A live object differs from Git|Open the Application in the Argo CD page and read the diff. Self-heal puts back anything changed by hand|
|The SearXNG pod shows `CreateContainerConfigError`, and `describe` says the Secret `searxng-secret` is not found|Step 7 was skipped, or run in another namespace|Run step 7. The pod starts by itself within a minute|
|The SearXNG pod is `CrashLoopBackOff`|Read the cause from the log, not from this table|`kubectl logs -n searxng deploy/searxng --previous`, and compare any variable it names with the `server:` settings page|
|The pod stays `0/1` and never becomes ready|The readiness probe path `/` is this guide's choice, not SearXNG's|`kubectl describe pod -n searxng` shows the probe result. Check the port with the logs, or remove the probe and push|
|The search page loads but every search says no results, or most engines are unresponsive|The Pi cannot reach the internet, or the engines block the request for a while|`kubectl logs -n searxng deploy/searxng`. Wait and try again. The engines list at `/preferences` shows which ones failed|
|The pod is `OOMKilled`|The memory limit of `512Mi` is too low|Raise `limits.memory` in `deployment.yaml` and push|


### Note: an old ConfigMap shows `OutOfSync` after a settings change

After you change a Homepage settings file and push, the Application can show `OutOfSync` even though the last sync says `Sync OK` and the health is `Healthy`. This is expected in this build.

**Why it happens.** Kustomize puts a hash of the contents in the ConfigMap's name. A change to a settings file makes a new ConfigMap (for example `homepage-config-k6dd94b9g8`) and points the Deployment at it. The old ConfigMap (for example `homepage-config-dtc2c6t8b5`) is no longer in Git. Pruning is off for apps the ApplicationSet creates, so Argo CD does not delete it. It marks the old object with a bin icon and counts the Application as `OutOfSync`.

**It is harmless.** The pod already uses the new ConfigMap. The old one is an unused leftover.

**To clean it up once.**
In the Argo CD page, press **Sync**, tick **Prune**, and synchronize. Or open the old ConfigMap and delete it.

**To stop it happening.** Turn pruning on in the ApplicationSet template (`prune: true` under `syncPolicy.automated`). Pruning deletes anything that is in the cluster but not in Git, so turn it on only when everything you want to keep is in Git. This guide leaves it off on purpose.


**Next:** _DNS and troubleshooting_.