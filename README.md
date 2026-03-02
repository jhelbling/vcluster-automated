# vCluster in Docker (vind) — Full Automation

> **Stop using KinD.** Run real virtual Kubernetes clusters directly in Docker — no host cluster needed.
> Based on [vCluster v0.31.0+](https://www.vcluster.com/) with Docker driver.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│  Your Machine (Docker Host)                                  │
│                                                             │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  vCluster Control Plane (Docker Container)            │  │
│  │  - Kubernetes API Server                              │  │
│  │  - Scheduler, Controller Manager                      │  │
│  │  - CoreDNS                                            │  │
│  └────────────────────┬──────────────────────────────────┘  │
│                       │ manages                             │
│  ┌────────────┐  ┌────┴───────┐  ┌────────────┐           │
│  │ worker-1   │  │ worker-2   │  │ worker-3   │ (Docker)  │
│  │ (Container)│  │ (Container)│  │ (Container)│           │
│  └────────────┘  └────────────┘  └────────────┘           │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Traefik LoadBalancer  →  nip.io DNS (no MetalLB!)  │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### Why vind over KinD?

| Feature | KinD | vind (vCluster in Docker) |
|---------|------|--------------------------|
| LoadBalancer support | x (needs MetalLB) | * Built-in |
| Multi-node | * | * |
| Cluster sharing | x | * (kubeconfig / Tailscale) |
| Pause/Resume | x | * |
| Image iteration | Slow (`kind load`) | * Shared Docker daemon |
| vCluster Platform UI | x | * |
| Node Autoscaler |x| * |

---

## Repository Structure

```
vind-automation/
├── .github/workflows/
│   ├── ci.yaml               # Validate configs on every PR
│   ├── vind-create.yaml      # Manual: create a cluster
│   ├── vind-destroy.yaml     # Manual: destroy a cluster
│   ├── e2e.yaml              # E2E tests in ephemeral vind per PR
│   └── nightly-cleanup.yaml  # Nightly stale cluster cleanup
│
├── vcluster/
│   ├── vcluster.yaml              # Single-node cluster
│   ├── vcluster-multi-node.yaml   # 3-node cluster
│   └── vcluster-tailscale.yaml    # Cluster sharing via Tailscale VPN
│
├── manifests/
│   ├── traefik/values.yaml        # Traefik ingress Helm values
│   ├── ingress/demo-ingress.yaml  # Ingress with nip.io DNS
│   └── sample-app/deployment.yaml # Demo nginx app
│
├── scripts/
│   ├── setup.sh              # Install all dependencies
│   ├── create-cluster.sh     # Full cluster creation
│   ├── destroy-cluster.sh    # Clean cluster removal
│   └── share-cluster.sh      # Export kubeconfig for sharing
│
├── Makefile                  # All automation commands
└── README.md
```

---

##  Quick Start

### 1. Prerequisites

- Docker Desktop (macOS/Windows) or Docker Engine (Linux)
- **Enable containerd image store** (required by vind):
  - **macOS/Windows**: Docker Desktop → Settings → General → ✅ *Use containerd for pulling and storing images*
  - **Linux**: run `make setup` — it configures this automatically

### 2. Install dependencies

```bash
make setup
```

This installs: `vcluster` CLI, `kubectl`, `helm`, and configures the Docker driver.

### 3. Create your cluster

```bash
# Single node (default)
make create

# With custom name
make create CLUSTER=my-dev

# Multi-node (3 workers)
make create-multi CLUSTER=workshop

# With Tailscale VPN for sharing
make create-vpn CLUSTER=shared-demo
```

### 4. Connect

```bash
# Opens a new shell with KUBECONFIG set
make connect CLUSTER=my-dev

# Or export the path manually:
export KUBECONFIG=~/.kube/vind/my-dev.yaml
kubectl get nodes
```

### 5. Install Traefik + Deploy app

```bash
make install-traefik CLUSTER=my-dev
make deploy-app      CLUSTER=my-dev

# Access: http://demo-app.<LoadBalancer-IP>.nip.io
```

---

## 🔄 GitHub Actions Workflows

### CI (automatic on every push/PR)

```
.github/workflows/ci.yaml
```
- Validates all YAML configs
- Lints Kubernetes manifests with `kubeval`
- Runs `helm lint` on Traefik values
- Shell script linting with `shellcheck`

### Create Cluster (manual)

Go to **Actions → Create vCluster in Docker → Run workflow**

Inputs:
- `cluster_name` — e.g. `demo`, `workshop`
- `config` — single-node / multi-node / tailscale
- `install_traefik` — true/false
- `deploy_sample_app` — true/false

The kubeconfig is saved as a **GitHub Actions artifact** (1 day retention).

> ️ For production use, configure a **self-hosted runner** with Docker installed.
> GitHub-hosted runners support Docker but have ephemeral storage.

### Destroy Cluster (manual)

**Actions → Destroy vCluster in Docker → Run workflow**
- Type `yes` to confirm

### E2E Tests (automatic on PRs to `main`)

Spins up an ephemeral vind cluster, runs tests, then destroys it automatically.
Triggered on changes to `manifests/`, `vcluster/`, or `scripts/`.

### Nightly Cleanup

Runs at 02:00 UTC every night.  
Removes any leftover `e2e-*` Docker containers from CI runs.

---

## 🌐 DNS with nip.io

vind assigns a **real Docker network IP** to LoadBalancer services — no MetalLB needed.

```bash
# Get Traefik's IP
kubectl get svc -n traefik traefik -o jsonpath='{.status.loadBalancer.ingress[0].ip}'
# e.g.: 172.18.255.254

# Your app is available at:
# http://demo-app.172.18.255.254.nip.io
# http://any-subdomain.172.18.255.254.nip.io
```

---

## 🤝 Sharing the Cluster

```bash
# Export kubeconfig
make share-cluster CLUSTER=my-dev OUTPUT=/tmp/shared-kubeconfig.yaml

# Share the file. Recipient uses:
export KUBECONFIG=/tmp/shared-kubeconfig.yaml
kubectl get nodes
```

For cross-machine sharing, use `vcluster/vcluster-tailscale.yaml` — requires Tailscale VPN on both machines.

---

## 💤 Pause / Resume

```bash
make pause  CLUSTER=my-dev   # Free Docker resources (containers stopped)
make resume CLUSTER=my-dev   # Restore the cluster
```

---

## 🗑️ Cleanup

```bash
make destroy CLUSTER=my-dev   # Destroy one cluster
make clean-all                # Destroy ALL vind clusters
```

---

## 🔧 Configuration Reference

### vcluster.yaml — Single node
| Field | Purpose |
|-------|---------|
| `experimental.docker.nodes[].name` | Docker container name for the worker node |
| `controlPlane.statefulSet.resources` | CPU/Memory for the control plane |
| `integrations.metricsServer` | Enable Kubernetes metrics |

### vcluster-tailscale.yaml — Sharing
| Field | Purpose |
|-------|---------|
| `privateNodes.vpn.enabled` | Enable Tailscale VPN |
| `privateNodes.vpn.nodeToNode.enabled` | Direct node-to-node traffic |
| `platform.apiKey.secretName` | vCluster Platform API key secret |

---

## Troubleshooting

**`Error: containerd image store not enabled`**
```bash
# Linux
echo '{"features":{"containerd-snapshotter":true}}' | sudo tee /etc/docker/daemon.json
sudo systemctl restart docker
# macOS: Docker Desktop → Settings → General → Use containerd
```

**`LoadBalancer stuck in <pending>`**
```bash
# Check vCluster version >= 0.31.0
vcluster version
# Recreate with correct config — vind handles LB automatically
```

**`Cannot connect to cluster after sharing`**
- Ensure the recipient has Tailscale running (for tailscale config)
- Or replace `127.0.0.1` in the kubeconfig with your host's actual IP

---
