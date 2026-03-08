# Kustomize Observability Stack

This repository demonstrates a **GitOps-friendly Kubernetes observability stack using Kustomize overlays**.

The project shows how to structure Kubernetes manifests for multiple environments such as **dev, QA, and production**.

---

# 🧰 Technologies

* Kubernetes
* Kustomize
* ArgoCD
* Elasticsearch
* Kibana

---

# 📦 Repository Structure

```
simple-platform/
├── argocd/
│   └── applications/
│
└── simple-observability/
    ├── base/
    └── overlays/
        ├── dev/
        ├── qa/
        └── prod/
```

---

# 🏗️ Architecture

The repository follows a **Kustomize base/overlay pattern**.

```
base
 │
 ├── elasticsearch
 ├── kibana
 └── namespace
 │
 ▼
overlays
 ├── dev
 ├── qa
 └── prod
```

Each environment customizes the base configuration using overlays.

---

# ▶️ Deployment

Apply using Kustomize:

```
kubectl apply -k simple-observability/overlays/dev
```

Or integrate with ArgoCD for GitOps automation.

---

# 🎯 Concepts Demonstrated

* Kustomize overlays
* multi-environment configuration
* Kubernetes observability stack
* GitOps deployment structure
