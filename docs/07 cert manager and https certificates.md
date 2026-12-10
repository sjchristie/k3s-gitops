## 1. Goal

The cluster can get HTTPS certificates from Let's Encrypt by itself, for `<DOMAIN>` and `*.<DOMAIN>`, and you have proven it with a **staging** test certificate.

## 2. Why this chapter matters

The Gateway in a later chapter serves HTTPS, and HTTPS needs a certificate. cert-manager requests certificates, proves you own the domain, stores the result in a Kubernetes Secret and renews it before it expires.

A wildcard certificate (`*.<DOMAIN>`, one certificate for every subdomain) can only be validated with the **DNS-01 challenge**:

1. cert-manager asks Let's Encrypt for a certificate.
2. Let's Encrypt asks it to publish a TXT record at `_acme-challenge.<DOMAIN>`.
3. cert-manager creates the record through the Cloudflare API, using a token that can only edit your zone's DNS.
4. cert-manager checks the record is visible in DNS, tells Let's Encrypt, and the certificate is issued.
5. cert-manager deletes the record.

No inbound port is opened, which suits a home network.

|Object|Role|
|---|---|
|cert-manager Helm chart|The controllers and the CRDs, in the `cert-manager` namespace|
|`ClusterIssuer`|**How** to get certificates: the Let's Encrypt address, your email and the Cloudflare token|
|`Certificate`|**What** you want: the DNS names, and the Secret that holds the result|

The controller and its issuers go in **separate folders**, because a `ClusterIssuer` cannot exist until the controller has installed its CRDs.

This guide uses the Let's Encrypt **staging** service until the whole path works, and asks for a production certificate once, at the end.

Production limits failed validations and duplicate certificates, and staging has much more generous limits. Staging certificates are not trusted by browsers, which is expected.

The chart version is `v1.21.2`. _Appendix: Version compatibility and sources_ says why.

## 3. Steps

### Step 1: Create the Cloudflare API token

This token lets cert-manager add and remove TXT records. 

In your host browser:

1. Sign in at [https://dash.cloudflare.com/login](https://dash.cloudflare.com/login).
2. Click the profile icon (top right) → **Settings**.
3. Expand **API credentials** → **API tokens**.
4. Click **Create Token**. Don't use the Global API Key, since it has far too much access.
5. Next to the **Edit zone DNS** template, click **Use template**.
6. Set **Token name** to "K3s GitOps on Raspberry Pi" or something else descriptive.
7. In the **Zone policy** box, click the pencil icon.
8. Under **DNS & Zones**, tick **Read** on the **Zone** row ("Grants read access to zone management"). **DNS → Edit** is already ticked, so leave it. The counter should change from 1/12 to 2/12.
9. At the top, keep **Include → Specific zone**, then in the third dropdown select `<DOMAIN>`.
10. Scroll down. Leave **Token expiration** as "No expiration" and **Client IP address filtering** blank.
11. Click **Continue to summary** and confirm it shows `<DOMAIN>` with DNS Write and Zone Read.
12. Click **Create Token**.
13. Copy the token immediately, since it's shown only once. Don't paste it into notes, chat, or a file in your repo. If it leaks, delete it in the dashboard and create another.
14. Optional: run the `curl` command from the creation page to verify. It should return `"status":"active"`.

Do not paste the token into notes, chat or a file in your repository. If it leaks, delete it in the dashboard and create another.

### Step 2: Store the token as a Secret

Create the namespace first, then the Secret, reading the token without showing it. 

Run in **[DEV]**:

```bash
kubectl create namespace cert-manager --dry-run=client -o yaml | kubectl apply -f -

read -s CF_TOKEN

# paste the cloudflare api toke previouly created in step 1 and press enter
# nothing will be displayed on the screen (for security purposes)

kubectl create secret generic cloudflare-api-token -n cert-manager \
  --from-literal=api-token="$CF_TOKEN" --dry-run=client -o yaml | kubectl apply -f -

# Clears the token  
unset CF_TOKEN
```

Paste the token after the `read -s` line. Nothing is shown, and the Secret never touches a file. Check the token without printing it:

Run in **[DEV]**:

```bash
curl -s https://api.cloudflare.com/client/v4/user/tokens/verify \
  -H "Authorization: Bearer $(kubectl get secret cloudflare-api-token -n cert-manager -o jsonpath='{.data.api-token}' | base64 -d)" \
  | jq '.success, .result.status'
```

Expected: `true` and `"active"`, which is what a real run printed. The Secret key is `api-token`, and the issuers below must name exactly that key.

### Step 3: Create the controller files

Each block below creates one file. Copy the **whole** block, from the `cat` line down to the line that says `EOF`, and paste it into the terminal. Everything between those two lines is written into the file exactly as shown. There is no editor to open.

These scripts will create 3 files in the infra/cert-manager directory.

- kustomization.yaml
- ns.yaml
- values.yaml


Run in **[DEV]**:

```bash
mkdir -p infra/cert-manager
```

```bash
cat > infra/cert-manager/ns.yaml <<'EOF'
apiVersion: v1
kind: Namespace
metadata:
  name: cert-manager
EOF
```

Run in **[DEV]**:

```bash
cat > infra/cert-manager/values.yaml <<'EOF'
# The chart does not install the CRDs unless asked.
crds:
  enabled: true

# Check the DNS-01 TXT record against public resolvers, not the cluster's
# resolver, which on a home network can lag or never see it.
dns01RecursiveNameserversOnly: true
dns01RecursiveNameservers: "1.1.1.1:53,8.8.8.8:53"
EOF
```

Run in **[DEV]**:

```bash
cat > infra/cert-manager/kustomization.yaml <<'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ns.yaml

helmCharts:
  - name: cert-manager
    repo: https://charts.jetstack.io
    version: v1.21.2
    releaseName: cert-manager
    namespace: cert-manager
    valuesFile: values.yaml
EOF
```

These three files have no placeholders. Check that none slipped in.

Run in **[DEV]**:

```bash
grep -n "<" infra/cert-manager/*.yaml
```

It must print nothing.

List the values file under `helmCharts` as `valuesFile`, not under `resources`. A values file in `resources` fails with "accumulating resources from 'values.yaml'".

**Where these files come from.**

|File|Where it comes from|Reference|
|---|---|---|
|`ns.yaml`|A plain Kubernetes `Namespace` object. The name matches the namespace the Secret is already in|Kubernetes documentation, Namespaces: `https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/` (opened 26 Nov 2026: it says a namespace gives a scope for names, that a namespace name must be a valid RFC 1123 DNS label, and that a namespace is not itself inside a namespace. The shape `apiVersion: v1`, `kind: Namespace`, `metadata.name` is on the page `https://kubernetes.io/docs/tasks/administer-cluster/namespaces/`, also opened)|
|`values.yaml`|Each key is in the chart's own defaults, which `helm show values jetstack/cert-manager --version v1.21.2` prints after `helm repo add jetstack https://charts.jetstack.io`. In that output `crds.enabled` is `false`, `dns01RecursiveNameservers` is `""` and `dns01RecursiveNameserversOnly` is `false`. The release notes for cert-manager 1.12 say these two DNS values set the controller's `--dns01-recursive-nameservers` and `--dns01-recursive-nameservers-only` flags|The chart defaults (the command above). cert-manager 1.12 release notes: `https://www.github.com/cert-manager/cert-manager/releases/tag/v1.12.0`. The chart README, `https://artifacthub.io/packages/helm/cert-manager/cert-manager`, describes both DNS values|
|`kustomization.yaml`|The `helmCharts` list is the same as in _Storage: local OpenEBS and NFS_. The chart address is the Jetstack repository from the command above, and the version is in the appendix|Kustomize, `examples/chart.md`, read through `https://sources.debian.org/src/kustomize/5.6.0%2Bds-1/examples/chart.md`. The original is in `https://github.com/kubernetes-sigs/kustomize`|

### Step 4: Install the controller

Apply with a server-side apply, because the CRDs are large.

Run in **[DEV]**:

```bash
kustomize build --enable-helm infra/cert-manager | kubectl apply --server-side -f -

kubectl get pods -n cert-manager

kubectl get crd | grep cert-manager
```

Expected: the `cert-manager`, `cert-manager-cainjector` and `cert-manager-webhook` pods `1/1 Running`, the `startupapicheck` job `Completed`, and six CRDs.

Output
```
NAME                                      READY   STATUS      RESTARTS   AGE
cert-manager-7d94d4488f-5clkk             1/1     Running     0          23s
cert-manager-cainjector-c8785f548-8j254   1/1     Running     0          23s
cert-manager-startupapicheck-4lhkj        0/1     Completed   0          23s
cert-manager-webhook-68877cb8f5-8djhc     1/1     Running     0          23s
```

```
certificaterequests.cert-manager.io
certificates.cert-manager.io
challenges.acme.cert-manager.io
clusterissuers.cert-manager.io
issuers.cert-manager.io
orders.acme.cert-manager.io
```

`kustomize build --enable-helm` downloads the chart into a `charts/` folder inside `infra/cert-manager`. That folder is a download, not something you wrote, so it is **not committed**: the `.gitignore` from _Workstation and dev container setup_ excludes `infra/**/charts/`. Check that Git ignores it. 

Run in **[DEV]**:

```bash
git check-ignore -v infra/cert-manager/charts
```

It prints the `.gitignore` line that matches, `infra/**/charts/`. 

Check that the DNS settings reached the controller.

Run in **[DEV]**:

```bash
kubectl -n cert-manager get deploy cert-manager -o yaml | grep dns01
```

Expected: two lines.

```
        - --dns01-recursive-nameservers-only=true
        - --dns01-recursive-nameservers=1.1.1.1:53,8.8.8.8:53
```

### Step 5: Create the issuers

Each block below creates one file, in the same way as step 3.

Run in **[DEV]**:

```bash
mkdir -p infra/cert-manager-config
```

```bash
cat > infra/cert-manager-config/cluster-issuer-staging.yaml <<'EOF'
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-staging
spec:
  acme:
    server: https://acme-staging-v02.api.letsencrypt.org/directory
    email: <EMAIL>
    privateKeySecretRef:
      name: letsencrypt-staging-account-key
    solvers:
      - dns01:
          cloudflare:
            apiTokenSecretRef:
              name: cloudflare-api-token
              key: api-token
EOF
```

Run in **[DEV]**:

```bash
cat > infra/cert-manager-config/cluster-issuer-prod.yaml <<'EOF'
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: <EMAIL>
    privateKeySecretRef:
      name: letsencrypt-prod-account-key
    solvers:
      - dns01:
          cloudflare:
            apiTokenSecretRef:
              name: cloudflare-api-token
              key: api-token
EOF
```

Each issuer has one placeholder, `<EMAIL>`. 

Set the variable to a real address you own (the example is from _Your values_), replace the placeholder in **both** files, then check that none is left. 

Let's Encrypt uses the address for expiry notices.

Run in **[DEV]**:

```bash
EMAIL=you@example.com

sed -i "s|<EMAIL>|$EMAIL|" infra/cert-manager-config/cluster-issuer-staging.yaml infra/cert-manager-config/cluster-issuer-prod.yaml

grep -n "<" infra/cert-manager-config/*.yaml
```

The `grep` line must print nothing. Then create the list of files:

Run in **[DEV]**:

```bash
cat > infra/cert-manager-config/kustomization.yaml <<'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - cluster-issuer-staging.yaml
  - cluster-issuer-prod.yaml
EOF
```

List **both** issuers under `resources`, or the one you leave out silently does nothing.

- A `ClusterIssuer` belongs to the whole cluster, so it has no namespace. The Secret it refers to must be in the `cert-manager` namespace.
- `apiTokenSecretRef` is the scoped-token method. `apiKeySecretRef` with an email is the older global-key method. Do not use it.
- `privateKeySecretRef` names a Secret that cert-manager **creates** for its Let's Encrypt account key. Staging and production need separate accounts, so the names differ. It is not the Cloudflare Secret.

**Where these files come from.**

|File|Where it comes from|Reference|
|---|---|---|
|Both issuers|The structure is the cert-manager ACME issuer with a DNS-01 `cloudflare` solver. `apiTokenSecretRef` takes the Secret's `name` and `key`. The cert-manager Cloudflare page lists the token permissions used in step 1 and the error you get without Zone Read. The staging address is the one on Let's Encrypt's staging page, which also says accounts are separate per environment|cert-manager, Cloudflare DNS01 page: `https://cert-manager.io/docs/configuration/acme/dns01/Cloudflare/`. Let's Encrypt, Staging Environment: `https://letsencrypt.org/docs/staging-environment/`, read through `https://letsencrypt.org/cs/docs/staging-environment`. The production address, `https://acme-v02.api.letsencrypt.org/directory`, was seen in cert-manager issuer examples. The production address is also stated by the server itself at `https://acme-v02.api.letsencrypt.org/`, opened on 26 Nov 2026, which says the starting point is `https://acme-v02.api.letsencrypt.org/directory`. The Let's Encrypt community forum thread `https://community.letsencrypt.org/t/whats-the-lets-encrypt-url/144562` says the same. A page in Let's Encrypt's own documentation that lists it was not found|
|`kustomization.yaml`|A plain Kustomize file that lists the two manifests. It has no Helm chart|Kustomize, `kustomization` reference: `https://kubectl.docs.kubernetes.io/references/kustomize/kustomization/` (opened 26 Nov 2026: it lists `resources` (the manifests or folders to include), and `namespace` (adds the namespace to every resource))|

Apply and check.

Run in **[DEV]**:

```bash
kubectl apply -k infra/cert-manager-config --dry-run=server

kubectl apply -k infra/cert-manager-config

kubectl get clusterissuer

kubectl describe clusterissuer letsencrypt-staging | grep -A6 "Status:"
```

Expected: both issuers `READY True`, and the staging issuer's conditions say the ACME account was registered. 

Output:
```
NAME                  READY   AGE
letsencrypt-prod      True    3m46s
letsencrypt-staging   True    3m46s
```

```
Status:
  Acme:
    Last Registered Email:  <EMAIL>
  Conditions:
    Message:               The ACME account was registered with the ACME server
    Status:                True
    Type:                  Ready
```

### Step 6: Prove it with a throwaway staging certificate

Set `DOMAIN` to your domain first (the example is from _Your values_). The block below reads it, so you never edit the file text. This heredoc has no quotes around `EOF`, so the shell fills in `$DOMAIN` for you. Then check that both names are in the certificate before you wait for it.

Run in **[DEV]**:

```bash
DOMAIN=example.com

kubectl create namespace cert-test
```

```bash
kubectl apply -f - <<EOF
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: test-tls
  namespace: cert-test
spec:
  secretName: test-tls-secret
  issuerRef:
    name: letsencrypt-staging
    kind: ClusterIssuer
  dnsNames:
    - $DOMAIN
    - "*.$DOMAIN"
EOF
```

```bash
kubectl get certificate test-tls -n cert-test -o jsonpath='{.spec.dnsNames}{"\n"}'
```

The last line must print both names, for example `["example.com","*.example.com"]`.

If it shows an empty name or a literal `$DOMAIN`, delete the namespace with `kubectl delete namespace cert-test` and start again.


Run in **[DEV]**:

```bash
kubectl wait --for=condition=Ready certificate/test-tls -n cert-test --timeout=15m

kubectl get certificate,certificaterequest,order,challenge -n cert-test
```

The first command prints `certificate.cert-manager.io/test-tls condition met` when it is done. It took about six minutes in a real run. 

Straight after you create the certificate, the order and the first challenge show `pending`. A challenge can sit in `pending` with "not yet propagated" for a while, because the TXT record's TTL is 120 seconds.

Do not delete and recreate the certificate while you wait. 

Output:
```
NAME                                   READY   SECRET            AGE
certificate.cert-manager.io/test-tls   True    test-tls-secret   6m14s

NAME                                            APPROVED   DENIED   READY   ISSUER                REQUESTER                                         AGE
certificaterequest.cert-manager.io/test-tls-1   True                True    letsencrypt-staging   system:serviceaccount:cert-manager:cert-manager   6m14s

NAME                                               STATE   AGE
order.acme.cert-manager.io/test-tls-1-2573196597   valid   6m14s
```

The challenges are gone because cert-manager removes them when the order is valid.

`issuerRef.kind: ClusterIssuer` is required. It defaults to `Issuer`, and cert-manager would look for a namespaced issuer and fail. The wildcard does not cover the bare domain, so list both names.

Check who issued it, then clean up.

Run in **[DEV]**:

```bash
kubectl get secret test-tls-secret -n cert-test -o jsonpath='{.data.tls\.crt}' \
  | base64 -d | openssl x509 -noout -issuer -subject -dates -ext subjectAltName
kubectl delete namespace cert-test
```

Expected: the issuer name contains `(STAGING)`, and the subject alternative names are both `<DOMAIN>` and `*.<DOMAIN>`.

Output:
```
issuer=C = US, O = Let's Encrypt, CN = (STAGING) Ersatz Emmer YR2
subject=CN = example.com
notBefore=Nov 16 22:46:55 2026 GMT
notAfter=Jan 19 22:46:54 2027 GMT
X509v3 Subject Alternative Name: 
    DNS:*.example.com, DNS:example.com
```

The issuer name is a staging root and changes over time. Look for `(STAGING)`, not the exact name.

For debugging, the chain is: `Certificate`, `CertificateRequest`, `Order`, one `Challenge` per name, a TXT record in Cloudflare, then the challenge, the order and the certificate become `valid`.

### Step 7: Commit and push

Everything you wrote in this chapter is a plain file, so save it to Git. Add the two folders. The `charts/` folder that step 4 downloaded is ignored, so Git skips it by itself.

Two things are **not** in these folders, on purpose: the Cloudflare token and the `cloudflare-api-token` Secret. They exist only in the cluster. One thing **is** in them: the two issuer files contain your email address. If the repository is public, that address is visible. Use one you are happy to publish.

Run in **[DEV]**:

```bash
git add infra/cert-manager infra/cert-manager-config docs/07 "cert manager and https certificates.md"

git status --short
```

You should see six new files and nothing else:

```
A  infra/cert-manager-config/cluster-issuer-prod.yaml
A  infra/cert-manager-config/cluster-issuer-staging.yaml
A  infra/cert-manager-config/kustomization.yaml
A  infra/cert-manager/kustomization.yaml
A  infra/cert-manager/ns.yaml
A  infra/cert-manager/values.yaml
A  docs/07 cert manager and https certificates.md
```

_Reconstructed_: not yet run. If a `charts/` file is listed, the `.gitignore` line is missing: see _Workstation and dev container setup_. Do not commit it.

Run in **[DEV]**:

```bash
git commit -m "Add cert-manager and Let's Encrypt issuers"
git push origin main
git status --short
```

The last command must print nothing.

## 4. Checkpoint

- [ ] **[DEV]** the token check printed `true` and `"active"`
- [ ] **[DEV]** `kubectl get pods -n cert-manager` shows three pods `1/1 Running`
- [ ] **[DEV]** `kubectl get crd | grep cert-manager` lists the CRDs
- [ ] **[DEV]** `kubectl get clusterissuer` shows both issuers `READY True`
- [ ] The staging test certificate reached `READY True`, its issuer shows `(STAGING)`, and both names are listed
- [ ] The test namespace is deleted
- [ ] No token or `cloudflare-api-token` Secret is in your repository (`git status` shows nothing under `infra/` that holds a token)
- [ ] **[DEV]** `git status --short` prints nothing after the push, and no `charts/` folder was committed

## 5. If it fails

|Symptom|Cause|Fix|
|---|---|---|
|`kubectl explain clusterissuer` says no resource type|The CRDs are not installed yet|Install the controller first (step 4)|
|Kustomize says "accumulating resources from 'values.yaml'"|The values file is listed under `resources`|Reference it from `helmCharts` as `valuesFile`|
|`unknown shorthand flag: 'c' in -c`|You ran `kubectl kustomize --enable-helm`|Use `kustomize build --enable-helm`|
|An issuer shows `READY False`, and `kubectl describe clusterissuer` says `invalidContact ... unable to parse email address`|The `email` line is not a valid address. In the real run it was the `<EMAIL>` placeholder, left in one of the two files. Real error, 16 Nov 2026|Put a real address you own in that issuer's file, check both files with `grep email infra/cert-manager-config/*.yaml`, and run `kubectl apply -k infra/cert-manager-config` again|
|An issuer cannot find the Secret|The Secret is not in the `cert-manager` namespace, or its key is not `api-token`|`kubectl get secret cloudflare-api-token -n cert-manager`|
|The challenge says the token needs permission to list zones|The token lacks Zone, Zone, Read, or cert-manager picked the wrong zone name|Check the token permissions in step 1|
|The `Order` shows `errored` seconds after you create the certificate|A name in `dnsNames` is not a real domain. In the real run the first name was still the literal `<DOMAIN>`, so the order errored twice. The order's own error message was not read|Delete the certificate, then create it again with both names filled in. `kubectl describe order -n cert-test` shows the reason|
|A challenge stays `pending` for minutes|The TXT record has not propagated|Wait. Check with `dig -t TXT _acme-challenge.<DOMAIN> @1.1.1.1`|
|A challenge never finishes and the controller has no DNS flags|The two DNS values did not reach the controller|Run the `grep dns01` check in step 4|
|The production issuer is missing after `kubectl apply -k`|It is not listed under `resources`|List it|
|The staging service does not answer|It was unreachable from one home network for a few days in an earlier run|`curl https://acme-staging-v02.api.letsencrypt.org/directory`. Production works independently|

**Next:** _Gateway and your first app_.