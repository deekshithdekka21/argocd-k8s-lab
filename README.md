# Kubernetes + Argo CD lab: GitOps deploy, break and troubleshoot

A local lab where Argo CD deploys a small nginx app from this repo, then gets broken on purpose so each failure can be diagnosed from the Argo CD UI, the `argocd` CLI and `kubectl`.

Write-up with every break, the outputs and screenshots: **https://argocd-lab-blog.vercel.app**

## What's in the repo

| Path | What it is |
|---|---|
| `apps/web-app/` | The app Argo CD syncs: an nginx Deployment (3 replicas) and a Service |
| `k8s-basics/app.yaml` | Stage 1 manifests applied with plain `kubectl` (ConfigMap, Secret with a dummy value, Deployment, Service) in namespace `demo-app` |
| `docs/lab-report.md` | The full report (same text as the blog post) |
| `argocd-lab-blog/` | The one-page site that renders the report |

## Tested with

- MacBook Air M2, 8 GB RAM, Docker Desktop
- kind, single-node cluster (Kubernetes v1.37)
- Argo CD v3.6.4 and the `argocd` CLI

On 8 GB of RAM, run only one kind cluster at a time and stop it when you're done (see Clean up).

## 1. Create the cluster

```bash
kind create cluster --name argocd-lab
kubectl cluster-info --context kind-argocd-lab
```

## 2. Install Argo CD

From the [Argo CD Getting Started guide](https://argo-cd.readthedocs.io/en/stable/getting_started/), pinned to the version I used:

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.4/manifests/install.yaml
kubectl get pods -n argocd
```

Install the CLI, open the UI and log in:

```bash
brew install argocd
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

In a second terminal:

```bash
argocd admin initial-password -n argocd
argocd login localhost:8080
```

The UI is at https://localhost:8080 (user `admin`). The certificate is self-signed, so the browser and CLI will warn about it.

## 3. Deploy the app with Argo CD

```bash
argocd app create web-app \
  --repo https://github.com/deekshithdekka21/argocd-k8s-lab.git \
  --path apps/web-app \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace gitops-demo \
  --sync-option CreateNamespace=true \
  --sync-policy automated --auto-prune --self-heal
```

Check it:

```bash
argocd app get web-app
kubectl get pods -n gitops-demo
```

You want `Sync Status: Synced` and `Health Status: Healthy`, with 3 `web-app` Pods running.

From here, every change goes through Git: edit `apps/web-app/`, commit, push, and Argo CD applies it. The breaks I ran (wrong path, private repo, invalid YAML, bad image tag, manual drift, missing namespace, prune, rollback) are in the [write-up](https://argocd-lab-blog.vercel.app).

## 4. Clean up

Pause the lab and keep everything:

```bash
docker stop argocd-lab-control-plane
```

Start it again later with `docker start argocd-lab-control-plane`.

Delete everything:

```bash
argocd app delete web-app --yes
kind delete cluster --name argocd-lab
```

## How I built this

I planned the steps and analysed the results with help from Claude. I ran every command myself, and every result in the write-up comes from my own runs.
