## 1. Goal

Give the cluster storage, so apps that ask for a volume do not sit `Pending`:

|Storage class|Where the data lives|Use it for|
|---|---|---|
|`openebs-hostpath`|A folder on the Pi's own disk, under `/var/openebs/local`|Disposable data: monitoring data, app config folders|
|`nfs-csi` (optional)|A shared folder on your NAS|Data that should survive a rebuild of the cluster|

Part 1 (OpenEBS) is required. Part 2 (NFS) is optional. Skip it if you have no NAS.

## 2. Why this chapter matters

The K3s install turned off its own local storage, so a volume claim has nothing to bind to. Monitoring and several apps ask for `storageClassName: openebs-hostpath` **by name**, so that class must exist first. Nothing marks it as the default, so every claim must name its class.

|Point|`openebs-hostpath`|`nfs-csi`|
|---|---|---|
|Survives a cluster rebuild|No|Yes|
|When you delete a claim|The folder is deleted (`Delete`)|The data stays on the NAS (`Retain`)|
|Never use it for|Anything you cannot lose|A database|

- **Disk space:** hostpath volumes share the Pi's disk with the operating system and do not enforce the size a claim asks for. Limit usage inside the application, and watch `df -h /`.
- **After a rebuild:** a new cluster does not reattach old volumes. Hostpath data is lost. NFS data stays on the NAS, and you reuse a folder by creating a `PersistentVolume` that points at it.
- **Why not Longhorn:** it uses too much memory and CPU for a single small Pi.

The chart versions are `4.6.0` for OpenEBS and `v4.13.4` for the NFS driver. _Appendix: Version compatibility and sources_ says why.

This chapter renders Helm charts with `kustomize build --enable-helm`, the way Argo CD does later. The `post-create` script from _Workstation and dev container_ installs Kustomize `v5.8.1`. Check it:

Run in **[DEV]**:

```bash
kustomize version
```

It should print `v5.8.1`. Do not use `kubectl kustomize --enable-helm`. The Kustomize inside `kubectl` 1.35 fails with Helm 4 and prints `unknown shorthand flag: 'c' in -c`.

## 3. Steps

### Part 1: OpenEBS local storage

https://openebs.io/docs

#### Step 1: Check what exists now

Run in **[DEV]**:

```bash
kubectl get storageclass
```

Expected: `No resources found`. If `local-path` is listed, K3s was installed without `local-storage` in its `disable` list. See _Install K3s and connect kubectl_.

#### Step 2: Create the OpenEBS files

Each block below creates one file. Copy the **whole** block, from the `cat` line down to the line that says `EOF`, and paste it into the terminal. Everything between those two lines is written into the file exactly as shown. There is no editor to open.

Run in **[DEV]**:

```
mkdir -p infra/storage/openebs
```

```bash
cat > infra/storage/openebs/ns.yaml <<'EOF'
apiVersion: v1
kind: Namespace
metadata:
  name: openebs
EOF
```

Run in **[DEV]**:

```bash
cat > infra/storage/openebs/values.yaml <<'EOF'
# Only the LocalPV hostpath provisioner is wanted.
# Chart 4.6.0 turns everything else on by default.
engines:
  local:
    lvm:
      enabled: false
    zfs:
      enabled: false
  replicated:
    mayastor:
      enabled: false

# The pre-upgrade check Job is not needed on a first install.
preUpgradeHook:
  enabled: false

# Log collection (Loki, with MinIO, and Alloy) is on by default.
loki:
  enabled: false
alloy:
  enabled: false
EOF
```

Run in **[DEV]**:

```bash
cat > infra/storage/openebs/kustomization.yaml <<'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: openebs

resources:
  - ns.yaml

helmCharts:
  - name: openebs
    repo: https://openebs.github.io/openebs
    version: 4.6.0
    releaseName: openebs
    namespace: openebs
    valuesFile: values.yaml
EOF
```

These three files have no placeholders. Check that none slipped in. 

Run in **[DEV]**:

```bash
grep -n "<" infra/storage/openebs/*.yaml
```

It must print nothing.

**Where these files come from.**

| File                 | Where it comes from                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Reference                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ns.yaml`            | A plain Kubernetes `Namespace` object. Its name must match `namespace:` in `kustomization.yaml`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Kubernetes documentation, Namespaces: `https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/` (opened 26 Nov 2026: it says a namespace gives a scope for names, that a namespace name must be a valid RFC 1123 DNS label, and that a namespace is not itself inside a namespace. The shape `apiVersion: v1`, `kind: Namespace`, `metadata.name` is on the page `https://kubernetes.io/docs/tasks/administer-cluster/namespaces/`, also opened) |
| `values.yaml`        | Every key is copied from the chart's own default values, which `helm show values openebs/openebs --version 4.6.0` prints after `helm repo add openebs https://openebs.github.io/openebs`. <br><br>The output has an `engines` block with `lvm`, `zfs`, `rawfile`, `hostpath` and `mayastor`, a `preUpgradeHook` block with `enabled: true`, and top-level `loki` and `alloy` blocks, both `enabled: true`. This file sets `lvm`, `zfs`, `mayastor`, `loki`, `alloy` and `preUpgradeHook` to `false`, and leaves `hostpath` on. <br><br>Use only keys that appear in that output, because Helm ignores unknown keys without an error | The chart's defaults (the command above). OpenEBS 4.6.0 release notes, which mention the Rawfile engine: `https://github.com/openebs/openebs/releases/tag/v4.6.0`                                                                                                                                                                                                                                                                                                      |
| `kustomization.yaml` | The `helmCharts` list tells Kustomize to run `helm template` on a chart and use the result. <br><br>Its fields `name`, `repo`, `version`, `releaseName`, `namespace` and `valuesFile` are Kustomize's own. <br><br>The top-level `namespace:` puts every resource in `openebs`. The chart address is the OpenEBS Helm repository from the command above                                                                                                                                                                                                                                                                             | Kustomize, `examples/chart.md` and `api/types/helmchartargs.go`, read through copies at `https://sources.debian.org/src/kustomize/5.6.0%2Bds-1/examples/chart.md` and `https://sources.debian.org/src/golang-k8s-sigs-kustomize-api/0.20.1%2Bds-1/api/types/helmchartargs.go`. The originals are in `https://github.com/kubernetes-sigs/kustomize`                                                                                                                     |

#### Step 3: Apply it

The snapshot CRDs are large, so use a server-side apply. Run in **[DEV]**:

```bash
kustomize build --enable-helm infra/storage/openebs | kubectl apply --server-side -f -

kubectl rollout status deploy/openebs-localpv-provisioner -n openebs --timeout=120s

kubectl get pods -n openebs

kubectl get storageclass
```

Expected: the provisioner pod `Running`, and one class, `openebs-hostpath`, with `WaitForFirstConsumer` and `Delete`. Real output:

```
NAME                                          READY   STATUS    RESTARTS   AGE
openebs-localpv-provisioner-fd4f5d454-f6qsl   1/1     Running   0          17s

NAME               PROVISIONER        RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
openebs-hostpath   openebs.io/local   Delete          WaitForFirstConsumer   false                  33s
```

`kustomize build --enable-helm` downloads the chart and writes it into a `charts/` folder inside the folder you rendered, here `infra/storage/openebs/charts/`.

That folder is a download, not something you wrote, so it is **not committed**: the `.gitignore` from _Workstation and dev container setup_ excludes `infra/**/charts/`. Check that the folder exists and that Git ignores it. Run in **[DEV]**:

```bash
ls infra/storage/openebs

git check-ignore -v infra/storage/openebs/charts
```

The first command lists `charts`, `kustomization.yaml`, `ns.yaml` and `values.yaml`. 

The second prints the `.gitignore` line that matches, `infra/**/charts/`. _Reconstructed_: not yet run.

#### Step 4: Test a volume

A claim for this class stays `Pending` until a pod uses it. That is `WaitForFirstConsumer`, not a fault.

Run in **[DEV]**:

```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-test
  namespace: default
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: openebs-hostpath
  resources:
    requests:
      storage: 100Mi
---
apiVersion: v1
kind: Pod
metadata:
  name: pvc-test
  namespace: default
spec:
  containers:
    - name: t
      image: busybox:1.36
      command: ["sh", "-c", "echo hello > /data/f && cat /data/f && sleep 3600"]
      volumeMounts:
        - name: d
          mountPath: /data
  volumes:
    - name: d
      persistentVolumeClaim:
        claimName: pvc-test
EOF
```

```bash
kubectl wait --for=condition=Ready pod/pvc-test --timeout=120s

kubectl get pvc,pod -n default

kubectl logs pvc-test -n default
```


Expected: the claim `Bound`, the pod `Running`, and the log printing `hello`. Real output:

```
NAME                             STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS       AGE
persistentvolumeclaim/pvc-test   Bound    pvc-8d9b603b-84ce-447b-8ae1-85497bfe9836   100Mi      RWO            openebs-hostpath   21s

NAME           READY   STATUS    RESTARTS   AGE
pod/pvc-test   1/1     Running   0          21s

hello
```

Clean up:

Run in **[DEV]**:

```bash
kubectl delete pod,pvc pvc-test -n default

kubectl get pv
```

Expected: `No resources found`. The volume and its folder went with the claim.

### Part 2: NFS storage on your NAS (optional)

Skip this part if you have no NAS.

#### Step 5: Prepare the NAS and test the share by hand

On the NAS, create a shared folder for the cluster and turn on NFS for it. The values are `<NAS_EXPORT_PATH>` for the folder and `<NAS_IP>` for the NAS. Menus differ between NAS brands, so follow your NAS manual. On a Synology:

1. Create a shared folder, for example `/volume1/k8s`.
2. Add an NFS rule for your cluster subnet, `<LAN_SUBNET>`: read/write, security `sys`, non-privileged ports allowed, async on, and squash set to "admin".

Test the share from the Pi before you build anything in Kubernetes. Run it **on the Pi**, not in the dev container: a container cannot mount NFS shares. The mount needs `nfs-common` from _Prepare the Raspberry Pis_, and `showmount` is part of that package. Set the two variables to your NAS's values first (the examples are from _Your values_), so you never type the angle brackets.

Run in **[CP]**:

```bash
NAS_IP=192.168.0.7

NAS_EXPORT_PATH=/volume1/k8s

showmount -e $NAS_IP

sudo mount -t nfs -o nfsvers=4.0 $NAS_IP:$NAS_EXPORT_PATH /mnt

touch /mnt/test && ls -l /mnt/test && rm /mnt/test

sudo umount /mnt
```

Write the export path exactly as `showmount` prints it, for example `/volume1/k8s`.

Expected: `showmount` lists the export, with your cluster's subnet next to it, and the file is created and removed with no error.


```
-rwxrwxrwx 1 1024 users 0 Dec  9 14:43 /mnt/test
```

Some NAS models refuse `nfsvers=4.1`, so this guide uses `4.0`.

#### Step 6: Create the NFS files

Run in **[DEV]**:

```
mkdir -p infra/storage/csi-driver-nfs
```

```bash
cat > infra/storage/csi-driver-nfs/sc.yaml <<'EOF'
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: nfs-csi
provisioner: nfs.csi.k8s.io
parameters:
  server: <NAS_IP>
  share: <NAS_EXPORT_PATH>
reclaimPolicy: Retain
volumeBindingMode: Immediate
mountOptions:
  - nfsvers=4.0
EOF
```

The file has two placeholders, `<NAS_IP>` and `<NAS_EXPORT_PATH>`. Set the variables to your NAS's values (the examples are from _Your values_), replace the placeholders, then check that none is left. The path contains slashes, so `sed` uses `|` between its parts instead of `/`.

Run in **[DEV]**:

```bash
NAS_IP=192.168.0.7

NAS_EXPORT_PATH=/volume1/k8s

sed -i -e "s|<NAS_IP>|$NAS_IP|" -e "s|<NAS_EXPORT_PATH>|$NAS_EXPORT_PATH|" infra/storage/csi-driver-nfs/sc.yaml

grep -n "<" infra/storage/csi-driver-nfs/sc.yaml
```

The `grep` line must print nothing. 

`Retain` keeps the data when a claim is deleted, which is what lets it survive a rebuild. This driver cannot resize volumes, so the NAS quota is the real limit.

Run in **[DEV]**:

```bash
cat > infra/storage/csi-driver-nfs/kustomization.yaml <<'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - sc.yaml

helmCharts:
  - name: csi-driver-nfs
    repo: https://raw.githubusercontent.com/kubernetes-csi/csi-driver-nfs/master/charts
    version: v4.13.4
    releaseName: csi-driver-nfs
    namespace: kube-system
EOF
```

The driver goes into `kube-system`, as its own documentation does.

**Where these files come from.**

|File|Where it comes from|Reference|
|---|---|---|
|`sc.yaml`|Adapted from the example `StorageClass` in the csi-driver-nfs repository, which sets `provisioner: nfs.csi.k8s.io`, `server` and `share` under `parameters` (you change both to your NAS), `volumeBindingMode: Immediate` and `mountOptions`. Two values differ from that example: `reclaimPolicy` is `Retain` (the example has `Delete`), and `nfsvers` is `4.0` (the example has `4.1`), because some NAS models refuse `4.1`. The AWS Storage Gateway documentation shows the same driver with `reclaimPolicy: Retain`|csi-driver-nfs example README: `https://github.com/kubernetes-csi/csi-driver-nfs/blob/8276121306f2/deploy/example/README.md`. AWS Storage Gateway, Working with NFS CSI drivers: `https://docs.aws.amazon.com/filegateway/latest/files3/use-nfs-csi.html`. The driver parameters page, `https://github.com/kubernetes-csi/csi-driver-nfs/blob/master/docs/driver-parameters.md`, was opened on 26 Nov 2026 through a mirror of it, `https://git.histb.com/kubernetes-csi/csi-driver-nfs/blob/master/docs/driver-parameters.md`: it lists `server` and `share` as required, `subDir` and `mountPermissions` as optional, and shows `mountOptions` with `nfsvers=4.1`|
|`kustomization.yaml`|The same `helmCharts` list as the OpenEBS file. The chart address and the `kube-system` namespace are the ones in the project's Helm install instructions. The chart version is in _Appendix: Version compatibility and sources_|The project's chart README, `https://github.com/kubernetes-csi/csi-driver-nfs/blob/master/charts/README.md`, was **not opened**. The chart address `https://raw.githubusercontent.com/kubernetes-csi/csi-driver-nfs/master/charts` and the `kube-system` namespace also appear in F5's installation steps for this driver, `https://clouddocs.f5.com/bigip-next-for-kubernetes/latest/bnk-storage-class.html`, a third-party page opened on 26 Nov 2026. For `helmCharts`, see the Kustomize references above|

#### Step 7: Apply it

Run in **[DEV]**:

```bash
kustomize build --enable-helm infra/storage/csi-driver-nfs | kubectl apply --server-side -f -

kubectl rollout status deploy/csi-nfs-controller -n kube-system --timeout=120s

kubectl rollout status ds/csi-nfs-node -n kube-system --timeout=120s

kubectl get pods -n kube-system | grep csi-nfs

kubectl get storageclass
```

This render also writes a `charts/` folder, in `infra/storage/csi-driver-nfs`, which is not committed for the same reason as in step 3.

Expected: the controller and node pods `Running`, and two classes, `openebs-hostpath` and `nfs-csi`. 

Output

```
csi-nfs-controller-7f8cc69c8-fbl26   5/5     Running   0            31s
csi-nfs-node-kbvzq                   3/3     Running   0            31s
```

```
NAME               PROVISIONER        RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
nfs-csi            nfs.csi.k8s.io     Retain          Immediate              false                  38s
openebs-hostpath   openebs.io/local   Delete          WaitForFirstConsumer   false                  25m
```

#### Step 8: Test it: write, delete the pod, read back

A write alone proves little. The proof is a file that survives a deleted pod and is read by a new one. 

Run in **[DEV]**:

```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: nfs-test
  namespace: default
spec:
  accessModes: [ReadWriteMany]
  storageClassName: nfs-csi
  resources:
    requests:
      storage: 100Mi
---
apiVersion: v1
kind: Pod
metadata:
  name: nfs-test
  namespace: default
spec:
  containers:
    - name: t
      image: busybox:1.36
      command: ["sh", "-c", "echo hello-nfs > /data/f && cat /data/f && sleep 3600"]
      volumeMounts:
        - name: d
          mountPath: /data
  volumes:
    - name: d
      persistentVolumeClaim:
        claimName: nfs-test
EOF
```

```bash
kubectl wait --for=condition=Ready pod/nfs-test --timeout=120s

kubectl logs nfs-test

kubectl delete pod nfs-test
```

Expected: the log prints `hello-nfs`. 

Now start a new pod that only **reads**, so the file can only come from the NAS:

Run in **[DEV]**:

```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: nfs-test
  namespace: default
spec:
  containers:
    - name: t
      image: busybox:1.36
      command: ["sh", "-c", "cat /data/f; sleep 3600"]
      volumeMounts:
        - name: d
          mountPath: /data
  volumes:
    - name: d
      persistentVolumeClaim:
        claimName: nfs-test
EOF
```

```bash
kubectl wait --for=condition=Ready pod/nfs-test --timeout=120s

kubectl logs nfs-test
```

Expected: `hello-nfs` again, with the first pod already deleted.

Cleanup is manual with `Retain`. 

Run in **[DEV]**:

```bash
PV=$(kubectl get pvc nfs-test -o jsonpath='{.spec.volumeName}')

kubectl delete pod nfs-test

kubectl delete pvc nfs-test

kubectl get pv "$PV"

kubectl delete pv "$PV"
```

Expected: the volume shows `Released` before you delete it.

Output:
```
NAME                                       CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS     CLAIM              STORAGECLASS
pvc-2e764458-5889-4249-8e37-cbe5230a1a60   100Mi      RWX            Retain           Released   default/nfs-test   nfs-csi
```

Deleting the volume does **not** touch the NAS, so delete the `pvc-...` folder inside `<NAS_EXPORT_PATH>` on the NAS yourself.

### Step 9: Commit and push

Everything you wrote in this chapter is a plain file, so save it to Git.

Add the whole `infra/storage` folder. 

The downloaded `charts/` folders inside it are ignored, so Git skips them by itself.

If you skipped the NFS part, the `csi-driver-nfs` folder does not exist and only the OpenEBS files are listed.

Run in **[DEV]**:

```bash
git add .

git status --short
```

You should see five new files and nothing else:

```
A  "docs/06 storage local OpenEBS and NFS.md"
A  infra/storage/csi-driver-nfs/kustomization.yaml
A  infra/storage/csi-driver-nfs/sc.yaml
A  infra/storage/openebs/kustomization.yaml
A  infra/storage/openebs/ns.yaml
A  infra/storage/openebs/values.yaml
```

_Reconstructed_: not yet run. If a `charts/` file is listed, the `.gitignore` line is missing: see _Workstation and dev container setup_. Do not commit it.

Run in **[DEV]**:

```bash
git commit -m "Add OpenEBS hostpath and NFS CSI storage"

git push origin main

git status --short
```

The last command must print nothing.

## 4. Checkpoint

- [ ] **[DEV]** `kubectl get storageclass` shows `openebs-hostpath` and no `local-path`
- [ ] **[DEV]** `kubectl get pods -n openebs` shows one provisioner pod `Running`
- [ ] The test claim became `Bound`, the log printed `hello`, and `kubectl get pv` was empty after the delete
- [ ] If you use NFS: the hand mount from the Pi worked
- [ ] If you use NFS: the `csi-nfs` pods in `kube-system` are `Running` and `nfs-csi` is listed
- [ ] If you use NFS: a new pod read back the file, and the volume showed `Released` after its claim was deleted
- [ ] **[DEV]** `git status --short` prints nothing after the push, and no `charts/` folder was committed

## 5. If it fails

|Symptom|Cause|Fix|
|---|---|---|
|`unknown shorthand flag: 'c' in -c` when rendering|You ran `kubectl kustomize --enable-helm`. Its built-in Kustomize does not work with Helm 4|Use `kustomize build --enable-helm`|
|The render or the apply installs Loki, Alloy or MinIO|`loki` and `alloy` are not set to `enabled: false` in `values.yaml`|Add them as in step 2 and render again. Delete the extra objects from the `openebs` namespace|
|`kubectl get pods -n openebs` is empty|The apply failed or ran in the wrong folder|Run the step 3 command again and read its output|
|A claim stays `Pending` with `openebs-hostpath`|No pod uses it yet. That is normal for this class|Start the pod. The claim binds when a pod is scheduled|
|A claim and its pod both stay `Pending`|The provisioner is not running|`kubectl -n openebs get pods` and `kubectl -n openebs logs deploy/openebs-localpv-provisioner`|
|A claim with no `storageClassName` stays `Pending`|No default storage class exists|Add `storageClassName: openebs-hostpath` to the claim|
|`showmount: command not found`, or `mount.nfs: Operation not permitted`|You ran the test in the dev container. A container has no NFS client set up and cannot mount shares. Real errors, 16 Nov 2026|Run the test on the Pi (`ssh <CP_NODE_NAME>`), and use the full export path as `showmount` prints it|
|The hand mount says `access denied`|The NAS export does not allow the Pi's address|Fix the NAS permission rule for `<CP_NODE_IP>` or `<LAN_SUBNET>`|
|The hand mount says "Protocol not supported"|The NAS does not offer that NFS version|Use `nfsvers=4.0`, in the mount and in `sc.yaml`|
|The NFS claim stays `Pending`, or a pod sticks in `ContainerCreating`|The driver pods are not running, the share path is wrong, or the Pi cannot mount the share|`kubectl -n kube-system get pods \| grep csi-nfs` and `kubectl describe pvc nfs-test`. Repeat the hand mount|
|A `StorageClass` change fails to apply|`parameters`, `reclaimPolicy` and `mountOptions` cannot be changed on an existing class|Delete the class and apply it again. Existing volumes keep their own settings|

**Next:** _cert-manager and HTTPS certificates_. The Argo CD chapter later adopts these folders as Applications.