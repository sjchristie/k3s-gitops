## 1. Goal

Make every private name in the guide (`hello.<DOMAIN>`, `argocd.<DOMAIN>` and the rest) open from the devices on your home network, and know where to look when one does not.

## 2. Why this chapter matters

A page opens only if six things in a row work. DNS is the first one, and the one the cluster cannot do for you:

1. **DNS** turns the name into the Gateway's address, `<INTERNAL_GATEWAY_IP>`
2. **The LAN** carries the request to that address. Cilium answers for it (ARP), as set up in _Cilium_.
3. **The Gateway** receives it and picks an app by the **name** the browser asked for.
4. **The route** for that name sends it to a Service.
5. **The Service** finds a ready pod.
6. **The pod** answers.

Two facts follow. First, every private name points at the **same** address, because the Gateway, not DNS, chooses the app. Second, a wrong name still reaches the Gateway and fails later, so "the page does not open" can be any of the six, and this chapter shows how to tell which.

A note on wildcards. Cloudflare has no wildcard record in this guide on purpose (see _Cloudflare Tunnel_). For private names this chapter also uses **one record per name**, not a wildcard such as `*.<DOMAIN>`. That is the guide's choice, and the reason is this chapter's own reasoning, not a tested result: a wildcard on your local DNS would also send the public name `demo.<DOMAIN>` to the internal Gateway when you test from home, and the internal Gateway has no route for it. 

Pi-hole's local records do not support wildcards anyway: a Pi-hole forum reply says they "are intentionally designed as simple HOSTS-like records" (`https://discourse.pi-hole.net/t/support-wildcards-in-local-dns-records/32098`).

## 3. Steps

### Step 1: Write down the names

These are the names the chapters create.

Private names all resolve to `<INTERNAL_GATEWAY_IP>`.

|Name|App|Chapter|Kind|
|---|---|---|---|
|`hello.<DOMAIN>`|Test app|_Gateway and your first app_|Private|
|`argocd.<DOMAIN>`|Argo CD|_Argo CD: install and first login_|Private|
|`homepage.<DOMAIN>`|Homepage|_More apps_|Private|
|`searxng.<DOMAIN>`|SearXNG|_More apps_|Private|
|`grafana.<DOMAIN>`|Grafana|_Monitoring_|Private|
|`prometheus.<DOMAIN>`|Prometheus|_Monitoring_|Private|
|`alertmanager.<DOMAIN>`|Alertmanager|_Monitoring_|Private|
|`demo.<DOMAIN>`|Public test page|_Cloudflare Tunnel_|Public: a record at Cloudflare, **no** local record|

### Step 2: Choose where the records live

Pick one place. The other devices must use it.

|Method|Good for|Cost|
|---|---|---|
|A hosts file on each device|Testing from one machine|Every device, every change. Phones cannot easily use it|
|Records in your router|Small networks, if the router supports it|Router menus differ and were not tested for this chapter|
|A local DNS server (Pi-hole, AdGuard Home)|Everything on the network|One more machine to keep running. Your DHCP must hand it out as the **only** DNS server, or some devices will ask another one and not find your names|

The last sentence is the same advice as a row of _Cloudflare Tunnel_'s troubleshooting table (the pod that restarted once with a DNS lookup error).

### Step 3: Set your values

Set these once.

Run in **[HOST]**:

```bash
DOMAIN=example.com

INTERNAL_GATEWAY_IP=192.168.30.220

DNS_SERVER_IP=192.168.0.150
```

Replace all three with your own, then check they are set. Nothing is printed when they are.

Run in **[HOST]**:

```bash
: "${DOMAIN:?DOMAIN is not set}" "${INTERNAL_GATEWAY_IP:?INTERNAL_GATEWAY_IP is not set}" "${DNS_SERVER_IP:?DNS_SERVER_IP is not set}"
```

If you do not know the Gateway address, read it from the cluster. This printed `192.168.30.220`.

Run in **[DEV]**:

```bash
kubectl get gateway gateway-internal -n gateway -o jsonpath='{.status.addresses[0].value}'; echo
```

### Step 4a: Add the records in Pi-hole

Open Pi-hole's admin page and find the page with the heading **Local DNS records**. The menu path depends on the Pi-hole version: community pages give _Local DNS → DNS Records_ for version 5 and _Settings → Local DNS Records_ for version 6, so look for the page, not the path. 

It lists the records you have and ends with two empty boxes, **Domain** and **Associated IP**, and a green plus button.

Add one record per private name from step 1, each with the Gateway address.

|Domain|IP|
|---|---|
|`alertmanager.example.com`|`192.168.30.220`|
|`argocd.example.com`|`192.168.30.220`|
|`grafana.example.com`|`192.168.30.220`|
|`hello-world.example.com`|`192.168.30.220`|
|`homepage.example.com`|`192.168.30.220`|
|`libreddit.example.com`|`192.168.30.220`|
|`nginx.example.com`|`192.168.30.220`|
|`prometheus.example.com`|`192.168.30.220`|
|`search.example.com`|`192.168.30.220`|
|`searxng.example.com`|`192.168.30.220`|

The page's own note says that adding or removing a record flushes the cache and does not need a restart of the DNS server (real text from the screen). 

### Step 4b: Or use a hosts file (instead of 4a, not as well)

A hosts file is an **alternative** to a DNS server, and it hides one: a hosts-file line is answered before any DNS server is asked. If you add these lines, the tests in step 5 can no longer show whether your DNS server has the records. 

In the real run the lines were added in the **dev container**, so the container's `getent` found all seven names while the DNS server was missing one.

A dev container's hosts file is also not your workstation's hosts file. 

Use this step only on a device that will not use a DNS server for these names. If you did both, remove the lines again (step 5 shows how).

On Linux and macOS the file is `/etc/hosts`, and on Windows it is `C:\Windows\System32\drivers\etc\hosts` (from general knowledge; not opened). The command adds one line per name and can be run once only: running it twice adds every line twice. 

Run in **[HOST]**:

```bash
for h in hello argocd homepage searxng grafana prometheus alertmanager; do echo "$INTERNAL_GATEWAY_IP $h.$DOMAIN"; done | sudo tee -a /etc/hosts
```

Expected: seven lines printed, each with your address and name.

### Step 5: Test the names

The first block asks your DNS server **directly**, so a hosts file cannot hide a missing record. Run it first. The second block asks the device's own resolver, which is what a browser normally uses.

Run in **[HOST]**:

```bash
for h in hello argocd homepage searxng grafana prometheus alertmanager; do printf "%s -> " $h; dig +short $h.$DOMAIN @$DNS_SERVER_IP; done

for h in hello argocd homepage searxng grafana prometheus alertmanager; do printf "%s -> " $h; getent hosts $h.$DOMAIN | awk '{print $1}'; done
```

Run it on the device that will open the apps, such as your workstation.

Inside the dev container you test the container's own resolver, which may not be your workstation's.

Expected: every line ends with your Gateway address. A line that ends after the arrow, with nothing, is a name that does not resolve.

If the first block is right and the second is wrong, the device is not using your DNS server.

If the first block is wrong and the second is right, a hosts-file line or another resolver is answering for it.

Output with the domain replaced.

First block, the DNS server:

```
hello -> 192.168.30.220
argocd -> 192.168.30.220
homepage -> 192.168.30.220
searxng -> 192.168.30.220
grafana -> 192.168.30.220
prometheus -> 192.168.30.220
alertmanager -> 192.168.30.220
```

Second block, the dev container's resolver, which had the hosts-file lines from step 4b:

```
hello -> 192.168.30.220
argocd -> 192.168.30.220
homepage -> 192.168.30.220
searxng -> 192.168.30.220
grafana -> 192.168.30.220
prometheus -> 192.168.30.220
alertmanager -> 192.168.30.220
```

To see why a name prints nothing, ask the DNS server for its full answer and read the status. 

Use any name from step 1 in place of `hello`. 

Run in **[HOST]**:

```bash
dig hello.$DOMAIN @$DNS_SERVER_IP | grep -E "status:|ANSWER SECTION"
```

`status: NOERROR` with an `ANSWER SECTION` means the record exists. 
`status: NXDOMAIN` means the DNS server does not know the name: the record is missing, or spelled differently. 


The first block shows that the DNS server had **no record for `hello`**: it returned nothing. After the record was added, the same block printed `192.168.30.220` on all seven lines 

The second block hid that, because of the hosts file. If you added hosts-file lines you do not want, look at them, then remove them. 

The pattern is your domain at the end of the line.

Run in **[HOST]**:

```bash
grep -n "$DOMAIN" /etc/hosts

grep -v "$DOMAIN\$" /etc/hosts > /tmp/hosts.new

sudo tee /etc/hosts < /tmp/hosts.new > /dev/null

grep -c "$DOMAIN" /etc/hosts

cat /etc/hosts
```

The `grep -c` line must print `0`, and `cat` must still show the file's other lines, such as `localhost`. The command writes the new text into the same file instead of replacing it. 

Real run in the dev container: `grep -c` printed `0`, and `cat` showed the file's other lines (`localhost`, the IPv6 lines and the container's own entry). 

`dig` is also used in _Cloudflare Tunnel_.

### Step 6: Test without DNS

This separates "DNS is wrong" from "the Gateway or the app is wrong". `--resolve` makes `curl` go straight to the Gateway address and ignore DNS.

Run in **[HOST]**:

```bash
for h in hello argocd homepage searxng grafana prometheus alertmanager; do curl -sk -o /dev/null -w "$h http=%{http_code}\n" --resolve $h.$DOMAIN:443:$INTERNAL_GATEWAY_IP https://$h.$DOMAIN/; done
```

Expected: `200` or `302` for each name, and `503` while an app is still starting. Real output, 24 Nov 2026:

```
hello http=200
argocd http=200
homepage http=200
searxng http=200
grafana http=302
prometheus http=302
alertmanager http=200
```

The same Gateway answered `grafana http=503`  Read the other codes with the table in section 4.

### Step 7: Open the names in a browser

Open `https://hello.<DOMAIN>`. The browser warns that the page is **Not secure**: the guide uses Let's Encrypt staging certificates until its last step, and a browser does not trust them (real: the browser showed "Not secure" for Argo CD and SearXNG). Accept the warning for each name.

If the name worked in step 5 and the browser still says it cannot find it, look at the browser, not the network:

- **Secure DNS (DNS over HTTPS).** A browser with this on sends its DNS questions to a public provider, which does not know your private names. Mozilla's page on the canary domain says that a network can switch the feature off for browsers that enable it by default, and that this **does not apply** to people who turned it on themselves (`https://support.mozilla.org/kb/canary-domain-use-application-dnsnet`). Turn Secure DNS off in the browser's settings, or set it to use the system's DNS. The menu names were not opened, so search the settings for "DNS".
- **Another DNS server on the device.** A second DNS server in the device's network settings, a VPN or an address from the router's IPv6 settings can answer first. The test in step 5, first block, shows what the device really uses.
- **Old lines in a hosts file.** A line from an earlier try wins over your DNS server. Remove it.
- **A cached answer.** Close and reopen the browser, and wait a minute.

### Step 8: Clean up records that point nowhere

A record for a name with no route reaches the Gateway and no app. In the list in step 4a, the routes in this cluster are the names in step 1.

Compare your list with the routes the cluster really has.

Run in **[DEV]**:

```bash
kubectl get httproute -A
```

Real output, with the domain replaced:

```
NAMESPACE    NAME           HOSTNAMES                            AGE
argocd       argocd         ["argocd.example.com"]               6d7h
hello        hello          ["hello.example.com"]                6d22h
hello        hello-public   ["demo.example.com"]                 6d21h
homepage     homepage       ["homepage.example.com"]             2d19h
monitoring   alertmanager   ["alertmanager.example.com"]         27h
monitoring   grafana        ["grafana.example.com"]              27h
monitoring   prometheus     ["prometheus.example.com"]           27h
searxng      searxng        ["searxng.example.com"]              46h
```

The seven private routes match the names in step 1, and `demo` is the public route. 

Compare with your records: the DNS server in this build holds `argocd`, `homepage`, `searxng`, `grafana`, `prometheus` and `alertmanager`, plus the four with no route, and lacks `hello`. 

In Pi-hole, add `hello.<DOMAIN>` pointing at the Gateway address, and delete the other four if you do not use them.

Delete the records that match no host name, and add the missing ones. What the Gateway answers for a name with no route was **not tested** for this chapter.


Run in **[DEV]**:

```bash
git status

git add "docs/14 DNS and troubleshooting.md"

git commit -m "Add DNS and troubleshooting document"

git push origin main

git status --short
```

The last command must print nothing. 


## 4. Finding where it breaks

Work from the top. Stop at the first test that fails. The `curl` test is the one in step 6.

|What you see|Meaning|What to do|
|---|---|---|
|Step 5, first block: a name prints nothing|The device's resolver does not know the name|Check the record (step 4a or 4b). If the second block of step 5 is right, the device is not using your DNS server: step 7, second bullet|
|Step 5 is right, and the browser says it cannot find the page|The browser is not using the system's DNS|Step 7, first bullet|
|`curl` prints `http=000`|`curl` could not connect at all. In the real run on 22 Nov 2026 this was an empty `INTERNAL_GATEWAY_IP`: the `--resolve` option had no address|Run the check in step 3. Then `kubectl get gateway -A` and look for an address|
|`curl` prints `http=404`|Usually the Gateway answered and no route matches the name. **Not seen in this build**, so confirm it|`kubectl get httproute -A`: is the name listed, spelled exactly, with the right domain?|
|`curl` prints `http=503`|The route matched and no ready pod is behind it. Real: Grafana, 23 Nov 2026|`kubectl get pods -A` shows the pod that is not `Running`, and `kubectl describe pod` shows why. See _Monitoring_|
|`curl` prints `200` or `302`, and the browser works except for a warning|Working. The warning is the staging certificate|Nothing. The last chapter switches to the production certificate|
|An Application is `OutOfSync`, `Degraded` or `Sync failed`|Argo CD's state, not the network|The three commands in section 5|

To find out whether the Gateway address is alive on the LAN, run the `curl` test from a machine that is on the same network.

A `http=000` there, with a correct address, means the address is not answering. That is Cilium's job: see _Cilium_, and `kubectl get ciliuml2announcementpolicies`, a command from that chapter.

## 5. Failures seen in this build

Each was a real failure, with its date. The chapter named has the fix.

|Message or symptom|Cause|Chapter|
|---|---|---|
|Argo CD: `HTTPRoute ... is invalid: spec.hostnames[0]: Invalid value: "searxng."` (22 Nov 2026)|A variable was empty when a `sed` ran, so the host name had nothing after the dot|_More apps_|
|`curl` printed `http=000` (22 Nov 2026)|`INTERNAL_GATEWAY_IP` was empty|_More apps_, step 12|
|An Application `OutOfSync` for days, with one old ConfigMap marked "not present in the application's source" (22 Nov 2026)|Kustomize renames a generated ConfigMap when its contents change, and apps are synced with `prune: false`|_More apps_, step 13|
|`Apply failed with 5 conflicts: conflicts with "argocd-controller"` (23 Nov 2026)|A hand `kubectl apply` of fields that Argo CD owns|_Monitoring_|
|A pod in `CrashLoopBackOff` with `Liveness probe failed ... connection refused` (23 Nov 2026)|Probably Grafana 13.3.0 starting too slowly for the chart's default probe. The cause was not established|_Monitoring_|
|`kubectl exec ... env` says `"env": executable file not found` (23 Nov 2026)|The Grafana image is "distroless": it has no shell and no `env`|Use `kubectl logs`|
|`ssh cp-01` from the Pi says `Permission denied (publickey)` (23 Nov 2026)|You were already on the Pi, and it logs in with keys only, from the dev container's key|Run the command directly on the Pi|
|`sudo: k3s: command not found` (24 Nov 2026)|`k3s` and `crictl` exist only on the Pi, and the command was run in the dev container|Run it on the Pi, in **[CP]**|
|`sed: cannot rename /etc/sedXXXXXX: Device or resource busy` when editing `/etc/hosts` in the dev container (24 Nov 2026)|The container system mounts `/etc/hosts`, and `sed -i` replaces a file by renaming. The cause is from the error text, not confirmed|This chapter, step 5: write the new text into the file with `tee`|

When an Application is not `Synced` and `Healthy`, three commands show why. 

They were used in this build. Set the Application's name and its namespace first. The example is `searxng` in the namespace `searxng`. 

Run in **[DEV]**:

```bash
APP=searxng

NS=searxng

: "${APP:?APP is not set}" "${NS:?NS is not set}"

kubectl get application $APP -n argocd -o jsonpath='{.status.operationState.phase}{"\n"}{.status.operationState.message}{"\n"}'

kubectl get application $APP -n argocd -o jsonpath='{range .status.conditions[*]}{.type}: {.message}{"\n"}{end}'

kubectl get events -n $NS --sort-by=.lastTimestamp | tail -12
```

The first command prints the result of the last sync and its error message, the second prints the conditions, and the third prints the latest events in the namespace.

`kubectl get applications -n argocd` lists every Application and its state.

## 6. Checkpoint

- [ ] **[HOST]** The check in step 3 printed nothing
- [ ] **[HOST]** Step 5, first block, ends every line with your Gateway address
- [ ] **[HOST]** Step 6 printed `200` or `302` for every name that has a running pod
- [ ] A private name opens in a browser, with the staging-certificate warning
- [ ] **[DEV]** The list from `kubectl get httproute -A` and your DNS records match, name for name
- [ ] The public name `demo.<DOMAIN>` has a record at Cloudflare and **no** local record

## 7. If it fails

|Symptom|Cause|Fix|
|---|---|---|
|`getent` is not found on macOS|It is a Linux tool|Use `dscacheutil -q host -a name hello.$DOMAIN`, or the `dig` block. _Not tested_|
|The hosts-file lines appear twice|The command was run twice|Remove the repeated lines|
|A record was added and the name still does not resolve|Another DNS server answers first, or the answer is cached|Step 7|
|Every name works from one device and none from another|The second device uses another DNS server|Check its network settings. Make your DNS server the only one your DHCP hands out|
|`dig` is not found|Not installed|Use `nslookup hello.$DOMAIN $DNS_SERVER_IP`, which gives the same answer|

**Next:** _Maintenance and backup_.