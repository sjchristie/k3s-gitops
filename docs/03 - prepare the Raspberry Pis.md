# Prepare the Raspberry Pis

## 1. Goal

A Raspberry Pi 5 running Ubuntu Server 24.04 LTS on a fixed address, reachable by SSH key only, updated, with the prerequisites K3s and Cilium need.

This chapter builds the control plane node, `<CP_NODE_NAME>`. The worker, `<WORKER_NAME>`, has identical steps. Prepare the control plane first, in Part 4, all the way through step 4.16. Then repeat the same steps on the worker in Part 5. In this chapter the tag **[CP]** means the control plane Pi and the tag **[WRK]** means the worker Pi.

**Decisions made**

- OS: Ubuntu Server **24.04.5 LTS (64-bit)** on every node, all on the same version.
- Do **not** run `do-release-upgrade` to the next release. K3s and Pi-specific kernel packages were not verified there. To move later, reflash every node.
- Authentication: SSH key only, with the login user `<LINUX_USER>`.
- Boot drive: one USB drive per node. A fast SSD is recommended.

## 2. Why this chapter matters

Kubernetes expects a clean Linux environment. Cilium needs specific kernel modules and network forwarding. K3s needs swap off and memory cgroups on. A node whose address changes breaks the cluster. Fixing these now is much easier than debugging pods that fail later.

## 3. Steps

### Before you start: set your values

The commands below use variables, so you never type a placeholder inside a command. Set them once in the terminal you use (the examples are from _Your values_ in _Start here_; use yours).

If you open a new terminal, run this block again. The `:` line stops with a message when a variable is empty. The worker values are needed too, because Part 5 prepares the worker.

Run in **[DEV]** (and again in **[HOST]**, for the SSH config in part 1):

```bash
CP_NODE_NAME=cp-01

CP_NODE_IP=192.168.30.20

WORKER_NAME=wrk-01

WORKER_IP=192.168.30.21

LINUX_USER=kubeadmin

: "${CP_NODE_NAME:?CP_NODE_NAME is not set}" "${CP_NODE_IP:?CP_NODE_IP is not set}" "${WORKER_NAME:?WORKER_NAME is not set}" "${WORKER_IP:?WORKER_IP is not set}" "${LINUX_USER:?LINUX_USER is not set}"
```

Nothing is printed when they are set.

### Part 1: The SSH key

You created `~/.ssh/pi_key` in _Workstation and dev container setup_. One key is used for every node. The dev container writes its own SSH config, so you only need the host config below if you also SSH from the host.

Optional, on the host. The next blocks write the two entries to a scratch file, fill in your values, check that no placeholder is left, and add the entries to the end of `~/.ssh/config`. Run them **once**: a second run adds the entries a second time.

Run in **[HOST]**:

```bash
cat > /tmp/ssh-hosts <<'EOF'
Host <CP_NODE_NAME>
    HostName <CP_NODE_IP>
    User <LINUX_USER>
    IdentityFile ~/.ssh/pi_key
    IdentitiesOnly yes

Host <WORKER_NAME>
    HostName <WORKER_IP>
    User <LINUX_USER>
    IdentityFile ~/.ssh/pi_key
    IdentitiesOnly yes
EOF
```

If you have **one node only**, delete the worker entry **now**, before the values are filled in. Skip this block if you have a worker.

Run in **[HOST]**, with one node only:

```bash
sed -i '/^Host <WORKER_NAME>/,/^    IdentitiesOnly yes$/d' /tmp/ssh-hosts
```

Fill in your values and check that no placeholder is left.

Run in **[HOST]**:

```bash
sed -i \
  -e "s|<CP_NODE_NAME>|$CP_NODE_NAME|g" \
  -e "s|<CP_NODE_IP>|$CP_NODE_IP|g" \
  -e "s|<LINUX_USER>|$LINUX_USER|g" \
  -e "s|<WORKER_NAME>|$WORKER_NAME|g" \
  -e "s|<WORKER_IP>|$WORKER_IP|g" \
  /tmp/ssh-hosts
  
grep -n "<" /tmp/ssh-hosts
```

The `grep` line must print nothing. Then add the entries and tidy up.

Run in **[HOST]**:

```bash
mkdir -p ~/.ssh
cat /tmp/ssh-hosts >> ~/.ssh/config
chmod 600 ~/.ssh/config
rm /tmp/ssh-hosts
```

### Part 2: Flash the images

#### 2.1 Install Raspberry Pi Imager

Install Raspberry Pi Imager on your admin machine, from raspberrypi.com/software or your package manager.

#### 2.2 Identify the correct USB drive

Insert the drive, then list disks. **Pick the right one: Imager overwrites it.**

Run in **[HOST]**:

```bash
lsblk -nd -e 7 -o NAME,SIZE,TYPE,MODEL
```

Match the size and model to your drive. Do not continue if you are unsure.

#### 2.3 Launch Imager

Run it as your **normal user**, not with `sudo`. Imager prompts for permission when it writes to the disk, and running as root can break the key file browser and home directory paths.

Run in **[HOST]**:

```bash
rpi-imager
```

#### 2.4 Configure the image

Flash **one USB drive per node** and repeat for each.

|Setting|Control plane|Worker (optional)|
|---|---|---|
|Device|Raspberry Pi 5|Raspberry Pi 4|
|OS|Other general-purpose OS, Ubuntu, **Ubuntu Server 24.04.5 LTS (64-bit)**|same|
|Storage|the USB drive identified above|same|
|Hostname|`<CP_NODE_NAME>`|`<WORKER_NAME>`|
|Capital city and time zone|yours|same|
|Keyboard|yours|same|
|Username|`<LINUX_USER>`|same|
|Password|set one (used for `sudo`)|same|
|Wi-Fi|leave blank (wired Ethernet)|same|
|Enable SSH|yes|yes|
|Authentication|public key|public key|
|Public key file|`~/.ssh/pi_key.pub`|same|

Review the summary (hostname, localisation, user account, SSH enabled) and write the image.

> **Check the time zone.** Imager can pre-select a time zone from the capital city you pick, and that zone may not match yours (daylight saving rules differ). You verify it after first boot.

#### 2.5 USB boot notes

- **Pi 5:** boots from USB by default when no SD card is present.
- **Pi 4:** needs a reasonably current bootloader EEPROM to boot from USB. If it stalls at a rainbow screen or does not boot, boot once from an SD card and run `sudo rpi-eeprom-update -a`, or use Imager's bootloader tool, then retry.

Plug in the Ethernet cable and the power supply, and wait a few minutes for the first boot.

### Part 3: Find the Pis and reserve their addresses

#### 3.1 Find the Pi and reserve its address

**Added.** A DHCP reservation needs the Pi's MAC address, which you can read only once the Pi is running.

1. In your router's device list, find the new device named `<CP_NODE_NAME>` (and `<WORKER_NAME>` for the worker). Each has a temporary address.
2. Create a DHCP reservation for its MAC address, giving it `<CP_NODE_IP>` (and `<WORKER_IP>` for the worker). If your router has no reservation feature, set the address in the operating system instead, once you are logged in.
3. Reboot the Pi (unplug and replug the power) so it takes the reserved address. **K3s nodes break if their addresses change.**

The load-balancer pool must also stay outside your router's DHCP range. _Planning and accounts_ covers this.

#### 3.2 Clear old host keys (only if the addresses were used before)

Run in **[DEV]**:

```bash
ssh-keygen -f "$HOME/.ssh/known_hosts" -R "$CP_NODE_IP"
ssh-keygen -f "$HOME/.ssh/known_hosts" -R "$WORKER_IP"
```

### Part 4: Prepare the control plane (cp-01)

Run every step in this part on `<CP_NODE_NAME>`. Part 5 repeats them on the worker.

#### 4.1 Log in

From the dev container, which has the SSH config:

Run in **[DEV]**:

```bash
ssh "$CP_NODE_NAME"
```

Or without a config entry:

Run in **[DEV]**:

```bash
ssh -i ~/.ssh/pi_key "$LINUX_USER@$CP_NODE_IP"
```

The rest of this part runs on the Pi.

Expected output, from a real login from the dev container (your values, load and temperature will differ; some lines are left out):

```text
Welcome to Ubuntu 24.04.5 LTS (GNU/Linux 6.8.0-1068-raspi aarch64)
...
  System load:  0.08               Temperature:           63.6 C
  Usage of /:   2.1% of 117.11GB   Processes:             139
  Memory usage: 2%                 Users logged in:       0
  Swap usage:   0%                 IPv4 address for eth0: <CP_NODE_IP>
...
0 updates can be applied immediately.
...
<LINUX_USER>@<CP_NODE_NAME>:~$
```

The prompt now shows `<LINUX_USER>@<CP_NODE_NAME>`, so you are on the Pi. The banner shows the network interface name (`eth0` here) with the Pi's address. That is the value for `<INTERFACE>`. The advertisement for Ubuntu Pro and Canonical Workshop is harmless. You can ignore it.

#### 4.2 Wait for cloud-init to finish

Run in **[CP]**:

```bash
sudo cloud-init status --wait
```

Expect `status: done`. The first `sudo` command asks for the password you set when you imaged the Pi.

#### 4.3 Update the system

Run in **[CP]**:

```bash
sudo apt update

sudo apt upgrade -y
```

#### 4.4 Fix the terminal type (only if you see the error)

If you see `Cannot find terminfo entry for '<terminal>'`, the Pi does not know your terminal. Install the terminfo package for your terminal on the Pi (for Kitty, `sudo apt install -y kitty-terminfo`), or copy the terminfo from your machine. A `SetEnv TERM=...` line in the SSH config is unreliable, because SSH sends `TERM` from the local terminal when the session opens.

#### 4.5 Verify identity and time

Run in **[CP]**:

```bash
hostnamectl

timedatectl

hostname -I
```

Expected output, from a real run (the kernel version, times and machine IDs will differ; `hostnamectl` also prints a machine ID and boot ID):

```text
 Static hostname: <CP_NODE_NAME>
Operating System: Ubuntu 24.04.5 LTS
          Kernel: Linux 6.8.0-1064-raspi
    Architecture: arm64

                Time zone: <TIME_ZONE> (...)
System clock synchronized: yes
              NTP service: active

<CP_NODE_IP>
```

The hostname must be `<CP_NODE_NAME>`, the time zone must be yours, the clock must say `synchronized: yes`, and the address must be the reserved `<CP_NODE_IP>`.

If the time zone is wrong:

Run in **[CP]**:

```bash
TIME_ZONE=Europe/Paris
: "${TIME_ZONE:?TIME_ZONE is not set}"
sudo timedatectl set-timezone "$TIME_ZONE"
```

`Europe/Paris` is an example. Use your own time zone, in the form `Area/City`. The clock must be synchronised: certificates and Let's Encrypt challenges break on a wrong clock.

#### 4.6 Reboot

Reboot after the update, wait about a minute, then log back in:

Run in **[CP]**:

```bash
sudo reboot
```

#### 4.7 Confirm password SSH login is disabled

Run in **[DEV]**:

```bash
ssh "$CP_NODE_NAME"
```

Run in **[CP]**:

```bash
sudo sshd -T | grep -i passwordauthentication
```

Expected output, from a real run:

```text
passwordauthentication no
```

With key-only login, a stolen or guessed password cannot get anyone onto a machine that holds your cluster's credentials.

#### 4.8 Stop the release upgrade prompt

The login banner offers the next Ubuntu release. Do **not** run `do-release-upgrade`. Turn the prompt off, then remove any notice that is already cached:

Run in **[CP]**:

```bash
sudo sed -i 's/^Prompt=.*/Prompt=never/' /etc/update-manager/release-upgrades

sudo rm -f /var/lib/ubuntu-release-upgrader/release-upgrade-available

sudo rm -f /var/lib/update-notifier/release-upgrade-available
```

The commands print nothing when it works.

**Optional: Stop the notice coming back.** The upgrade tool writes a file called `/var/lib/ubuntu-release-upgrader/release-upgrade-available`. Replacing that file with a read-only directory stops it from being written. This only hides the notice. It does not change which updates you receive.

Run in **[CP]**:

```bash
sudo rm -f /var/lib/ubuntu-release-upgrader/release-upgrade-available
sudo mkdir /var/lib/ubuntu-release-upgrader/release-upgrade-available
sudo chmod 555 /var/lib/ubuntu-release-upgrader/release-upgrade-available
```

Check it, as your normal user, **without** `sudo`:

Run in **[CP]**:

```bash
touch /var/lib/ubuntu-release-upgrader/release-upgrade-available
```

Expected: an error that mentions `Permission denied` or `Is a directory`. If the command succeeds silently, the block did not work.

#### 4.9 VXLAN module

Run in **[CP]**:

```bash
sudo modprobe vxlan && echo "vxlan OK"
```

Expected output, from a real run:

```text
vxlan OK
```

On Ubuntu 24.04 for Raspberry Pi this works out of the box. The Cilium installation docs tell **Ubuntu 22.04** users on a Raspberry Pi to install `linux-modules-extra-raspi` before running Cilium. That note does not apply here: the package does **not** exist on 24.04, so do not try to install it. If you use 22.04 instead, install it first, and note that this guide has not been run on 22.04. If `modprobe vxlan` ever fails, run `modinfo vxlan` and check that `uname -r` matches the installed kernel (reboot after kernel updates).

#### 4.10 NFS client

**Added.** The node must be able to mount your NAS, and the NFS storage driver relies on the host's NFS client. Skip this if you will not use NFS.

Run in **[CP]**:

```bash
sudo apt install -y nfs-common
```

Expected output, from a real run (the middle is long, so only the key lines are shown):

```text
The following NEW packages will be installed:
  keyutils libnfsidmap1 nfs-common rpcbind
0 upgraded, 4 newly installed, 0 to remove and 0 not upgraded.
...
Pending kernel upgrade!
Running kernel version:
  6.8.0-1064-raspi
...
Service restarts being deferred:
...
```

The `Pending kernel upgrade!` message and the list of deferred service restarts come from a tool called `needrestart`. They are expected. They mean a newer kernel is installed but not yet running. The final reboot in step 4.16 loads it.

**Added: why each of these matters.** These are general Kubernetes requirements.

|Setting|Why|
|---|---|
|`overlay` module|The filesystem container images are layered on|
|`br_netfilter` and the two `bridge-nf-call` sysctls|Make traffic that crosses a Linux bridge visible to the firewall rules Kubernetes networking relies on|
|`net.ipv4.ip_forward = 1`|Lets the node route packets between pods and the network|
|`vxlan` module|The tunnel Cilium uses by default between nodes|
|No swap|Kubernetes expects memory limits to mean something, and the kubelet is traditionally configured to refuse swap. The Pi image has none|
|Memory cgroup|Lets the kernel enforce the memory limits you set on pods|
|UFW inactive|K3s and Cilium manage their own firewall rules, and a second firewall can silently block pod traffic|

#### 4.11 Kernel modules

Load them now, then make them load at every boot:

Run in **[CP]**:

```bash
sudo modprobe overlay

sudo modprobe br_netfilter

sudo modprobe vxlan
```

Run in **[CP]**:

```bash
cat <<EOF | sudo tee /etc/modules-load.d/k3s.conf
overlay
br_netfilter
vxlan
EOF
```

#### 4.12 Sysctl networking parameters

Run in **[CP]**:

```bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
```

Run in **[CP]**:

```bash
sudo sysctl --system
```

#### 4.13 Disable swap

Ubuntu's Pi image normally has no swap. Check first:

Run in **[CP]**:

```bash
swapon --show
```

No output means swap is off. If anything is listed, run `sudo swapoff -a`, then edit `/etc/fstab` and comment out any line containing `swap`.

#### 4.14 Memory cgroup

Run in **[CP]**:

```bash
grep memory /proc/cgroups
```

Expected output, from a real Pi 5 on a fresh Ubuntu 24.04 image:

```text
memory	0	96	1
```

The columns are the name, the hierarchy, the number of cgroups and `enabled`. The **last number** is the one that matters. The middle number changes from run to run. On this image it was already `1`, so the edit below was not needed.

If the last number is `0`, the two settings must be added to the end of the **single line** in `/boot/firmware/cmdline.txt`. Do not add a new line. First save a copy in your home folder, then add the settings, but only if they are not already there. The `sed` command `1 s/$/ TEXT/` means: on line 1, replace the end of the line with a space and the text.

Run in **[CP]**:

```bash
cp /boot/firmware/cmdline.txt ~/cmdline.txt.bak

grep -q "cgroup_enable=memory" /boot/firmware/cmdline.txt || sudo sed -i '1 s/$/ cgroup_memory=1 cgroup_enable=memory/' /boot/firmware/cmdline.txt
```

The second line does nothing if the settings are already in the file. __

Check that the file is still one line that ends with those two settings:

Run in **[CP]**:

```bash
sudo cat /boot/firmware/cmdline.txt
```

Then continue to the final reboot in step 4.16 and check again afterwards.

#### 4.15 Firewall

Run in **[CP]**:

```bash
sudo ufw status
```

Expected output, from a real run:

```text
Status: inactive
```

Ubuntu ships with UFW inactive, which is what K3s wants. If you enable it later, allow between nodes: `6443/tcp` (API), `10250/tcp` (kubelet) and `8472/udp` (VXLAN).

#### 4.16 Final reboot

Reboot once more, so the newer kernel, the module settings and the other changes all load. Then log in again and run the checkpoint.

Run in **[CP]**:

```bash
sudo reboot
```

Wait about a minute. Then log in again.

Run in **[DEV]**:

```bash
ssh "$CP_NODE_NAME"
```


### Part 5: Prepare the worker (wrk-01)

Do this after the control plane has finished step 4.16. Repeat steps 4.1 to 4.16 on `<WORKER_NAME>`, with the same commands, now tagged **[WRK]**. The worker is a Raspberry Pi 4, so its kernel version and temperature may differ from the sample output. The table of why each prerequisite matters is in Part 4.

#### 5.1 Log in

From the dev container, which has the SSH config:

Run in **[DEV]**:

```bash
ssh "$WORKER_NAME"
```

Or without a config entry:

Run in **[DEV]**:

```bash
ssh -i ~/.ssh/pi_key "$LINUX_USER@$WORKER_IP"
```

The rest of this part runs on the worker Pi.

Expected output, from a real login from the dev container (your values, load and temperature will differ; some lines are left out):

```text
Welcome to Ubuntu 24.04.5 LTS (GNU/Linux 6.8.0-1068-raspi aarch64)
...
  System load:  0.08               Temperature:           63.6 C
  Usage of /:   2.1% of 117.11GB   Processes:             139
  Memory usage: 2%                 Users logged in:       0
  Swap usage:   0%                 IPv4 address for eth0: <WORKER_IP>
...
0 updates can be applied immediately.
...
<LINUX_USER>@<WORKER_NAME>:~$
```

The prompt now shows `<LINUX_USER>@<WORKER_NAME>`, so you are on the Pi. The banner shows the network interface name (`eth0` here) with the Pi's address. That is the value for `<INTERFACE>`. The advertisement for Ubuntu Pro and Canonical Workshop is harmless. You can ignore it.

#### 5.2 Wait for cloud-init to finish

Run in **[WRK]**:

```bash
sudo cloud-init status --wait
```

Expect `status: done`. The first `sudo` command asks for the password you set when you imaged the Pi.

#### 5.3 Update the system

Run in **[WRK]**:

```bash
sudo apt update

sudo apt upgrade -y
```

#### 5.4 Fix the terminal type (only if you see the error)

If you see `Cannot find terminfo entry for '<terminal>'`, the Pi does not know your terminal. Install the terminfo package for your terminal on the Pi (for Kitty, `sudo apt install -y kitty-terminfo`), or copy the terminfo from your machine. A `SetEnv TERM=...` line in the SSH config is unreliable, because SSH sends `TERM` from the local terminal when the session opens.

#### 5.5 Verify identity and time

Run in **[WRK]**:

```bash
hostnamectl

timedatectl

hostname -I
```

Expected output, from a real run (the kernel version, times and machine IDs will differ; `hostnamectl` also prints a machine ID and boot ID):

```text
 Static hostname: <WORKER_NAME>
Operating System: Ubuntu 24.04.5 LTS
          Kernel: Linux 6.8.0-1064-raspi
    Architecture: arm64

                Time zone: <TIME_ZONE> (...)
System clock synchronized: yes
              NTP service: active

<WORKER_IP>
```

The hostname must be `<WORKER_NAME>`, the time zone must be yours, the clock must say `synchronized: yes`, and the address must be the reserved `<WORKER_IP>`.

If the time zone is wrong:

Run in **[WRK]**:

```bash
TIME_ZONE=Europe/Paris
: "${TIME_ZONE:?TIME_ZONE is not set}"
sudo timedatectl set-timezone "$TIME_ZONE"
```

`Europe/Paris` is an example. Use your own time zone, in the form `Area/City`. The clock must be synchronised: certificates and Let's Encrypt challenges break on a wrong clock.

#### 5.6 Reboot

Reboot after the update, wait about a minute, then log back in:

Run in **[WRK]**:

```bash
sudo reboot
```

#### 5.7 Confirm password SSH login is disabled

Run in **[DEV]**:

```bash
ssh "$WORKER_NAME"
```

Run in **[WRK]**:

```bash
sudo sshd -T | grep -i passwordauthentication
```

Expected output, from a real run:

```text
passwordauthentication no
```

With key-only login, a stolen or guessed password cannot get anyone onto a machine that holds your cluster's credentials.

#### 5.8 Stop the release upgrade prompt

The login banner offers the next Ubuntu release. Do **not** run `do-release-upgrade`. Turn the prompt off, then remove any notice that is already cached:

Run in **[WRK]**:

```bash
sudo sed -i 's/^Prompt=.*/Prompt=never/' /etc/update-manager/release-upgrades

sudo rm -f /var/lib/ubuntu-release-upgrader/release-upgrade-available

sudo rm -f /var/lib/update-notifier/release-upgrade-available
```

The commands print nothing when it works.

**Optional: Stop the notice coming back.** The upgrade tool writes a file called `/var/lib/ubuntu-release-upgrader/release-upgrade-available`. Replacing that file with a read-only directory stops it from being written. This only hides the notice. It does not change which updates you receive.

Run in **[WRK]**:

```bash
sudo rm -f /var/lib/ubuntu-release-upgrader/release-upgrade-available
sudo mkdir /var/lib/ubuntu-release-upgrader/release-upgrade-available
sudo chmod 555 /var/lib/ubuntu-release-upgrader/release-upgrade-available
```

Check it, as your normal user, **without** `sudo`:

Run in **[WRK]**:

```bash
touch /var/lib/ubuntu-release-upgrader/release-upgrade-available
```

Expected: an error that mentions `Permission denied` or `Is a directory`. If the command succeeds silently, the block did not work.

#### 5.9 VXLAN module

Run in **[WRK]**:

```bash
sudo modprobe vxlan && echo "vxlan OK"
```

Expected output, from a real run:

```text
vxlan OK
```

On Ubuntu 24.04 for Raspberry Pi this works out of the box. The Cilium installation docs tell **Ubuntu 22.04** users on a Raspberry Pi to install `linux-modules-extra-raspi` before running Cilium. That note does not apply here: the package does **not** exist on 24.04, so do not try to install it. If you use 22.04 instead, install it first, and note that this guide has not been run on 22.04. If `modprobe vxlan` ever fails, run `modinfo vxlan` and check that `uname -r` matches the installed kernel (reboot after kernel updates).

#### 5.10 NFS client

**Added.** The node must be able to mount your NAS, and the NFS storage driver relies on the host's NFS client. Skip this if you will not use NFS.

Run in **[WRK]**:

```bash
sudo apt install -y nfs-common
```

Expected output, from a real run (the middle is long, so only the key lines are shown):

```text
The following NEW packages will be installed:
  keyutils libnfsidmap1 nfs-common rpcbind
0 upgraded, 4 newly installed, 0 to remove and 0 not upgraded.
...
Pending kernel upgrade!
Running kernel version:
  6.8.0-1064-raspi
...
Service restarts being deferred:
...
```

The `Pending kernel upgrade!` message and the list of deferred service restarts come from a tool called `needrestart`. They are expected. They mean a newer kernel is installed but not yet running. The final reboot in step 5.16 loads it.

#### 5.11 Kernel modules

Load them now, then make them load at every boot:

Run in **[WRK]**:

```bash
sudo modprobe overlay

sudo modprobe br_netfilter

sudo modprobe vxlan
```

Run in **[WRK]**:

```bash
cat <<EOF | sudo tee /etc/modules-load.d/k3s.conf
overlay
br_netfilter
vxlan
EOF
```

#### 5.12 Sysctl networking parameters

Run in **[WRK]**:

```bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
```

Run in **[WRK]**:

```bash
sudo sysctl --system
```

#### 5.13 Disable swap

Ubuntu's Pi image normally has no swap. Check first:

Run in **[WRK]**:

```bash
swapon --show
```

No output means swap is off. If anything is listed, run `sudo swapoff -a`, then edit `/etc/fstab` and comment out any line containing `swap`.

#### 5.14 Memory cgroup

Run in **[WRK]**:

```bash
grep memory /proc/cgroups
```

Expected output, from a real Pi 5 on a fresh Ubuntu 24.04 image:

```text
memory	0	137 	1
```

The columns are the name, the hierarchy, the number of cgroups and `enabled`. The **last number** is the one that matters. The middle number changes from run to run. On this image it was already `1`, so the edit below was not needed.

If the last number is `0`, the two settings must be added to the end of the **single line** in `/boot/firmware/cmdline.txt`. Do not add a new line. First save a copy in your home folder, then add the settings, but only if they are not already there. The `sed` command `1 s/$/ TEXT/` means: on line 1, replace the end of the line with a space and the text.

Run in **[WRK]**:

```bash
cp /boot/firmware/cmdline.txt ~/cmdline.txt.bak

grep -q "cgroup_enable=memory" /boot/firmware/cmdline.txt || sudo sed -i '1 s/$/ cgroup_memory=1 cgroup_enable=memory/' /boot/firmware/cmdline.txt
```

The second line does nothing if the settings are already in the file. __

Check that the file is still one line that ends with those two settings:

Run in **[WRK]**:

```bash
sudo cat /boot/firmware/cmdline.txt
```

Then continue to the final reboot in step 5.16 and check again afterwards.

#### 5.15 Firewall

Run in **[WRK]**:

```bash
sudo ufw status
```

Expected output, from a real run:

```text
Status: inactive
```

Ubuntu ships with UFW inactive, which is what K3s wants. If you enable it later, allow between nodes: `6443/tcp` (API), `10250/tcp` (kubelet) and `8472/udp` (VXLAN).

#### 5.16 Final reboot

Reboot once more, so the newer kernel, the module settings and the other changes all load. Then log in again and run the checkpoint.

Run in **[WRK]**:

```bash
sudo reboot
```

Wait about a minute. Then log in again.

Run in **[DEV]**:

```bash
ssh "$WORKER_NAME"
```

In the real run, the kernel changed from `6.8.0-1064-raspi` to `6.8.0-1068-raspi` at this point.

## 4. Checkpoint

Run the **[CP]** block on the control plane, then the **[WRK]** block on the worker. Everything should match, except that the worker shows `<WORKER_NAME>` and `<WORKER_IP>`.

Run in **[CP]**:

```bash
# Ubuntu 24.04.x LTS
lsb_release -a

# kernel 5.10 or newer (Cilium requirement)
uname -r

# correct hostname
hostnamectl | grep -E 'Static hostname|Kernel'

# your time zone
timedatectl | grep 'Time zone'

# the reserved address
hostname -I

# all three listed
lsmod | grep -E 'overlay|br_netfilter|vxlan'

# exactly three lines: overlay, br_netfilter, vxlan
cat /etc/modules-load.d/k3s.conf


# exactly three lines, all = 1
cat /etc/sysctl.d/k8s.conf

# all four available (Gateway traffic needs them)
for m in xt_TPROXY xt_socket xt_mark xt_CT; do modinfo $m >/dev/null 2>&1 && echo "$m available" || echo "$m MISSING"; done

# iptables is installed
iptables --version

# all = 1
sysctl net.bridge.bridge-nf-call-iptables net.bridge.bridge-nf-call-ip6tables net.ipv4.ip_forward

# no output
swapon --show

# enabled column = 1
grep memory /proc/cgroups

# inactive (or required ports open)
sudo ufw status

# no
sudo sshd -T | grep -i passwordauthentication

# status: done
sudo cloud-init status

# install ok installed (only if you installed it)
dpkg -s nfs-common | grep Status
```

Then run the same checks on the worker.

Run in **[WRK]**:

```bash
# Ubuntu 24.04.x LTS
lsb_release -a

# kernel 5.10 or newer (Cilium requirement)
uname -r

# correct hostname
hostnamectl | grep -E 'Static hostname|Kernel'

# your time zone
timedatectl | grep 'Time zone'

# the reserved address
hostname -I

# all three listed
lsmod | grep -E 'overlay|br_netfilter|vxlan'

# exactly three lines: overlay, br_netfilter, vxlan
cat /etc/modules-load.d/k3s.conf


# exactly three lines, all = 1
cat /etc/sysctl.d/k8s.conf

# all four available (Gateway traffic needs them)
for m in xt_TPROXY xt_socket xt_mark xt_CT; do modinfo $m >/dev/null 2>&1 && echo "$m available" || echo "$m MISSING"; done

# iptables is installed
iptables --version

# all = 1
sysctl net.bridge.bridge-nf-call-iptables net.bridge.bridge-nf-call-ip6tables net.ipv4.ip_forward

# no output
swapon --show

# enabled column = 1
grep memory /proc/cgroups

# inactive (or required ports open)
sudo ufw status

# no
sudo sshd -T | grep -i passwordauthentication

# status: done
sudo cloud-init status

# install ok installed (only if you installed it)
dpkg -s nfs-common | grep Status
```

Expected output, copied from a real Pi 5 on 15 November 2026. Your kernel version may be newer, and `<CP_NODE_NAME>`, `<TIME_ZONE>` and `<CP_NODE_IP>` will show your own values. The lines starting with `#` name the command:

```text
# lsb_release -a
No LSB modules are available.
Distributor ID:	Ubuntu
Description:	Ubuntu 24.04.5 LTS
Release:	24.04
Codename:	noble

# uname -r
6.8.0-1068-raspi

# hostnamectl | grep ...
 Static hostname: <CP_NODE_NAME>
          Kernel: Linux 6.8.0-1068-raspi

# timedatectl | grep 'Time zone'
                Time zone: <TIME_ZONE> (...)

# hostname -I
<CP_NODE_IP>

# lsmod | grep ...
vxlan                 143360  0
ip6_udp_tunnel         16384  1 vxlan
udp_tunnel             32768  1 vxlan
br_netfilter           32768  0
bridge                372736  1 br_netfilter
overlay               192512  0

# cat /etc/modules-load.d/k3s.conf
overlay
br_netfilter
vxlan

# cat /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1

# the modinfo loop
xt_TPROXY available
xt_socket available
xt_mark available
xt_CT available

# iptables --version
iptables v1.8.10 (nf_tables)

# sysctl ...
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1

# swapon --show
(no output)

# grep memory /proc/cgroups
memory	0	95	1

# sudo ufw status
Status: inactive

# sudo sshd -T | grep -i passwordauthentication
passwordauthentication no

# sudo cloud-init status
status: done

# dpkg -s nfs-common | grep Status
Status: install ok installed
```

The output of `cat /etc/modules-load.d/k3s.conf` was confirmed on a real Pi on 15 November 2026. The `cat` of `/etc/sysctl.d/k8s.conf` was not run. Its content is what the real run wrote with `tee`, so that one is **Reconstructed**. All four `xt_` modules were available and `iptables` was present, so no extra module needed loading on this image.

Confirm the two nodes can reach each other from the dev container:

Run in **[DEV]**:

```bash
ssh "$CP_NODE_NAME" "ping -c 2 $WORKER_IP"

ssh "$WORKER_NAME" "ping -c 2 $CP_NODE_IP"
```

Output

```
vscode ➜ /workspaces/k3s-gitops (main) $ ssh "$CP_NODE_NAME" "ping -c 2 $WORKER_IP"
PING 192.168.30.21 (192.168.30.21) 56(84) bytes of data.
64 bytes from 192.168.30.21: icmp_seq=1 ttl=64 time=0.501 ms
64 bytes from 192.168.30.21: icmp_seq=2 ttl=64 time=0.224 ms

--- 192.168.30.21 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1048ms
rtt min/avg/max/mdev = 0.224/0.362/0.501/0.138 ms
vscode ➜ /workspaces/k3s-gitops (main) $ ssh "$WORKER_NAME" "ping -c 2 $CP_NODE_IP"
PING 192.168.30.20 (192.168.30.20) 56(84) bytes of data.
64 bytes from 192.168.30.20: icmp_seq=1 ttl=64 time=0.234 ms
64 bytes from 192.168.30.20: icmp_seq=2 ttl=64 time=0.261 ms

--- 192.168.30.20 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1035ms
rtt min/avg/max/mdev = 0.234/0.247/0.261/0.013 ms
vscode ➜ /workspaces/k3s-gitops (main) $ 
```
## 5. If it fails

|Symptom|Likely cause and fix|
|---|---|
|Cannot find the Pi in the router's device list|Check the cable and the power. Wait a few more minutes. Pi 4: check the USB boot notes|
|`Cannot find terminfo entry`|Install the terminfo package for your terminal on the Pi, or copy the terminfo across|
|`REMOTE HOST IDENTIFICATION HAS CHANGED`|Reflashed Pi: remove the old key with `ssh-keygen -R <ip>`|
|`ssh <CP_NODE_NAME>` does not resolve|Missing entry in the SSH config, or the dev container was not rebuilt|
|Permission denied (publickey)|Wrong key chosen in Imager. Reflash with `~/.ssh/pi_key.pub`|
|Imager window does not open on Wayland|Run `env QT_QPA_PLATFORM=xcb rpi-imager`|
|`vxlan` module not found|The running kernel does not match the installed one: reboot after updates, then `modinfo vxlan`. Do not look for `linux-modules-extra-raspi`|
|A command waits at a `>` prompt and nothing happens|You pasted a line of three backticks, or the closing `EOF` of a `cat <<EOF` command was missing|
|`/etc/modules-load.d/k3s.conf` has a stray line such as three backticks|The same paste problem|
|The checkpoint shows an older kernel than `needrestart` mentioned|The final reboot has not happened|
|Time zone is wrong|`sudo timedatectl set-timezone <TIME_ZONE>`|
|Cilium reports a missing kernel module (seen later, in the Cilium chapter)|Run `sudo modprobe <module>` for the module named in the error, add it to `/etc/modules-load.d/k3s.conf`, and restart the failing pod. The Cilium requirements page names these modules for specific features: `xt_socket`, `xt_TPROXY`, `xt_mark`, `xt_CT` (Layer 7 proxying), `sch_fq` (bandwidth manager), and `xt_set`, `ip_set`, `ip_set_hash_ip`, `xt_comment` (iptables masquerading). Tell the guide's author which module it was|
|Memory cgroup `enabled` = 0|Add the `cmdline.txt` parameters (step 4.14, or 5.14 on the worker) and reboot|
|`sudo: a terminal is required` over SSH|`ssh host 'cmd'` has no terminal. Use `ssh -t`|

Optional: _Appendix: Raspberry Pi LED behaviour_ shows how to make the LEDs blink. Nothing in the build depends on it.

**Next:** _Install K3s and connect kubectl_.

Do not use the plain `curl -sfL https://get.k3s.io | sh -` command found in most tutorials. It installs K3s with flannel, Traefik, servicelb, local storage and the metrics server, and this build replaces every one of them.