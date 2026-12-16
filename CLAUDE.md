# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Single-node Kubernetes homelab running on **Talos Linux**, managed via **GitOps with ArgoCD**. The cluster runs on an Intel NUC (192.168.1.10) with all workloads scheduled on the control plane node.

## Architecture

### Bootstrap Flow

1. `talos/talconfig.yaml` defines the cluster (processed by **talhelper** to generate node configs)
2. `talosctl` bootstraps the node, deploying critical components as **inlineManifests**: Cilium (CNI), ArgoCD, and External Secrets Operator
3. ArgoCD takes over, syncing all apps from Git automatically

### ArgoCD ApplicationSets

Two ApplicationSets in `bootstrap/argocd/applicationSet.yaml` auto-discover apps:
- **apps** — scans `apps/*/` (user workloads) → deployed to `<app-name>` namespace
- **apps-infra** — scans `apps/infra/*/` → deployed to `infra-<app-name>` namespace

Sync policy: automated + prune enabled, selfHeal disabled (allows manual debugging).

### Secret Management

- **SOPS** with **age** encryption for secrets committed to Git (`.sops.yaml` config)
- **External Secrets Operator** fetches runtime secrets from **Bitwarden Secrets Manager**
- Flow: encrypted `talsecret.sops.yaml` → `bootstrap/generate-manifests.sh` decrypts locally → Bitwarden token deployed → ESO syncs secrets into apps

### Networking

- **Cilium**: CNI + kube-proxy replacement + L2/LB IPAM
- **Traefik**: Ingress controller with Let's Encrypt TLS (DNS-01 via OVH)
- **Authentik**: SSO/OIDC forward auth middleware
- Domain: `sachathommet.fr` with wildcard TLS

## Repository Structure

```
talos/           Talos OS config (talconfig.yaml is the source of truth, clusterconfig/ is generated & gitignored)
bootstrap/       Components deployed during cluster bootstrap (ArgoCD, Cilium, External Secrets)
apps/            User application deployments (portfolio, affine, media)
apps/infra/      Infrastructure apps (cert-manager, traefik, longhorn, authentik, monitoring stack)
```

### App Structure Convention

Each app directory uses **Kustomize** (often with `helmCharts` for Helm integration):
- `kustomization.yaml` — base config, often containing `helmCharts` with pinned versions
- Standard K8s manifests: deployment, service, ingress-route, pvc, configmap, etc.

## Key Commands

```bash
# Generate Talos node configs from talconfig.yaml
talhelper genconfig

# Apply Talos config to node
talosctl apply-config --nodes 192.168.1.10 -f talos/clusterconfig/homelab-server1.yaml

# Bootstrap: generate & decrypt manifests locally
./bootstrap/generate-manifests.sh

# Decrypt a SOPS-encrypted file
sops -d <file>.sops.yaml

# Build kustomize output (with Helm support)
kustomize build --enable-helm <app-dir>
```

## Conventions

- **Commit messages**: Conventional Commits — `feat(component):`, `fix(component):`, `chore(component):`
- **Helm charts**: Managed through Kustomize's `helmCharts` field, always version-pinned
- **No generated files in Git**: `clusterconfig/` and built manifests are gitignored
- **ServerSideApply**: Enabled for CRD-heavy apps (external-secrets, monitoring)
