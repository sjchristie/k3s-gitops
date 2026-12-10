## 1. Goal

An app on your LAN that opens over HTTPS by name. At the end `https://hello.<DOMAIN>` returns the nginx welcome page through the internal Gateway. The certificate is a Let's Encrypt **staging** certificate until the end of the guide, so curl needs `-k` and browsers warn.

## 2. Why this chapter matters

```
client -> name -> LoadBalancer address -> Gateway listener :443
       -> TLS ends here, using the wildcard certificate
       -> HTTPRoute matches the hostname -> Service -> Pod
```

|Object|Namespace|Role|
|---|---|---|
|`GatewayClass` `cilium`|cluster|Hands Gateways to Cilium's operator|
|`Certificate`|`gateway`|The wildcard certificate, and the Secret that holds it|
|`Gateway` `gateway-internal`|`gateway`|The front door: port 443, TLS, and which namespaces may attach routes|
|`HTTPRoute`|the app's namespace|Maps a hostname to a Service|

- A Gateway can only use a TLS Secret in **its own namespace**, which is why the certificate lives in `gateway`.
- Cilium turns each Gateway into a `LoadBalancer` Service called `cilium-gateway-<gateway name>`. It takes its address from your pool.
- This is the **internal** Gateway, for your LAN. A second Gateway for the internet comes with the Cloudflare Tunnel chapter.

## 3. Steps

### Step 1: Check the GatewayClass

Cilium's operator creates the `cilium` class itself once `gatewayAPI.enabled` is set.

Run in **[DEV]**:

```bash
kubectl get gatewayclass
```

Expected, from a real run on Cilium `1.20.4`:

```
NAME     CONTROLLER                     ACCEPTED   AGE
cilium   io.cilium/gateway-controller   True       26h
```

If nothing is listed, the Gateway API CRDs were installed after Cilium. See _Cilium: networking, Gateway API and LoadBalancer IPs_.

### Step 2: Create the Gateway files

Each block below creates one file. Copy the **whole** block, from the `cat` line down to the line that says `EOF`, and paste it into the terminal. 

Everything between those two lines is written into the file exactly as shown. There is no editor to open.

Creates the following files in the infra/gateway directory

- certificate.yaml
- gateway-internal.yaml
- kustomization.yaml
- ns.yaml

**Note:** `kubectl create ... --dry-run -o yaml` only works for built-in resource types that kubectl has generators for (e.g. Namespace, Deployment). `Certificate` (cert-manager) and `Gateway` (Gateway API) are CRDs, which kubectl can't generate, and `kustomization.yaml` is a kustomize config file, not a Kubernetes resource. So those files are written by hand with heredocs, then checked with `kubectl apply --dry-run` and `kubectl kustomize`.


Run in **[DEV]**:

```bash
mkdir -p infra/gateway
```

```bash
cat > infra/gateway/ns.yaml <<'EOF'
apiVersion: v1
kind: Namespace
metadata:
  name: gateway
EOF
```

Run in **[DEV]**:

```bash
cat > infra/gateway/certificate.yaml <<'EOF'
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: wildcard-tls
  namespace: gateway
spec:
  secretName: wildcard-tls
  issuerRef:
    name: letsencrypt-staging
    kind: ClusterIssuer
  dnsNames:
    - <DOMAIN>
    - "*.<DOMAIN>"
EOF
```

Run in **[DEV]**:

```bash
cat > infra/gateway/gateway-internal.yaml <<'EOF'
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: gateway-internal
  namespace: gateway
spec:
  gatewayClassName: cilium
  addresses:
    - type: IPAddress
      value: <INTERNAL_GATEWAY_IP>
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

Run in **[DEV]**:

```bash
cat > infra/gateway/kustomization.yaml <<'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ns.yaml
  - certificate.yaml
  - gateway-internal.yaml
EOF
```

The certificate and the Gateway have two placeholders: 
`<DOMAIN>`, which appears three times, and `<INTERNAL_GATEWAY_IP>`. 

Set the variables to your values (the examples are from _Your values_), replace the placeholders, then check that none is left.

`<INTERNAL_GATEWAY_IP>` must be an address **from the pool**, not the Pi's own address.

Run in **[DEV]**:

```bash
DOMAIN=example.com

INTERNAL_GATEWAY_IP=<an ip address from pool>

sed -i "s|<DOMAIN>|$DOMAIN|g" infra/gateway/certificate.yaml infra/gateway/gateway-internal.yaml

sed -i "s|<INTERNAL_GATEWAY_IP>|$INTERNAL_GATEWAY_IP|" infra/gateway/gateway-internal.yaml

grep -n "<" infra/gateway/*.yaml
```

The `sed` lines replace the placeholders in the files.

The `grep` line must print nothing.

A leftover `<DOMAIN>` in the certificate makes Let's Encrypt reject the request.

- `addresses` pins the address, so a recreated Gateway cannot take a different one and make your DNS record stale.
- `tls.mode: Terminate` decrypts at the Gateway and passes plain HTTP to the apps.
- `allowedRoutes.namespaces.from: All` lets routes from any namespace attach. The default, `Same`, rejects routes from app namespaces.
- The listener name, `https`, is what a route's `sectionName` refers to.
- A wildcard certificate does not cover the bare domain, so the certificate lists both names.
- Kustomize applies only what is listed under `resources`. A file in the folder that is not listed is ignored without a warning.

Check the syntax of the files

```bash
python3 -c "import yaml,sys; [list(yaml.safe_load_all(open(f))) for f in sys.argv[1:]]; print('ok')" infra/gateway/*.yaml
```

Output
```
ok
```

**Where these files come from.**

|File|Where it comes from|Reference|
|---|---|---|
|`ns.yaml`|A plain Kubernetes `Namespace`|Kubernetes documentation, Namespaces: `https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/` (opened 26 Nov 2026: it says a namespace gives a scope for names, that a namespace name must be a valid RFC 1123 DNS label, and that a namespace is not itself inside a namespace. The shape `apiVersion: v1`, `kind: Namespace`, `metadata.name` is on the page `https://kubernetes.io/docs/tasks/administer-cluster/namespaces/`, also opened)|
|`certificate.yaml`|The same `Certificate` form as in _cert-manager and HTTPS certificates_, with its own name and Secret, in the Gateway's namespace|cert-manager, Certificate usage: `https://cert-manager.io/docs/usage/certificate/` (the v1.14 copy of this page, `https://cert-manager.io/v1.14-docs/usage/certificate/`, was opened on 26 Nov 2026, not the page for the version used here: it says `secretName` is always required, `issuerRef` names the Issuer, its `kind` defaults to `Issuer` and is set to `ClusterIssuer` for a cluster-wide one, `dnsNames` lists the names, and the resulting Secret is in the Certificate's own namespace)|
|`gateway-internal.yaml`|A Gateway API `Gateway` with one HTTPS listener. `gatewayClassName: cilium` names the class Cilium created in step 1, and `controllerName: io.cilium/gateway-controller` is the value Cilium's own controller code and documentation use. The listener, `tls.certificateRefs` and `allowedRoutes` fields follow the examples in Cilium's issue tracker, which use `protocol: HTTPS`, `port: 443`, `hostname`, `tls.certificateRefs` and `allowedRoutes.namespaces.from: All`. `spec.addresses` is a Gateway API field, and the earlier run on Cilium `1.17.1` showed Cilium honours it|Cilium issue 28186 (example Gateways and routes): `https://github.com/cilium/cilium/issues/28186`. Cilium source, `operator/pkg/gateway-api/controller.go`: `https://github.com/cilium/cilium/blob/v1.14.0-snapshot.6/operator/pkg/gateway-api/controller.go`. Cilium documentation, GatewayClass parameters: `https://docs.cilium.io/en/latest/network/servicemesh/gateway-api/parameterized-gatewayclass/`. The Gateway API reference was opened on 26 Nov 2026 (`https://gateway-api.sigs.k8s.io/references/spec/` and the page `https://gateway-api.sigs.k8s.io/reference/`): the Gateway spec defines `gatewayClassName`, `listeners` (hostnames, ports, protocol, termination, TLS settings, and which routes may attach) and `addresses`; `addresses` is optional and its behaviour can depend on the implementation; `allowedRoutes.namespaces` is restricted to the Gateway's own namespace by default (`from: Same`); and an `IPAddress` is a single numeric address, not a range|
|`kustomization.yaml`|A plain Kustomize file that lists the manifests. No Helm chart|Kustomize, `kustomization` reference: `https://kubectl.docs.kubernetes.io/references/kustomize/kustomization/` (opened 26 Nov 2026: it lists `resources` (the manifests or folders to include), and `namespace` (adds the namespace to every resource))|

### Step 3: Apply and check

Render first, so you can count what will be applied. 

Run in **[DEV]**:

```bash
kustomize build infra/gateway | grep -E "^kind: "

kubectl apply -k infra/gateway

kubectl get gatewayclass

kubectl wait --for=condition=Ready certificate/wildcard-tls -n gateway --timeout=15m

kubectl get gateway -n gateway

kubectl get svc -n gateway
```

Expected:
- three kinds in the render (`Namespace`, `Certificate`, `Gateway`).
- The class stays `cilium` with `ACCEPTED True`.
- The certificate took about six minutes in a real run.
- The Gateway shows `PROGRAMMED True` with your `<INTERNAL_GATEWAY_IP>`
- A Service named `cilium-gateway-gateway-internal` has that address. Real 

Output:
```
NAME                                                 CLASS    ADDRESS          PROGRAMMED   AGE
gateway.gateway.networking.k8s.io/gateway-internal   cilium   192.168.30.220   True         28m

NAME                                      TYPE           CLUSTER-IP      EXTERNAL-IP      PORT(S)         AGE
service/cilium-gateway-gateway-internal   LoadBalancer   10.43.198.223   192.168.30.220   443:31838/TCP   5m58s
```

If the Gateway shows `PROGRAMMED True`, the listener is up. The next step proves it.

### Step 4: Test the TLS path before any app exists

No DNS record is needed. `--resolve` points curl straight at the Gateway. Set the two variables again if you opened a new terminal (the examples are from _Your values_).

Run in **[DEV]**:

```bash
DOMAIN=example.com

IP=<the external ip from previous command>

curl -skI --resolve hello.$DOMAIN:443:$IP https://hello.$DOMAIN | head -3
```

Expected: a `404` response from Envoy. The Gateway answers, and no route exists yet. `-k` is needed because a staging certificate is not trusted. 

```
HTTP/1.1 404 Not Found
date: Tue, 17 Nov 2026 03:26:47 GMT
server: envoy
```

### Step 5: Create the first app

Each block creates one file, in the same way as step 2.

Creates the following files in the apps/hello directory

- deployment.yaml
- httproute.yaml
- ns.yaml
- service.yaml


Run in **[DEV]**:

```bash
mkdir -p apps/hello
```

```bash
cat > apps/hello/ns.yaml <<'EOF'
apiVersion: v1
kind: Namespace
metadata:
  name: hello
EOF
```


```bash
cat > apps/hello/deployment.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello
spec:
  replicas: 1
  selector:
    matchLabels:
      app: hello
  template:
    metadata:
      labels:
        app: hello
    spec:
      containers:
        - name: nginx
          image: nginx:alpine
          ports:
            - containerPort: 80
EOF
```


```bash
cat > apps/hello/service.yaml <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: hello
spec:
  selector:
    app: hello
  ports:
    - port: 80
      targetPort: 80
EOF
```


```bash
cat > apps/hello/httproute.yaml <<'EOF'
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: hello
spec:
  parentRefs:
    - name: gateway-internal
      namespace: gateway
      sectionName: https
  hostnames:
    - hello.<DOMAIN>
  rules:
    - backendRefs:
        - name: hello
          port: 80
EOF
```

The route has one placeholder, `<DOMAIN>`. Replace it, then check that none is left in any of the app's files.

Run in **[DEV]**:

```bash
DOMAIN=example.com

sed -i "s|<DOMAIN>|$DOMAIN|" apps/hello/httproute.yaml
```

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
EOF
```


```bash
grep -n "<" apps/hello/*.yaml
```

It must print nothing. 

`parentRefs.namespace` is required, because the route is in a different namespace from the Gateway.

`sectionName: https` binds it to the listener of that name.

A rule with no `matches` catches every path. 

The `Namespace` and the `Service` use `apiVersion: v1`; `apps/v1` is only for workloads such as a `Deployment`.

**Where these files come from.**

|File|Where it comes from|Reference|
|---|---|---|
|`deployment.yaml`, `service.yaml`, `ns.yaml`|Plain Kubernetes objects. The image is the one `nginx:alpine` used for the load balancer test in _Cilium: networking, Gateway API and LoadBalancer IPs_, which ran on the Pi|Kubernetes documentation, Deployments: `https://kubernetes.io/docs/concepts/workloads/controllers/deployment/` (opened 26 Nov 2026: it says `.spec.replicas` sets how many Pods run, `.spec.selector` is how the ReplicaSet finds the Pods it manages, the selector and the Pod template's labels must both be given and must match, and a rollout starts only when `.spec.template` changes)|
|`httproute.yaml`|A Gateway API `HTTPRoute`. `parentRefs` names the Gateway, its namespace and the listener, and `hostnames` and `backendRefs` follow the examples in the Cilium issue above|Cilium issue 28186: `https://github.com/cilium/cilium/issues/28186`|
|`kustomization.yaml`|A plain Kustomize file. The top-level `namespace` puts the app's objects in `hello`|Kustomize, `kustomization` reference (see above)|

Apply and check. Run in **[DEV]**:

```bash
kubectl apply -k apps/hello

kubectl rollout status deploy/hello -n hello --timeout=120s

kubectl get pods -n hello

kubectl describe httproute hello -n hello | sed -n '/Status:/,$p'
```

Expected: the pod `1/1 Running`, and the route's parent showing `Accepted True` and `ResolvedRefs True`.

Output:
```
NAME                    READY   STATUS    RESTARTS   AGE
hello-79d7f8545-kxngf   1/1     Running   0          13s
```

```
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
```

### Step 6: Test the app

Set the two variables to your domain and address (the examples are from _Appendix: Example files filled in with the example values_), then run both `curl` commands. Never leave angle brackets in a command: a shell reads `<` as a redirection, and the command fails with a syntax error.

Run in **[DEV]**:

```bash
DOMAIN=example.com

IP=<extranal IP address>

curl -sk --resolve hello.$DOMAIN:443:$IP https://hello.$DOMAIN | grep -i "<title>"

curl -sk -o /dev/null -w "http=%{http_code}\n" --resolve hello.$DOMAIN:443:$IP https://hello.$DOMAIN
```

Expected: `<title>Welcome to nginx!</title>` and `http=200`.

```
<title>Welcome to nginx!</title>
http=200
```

A Gateway 404 has an empty body, so the second command prints the status code instead.

To open the app in a browser, the name `https://hello.<DOMAIN>` must resolve to `<INTERNAL_GATEWAY_IP>` on your LAN.

_DNS and troubleshooting_ sets that up. The staging certificate will show a warning. You switch to the production certificate once, at the end of the guide.


### Step 7: Commit and push

Everything you wrote in this chapter is a plain file, so save it to Git. Add the two folders and look at what Git is about to save.

These files contain your domain name and your Gateway address. If the repository is public, both are visible. The address cannot be reached from the internet, but it shows how your network is laid out. Decide whether you are happy with that before you push.

Run in **[DEV]**:

```bash
git status

git add infra/gateway apps/hello "docs/08 gateway and your first app.md"

git status --short
```

You should see nine new files and nothing else:

```
A  apps/hello/deployment.yaml
A  apps/hello/httproute.yaml
A  apps/hello/kustomization.yaml
A  apps/hello/ns.yaml
A  apps/hello/service.yaml
A  "docs/08 gateway and your first app.md"
A  infra/gateway/certificate.yaml
A  infra/gateway/gateway-internal.yaml
A  infra/gateway/kustomization.yaml
A  infra/gateway/ns.yaml
```

```bash
git commit -m "Add internal Gateway, wildcard certificate and hello app"

git push origin main

git status --short
```

The last command must print nothing.

## 4. Checkpoint

- [ ] **[DEV]** `kubectl get gatewayclass` shows `cilium` with `ACCEPTED True`
- [ ] **[DEV]** `kubectl get certificate -n gateway` shows `wildcard-tls` `READY True`
- [ ] **[DEV]** `kubectl get gateway -n gateway` shows `PROGRAMMED True` and your Gateway address
- [ ] The step 4 test answered `404` from `server: envoy` before the app existed
- [ ] **[DEV]** `kubectl get pods -n hello` shows one pod `Running`, and the route shows `Accepted True`
- [ ] The step 6 test printed the nginx title and `http=200`
- [ ] **[DEV]** `git status --short` prints nothing after the push

## 5. If it fails

Where to read a reason:

|Object|Where|
|---|---|
|`GatewayClass`|`kubectl describe gatewayclass cilium`, Conditions|
|`Gateway`|`kubectl describe gateway gateway-internal -n gateway`. A missing TLS Secret shows under the listener's `ResolvedRefs`|
|`HTTPRoute`|`kubectl describe httproute hello -n hello`, under Status, Parents: `Accepted` (is the Gateway valid?) and `ResolvedRefs` (does the Service exist?)|
|`Certificate`|`kubectl get certificate,certificaterequest,order,challenge -n gateway`|

|Symptom|Cause|Fix|
|---|---|---|
|`kubectl get gatewayclass` prints nothing|The Gateway API CRDs were installed after Cilium, and the operator only checks at startup|Restart the operator as in the Cilium chapter|
|The Gateway shows `AddressNotAssigned`, and its Service stays `EXTERNAL-IP <pending>`|The address in `gateway-internal.yaml` is not in the pool. In the real run it was the Pi's own address, `192.168.30.20`, which showed in the Service's `io.cilium/lb-ipam-ips` annotation. Real status, 17 Nov 2026|Put an unused address from your pool in `addresses`. Check the annotation with `kubectl describe svc cilium-gateway-gateway-internal -n gateway`, and the pool with `kubectl get ciliumloadbalancerippools`|
|The certificate stays `READY False` and its order is `errored`, with `Cannot issue for "<domain>": Domain name contains an invalid character`|A placeholder was left in `dnsNames`. Real error, 17 Nov 2026|Fix `certificate.yaml`, run the placeholder check in step 2, apply again, and delete and recreate the certificate if the order stays `errored`|
|The Gateway shows `PROGRAMMED False`, and its listener says `Invalid CertificateRef, Secret "wildcard-tls" not found`|The certificate has not been issued yet. A Gateway cannot accept an HTTPS listener without its Secret. Real status, 17 Nov 2026|Fix the certificate first. The Gateway recovers when the Secret appears|
|The Gateway shows an address other than `<INTERNAL_GATEWAY_IP>`, or `Pending`|The address is outside the pool, or already in use|Check the pool with `kubectl get ciliumloadbalancerippools`|
|The listener's `ResolvedRefs` is `False`|The TLS Secret does not exist yet, or is in another namespace|Wait for the certificate, and keep it in `gateway`|
|The route is not `Accepted`|`parentRefs` has no `namespace`, or the listener name does not match|Use `namespace: gateway` and `sectionName: https`|
|`bash: syntax error near unexpected token`, or `curl` prints nothing after a command that still has `<DOMAIN>` in it|A placeholder was left in the command, and the shell reads `<` as a redirection. A short address such as `:220` also fails, because `--resolve` needs the full IP. Real errors, 17 Nov 2026|Set `DOMAIN` and `IP` to real values and run the two `curl` commands from step 6|
|`curl` prints nothing|A Gateway 404 has no body|Print the status with `-w "%{http_code}"`|
|`ping` to the Gateway address says host unreachable|A load balancer address does not answer ICMP|Test with `curl`, or `nc -vz <INTERNAL_GATEWAY_IP> 443`|
|The name does not resolve in a browser|The device does not use a DNS server that knows the name|See _DNS and troubleshooting_|

**Next:** _Cloudflare Tunnel_.