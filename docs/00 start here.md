# Planning and accounts

**Goal:** Have everything ready (hardware, accounts, tools and a written IP plan) before you type a single build command.

**Time:** 30 to 60 minutes of work, plus waiting for your domain to become active (this can take hours).

## 1. Why this chapter matters

Most "it doesn't work" problems later trace back to skipped planning, especially IP addresses. A pool address that your router also hands out, or a node address that changes after a reboot, makes services fail silently.

You will decide every value in this chapter and write it into the table in _Start here_ (the section _Your values_). Every later chapter uses those values.

## 2. Steps

### Step 1: Check your hardware

|Item|Notes|
|---|---|
|Control plane: Raspberry Pi 5|4 GB or 8 GB. 8 GB leaves more room|
|Worker: Raspberry Pi 4 or 5|Takes load off the control plane. It is added in _Add a worker node_|
|One USB drive or SSD per Pi (about 120 GB)|Booting from USB or SSD is far more reliable than an SD card|
|Official power supply per Pi|Under-powered Pis cause random crashes|
|Wired Ethernet to your router or switch|Do not use Wi-Fi for cluster nodes|
|NAS that exports NFS (optional)|Only needed for NFS storage in _Storage: local OpenEBS and NFS_|

### Step 2: Check your workstation

You need a Linux or macOS computer, or Windows with WSL2 already set up. Install:

- **Docker**
- **Node.js** with npm (for the `devcontainer` CLI, which _Workstation and dev container setup_ installs)
- **Git**

You do not need a code editor. Check Docker, Node.js and Git work:

Run in **[HOST]**:

```bash
docker --version
node --version
git --version
```

### Step 3: Create your accounts

**GitHub (free).** Create an account and turn on two-factor sign-in. Your GitHub username is `<GITHUB_USER>`. Choose the name Git will show on your commits. This is `<GIT_NAME>`. You create the repository later, in _Workstation and dev container setup_.

**Email.** Let's Encrypt requires a real address you own. This is `<EMAIL>`. _Workstation and dev container setup_ also writes it into your Git settings, and the repository is public, so that chapter explains how to use your GitHub private address there instead.

**Cloudflare (free) with a domain.** Do this step first, because the domain can take hours to become active.

1. Add your domain to Cloudflare.
    - If you bought the domain at Cloudflare, it is added for you.
    - If you bought it elsewhere, add the site in the Cloudflare dashboard, then change the nameservers at your registrar to the two Cloudflare gives you.
2. Wait until the dashboard shows the domain as **Active**. Carry on with the other steps while you wait.
3. Make sure Cloudflare **Zero Trust** is enabled on the account. The tunnel chapter needs it. _Not yet verified: whether it asks for payment details on the free plan._

You will create the Cloudflare API token and the tunnel token later, in _cert-manager and HTTPS certificates_ and _Cloudflare Tunnel_. Do not create or write them down now.

### Step 4: Find your LAN subnet

Run the command for your system and note the network range it shows (for example, an address ending in `/24`). This is `<LAN_SUBNET>`.

Run in **[HOST]**:

```bash
ip route                  # Linux
route -n get default      # macOS
```

On Windows, run `ipconfig` and read the IPv4 address and subnet mask of your wired adapter. _Not yet verified on all systems._

All of these must be on the **same LAN**: the Pis, your workstation, the NAS, and every device that will open your apps. Cilium announces the Gateway addresses with ARP, which works only inside one network segment.

### Step 5: Choose fixed addresses for the Pis

Choose a free address on your LAN for each Pi, outside your router's DHCP range if it allows. Write them down:

- `<CP_NODE_IP>` for the control plane
- `<WORKER_IP>` for the worker

You cannot create the router reservation yet. A reservation needs the Pi's MAC address, which you can read only after the Pi has been set up and booted. You create the reservation in _Prepare the Raspberry Pis_, at first boot.

### Step 6: Choose the load-balancer pool

The pool is a block of spare addresses that Cilium gives to services. Your router must **never** hand these out.

1. Log in to your router and find its **DHCP range**.
2. Choose a block of **consecutive addresses outside that range** (or reduce the router's DHCP range so they are free). The guide needs two of them for the Gateways, and the example pool has 11.
3. Make sure no device already uses a fixed address in the block. Check your router's device list.
4. Write down:
    - `<POOL_START>` and `<POOL_END>`: the first and last address of the block. The guide writes the pool as a start and stop, so it need not line up with a CIDR block
    - `<INTERNAL_GATEWAY_IP>`: one address from the pool
    - `<EXTERNAL_GATEWAY_IP>`: a different address from the pool

Test each pool address from your workstation: an address in use will answer a ping.

Set the first three parts of the address and the last part of the first and last pool address (the values shown are examples, so use your own; the pool must be in one `/24` for this loop). The loop pings every address in the pool once and says which ones answered. Run in **[HOST]**:

```bash
PREFIX=192.168.30
FIRST=220
LAST=230
: "${PREFIX:?PREFIX is not set}" "${FIRST:?FIRST is not set}" "${LAST:?LAST is not set}"
for N in $(seq "$FIRST" "$LAST"); do
  if ping -c 1 -W 1 "$PREFIX.$N" > /dev/null 2>&1; then echo "$PREFIX.$N ANSWERED (in use)"; else echo "$PREFIX.$N silent (good)"; fi
done
```

You want **no reply** from any address: every line must end in `silent (good)`. A silent address can still belong to a device that blocks ping, which is why you also check the router's device list in step 3. _The Cilium chapter scans the whole pool again from the Pi later._

### Step 7: Choose your NAS details (only if you use NFS)

- `<NAS_IP>`: a fixed address for the NAS, on the same LAN
- `<NAS_EXPORT_PATH>`: the folder you will export over NFS for the cluster

Creating the export is covered in _Storage: local OpenEBS and NFS_. Skip this step if you will use only local storage.

### Step 8: Plan how private names resolve

Devices on your LAN must turn names such as `argocd.<DOMAIN>` into a Gateway address. Choose one method now:

- a hosts file on each device (fine for testing)
- custom DNS records in your router
- a local DNS server such as Pi-hole or AdGuard Home (`<DNS_SERVER_IP>`)

The setup itself is in _DNS and troubleshooting_. Here you only decide which method.

Names the finished guide uses, each under `<DOMAIN>` (from the chapters _More apps_ and _Monitoring_):

|Name|Used for|Reached from|
|---|---|---|
|`hello`|Test app|LAN only|
|`homepage`|Homepage dashboard|LAN only|
|`searxng`|SearXNG search|LAN only|
|`argocd`|Argo CD dashboard|LAN only|
|`grafana`|Grafana dashboards|LAN only|
|`prometheus`|Prometheus|LAN only|
|`alertmanager`|Alertmanager|LAN only|
|`demo`|A public test page|The internet, through the tunnel|

Only `demo` is public in this guide. Each public name needs its own DNS record in Cloudflare, and each private name needs a record in your local DNS.

### Step 9: Fill in the values table

Open _Start here_ and fill in the **Your value** column of _Your values_ for everything you decided above, including `<LAN_SUBNET>` and `<GIT_NAME>`. Also fill in `<TIME_ZONE>` (in the form `Area/City`). Also choose the values that are only names: `<LINUX_USER>` (the Linux user you create when imaging the Pis), `<CP_NODE_NAME>` and `<WORKER_NAME>` (the hostnames of the two Pis), `<TUNNEL_NAME>` (the name of the Cloudflare tunnel) and `<GITHUB_USER>` from step 3. Leave `<INTERFACE>` blank for now: you read it from `ip route` on the Pi. Leave the NAS rows blank if you do not use NFS.

## 3. Checkpoint

- [ ] Docker, Node.js with npm, and Git are installed and work
- [ ] You have a GitHub account with two-factor sign-in on
- [ ] Cloudflare shows your domain as **Active**, and Zero Trust is enabled
- [ ] You know your `<LAN_SUBNET>`, and the Pis, workstation and NAS are on it
- [ ] `<CP_NODE_IP>` and `<WORKER_IP>` are chosen
- [ ] The pool is outside your router's DHCP range, no pool address answers a ping, and no device in your router's list uses one
- [ ] `<NAS_IP>` and `<NAS_EXPORT_PATH>` are chosen, or you decided not to use NFS
- [ ] You chose a method for private names
- [ ] You chose the Linux user, both hostnames and the tunnel name
- [ ] The values table in _Start here_ is filled in

## 4. If it fails

| Symptom                                                   | Cause                                                                       | Fix                                                                                                               |
| --------------------------------------------------------- | --------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Cloudflare still shows the domain as pending              | Nameserver change has not propagated, or the wrong nameservers were entered | Wait, then check the registrar shows exactly the two nameservers Cloudflare gave you                              |
| Cannot find the router's DHCP range                       | Setting is under a different name                                           | Look for "DHCP", "LAN" or "address pool" in the router settings. Check its manual                                 |
| The router cannot exclude addresses from DHCP             | No such option                                                              | Shrink the DHCP range so the pool sits outside it                                                                 |
| A pool address answers a ping                             | Another device already uses it                                              | Pick a different block, or move that device                                                                       |
| No pool address answers, but a device later fights for it | The device blocks ping                                                      | Check the router's device list for the address                                                                    |
| Router has no DHCP reservation feature                    | Basic router                                                                | Set a fixed address in the Pi's operating system instead. _Prepare the Raspberry Pis_ covers the reservation step |
| `docker` or `git` is not found                            | Not installed, or not on your path                                          | Install it, then open a new terminal                                                                              |