# Workstation and dev container setup

## 1. Goal

A terminal-only toolbox container. Everything except flashing the Pis and building the container runs **inside** it.

- The host provides Docker, Git, the `devcontainer` CLI and one SSH key (`~/.ssh/pi_key`).
- **No VS Code and no GUI apps.** You work through `devcontainer exec`, with **k9s** in the terminal.
- State that must survive rebuilds (kubeconfig, Cloudflare credentials, GitHub login) lives in **Docker volumes**, not host folders, so the host stays clean.
- The container has a **fixed name**, `k3s-gitops`, so you never deal with a random Docker name.

Before you start, replace every `<PLACEHOLDER>` in the files below with your value from _Your values_ in _Start here_. The build does not substitute them for you.

## 2. Tools in the container

When this chapter is finished, these tools are available inside the container.

|Tool|Gives you|How it gets there|
|---|---|---|
|`kubectl` 1.35|Every cluster command. Its built-in Kustomize (`v5.7.1`) cannot render Helm charts when Helm is version 4|Dev container feature|
|`helm` 4.3.1|Cilium, cert-manager and monitoring|Dev container feature|
|`kustomize` 5.8.1|`kustomize build --enable-helm`, which renders a Helm chart the way Argo CD does. This is the first Kustomize release with Helm 4 support|`post-create`|
|`git`|Commits and pushes|Dev container feature|
|`gh`|GitHub login and repository creation|Dev container feature|
|`cloudflared` 2026.10.7|`cloudflared tunnel login` and tunnel creation. The same version as the tunnel's container image|`post-create`|
|`k9s`|A terminal view of the cluster|`post-create`|
|`dig`|Testing which DNS server knows a name|`post-create` (`dnsutils`)|
|`ping`|Reaching the DNS server and nodes|`post-create` (`iputils-ping`)|
|`nc`|Testing a port, since load balancer addresses do not answer ping|`post-create` (`netcat-openbsd`)|
|`python3` with `yaml`|The "every namespaced object has a namespace" render check|`post-create` (`python3-yaml`)|
|`jq`|Reading Argo CD and Prometheus JSON|Already in the base image|
|`openssl`|Reading a certificate's issuer and dates|Already in the base image|
|`curl`|Downloading files and applying manifests from a URL|Already in the base image|
|`vim`|Editing a file later, inside the container|`post-create` (`vim`)|

The base image items were checked against the build log of a fresh build. If you switch to a different base image, add `jq`, `openssl` and `curl` to the `apt-get install` line in `post-create`.

## 3. Steps

### Step 1: Host prerequisites

The commands assume a Linux shell: Linux, macOS, or WSL2 on Windows. Only Linux has been used so far. _Not verified on macOS or WSL2._

Install Docker, Node.js with npm, Git and OpenSSH with your system's package manager. Your user must be able to run Docker without `sudo`.

Run in **[HOST]**:

```bash
docker ps
```

This should print a table (empty is fine), not a permission error.

Install the dev container CLI:

Run in **[HOST]**:

```bash
npm install -g @devcontainers/cli

devcontainer --version
```

Create the SSH key the Pis will trust (one key for both Pis). An empty passphrase is acceptable for a lab. If you add one later, use `ssh-agent`.

Run in **[HOST]**:

```bash
ssh-keygen -t ed25519 -C "workstation-to-pi" -f ~/.ssh/pi_key
```

Check it:

Run in **[HOST]**:

```bash
ls -la ~/.ssh/pi_key*

cat ~/.ssh/pi_key.pub
```

`pi_key` should be `-rw-------`, `pi_key.pub` should be `-rw-r--r--`, and the public key should be one line starting with `ssh-ed25519`. The key must exist **before** you build the container, because the build mounts it.

You also need a browser on the host. `cloudflared tunnel login` prints a URL that you open there, in _Cloudflare Tunnel_.

### Step 2: Create the project folder

You build everything by hand, in a plain local folder, and save it to a repository as you go.

Steps 2 to 4 run in **[HOST]**, because the container is built from the files you create here and does not exist yet. From step 5 on, everything runs in the container, including creating and editing files.

Each file below is created by one block. Copy the **whole** block, from the `cat` line down to the line that says `EOF`, and paste it into the terminal. Everything between those two lines is written into the file exactly as shown. There is no editor to open.

Run in **[HOST]**:

```bash
mkdir -p ~/projects/k3s-gitops && cd ~/projects/k3s-gitops

git init -b main

mkdir -p .devcontainer infra apps docs/images
```

**Added: a `.gitignore` before your first commit**, so a token or a tunnel credential can never be committed. The `!` line keeps the devcontainer file, which `*.json` would otherwise hide.

The last line keeps downloaded Helm charts out of Git: later chapters run `kustomize build --enable-helm`, which downloads each chart into a `charts/` folder inside the app's folder.

Run in **[HOST]**:

```bash
cat > .gitignore <<'EOF'
*.json
!.devcontainer/devcontainer.json
*creds*
*.pem
*kubeconfig*
.env
infra/**/charts/
EOF
```

Any other JSON you want to commit needs its own `!` line. **Never commit `tunnel-creds.json`** or anything from `~/.cloudflared`. Run `git status` before every commit.

The GitHub repository is created in step 8. You only need it by _Argo CD: GitOps takes over_, when Argo CD starts reading from it.

### Step 3: `.devcontainer/devcontainer.json`

Run in **[HOST]**:

```bash
cat > .devcontainer/devcontainer.json <<'EOF'
{
  "name": "K3s GitOps",
  "image": "mcr.microsoft.com/devcontainers/base:ubuntu-24.04",

  "runArgs": ["--name", "k3s-gitops", "--dns", "<DNS_SERVER_IP>", "--dns", "1.1.1.1"],

  "features": {
    "ghcr.io/devcontainers/features/kubectl-helm-minikube:1": {
      "version": "1.35",
      "helm": "4.3.1",
      "minikube": "none"
    },
    "ghcr.io/devcontainers/features/git:1": {},
    "ghcr.io/devcontainers/features/github-cli:1": {}
  },

  "postCreateCommand": "bash .devcontainer/post-create",

  "mounts": [
    "source=k3s-kubeconfig,target=/home/vscode/.kube,type=volume",
    "source=k3s-cloudflared,target=/home/vscode/.cloudflared,type=volume",
    "source=k3s-gh-config,target=/home/vscode/.config/gh,type=volume",
    "source=${localEnv:HOME}/.ssh/pi_key,target=/home/vscode/.ssh-host/pi_key,type=bind,readonly",
    "source=${localEnv:HOME}/.ssh/pi_key.pub,target=/home/vscode/.ssh-host/pi_key.pub,type=bind,readonly"
  ],

  "appPort": ["127.0.0.1:8080:8080"],
  "remoteUser": "vscode"
}
EOF
```

The file contains one placeholder, `<DNS_SERVER_IP>`. Set the variable to your DNS server's address (the example value is from _Your values_), replace the placeholder, then check that none is left.

Run in **[HOST]**:

```bash
DNS_SERVER_IP=192.168.0.150

sed -i "s/<DNS_SERVER_IP>/$DNS_SERVER_IP/" .devcontainer/devcontainer.json

grep -n "<" .devcontainer/devcontainer.json
```

The `sed` line replaces the placeholder in the file. The `grep` line must print nothing.

|Setting|Purpose|
|---|---|
|`name`|The label shown by dev container tools. It is not the Docker container name|
|`runArgs` `--name`|Gives the Docker container the fixed name `k3s-gitops`, for `docker stop` and `docker logs`. Without it Docker picks a random name such as `quirky_hopper`|
|`runArgs` `--dns`|Your local DNS server first, a public fallback second (see below)|
|`kubectl-helm-minikube`|Installs the tools. The option `version` sets `kubectl` (pinned to 1.35), `helm` sets Helm (pinned to 4.3.1), and `"minikube": "none"` skips minikube. There is no option called `kubectl`. Helm is needed for `kustomize build --enable-helm`|
|`github-cli`|Sign in once with `gh` and push to your repository|
|`k3s-kubeconfig` volume|Keeps `~/.kube/config` across rebuilds without touching the host|
|`k3s-cloudflared` volume|Keeps the Cloudflare `cert.pem` and tunnel credentials across rebuilds|
|`k3s-gh-config` volume|Keeps your GitHub CLI login across rebuilds|
|`pi_key` bind mounts (read-only)|Only the one key the Pis trust is exposed, not all of `~/.ssh`|

**Private DNS names.** The container resolves your private app names only if it asks your local DNS server first. The `1.1.1.1` entry is used only when the first server does not answer, so keep your own server first. If it is down, public names still work after a delay per lookup, but private names fail. Swap `1.1.1.1` for any public resolver you prefer. After the build, `cat /etc/resolv.conf` inside the container should show both servers, yours first. |`appPort`|Publishes port 8080 to `localhost` on the host only (not the LAN), for the Argo CD UI port-forward| |`remoteUser: vscode`|The username baked into the base image. It has nothing to do with the VS Code editor|

### Step 4: `.devcontainer/post-create`

Run in **[HOST]**:

```bash
cat > .devcontainer/post-create <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

ARCH=$(dpkg --print-architecture)   # amd64 or arm64

echo "==> Fix ownership of volume mount points..."
sudo chown -R vscode:vscode ~/.kube ~/.cloudflared ~/.config

echo "==> SSH key + config..."
mkdir -p ~/.ssh && chmod 700 ~/.ssh
cp /home/vscode/.ssh-host/pi_key     ~/.ssh/pi_key
cp /home/vscode/.ssh-host/pi_key.pub ~/.ssh/pi_key.pub
chmod 600 ~/.ssh/pi_key && chmod 644 ~/.ssh/pi_key.pub
cat > ~/.ssh/config <<'CFG'
Host <CP_NODE_NAME>
    HostName <CP_NODE_IP>
    User <LINUX_USER>
    IdentityFile ~/.ssh/pi_key
    IdentitiesOnly yes
    StrictHostKeyChecking accept-new

Host <WORKER_NAME>
    HostName <WORKER_IP>
    User <LINUX_USER>
    IdentityFile ~/.ssh/pi_key
    IdentitiesOnly yes
    StrictHostKeyChecking accept-new
CFG
chmod 600 ~/.ssh/config

echo "==> Git name, email and GitHub sign-in helper..."
git config --global user.name  "<GIT_NAME>"
git config --global user.email "<EMAIL>"
gh auth setup-git --hostname github.com --force

echo "==> cloudflared..."
CLOUDFLARED_VERSION=2026.10.7
curl -L --fail -o /tmp/cloudflared.deb "https://github.com/cloudflare/cloudflared/releases/download/${CLOUDFLARED_VERSION}/cloudflared-linux-${ARCH}.deb"
sudo dpkg -i /tmp/cloudflared.deb && rm /tmp/cloudflared.deb

echo "==> k9s..."
curl -L --fail -o /tmp/k9s.tgz "https://github.com/derailed/k9s/releases/latest/download/k9s_Linux_${ARCH}.tar.gz"
sudo tar xzf /tmp/k9s.tgz -C /usr/local/bin k9s && rm /tmp/k9s.tgz

echo "==> kustomize..."
KUSTOMIZE_VERSION=5.8.1
curl -L --fail -o /tmp/kustomize.tgz "https://github.com/kubernetes-sigs/kustomize/releases/download/kustomize%2Fv${KUSTOMIZE_VERSION}/kustomize_v${KUSTOMIZE_VERSION}_linux_${ARCH}.tar.gz"
sudo tar xzf /tmp/kustomize.tgz -C /usr/local/bin kustomize && rm /tmp/kustomize.tgz

echo "==> Tools used by the build chapters..."
sudo apt-get update
sudo apt-get install -y dnsutils iputils-ping netcat-openbsd python3-yaml vim

echo "==> Done."
EOF
```

The file contains placeholders for your node names, addresses and Linux user. Set the variables to your values (the example values are from _Your values_), replace the placeholders, then check that none is left.

Run in **[HOST]**:

```bash
CP_NODE_NAME=cp-01

CP_NODE_IP=192.168.30.20

LINUX_USER=kubeadmin

sed -i \
  -e "s/<CP_NODE_NAME>/$CP_NODE_NAME/g" \
  -e "s/<CP_NODE_IP>/$CP_NODE_IP/g" \
  -e "s/<LINUX_USER>/$LINUX_USER/g" \
  .devcontainer/post-create
```

The file also holds your Git name and email. Git writes them into every commit, and this repository is public, so anyone can read them. If you prefer, use your GitHub private address as the email (in your GitHub email settings it looks like `ID+your-github-user@users.noreply.github.com`). Use `|` between the parts, because a name or an address can contain other characters. Check that neither variable is empty, because an empty variable leaves no `<` behind and the `grep` below could not catch it.

Run in **[HOST]**:

```bash
GIT_NAME="Your Name"

EMAIL=you@example.com

: "${GIT_NAME:?GIT_NAME is not set}" "${EMAIL:?EMAIL is not set}"

sed -i \
  -e "s|<GIT_NAME>|$GIT_NAME|g" \
  -e "s|<EMAIL>|$EMAIL|g" \
  .devcontainer/post-create
```

`Your Name` and `you@example.com` are examples from _Your values_. Use your own.

If you build a worker node, replace its two placeholders the same way. If you build **one node only**, delete the worker block instead. The first command below does that, and the second replaces the worker placeholders. Run only the one that fits.

Run in **[HOST]**, with a worker:

```bash
WORKER_NAME=wrk-01

WORKER_IP=192.168.30.21

sed -i \
  -e "s/<WORKER_NAME>/$WORKER_NAME/g" \
  -e "s/<WORKER_IP>/$WORKER_IP/g" \
  .devcontainer/post-create
```

Run in **[HOST]**, with one node only:

```bash
sed -i '/^Host <WORKER_NAME>/,/^    StrictHostKeyChecking accept-new$/d' .devcontainer/post-create
```

Then check that no placeholder is left. The pattern looks for a name in capitals between angle brackets, because the file also contains `<<` as part of the `cat` command, which is not a placeholder.

Run in **[HOST]**:

```bash
grep -n "<[A-Z_]*>" .devcontainer/post-create
```

It must print nothing.

Run in **[HOST]**:

```bash
chmod +x .devcontainer/post-create
```

This step is optional. The dev container runs the file with `bash .devcontainer/post-create`, which does not need the executable permission or a `.sh` extension. The file has no extension because Linux decides how to run a file from its permissions and its first line (`#!/usr/bin/env bash`), not from its name.

**The Git lines in `post-create`.** A rebuild deletes the container, and the global Git settings (`~/.gitconfig`) live in the container, not in a saved volume. Before this step existed, a rebuild lost your name, your email and the sign-in helper, and `git push` stopped at `Username for 'https://github.com':` (real error, 21 Nov 2026). The three lines put them back every time the container is created:

|Line|What it does|
|---|---|
|`git config --global user.name`, `user.email`|Sets the author of your commits|
|`gh auth setup-git --hostname github.com --force`|Makes Git use the GitHub CLI as its credential helper for `github.com`. The `gh` manual page for `setup-git` (opened 26 Nov 2026) says the plain command fails with an error when no host is logged in, which is the case on the very first build, before step 7. `--hostname` names one host, and `--force` sets it up even if the host is not logged in yet. The helper reads the token from the `k3s-gh-config` volume when Git needs it, so after step 7 it works, and after a rebuild it works at once|

### Step 5: Build and enter the container

Run in **[HOST]**:

```bash
cd ~/projects/k3s-gitops
devcontainer up --workspace-folder .
devcontainer exec --workspace-folder . bash
```

Your repository is mounted inside the container at `/workspaces/k3s-gitops`, so edits are saved on the host. From here on, commands tagged **[DEV]** run in this shell.

#### Rebuilding the container

`devcontainer.json` and `post-create` run only when a container is **created**. After you change either file, rebuild, or the change is not applied: plain `devcontainer up` reuses the container that already exists.

A rebuild deletes the container and builds a new one, so every tool is installed again, and `post-create` sets your Git name, email and sign-in helper again. Your repository folder and the three Docker volumes (kubeconfig, Cloudflare login, GitHub login) are kept.

Run it in a terminal on your workstation, **not** inside the container, because the rebuild deletes the container you would be typing in. If you are inside it, type `exit` first.

Run in **[HOST]**:

```bash
cd ~/projects/k3s-gitops
devcontainer up --workspace-folder . --remove-existing-container
devcontainer exec --workspace-folder . bash
```

The first command removes the old container and builds the new one. The second opens a shell in it. Then run the tool checks from step 6 again.

### Step 6: First-run setup inside the container

Run in **[DEV]**:

```bash
sudo apt update

sudo apt upgrade -y
```

Check the tools:

Run in **[DEV]**:

```bash
kubectl version --client

helm version

k9s version

cloudflared --version

kustomize version

vim --version | head -1
```

Expected output.

```text
Client Version: v1.35.10
Kustomize Version: v5.7.1
version.BuildInfo{Version:"v4.3.1", GitCommit:"c0d08d0d6d9424d4a14febb5e8a3e51b0dd00dff", GitTreeState:"clean", GoVersion:"go1.27.2", KubeClientVersion:"v1.37"}
 ____  __ ________       
|    |/  /   __   \______
|       /\____    /  ___/
|    \   \  /    /\___  \
|____|\__ \/____//____  /
         \/           \/ 

Version:    v0.51.0
Commit:     558caafe7ba067467de46b320cc22ef11fef9c34
Date:       2026-06-06T14:04:25Z
cloudflared version 2026.10.7 (built 2026-10-30-17:05 UTC)
v5.8.1
VIM - Vi IMproved 9.1 (2024 Jan 02, compiled Aug 24 2026 22:13:04)
```

What each part means:

- `kubectl` should print `v1.35.x`. If it prints another version, check that `.devcontainer/devcontainer.json` uses the option name `version` (not `kubectl`), then rebuild the container.
- The `Kustomize Version: v5.7.1` line belongs to `kubectl`, which carries its own copy. It is not the one you use for Helm charts. The line that says `v5.8.1` further down is the standalone Kustomize, and that is the one every chapter uses.
- `KubeClientVersion: v1.37` is the library Helm was built with. It is not your `kubectl`.
- `k9s version` prints a logo before the version lines. Its version can differ for you, because it is downloaded as the latest release.
- `cloudflared` prints the pinned version, `2026.10.7`.
- The Vim version and build date can differ for you. Any Vim 9 is fine.

### Step 7: Sign in to GitHub

Run in **[DEV]**:

```bash
gh auth login
```

Answer the four questions like this:

|Question|Answer|
|---|---|
|Where do you use GitHub?|`GitHub.com`|
|How would you like to authenticate GitHub CLI?|`Login with a web browser`|
|What is your preferred protocol for Git operations on this host?|`HTTPS`|
|Authenticate Git with your GitHub credentials?|`Yes`|

Expected output, copied from a real run (your code and username will differ):

```text
? Where do you use GitHub? GitHub.com
! Did you know that expiring tokens can be requested with --expiring? Read more at https://gh.io/gh-expiring-tokens
? How would you like to authenticate GitHub CLI? Login with a web browser
? What is your preferred protocol for Git operations on this host? HTTPS
? Authenticate Git with your GitHub credentials? Yes

! Failed to copy one-time code to clipboard
  No clipboard utilities available. Please install xsel, xclip, wl-clipboard or Termux:API add-on for termux-clipboard-get/set.
! First copy your one-time code: XXXX-XXXX
Press Enter to open https://github.com/login/device in your browser...
! Failed opening a web browser at https://github.com/login/device
  exec: "xdg-open,x-www-browser,www-browser,wslview": executable file not found in $PATH
  Please try entering the URL in your browser manually
✓ Authentication complete.
- gh config set -h github.com git_protocol https
✓ Configured git protocol
! Authentication credentials saved in plain text
✓ Logged in as <GITHUB_USER>
```

What to do when you see the one-time code:

1. Write down the code. Both `!` warnings about the clipboard and the browser are expected, because the container has neither.
2. Press Enter.
3. On your workstation, open `https://github.com/login/device` in a browser, enter the code, sign in if asked, and approve the request.
4. Go back to the terminal and wait for `Authentication complete`. The last line shows your username.

The name, the email and the sign-in helper were already set by `post-create` in step 4, so nothing more is needed. Check them.

Run in **[DEV]**:

```bash
git config --global user.name

git config --global user.email

git config --global --get-all credential.https://github.com.helper

gh auth status
```

Expected: your name, your email, two helper lines (the first is empty, the second ends in `gh auth git-credential`; that is how `gh` writes it, seen in the scratch test), and `Logged in to github.com`. _Reconstructed: the exact `gh auth status` wording is not recorded._ GitHub does not accept passwords for Git over HTTPS, and the helper is what lets `git push` use your login.

#### What `gh auth login` stores, and where

**On GitHub.** The login creates an authorization for the GitHub CLI on your account: a token that lets `gh` make API requests as you. You can view or remove it in your GitHub account under Settings, then Applications, then Authorized OAuth Apps. No files from your computer or this repository are uploaded when you log in. _Reconstructed: the Settings path is not verified._

**In the container.** The token is written without encryption to `~/.config/gh/hosts.yml`. That is what the warning "Authentication credentials saved in plain text" means. The folder is the Docker volume `k3s-gh-config`, so the token survives a rebuild and is not part of your repository. Anyone who can read that volume can use the token, so keep your Docker host to yourself. To remove the token, run **[DEV]** `gh auth logout`, or delete the volume (see _Appendix: Remove the dev container and clean up_).

Logging in does not push, pull or change any of your files. `gh` uses the token only when you run commands such as `gh repo create` or `git push`.

### Step 8: Save the project to a new GitHub repository

Run in **[DEV]**:

```bash
GITHUB_USER=your-github-user

: "${GITHUB_USER:?GITHUB_USER is not set}"

git status

git add -A && git commit -m "Initial commit"

gh repo create "$GITHUB_USER/k3s-gitops" --public --source=. --remote=origin --push
```

`your-github-user` is the example from _Your values_. Use your own GitHub user name.

Check `git status` first: nothing secret should be staged. The last command creates a new, empty repository and pushes your folder to it.

Expected output of the last command, copied from a real run (the object counts can differ):

```text
✓ Created repository <GITHUB_USER>/k3s-gitops on github.com
  https://github.com/<GITHUB_USER>/k3s-gitops
✓ Added remote https://github.com/<GITHUB_USER>/k3s-gitops.git
...
branch 'main' set up to track 'origin/main'.
✓ Pushed commits to https://github.com/<GITHUB_USER>/k3s-gitops.git
```

**Make it public.** Argo CD clones over plain HTTPS with no credentials, so a private repository does not sync unless you add a repository credential in Argo CD. Public also means everything in it is visible, so keep your email address and internal details in mind.

After the push, check that nothing is left uncommitted.

Run in **[DEV]**:

```bash
git status --short
```

It must print nothing. From then on, commit and `git push origin main` as you build each chapter.

## 4. What persists and what does not

|Item|Survives a rebuild?|Where it lives|
|---|---|---|
|Repository files and `.devcontainer/`|Yes|The host folder, bind-mounted into the container|
|Kubeconfig (`~/.kube`)|Yes|Docker volume `k3s-kubeconfig`|
|Cloudflare `cert.pem` and tunnel credentials|Yes|Docker volume `k3s-cloudflared`|
|GitHub CLI login|Yes|Docker volume `k3s-gh-config`|
|Global Git settings: name, email and the sign-in helper (`~/.gitconfig`)|The file itself, no. `post-create` writes it again on every build|The container filesystem. The values are written into `post-create` in step 4. The helper works after a rebuild because the GitHub login is in a volume|
|Installed tools, shell history, anything else|No|The container filesystem, recreated by `post-create`|

The volumes survive a container rebuild, but **not** deleting them with `docker volume rm`. Deleting them removes the kubeconfig and Cloudflare credentials, and you must create them again.

## 5. Everyday commands

Run in **[HOST]**:

```bash
# enter the running container
devcontainer exec --workspace-folder . bash

# rebuild from scratch (keeps volumes)
devcontainer up --workspace-folder . --remove-existing-container

# stop without deleting
docker stop k3s-gitops

# restart a stopped container
devcontainer up --workspace-folder .
```

To check which shell you are in:

```bash
test -f /.dockerenv && echo CONTAINER || echo HOST
```

## 6. Checkpoint

_Reconstructed. Run these after the build._

- [ ] **[HOST]** `docker ps --filter name=k3s-gitops --format '{{.Names}}'` prints `k3s-gitops`
- [ ] **[DEV]** `test -f /.dockerenv && echo CONTAINER || echo HOST` prints `CONTAINER`
- [ ] **[DEV]** `kubectl version --client` prints `v1.35.x`
- [ ] **[DEV]** `helm version` prints `v4.3.1`, `kustomize version` prints `v5.8.1`, and `k9s version` prints a version and `cloudflared --version` prints `2026.10.7`
- [ ] **[DEV]** `dig -v`, `jq --version` and `nc -h` each run without "command not found"
- [ ] **[DEV]** `cat /etc/resolv.conf` shows both DNS servers, yours first
- [ ] **[DEV]** `ssh -G <CP_NODE_NAME> | grep -E '^(hostname|user) '` shows your node address and Linux user
- [ ] **[DEV]** `gh auth status` shows you are logged in
- [ ] **[DEV]** `git config --global user.name` and `git config --global user.email` print your name and your email
- [ ] **[DEV]** `git status` shows branch `main` and nothing secret staged, the repository exists on GitHub, and `git status --short` prints nothing after the push
- [ ] **[DEV]** `vim --version | head -1` prints a version

## 7. If it fails

|Symptom|Fix|
|---|---|
|After a rebuild, `git push` stops at `Username for 'https://github.com':`, or a commit has the wrong author|This happened on 21 Nov 2026 with the first version of this chapter, because the global Git settings were not saved. `post-create` now sets them. If your container was built **before** that step existed, run the three lines by hand in **[DEV]**: `git config --global user.name "Your Name"`, `git config --global user.email "you@example.com"` (your own values) and `gh auth setup-git`. If `gh auth status` says you are not logged in, run `gh auth login` first (GitHub.com, HTTPS). A commit with the wrong author can be fixed with `git commit --amend --reset-author --no-edit`|
|`kubectl version --client` prints the wrong version|The feature option for `kubectl` is `version`. A key named `kubectl` is silently ignored|
|`git push` asks for a password|Run `gh auth setup-git` again|
|`gh auth login` says it cannot copy the code or open the browser|Expected in a container. Open `https://github.com/login/device` on your workstation and type the code shown|
|`container name "/k3s-gitops" is already in use`|Run `docker rm k3s-gitops`, or rebuild with `--remove-existing-container`|
|`devcontainer: command not found`|Check that `npm install -g @devcontainers/cli` succeeded and that npm's global bin directory is on your `PATH`|
|Build fails with an error about a missing `pi_key` path|Create the key in step 1 first. The build mounts it. _Reconstructed_|
|`permission denied` from Docker|Add your user to the `docker` group, then log out and back in. _Reconstructed_|
|A private name does not resolve inside the container|Check `/etc/resolv.conf` has your DNS server first, and rebuild the container. _Reconstructed_|
|A tool is missing after a rebuild|Re-run `bash .devcontainer/post-create` and read its output for the failing line. _Reconstructed_|

**Next:** _Prepare the Raspberry Pis_