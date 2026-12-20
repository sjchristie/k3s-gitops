📖 **Architecture Series & Trade-Offs:** [blog.christiehome.work](https://blog.christiehome.work)

<div align="center">

# k3s-gitops
### Production-Style Kubernetes & GitOps on Bare-Metal ARM64 (Raspberry Pi 5)

[![Kubernetes](https://img.shields.io/badge/K3s-v1.35.10%2Bk3s1-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://k3s.io/)
[![Cilium](https://img.shields.io/badge/Cilium-1.20.4-F8C517?style=for-the-badge&logo=cilium&logoColor=black)](https://cilium.io/)
[![Argo CD](https://img.shields.io/badge/Argo%20CD-v3.4.6-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)](https://argo-cd.readthedocs.io/)
[![Gateway API](https://img.shields.io/badge/Gateway%20API-v1.6.3-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://gateway-api.sigs.k8s.io/)
[![cert-manager](https://img.shields.io/badge/cert--manager-v1.21.2-326CE5?style=for-the-badge&logo=letsencrypt&logoColor=white)](https://cert-manager.io/)
[![Cloudflare Tunnel](https://img.shields.io/badge/Cloudflare%20Tunnel-2026.10.7-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)
[![Prometheus](https://img.shields.io/badge/Prometheus-v3.16.0-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)](https://prometheus.io/)
[![Grafana](https://img.shields.io/badge/Grafana-13.3.0-F46800?style=for-the-badge&logo=grafana&logoColor=white)](https://grafana.com/)
[![OpenEBS](https://img.shields.io/badge/OpenEBS-4.6.0-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://openebs.io/)
[![Helm](https://img.shields.io/badge/Helm-4.3.1-0F1689?style=for-the-badge&logo=helm&logoColor=white)](https://helm.sh/)
[![Platform](https://img.shields.io/badge/Raspberry%20Pi-5-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white)](https://www.raspberrypi.com/)
[![OS](https://img.shields.io/badge/Ubuntu%20Server-24.04.5%20LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)](https://ubuntu.com/download/raspberry-pi)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

[Executive Summary](#executive-summary) · [Architecture](#how-the-pieces-fit) · [Tech Stack](#what-is-running) · [GitOps Strategy](#how-argo-cd-is-used) · [Repo Layout](#repository-layout) · [Status](#status) · [Runbooks & Guide](#the-guide) · [Screenshots](#screenshots) · [Security](#security)

</div>

---

## Executive Summary

A multi-node [K3s](https://k3s.io/) cluster running on Raspberry Pi 5 hardware (Ubuntu Server 24.04.5 LTS), designed to mirror production platform engineering patterns rather than default out-of-the-box tooling. Bundled networking, `kube-proxy`, load balancing, ingress, and storage are intentionally disabled and replaced with **Cilium**, **Kubernetes Gateway API**, **cert-manager**, **Cloudflare Tunnels**, **OpenEBS/NFS**, and **Argo CD**.

* **Zero-Trust Public Ingress:** Public workloads are exposed exclusively via outbound Cloudflare Tunnels—zero router port forwarding and no wildcard DNS records.
* **Split-Horizon Traffic Routing:** Separate `gateway-internal` (LAN-only via Pi-hole) and `gateway-external` entry points enforce strict network boundaries between private management tools and public apps.
* **Blast-Radius-Aware GitOps:** Core infrastructure uses manual sync without auto-pruning to prevent accidental outages, while user applications auto-sync via an Argo CD `ApplicationSet`.
* **Validated Disaster Recovery:** Full cluster teardown, bare-metal rebuild, secret restoration, and `etcd` snapshot workflows tested and verified end-to-end across a 2-node control-plane/worker topology.
* **Reproducible Tooling & Documentation:** Includes a pinned `.devcontainer` environment and 20 verified operational runbooks capturing real command outputs and troubleshooting steps.

## What is running

|Layer|Choice|What it does|
|---|---|---|
|Kubernetes|K3s `v1.35.10+k3s1`|A small, real Kubernetes on a Pi 5 (Ubuntu Server 24.04.5 LTS). The build is two nodes: a control plane and a worker. Its bundled network plugin, kube-proxy, load balancer, ingress and storage are turned off on purpose, so each is replaced|
|Networking|Cilium `1.20.4`|Pod networking, replaces kube-proxy, gives `LoadBalancer` services addresses on the home network, and implements the Gateway API|
|Entry points|Gateway API `v1.6.3`|Two Gateways: one reachable only from the LAN, one for chosen public apps|
|Certificates|cert-manager `v1.21.2`|Let's Encrypt wildcard certificate using the DNS challenge, so no inbound ports are needed|
|Public access|Cloudflare Tunnel (`cloudflared` `2026.10.7`)|Public apps are reached through an outbound connection from the cluster. No router port forwarding. One DNS record per public app, no wildcard record|
|Storage|OpenEBS `4.6.0` (hostpath) and csi-driver-nfs `v4.13.4`|Local volumes for disposable data. NFS volumes on a NAS, with `Retain`, for data that should survive a rebuild|
|GitOps|Argo CD `v3.4.6` (chart `10.2.2`)|Applies this repository to the cluster and manages itself|
|Apps|Homepage `v1.5.0`, SearXNG (a pinned dated tag)|A dashboard and a private search page, each added by putting one folder in `apps/`. Both are reachable from the LAN only|
|Monitoring|kube-prometheus-stack chart `92.22.0` (Grafana 13.3.0, Prometheus v3.16.0, Alertmanager v0.34.2)|Metrics, dashboards and alerts, on LAN-only routes. Prometheus keeps 10 days of data, capped at 12 GB|
|Private DNS|A local DNS server (Pi-hole in this guide)|One record per private name, pointing at the internal Gateway. There is no wildcard record|
|Workstation|Dev container (kubectl 1.35, Helm 4.3.1, Kustomize `v5.8.1`)|Every command in the guide runs in the same container, so the tools match the guide|

The versions are deliberately supported but not the newest, so that upgrading the cluster can be practised once the build is done.

## How the pieces fit

```mermaid
flowchart LR
    LAN["LAN client"] -->|"private DNS name"| GWI["gateway-internal<br/>LAN only"]
    NET["Internet visitor"] --> CF["Cloudflare"] -->|"tunnel (opened from the cluster)"| CFD["cloudflared"] --> GWE["gateway-external"]
    GWI --> APP["Apps"]
    GWE --> APP
    GIT["This repository"] -->|"Argo CD"| CL["K3s on a Raspberry Pi 5"]
```

A name is public only when three separate things exist: a Cloudflare DNS record, a rule in the tunnel's configuration, and an `HTTPRoute` on the external Gateway. A private app never attaches to the external Gateway.

## How Argo CD is used

- **Infrastructure** (cert-manager, the Gateway, the tunnel, storage, Argo CD itself): one hand-written Application per folder, **manual sync**, no automatic pruning. Networking, certificates and storage are risky, so a person presses sync.
- **Apps** (`hello`, `homepage`, `searxng`): one ApplicationSet watches the `apps/` folder. A new folder there becomes an Application by itself, with automatic sync and self-heal, and with pruning off.
- **Monitoring** is an infrastructure Application, so it is also synced by hand.
- **Kept outside Argo CD, on purpose:** Cilium and its address pool (a mistake there cuts the cluster off from the network), the Gateway API definitions, and the Secrets.

## Repository layout

```
k3s-gitops/
├── .devcontainer/        # dev container: the tools the guide uses
├── infra/
│   ├── cilium/           # Helm values, installed by hand (outside Argo CD)
│   ├── cilium-config/    # address pool and layer 2 policy (outside Argo CD)
│   ├── storage/          # openebs/ and csi-driver-nfs/
│   ├── cert-manager/     # the controller
│   ├── cert-manager-config/  # the certificate issuers
│   ├── gateway/          # the two Gateways and the wildcard certificate
│   ├── cloudflared/      # the tunnel
│   ├── monitoring/       # Prometheus, Grafana and Alertmanager (Helm values and routes)
│   └── argocd/           # Argo CD, its Applications and the apps ApplicationSet
└── apps/
    ├── hello/            # the first test app
    ├── homepage/         # the dashboard
    └── searxng/          # the private search page
```

Downloaded Helm charts (`infra/**/charts/`) are not committed.

## Status

|Part|State|
|---|---|
|Planning, workstation and dev container, Raspberry Pi preparation|Built and run on a Pi 5|
|K3s, Cilium, storage, cert-manager, Gateway and first app, Cloudflare Tunnel|Built and run. A public test page loaded from a phone on mobile data|
|Argo CD|Built and run. Eleven Applications are `Synced` and `Healthy`: eight infrastructure Applications and three apps|
|More apps (Homepage, SearXNG)|Built and run from real output|
|Monitoring (Prometheus, Grafana, Alertmanager)|Built and run. Disk wait on the USB stick is still being measured, so the chapter has open items|
|DNS and troubleshooting|Built and run for the Pi-hole records, `dig`, `curl --resolve` and the browser. The router and macOS steps have not been run|
|Maintenance and backup|etcd snapshots, copying a snapshot off the Pi, and backing up the Secrets that are not in Git have been run. A snapshot **restore** has not been run|
|Worker node|A second Pi was joined as an agent on 25 Nov 2026 and reached `Ready`, so the cluster has two nodes|
|Teardown and rebuild|Built and run. The second teardown and rebuild on 1 Dec 2026 ended with all eleven Applications `Synced` and `Healthy`|
|Upgrading the cluster|Draft, never run|

Known limits of the current build:

- The public test page has no login. Put Cloudflare Access in front of anything real before publishing it.

## The guide

The guide is a set of Markdown chapters. Every chapter has the same four parts: **Why** (the idea in plain words), **Steps** (exact commands), **Checkpoint** (how to prove it worked) and **If it fails** (a troubleshooting table). Output copied from a real run is marked as real, with the date. Anything not yet run is marked **Reconstructed**.

The chapters live in the [`docs`](docs/) folder. Read them in this order:

1. [Start here](docs/00%20start%20here.md)
2. [Planning and accounts](docs/01%20planning%20and%20accounts.md)
3. [Workstation and dev container setup](docs/02%20-%20workstation%20and%20devcontainer.md)
4. [Prepare the Raspberry Pis](docs/03%20-%20prepare%20the%20Raspberry%20Pis.md)
5. [Install K3s and connect kubectl](docs/04%20install%20k3s%20and%20connect%20kubectl.md)
6. [Cilium: networking, Gateway API and LoadBalancer IPs](docs/05%20cilium%20networking.md)
7. [Storage: local OpenEBS and NFS](docs/06%20storage%20local%20OpenEBS%20and%20NFS.md)
8. [cert-manager and HTTPS certificates](docs/07%20cert%20manager%20and%20https%20certificates.md)
9. [Gateway and your first app](docs/08%20gateway%20and%20your%20first%20app.md)
10. [Cloudflare Tunnel](docs/09%20cloudflare%20tunnel.md)
11. [Argo CD: install and first login](docs/10%20Argo%20CD%20install%20and%20first%20login.md)
12. [Argo CD: GitOps takes over](docs/11%20Argo%20CD%20GitOps%20takes%20over.md)
13. [More apps](docs/12%20more%20apps.md)
14. [Monitoring: Prometheus, Grafana and Alertmanager](docs/13%20monitoring.md)
15. [DNS and troubleshooting](docs/14%20DNS%20and%20troubleshooting.md)
16. [Maintenance and backup](docs/15%20maintenance%20and%20backup.md)
17. [Worker node](docs/16%20worker%20node.md)
18. [Teardown and rebuild](docs/17%20Teardown%20and%20rebuild.md)
19. [Upgrading the cluster](docs/18%20Upgrading%20the%20cluster.md) (draft, not yet run)
20. [Add services to the Homepage dashboard](docs/19%20Add%20services%20to%20the%20Homepage%20dashboard.md)

Appendices: [example files filled in](docs/Appendix%20example%20files.md), [Hubble relay and UI](docs/appendix%20hubble%20relay%20and%20ui.md), [Raspberry Pi LED behaviour](docs/Appendix%20pi%20led%20behaviour.md), [remove the dev container](docs/appendix%20remove%20the%20dev%20container.md), [version compatibility and sources](docs/appendix%20version%20compatibility%20and%20sources.md).

## Screenshots

![Argo CD showing all eleven Applications Synced and Healthy](images/argocd-applications.png)

![The Homepage dashboard listing the cluster's services](images/homepage-dashboard.png)

![A Grafana dashboard showing node metrics from the cluster](images/grafana-dashboard.png)

## Security

- No secret is in this repository: no API tokens, tunnel credentials, `cert.pem`, kubeconfig or passwords. The `.gitignore` excludes them.
- Four Secrets are created by hand with `kubectl` and are not managed by Argo CD: the tunnel credentials, the Cloudflare API token, `searxng-secret` and `grafana-admin`. A rebuild means creating them again. The chapter _Maintenance and backup_ shows how to back them up, encrypted and outside the repository.
- An etcd snapshot holds every Secret in readable form, because this build does not turn on Secrets encryption. Keep snapshots out of the repository and store them encrypted.
- Exposing a home cluster to the internet carries risk. Cloudflare terminates the traffic and can see it. Only chosen apps are published, one DNS record each.

## Credit

The design follows [`mitchross/k3s-argocd-starter`](https://github.com/mitchross/k3s-argocd-starter), used for reading only. This repository is released under the [MIT licence](LICENSE).
