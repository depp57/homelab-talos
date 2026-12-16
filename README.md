<div align="center">

# homelab-talos

This repository contains the configuration of my kubernetes homelab running on [Talos](https://www.talos.dev/).

</div>

## Preamble

My previous iteration of this cluster, also using GitOps can be found at `https://github.com/depp57/ops`.

<details>

I started this journey during the final year of my studies on October 1st 2023, after a 6-month internship at a company
specializing in Kubernetes and OpenShift. I loved the experience and wanted to learn more by building my own cluster.

![initial commit](doc/initial-commit-ops.png)

I made three major mistakes:

- **Automated... But not enough.** When I moved from my apartment, I understood that I have not automated everything,
  and it will be painful to rebuild everything.
- **No backup for storage.** I lost my data when I moved.
- **All secrets were hardcoded in the git repo.** Initially, to save time, I hardcoded them, planning to address this later.
  Now, the repository is saturated with secrets, preventing me from making it public without first rewriting the entire Git history.

</details>

## Folder structure

```shell
├── 📂 doc          # Documentation
├── 📂 apps         # Applications
│   └── 📂 infra    # Infrastructure/system related apps (storage, ingress-controller, ...)
├── 📂 bootstrap    # Kubernetes bootstrap config
└── 📂 talos        # Talos OS configuration
```

## Deployment

I try to automate almost everything, keeping the deployment as simple as possible.

```shell
# 1. Clone the repo
git clone https://github.com/depp57/homelab-talos.git

# 2. Install the required tools:
#   - talosctl: Official Talos CLI
#       https://docs.siderolabs.com/talos/v1.13/getting-started/talosctl
#   - talhelper: Manage Talos configs declaratively
#       https://budimanjojo.github.io/talhelper/latest/installation/
#   - sops: Manage secrets in config files
#       https://github.com/getsops/sops/releases

# 3. Download the Talos Linux ISO. Required extensions/kernel modules will be automatically downloaded during step 8.
wget https://github.com/siderolabs/talos/releases/download/v1.13.9/metal-amd64.iso

# 4. Boot your hardware using the ISO you just downloaded
#   Ensure secureboot is in 'setup' mode before booting Talos. The ISO bootloader will enroll the keys in the UEFI firmware

# 5. Once you'll see the Talos dashboard, unmount the ISO or unplug the USB drive
#   This prevents you from accidentally installing to the USB drive

# 6. Generate static manifests for services required during bootstrap (e.g. argocd, cilium, external-secrets)
bash ./bootstrap/generate-manifests.sh

# 7. List your disks, and choose which one to use for the installation
talosctl get disks --insecure --nodes <ip_address>
#   Then update ./talos/talconfig.yaml -> nodes.installDisk accordingly.

# 8. Generate and apply Talos config
cd talos
talhelper genconfig # Automatically uses talsecret.sops.yaml and decrypt it using sops
talosctl apply-config --insecure -n <ip_address> --file ./clusterconfig/homelab-server1.yaml
cd ..

# 9. Save Talos config locally to avoid repeating --node and --endpoint parameters
talosctl config merge ./clusterconfig/talosconfig

# 10. Bootstrap the etcd cluster
talosctl bootstrap

# 11. Get kubernetes access through kubectl, either:
#   -> Merge your new cluster into your local Kubernetes configuration:
talosctl kubeconfig
#   -> Specify a filename if you prefer not to merge with your default Kubernetes configuration:
talosctl kubeconfig alternative-kubeconfig-name
```

And voilà! You can now run kubectl commands.

Thanks to `inlineManifests` defined in `./talos/talconfig.yaml`, **argoCD** is automatically deployed during bootstrapping.
ArgoCD will then take care of installing all other apps in the cluster.

Additionally, a Kubernetes Secret `bitwarden-access-token` is created in the `infra-external-secrets` namespace, which is
used by the operator to fetch secrets and create `Secret` from `ExternalSecret`.

In a few minutes, you'll get a running cluster with all workload up & running.

## Hardware

Currently, it is a single-node cluster.

|      **Device**      | **Hostname** | **RAM** |      **CPU**      | **Disk** | **GPU** |
|:--------------------:|:------------:|:-------:|:-----------------:|:--------:|:-------:|
| Intel NUC NUC10i3FNK | server1      | 32GB    | I3-10110U · 2C/4T | 1To NVMe | N/A     |

## Network diagram

![home network](doc/home-network.jpg)


# TODO

- think of a way to hide bot commits
- Automatic update dependencies with renovate
- explain DNS tricks for local LAN
- External Secrets Operator : delegates to a proper secret management tool (secret rotation, nice UI, etc.)
  - infisical (free plan) (or bitwarden with https://bitwarden.com/products/secrets-manager/#pricing?)
- auto backup etcd to s3 (explain why - longhorn storage)
- doc: metallb disabled since [Cilium replaces it](https://docs.cilium.io/en/stable/network/lb-ipam/).


# Disaster recovery

https://gist.github.com/MahdadGhasemian/0a0a88158d4c07f8082352aad488804e (works, tested)

## Backup strategy

| What | Where | How |
|---|---|---|
| Application data (PVCs) | Longhorn → NFS at `nfs://192.168.1.20:/mnt/k8s_backups` | Recurring jobs in `apps/infra/longhorn-storage/recurring-jobs.yaml` |
| Cluster manifests | This Git repo | GitOps |
| Talos node config | `talos/talconfig.yaml` + encrypted `talsecret.sops.yaml` | Committed (secrets SOPS-encrypted) |
| Runtime secrets | Bitwarden Secrets Manager | Pulled via External Secrets Operator |

## Off-cluster prerequisites

Recovery is only possible if **all** of the following survive the disaster. Each one is a single point of failure — back them up off-site:

- 🗝️ **SOPS age key** — `~/.config/sops/age/keys.txt`. Without it you can't decrypt the Bitwarden token nor the Talos secrets.
- 🔑 **Bitwarden Secrets Manager access token** — encrypted in repo, decryptable with the age key above.
- 📦 **NFS backup share** — `192.168.1.20:/mnt/k8s_backups`. Same physical location as the cluster, so it dies in the same fire. Mirror it off-site (rsync to a cloud bucket, second NAS, etc.).
- 🌳 **This Git repo** — pushed to GitHub.

If any of these is lost, recovery becomes proportionally harder (or impossible).

## Levels of recovery

### Level 1 — Single PVC restore

A volume got corrupted, was accidentally deleted, or you want to roll back data.

1. In Longhorn UI → **Backup** tab, find the relevant volume → **Restore Latest Backup** (or pick an earlier one).
2. Once the restored volume shows **Detached**, click it → **Create PV/PVC** with the original PV/PVC names + namespace so the existing workload binds to it.
3. If a Pod was using the old PVC, scale its owner to 0 first, delete the old PVC, restore as above, scale back up.

For workloads managed by an operator (e.g. prometheus-operator), suspend the operator first so it doesn't fight you:

```bash
kubectl -n infra-monitoring scale deploy/monitoring-kube-prometheus-operator --replicas=0
# … swap PVC …
kubectl -n infra-monitoring scale deploy/monitoring-kube-prometheus-operator --replicas=1
```

### Level 2 — Longhorn reinstall

Longhorn itself is broken. Backup data on NFS is fine.

1. Scale every workload that uses a Longhorn PVC down to 0.
2. Delete the ArgoCD Application: `kubectl -n infra-argocd delete application longhorn-storage`.
3. Run the official Longhorn uninstall (sets `deleting-confirmation-flag`, runs the uninstall job, then deletes CRDs). See [Longhorn docs](https://longhorn.io/docs/1.11.1/deploy/uninstall/).
4. Re-apply the ApplicationSet → ArgoCD redeploys Longhorn → it auto-discovers all backups on the NFS target.
5. Restore each PVC as in Level 1.

### Level 3 — Full cluster recovery

The cluster (or the whole NUC) is gone. This is the runbook that matters.

#### Phase 1 — Rebuild the cluster

Follow the standard [Deployment](#deployment) steps to bring up Talos, ArgoCD, and the bootstrap apps. Stop **before** ArgoCD starts syncing stateful applications — they'll otherwise create empty PVCs that you'll have to delete.

The simplest way to keep them paused: leave them as-is (selfHeal is off), and when needed, individually scale workloads to 0 *before* you create their PVCs.

#### Phase 2 — Wait for Longhorn to discover backups

Once the `longhorn-storage` ArgoCD app is healthy, the `default` BackupTarget reconciles against the NFS share and the previous `BackupVolume`s reappear automatically — no extra config needed.

```bash
kubectl get backupvolumes -n infra-longhorn-storage
# Should list one entry per PVC that was being backed up.
```

#### Phase 3 — Identify which backup belongs to which PVC

Each `BackupVolume` carries a `KubernetesStatus` label with the original namespace, PVC name, and PV name. Use it to map backups to apps:

```bash
kubectl get backupvolume -n infra-longhorn-storage -o json | python3 -c "
import json, sys
for v in json.load(sys.stdin)['items']:
    ks = json.loads(v['status']['labels']['KubernetesStatus'])
    print(f\"{v['metadata']['name']}\")
    print(f\"  namespace: {ks['namespace']}\")
    print(f\"  pvcName:   {ks['pvcName']}\")
    print(f\"  pvName:    {ks['pvName']}\")
    print()
"
```

#### Phase 4 — Restore each PVC

For every workload, *before* it starts:

1. **Stateful workload via operator (Prometheus, etc.)**: scale the operator to 0 so it stops reconciling, scale the StatefulSet to 0, delete the empty PVC.
2. **Plain Deployment**: scale the Deployment to 0, delete the empty PVC.
3. **Workload not deployed yet** (e.g. apps not in ArgoCD): just create the namespace.

Then in the Longhorn UI:

- **Backup** tab → expand the relevant `BackupVolume` → **Restore Latest Backup**.
  - **Name**: reuse the original PV name (the `pvName` from phase 3) for clarity.
  - **Number of Replicas**: `1`.
- Wait for `Detached` → click the volume → **Create PV/PVC**.
  - **PV Name**: original `pvName`.
  - **Filesystem**: `ext4`.
  - ✓ **Create PVC** — set the original `namespace` and `pvcName` exactly. For StatefulSet-owned PVCs the name *must* match `<volumeClaimTemplate>-<sts>-<ordinal>` or the STS won't pick it up.

Then resume the workload (scale operator/STS/deployment back up).

#### Phase 5 — Verify

- For each restored PVC: `kubectl -n <ns> get pvc <name>` shows `Bound`.
- For each app: hit its UI / query its data → confirm history extends back to before the disaster (e.g. Grafana metrics from days ago, Jellyfin library populated, etc.).
- ArgoCD may show some apps `OutOfSync` because PV/PVCs created via the Longhorn UI aren't in git. **Do not click Sync with prune enabled** — it will delete the restored PVC. Leave selfHeal off (the default in this repo).

## Testing

A backup strategy you haven't tested isn't a backup strategy. Exercise the levels periodically:

- **Level 1**: every release that changes Longhorn or a stateful app — restore one PVC to a side volume and diff.
- **Level 2**: once a quarter — uninstall Longhorn, reinstall, verify backups are visible. Doesn't require any downtime of the node itself.
- **Level 3**: once a year — full Talos wipe, follow this runbook end-to-end, time it. Update this doc with anything that didn't match reality.