## 1. Goal

Publish one app to the internet **without opening a router port**. At the end `https://demo.<DOMAIN>` opens from a phone on mobile data and shows the nginx page from your cluster.

## 2. Why this chapter matters

A tunnel is an **outbound** connection from a `cloudflared` pod to Cloudflare. Cloudflare then sends requests for chosen hostnames back down that connection, so nothing on your router has to accept inbound traffic.

Two Gateways keep public and private apart:

|Gateway|Address|Reachable from|Used for|
|---|---|---|---|
|`gateway-internal`|`<INTERNAL_GATEWAY_IP>`|The LAN|Private apps: dashboards, Argo CD|
|`gateway-external`|`<EXTERNAL_GATEWAY_IP>`|The internet, only through the tunnel|Apps you choose to publish|

```
visitor -> Cloudflare -> tunnel (outbound from the Pi) -> cloudflared pod
  -> https://cilium-gateway-gateway-external.gateway.svc.cluster.local:443
  -> external Gateway (TLS) -> HTTPRoute -> Service -> Pod
```

A name is public only when **three separate things** exist:

1. A Cloudflare DNS record for the name.
2. A rule for the name in the tunnel's config.
3. An `HTTPRoute` on the **external** Gateway.

A private app never attaches to the external Gateway, and its name is never in the tunnel's config. There is **no wildcard DNS record**, on purpose: a wildcard would send every possible subdomain into the tunnel.

Visitors see **Cloudflare's** certificate. The Let's Encrypt staging certificate from the earlier chapters is only used between `cloudflared` and the Gateway, which is why the config below turns off certificate checking for now.

The test names are `tunnel.<DOMAIN>` for `cloudflared`'s built-in test page and `demo.<DOMAIN>` for the app. They are different from the LAN name `hello.<DOMAIN>`, so a test from home really goes through Cloudflare. If your LAN DNS answers `hello.<DOMAIN>` itself, a public test with that name would never touch the tunnel.

## 3. Steps

### Before you start: set your values

The commands below read your values from variables, so you never type angle brackets. Set the three variables once (the examples are from _Your values_). If you open a new terminal later, run this block again, and the `TUNNEL_ID` line from step 1.

Run in **[DEV]**:

```bash
DOMAIN=<your domain name>

TUNNEL_NAME=k3s-gitops-tunnel

EXTERNAL_GATEWAY_IP=<an ip from the pool>
```

### Step 1: Log in and create the tunnel

Run in **[DEV]**:

```bash
cloudflared tunnel login
```

It prints a URL.

Run in **[HOST]**:

1. Copy the URL into your **host** browser
2. Click on your domain
3. Click the Authorise button.

Output from the browser
```
## Success

Cloudflared has installed a certificate allowing your origin to create a Tunnel on this zone.You may now close this window and start your Cloudflare Tunnel!
```

The `cert.pem` it writes is kept in the dev container's `k3s-cloudflared` volume, so a rebuild does not lose it. 

```
Leave cloudflared running to download the cert automatically.
2026-12-11T23:02:44Z INF Waiting for login...
2026-12-11T23:03:24Z INF You have successfully logged in.
If you wish to copy your credentials to a server, they have been saved to:
.cloudflared/cert.pem
```


Then run in **[DEV]**:

```bash
cloudflared tunnel create $TUNNEL_NAME

cloudflared tunnel list
```

`create` prints the tunnel's **ID** and writes `~/.cloudflared/<TUNNEL_ID>.json`. 

The ID is not a secret, but the JSON file is: it is the tunnel's credential.

**Never commit it.** 

Your `.gitignore` already excludes `*.json` and `.cloudflared`.

Keep the ID in a variable. The `awk` command reads `cloudflared tunnel list` and prints the first column (the ID) of the line whose second column is your tunnel's name. 

The second line checks that the credential file for that ID exists. 

Run in **[DEV]**:

```bash
TUNNEL_ID=$(cloudflared tunnel list | awk -v n="$TUNNEL_NAME" '$2==n {print $1}')

echo "$TUNNEL_ID"

ls ~/.cloudflared/$TUNNEL_ID.json
```

Expected: a long ID made of letters, numbers and dashes, and the path of the JSON file. If the ID line is empty, read the ID from the `cloudflared tunnel list` output and set it by typing `TUNNEL_ID=` followed by the ID.

### Step 2: Store the credentials as a Secret

Run in **[DEV]**:

```bash
kubectl create namespace cloudflared

kubectl create secret generic tunnel-credentials -n cloudflared \
  --from-file=credentials.json="$HOME/.cloudflared/$TUNNEL_ID.json"
```

Do **not** run any command that creates a wildcard DNS record, such as `cloudflared tunnel route dns ... "*.<DOMAIN>"`.

### Step 3: Create the tunnel files

Each block below creates one file. Copy the **whole** block, from the `cat` line down to the line that says `EOF`, and paste it into the terminal. Everything between those two lines is written into the file exactly as shown. There is no editor to open.

Run in **[DEV]**:

```bash
mkdir -p infra/cloudflared
```

```bash
cat > infra/cloudflared/ns.yaml <<'EOF'
apiVersion: v1
kind: Namespace
metadata:
  name: cloudflared
EOF
```


```bash
cat > infra/cloudflared/config.yaml <<'EOF'
tunnel: <TUNNEL_ID>
credentials-file: /etc/cloudflared/creds/credentials.json
metrics: 0.0.0.0:2000
no-autoupdate: true
ingress:
  - hostname: tunnel.<DOMAIN>
    service: hello_world
  - hostname: demo.<DOMAIN>
    service: https://cilium-gateway-gateway-external.gateway.svc.cluster.local:443
    originRequest:
      originServerName: demo.<DOMAIN>
      noTLSVerify: true
  - service: http_status:404
EOF
```

The file has two placeholders: `<TUNNEL_ID>` and `<DOMAIN>` (three times). Replace them from your variables, then check that none is left.

Run in **[DEV]**:

```bash
sed -i -e "s|<TUNNEL_ID>|$TUNNEL_ID|" -e "s|<DOMAIN>|$DOMAIN|g" infra/cloudflared/config.yaml

grep -n "<" infra/cloudflared/config.yaml
```

The `grep` line must print nothing.

- `hello_world` is `cloudflared`'s built-in test page. It needs nothing in the cluster, so it proves the tunnel by itself.
- Rules match from the top. The last rule, `http_status:404`, is **mandatory**, and it answers any other hostname that reaches the tunnel with a 404.
- `cilium-gateway-gateway-external` is the Service Cilium creates for a Gateway called `gateway-external`.
- `originServerName` is the name `cloudflared` expects in the Gateway's certificate.
- `noTLSVerify: true` is **temporary**. A staging certificate is not trusted, so the check fails and Cloudflare shows a 502. Remove the line when you switch to the production certificate at the end of the guide.

Run in **[DEV]**:

```bash
cat > infra/cloudflared/deployment.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cloudflared
spec:
  replicas: 1
  selector:
    matchLabels:
      app: cloudflared
  template:
    metadata:
      labels:
        app: cloudflared
    spec:
      containers:
        - name: cloudflared
          image: cloudflare/cloudflared:2026.10.7
          args: ["tunnel", "--config", "/etc/cloudflared/config/config.yaml", "run"]
          livenessProbe:
            httpGet:
              path: /ready
              port: 2000
            initialDelaySeconds: 60
          resources:
            requests:
              cpu: 100m
              memory: 64Mi
            limits:
              memory: 512Mi
          volumeMounts:
            - name: config
              mountPath: /etc/cloudflared/config
              readOnly: true
            - name: creds
              mountPath: /etc/cloudflared/creds
              readOnly: true
      volumes:
        - name: config
          configMap:
            name: config
        - name: creds
          secret:
            secretName: tunnel-credentials
EOF
```

Three things must line up, and a mismatch is the usual reason a tunnel pod starts and then fails: the `app: cloudflared` label in both places, the volume names between `volumes` and `volumeMounts`, and the credentials path in `config.yaml` against the Secret's mount.

Run in **[DEV]**:

```bash
cat > infra/cloudflared/kustomization.yaml <<'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: cloudflared

resources:
  - ns.yaml
  - deployment.yaml

configMapGenerator:
  - name: config
    files:
      - config.yaml
EOF
```

Kustomize adds a short hash to the ConfigMap's name and updates the Deployment to match, so **a change to `config.yaml` restarts the pod by itself**.

Check that no placeholder is left in any of the files.

Run in **[DEV]**:

```bash
grep -n "<" infra/cloudflared/*.yaml
```

It must print nothing.

**Where these files come from.**

https://developers.cloudflare.com/tunnel/guides/kubernetes/

https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/do-more-with-tunnels/local-management/create-local-tunnel/


|File|Where it comes from|Reference|
|---|---|---|
|`config.yaml`|`cloudflared`'s locally-managed tunnel configuration file. `tunnel` and `credentials-file` name the tunnel and its credentials, `ingress` lists the rules top to bottom, and a final catch-all rule is required. `hello_world` and `http_status:404` are built-in services. `originServerName` and `noTLSVerify` are origin options. `metrics: 0.0.0.0:2000` serves `/metrics` and `/ready`, and `no-autoupdate: true` is there because an update inside a pod is lost when the pod restarts|Cloudflare, Configuration file: `https://developers.cloudflare.com/tunnel/advanced/local-management/configuration-file/`. Cloudflare, Ingress rules and origin options: `https://developers.cloudflare.com/cloudflare-one/connections/connect-apps/configuration/ingress`. Cloudflare's example Kubernetes manifest, `named-tunnel-k8s/cloudflared.yaml` in `https://github.com/cloudflare/argo-tunnel-examples`|
|`deployment.yaml`|A Deployment that runs `cloudflared tunnel run`. The `/ready` liveness probe on port 2000 follows Cloudflare's example, which says `/ready` returns 200 only while there is an active connection to the edge. The credentials Secret is mounted as a file, as in the example. The image tag is the one pinned in _Appendix: Version compatibility and sources_|Cloudflare's example manifest above. Cloudflare, Deploy cloudflared in Kubernetes: `https://developers.cloudflare.com/tunnel/guides/kubernetes/` (a remotely-managed tunnel, so only its probe and arguments apply)|
|`kustomization.yaml`|A plain Kustomize file. `configMapGenerator` builds the ConfigMap from `config.yaml`|Kustomize, `kustomization` reference: `https://kubectl.docs.kubernetes.io/references/kustomize/kustomization/` (opened 26 Nov 2026: it lists `resources` (the manifests or folders to include), and `namespace` (adds the namespace to every resource), and `configMapGenerator` (generates ConfigMaps). The Kubernetes page on Kustomize, `https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/`, was opened too: a generated ConfigMap gets a hash of its contents added to its name, so a change makes a new ConfigMap, and a Deployment refers to it by the generator's name)|
|`ns.yaml`|A plain Kubernetes `Namespace`|Kubernetes documentation, Namespaces: `https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/` (opened 26 Nov 2026: it says a namespace gives a scope for names, that a namespace name must be a valid RFC 1123 DNS label, and that a namespace is not itself inside a namespace. The shape `apiVersion: v1`, `kind: Namespace`, `metadata.name` is on the page `https://kubernetes.io/docs/tasks/administer-cluster/namespaces/`, also opened)|

### Step 4: Start the tunnel and prove it with the built-in page

Run in **[DEV]**:

```bash
# Ignore the warning message
kubectl apply -k infra/cloudflared

kubectl rollout status deploy/cloudflared -n cloudflared --timeout=120s

kubectl get pods -n cloudflared

kubectl logs -n cloudflared deploy/cloudflared --tail=20

cloudflared tunnel list

cloudflared tunnel route dns $TUNNEL_NAME tunnel.$DOMAIN
```

Expected: the pod `1/1 Running`, log lines saying a tunnel connection is registered, and `CONNECTIONS` filled in for your tunnel.
A healthy tunnel registers four connections.
`route dns` creates one DNS record for that one name.

Then open `https://tunnel.<DOMAIN>` in a browser.

You should see `cloudflared`'s "Congrats! You created a tunnel!" page, answered by the pod itself.

### Step 5: Create the external Gateway

This is `gateway-internal.yaml` with a different name and address. It uses the same certificate Secret. The address must be a second unused address **from your pool**, not the one the internal Gateway uses.

Run in **[DEV]**:

```bash
cat > infra/gateway/gateway-external.yaml <<'EOF'
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: gateway-external
  namespace: gateway
spec:
  gatewayClassName: cilium
  addresses:
    - type: IPAddress
      value: <EXTERNAL_GATEWAY_IP>
  listeners:
    - name: https
      protocol: HTTPS
      port: 443
      hostname: "*.<DOMAIN>"
      tls:
        mode: Terminate
        certificateRefs:
          - kind: Secret
            name: wildcard-tls
      allowedRoutes:
        namespaces:
          from: All
EOF
```

The file has two placeholders: `<EXTERNAL_GATEWAY_IP>` and `<DOMAIN>`. Replace them from your variables, then check that none is left.

Run in **[DEV]**:

```bash
sed -i -e "s|<EXTERNAL_GATEWAY_IP>|$EXTERNAL_GATEWAY_IP|" -e "s|<DOMAIN>|$DOMAIN|" infra/gateway/gateway-external.yaml

grep -n "<" infra/gateway/gateway-external.yaml
```

The `grep` line must print nothing.

Now list the new file in `infra/gateway/kustomization.yaml`. A file that is not listed is ignored without a warning. This replaces the whole file, with the new line at the end.

Run in **[DEV]**:

```bash
cat > infra/gateway/kustomization.yaml <<'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ns.yaml
  - certificate.yaml
  - gateway-internal.yaml
  - gateway-external.yaml
EOF
```

Then render, apply and check.

Run in **[DEV]**:

```bash
kustomize build infra/gateway | grep -E "^  name: gateway-"

kubectl apply -k infra/gateway

kubectl get gateway -n gateway

kubectl get svc -n gateway
```

Expected: two Gateways in the render, both `PROGRAMMED True`, and a Service `cilium-gateway-gateway-external` with your external Gateway address.

### Step 6: Add a public route, and test the external Gateway directly

This route differs from the LAN route in two lines: the Gateway it attaches to, and the hostname.

Run in **[DEV]**:

```bash
cat > apps/hello/httproute-public.yaml <<'EOF'
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: hello-public
spec:
  parentRefs:
    - name: gateway-external
      namespace: gateway
      sectionName: https
  hostnames:
    - demo.<DOMAIN>
  rules:
    - backendRefs:
        - name: hello
          port: 80
EOF
```


```
sed -i "s|<DOMAIN>|$DOMAIN|" apps/hello/httproute-public.yaml
```


Now list the new file in `apps/hello/kustomization.yaml`. This replaces the whole file, with the new line at the end.

Run in **[DEV]**:

```bash
cat > apps/hello/kustomization.yaml <<'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: hello

resources:
  - ns.yaml
  - deployment.yaml
  - service.yaml
  - httproute.yaml
  - httproute-public.yaml
EOF
```


```
grep -n "<" apps/hello/*.yaml
```

The `grep` line must print nothing. Then apply, and test the external Gateway **before** you involve the tunnel, so a later failure points at the tunnel.

Run in **[DEV]**:

```bash
kubectl apply -k apps/hello

kubectl describe httproute hello-public -n hello | sed -n '/Status:/,$p'

curl -sk -o /dev/null -w "http=%{http_code}\n" --resolve demo.$DOMAIN:443:$EXTERNAL_GATEWAY_IP https://demo.$DOMAIN
```

Expected: the route `Accepted True` and `ResolvedRefs True`, and `http=200`.

### Step 7: Point the tunnel at the Gateway

The `demo.<DOMAIN>` rule is already in `config.yaml`. Create its DNS record and check that the pod is healthy.

Run in **[DEV]**:

```bash
kubectl apply -k infra/cloudflared

kubectl rollout status deploy/cloudflared -n cloudflared --timeout=120s

cloudflared tunnel route dns $TUNNEL_NAME demo.$DOMAIN

kubectl logs -n cloudflared deploy/cloudflared --tail=10
```

If you edit `config.yaml` later, apply it again, and the pod restarts on its own.

### Step 8: Test from outside

Use a phone on **mobile data**, not Wi-Fi. Open `https://demo.<DOMAIN>`. 

You should see the nginx welcome page, with a normal padlock, because the visitor's certificate is Cloudflare's.

### Step 9: Remove the test page

The `tunnel.<DOMAIN>` page proved the tunnel worked. It is public and does nothing else, so remove it. 

That takes three changes: drop its rule from the tunnel's config, apply it, and delete its DNS record. **Keep the `demo` record.**

First, replace the config file, without the `tunnel.<DOMAIN>` rule. Set the variables again if you opened a new terminal.

Run in **[DEV]**:

```bash
cat > infra/cloudflared/config.yaml <<'EOF'
tunnel: <TUNNEL_ID>
credentials-file: /etc/cloudflared/creds/credentials.json
metrics: 0.0.0.0:2000
no-autoupdate: true
ingress:
  - hostname: demo.<DOMAIN>
    service: https://cilium-gateway-gateway-external.gateway.svc.cluster.local:443
    originRequest:
      originServerName: demo.<DOMAIN>
      noTLSVerify: true
  - service: http_status:404
EOF
```

```bash
sed -i -e "s|<TUNNEL_ID>|$TUNNEL_ID|" -e "s|<DOMAIN>|$DOMAIN|g" infra/cloudflared/config.yaml

grep -n "<" infra/cloudflared/config.yaml
```

The `grep` line must print nothing. The last rule, `http_status:404`, stays: it is mandatory. 

Apply it. The pod restarts by itself, because Kustomize changes the ConfigMap's name when its content changes.

Run in **[DEV]**:

```bash
kubectl apply -k infra/cloudflared

kubectl rollout status deploy/cloudflared -n cloudflared --timeout=120s

kubectl get pods -n cloudflared
```

Expected: the pod `1/1 Running`. 

Now delete the DNS record. The `cloudflared` command can create DNS records but cannot delete them, so use the Cloudflare dashboard:

Run in **[HOST]**:

1. Open the Cloudflare dashboard and choose your domain.
2. Open **DNS**, then **Records**.
3. Find the `CNAME` record named `tunnel`. Its target ends in `cfargotunnel.com`.
4. Delete **that record only**.

Review the list before you leave the page:

- A `CNAME` record named `demo`, pointing at your tunnel's ID followed by `.cfargotunnel.com`, is still there.
- There is no `tunnel` record.
- There is **no wildcard record**, that is, no record named `*`.
- Any other record that points at `cfargotunnel.com` belongs to an app you chose to publish. If you do not recognise one, find out what it is before you go on. A record that points at a tunnel you have deleted does nothing useful and can be removed.

Check from the command line. The first command asks a public DNS server for the `tunnel` name, and should print nothing once the record is gone. The second should still print `http=200`.

Run in **[DEV]**:

```bash
dig +short tunnel.$DOMAIN @1.1.1.1

curl -s -o /dev/null -w "http=%{http_code}\n" https://demo.$DOMAIN
```

A deleted name can keep answering for a few minutes while resolvers cache it. 

### Step 10: Commit and push

Everything you wrote in this chapter is a plain file, so save it to Git. Add the three folders and look at what Git is about to save.

This chapter changed two files from earlier chapters, `infra/gateway/kustomization.yaml` and `apps/hello/kustomization.yaml`, so they show as `M`.

The tunnel credential file, `~/.cloudflared/<TUNNEL_ID>.json`, is **not** in the repository: it lives in your home folder, and the `.gitignore` excludes `*.json` anyway.

The tunnel ID in `config.yaml` is not a secret. The files do contain your domain and the external Gateway address. If the repository is public, both are visible.

Run in **[DEV]**:

```bash
git add infra/cloudflared infra/gateway apps/hello
git add "docs/09 cloudflare tunnel.md"

git status --short
```

You should see eight changes and nothing else:

```
A  apps/hello/httproute-public.yaml
M  apps/hello/kustomization.yaml
A  "docs/09 cloudflare tunnel.md"
A  infra/cloudflared/config.yaml
A  infra/cloudflared/deployment.yaml
A  infra/cloudflared/kustomization.yaml
A  infra/cloudflared/ns.yaml
A  infra/gateway/gateway-external.yaml
M  infra/gateway/kustomization.yaml
```

Run in **[DEV]**:

```bash
git commit -m "Add Cloudflare Tunnel, external Gateway and public route"

git push origin main

git status --short
```

The last command must print nothing.

## 4. Checkpoint

- [ ] **[DEV]** `kubectl get pods -n cloudflared` shows one pod `Running`, and `cloudflared tunnel list` shows connections
- [ ] `https://tunnel.<DOMAIN>` showed the built-in tunnel page, before step 9
- [ ] **[DEV]** `kubectl get gateway -n gateway` shows both Gateways `PROGRAMMED True`
- [ ] The direct test against `<EXTERNAL_GATEWAY_IP>` printed `http=200`
- [ ] `https://demo.<DOMAIN>` loads from a phone on mobile data
- [ ] The `tunnel` DNS record and its rule are gone, the `demo` record is still there, and the record list has no `*` record
- [ ] `dig +short tunnel.$DOMAIN @1.1.1.1` prints nothing, and `https://demo.<DOMAIN>` still loads
- [ ] No tunnel JSON file or token is in your repository (`git status` shows none)
- [ ] **[DEV]** `git status --short` prints nothing after the push

## 5. If it fails

What you see on the public name:

|What you see|Meaning|Check|
|---|---|---|
|The nginx page|Everything works||
|Cloudflare error 1033|No connector is registered for the tunnel|`cloudflared tunnel list`, and the pod logs|
|Cloudflare error 502|The tunnel could not reach the Gateway, or the certificate check failed|The pod logs. `noTLSVerify: true` for a certificate error|
|A 404 or "not found"|No ingress rule matches the hostname|The spelling in `config.yaml`, and whether the pod restarted after the change|
|"Server not found"|No DNS record|`cloudflared tunnel route dns <TUNNEL_NAME> <host>`|

|Symptom|Cause|Fix|
|---|---|---|
|`apply -k infra/gateway` shows only one Gateway|`gateway-external.yaml` is not under `resources`|List it|
|`describe httproute hello-public` says not found|The route file is not listed in the app's kustomization|List it|
|The pod starts and then fails|The label pair, the volume names or the credentials path do not match|Compare with the three things that must line up in step 3|
|`tunnel.<DOMAIN>` still answers after step 9|The DNS record was not deleted, a resolver is caching it, or the pod still runs the old config|Check the record list in the dashboard, wait a few minutes, and check `kubectl get pods -n cloudflared` shows a recent restart|
|The log has a QUIC warning about the UDP receive buffer|The Pi's kernel limit is low|A warning only. The tunnel works|
|The pod restarted once with a DNS lookup error for `argotunnel.com`|In-cluster DNS failed briefly|Watch the restart count. Make your local DNS server the only one your DHCP hands out|

To separate "the tunnel cannot reach the Gateway" from "Cloudflare cannot reach the tunnel", run the direct `--resolve` test from step 6 from a pod inside the cluster.

## Security notes

- `demo.<DOMAIN>` is public with **no login**. That is fine for a welcome page. Before you publish anything real, put **Cloudflare Access** (Zero Trust) in front of it.
- The `tunnel.<DOMAIN>` test page was public too. Step 9 removes its rule and its DNS record.
- Private apps stay on `gateway-internal`, with local DNS names only.

**Next:** _Argo CD: install and first login_.