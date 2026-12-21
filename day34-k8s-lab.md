# DevOps Winter Arc — Day 34/90: Kubernetes Deployment & Operations Lab

**Date:** December 17, 2026  
**Week Mapping:** Revision + Integration Project Week (Day 5 of 7)  
**Repository:** `winter-arc-integration-project`  
**Cluster / Namespace:** Docker Desktop Kubernetes (`v1.36.1`) / `day34-revision`  
**Image:** `winter-arc-app:day32` (Container Port: `3000/TCP`)  
**Host Access Mapping:** `8081:80` (Service `ClusterIP` Port `80` → `targetPort: 3000`)

---

## 1. Objective

Deploy, expose, scale, update, and troubleshoot the Day 32 containerized Node.js/Express application on a local Kubernetes cluster inside an isolated namespace (`day34-revision`) with:
- Declarative manifests grouped under `k8s/` (`configmap.yaml`, `deployment.yaml`, `service.yaml`)
- Non-secret runtime configuration injected via a `ConfigMap` (`APP_ENV=revision`)
- Internal service discovery using a `ClusterIP` `Service` (`revision-app`)
- Replica scaling (`2 → 3`), rollout history inspection, and rollback recovery
- Real troubleshooting diagnostics and verification screenshots

---

## 2. Architecture

![Day 34 Kubernetes Architecture](screenshots/day34-architecture.png)

### Resources Overview

| Resource | Name | Details | Ports / Config | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Namespace** | `day34-revision` | Isolated lab namespace | — | Scopes all Day 34 resources |
| **ConfigMap** | `revision-app-config` | `APP_ENV=revision` | Injected via `envFrom` | Non-secret runtime config |
| **Deployment** | `revision-app` | `winter-arc-app:day32`, `3` replicas | `containerPort: 3000` | Manages Pods & RollingUpdates |
| **Service** | `revision-app` | `ClusterIP` (`app=revision-app`) | `80/TCP → 3000/TCP` | Internal load-balanced access |

### File Layout (Manifests Grouped Under `k8s/`)

```text
winter-arc-integration-project/
├── k8s/
│   ├── configmap.yaml       # Non-secret APP_ENV=revision config
│   ├── deployment.yaml      # Deployment (revision-app, port 3000)
│   └── service.yaml         # ClusterIP Service (port 80 -> 3000)
├── docs/
│   └── day34-k8s-lab.md
└── screenshots/
    ├── day34-architecture.png
    ├── day34-01-deployment-pods-ready.png
    ├── day34-02-service-clusterip.png
    ├── day34-03-port-forward-curl-response.png
    ├── day34-04-rollout-history-undo.png
    └── day34-05-troubleshooting-diagnosis-fix.png
```

---

## 3. Implementation & Verification

### A. Create Namespace, Apply Manifests & Verify Readiness

```bash
kubectl create namespace day34-revision
kubectl apply -f k8s/
kubectl -n day34-revision rollout status deployment/revision-app
kubectl -n day34-revision get deploy,pods
```

**Result:**
- `deployment.apps/revision-app` reached **`3/3`** available replicas (`revision-app-78754cb697-*`).
- All Pods reported **`Running`** (`1/1` Ready, `0` restarts).

![Deployment and Pods Ready](screenshots/day34-01-deployment-pods-ready.png)

---

### B. Verify Service Details

```bash
kubectl -n day34-revision get svc -o wide
kubectl -n day34-revision describe svc revision-app
```

**Result:**
- Confirmed `ClusterIP` Service `revision-app` exposes port `80/TCP` forwarding to `TargetPort: 3000/TCP`.
- Selector `app=revision-app` matched all three Pod endpoints.

![Service ClusterIP Details](screenshots/day34-02-service-clusterip.png)

---

### C. Access the Service via Port-Forward

In Terminal 1:

```bash
kubectl -n day34-revision port-forward svc/revision-app 8081:80
```

In Terminal 2:

```bash
curl -i http://localhost:8081
```

**Result:**
- **App Response (`http://localhost:8081`):** Returned `HTTP/1.1 200 OK` with the JSON response from `winter-arc-app` running on port `3000`.
- Stopped `port-forward` cleanly with `Ctrl+C` after verification.

![Port-Forward and Curl Response](screenshots/day34-03-port-forward-curl-response.png)

---

### D. Scale, Rollout History & Rollback

```bash
# Scale to 3 replicas and verify readiness
kubectl -n day34-revision scale deployment/revision-app --replicas=3
kubectl -n day34-revision get pods
kubectl -n day34-revision get deployment revision-app

# Trigger a rollout update (harmless pod-template label patch)
kubectl -n day34-revision patch deployment revision-app --type='merge' \
  -p '{"spec":{"template":{"metadata":{"labels":{"revision-test":"v2"}}}}}'
kubectl -n day34-revision rollout status deployment/revision-app

# Inspect history and roll back
kubectl -n day34-revision rollout history deployment/revision-app
kubectl -n day34-revision rollout undo deployment/revision-app
kubectl -n day34-revision rollout status deployment/revision-app
```

**Result:**
- Rolling update cleanly cycled ReplicaSets (`revision-app-667649859c` and `revision-app-78754cb697`).
- `rollout undo` restored the previous revision with `3/3` replicas available.

![Rollout History and Rollback](screenshots/day34-04-rollout-history-undo.png)

---

## 4. Troubleshooting & Diagnostics

### Issue Diagnosed & Fixed: Local Port `8080` Conflict on `port-forward`

| Stage | Details |
| :--- | :--- |
| **Symptom** | `kubectl -n day34-revision port-forward svc/revision-app 8080:80` failed with `bind: An attempt was made to access a socket in a way forbidden by its access permissions` on `127.0.0.1:8080` and `[::1]:8080`. |
| **Evidence** | `netsh interface ipv4 show excludedportrange protocol=tcp` confirmed `8080` was **not** a Windows excluded port range. `netstat -ano | grep ":8080"` revealed **PID `5924`** was actively listening on `0.0.0.0:8080` and `[::]:8080`. |
| **Root Cause Fix** | Left PID `5924` untouched and forwarded an available local port (`8081`) instead: `kubectl -n day34-revision port-forward svc/revision-app 8081:80`. |
| **Verification** | `port-forward` bound cleanly to `127.0.0.1:8081 -> 80` and `curl -i http://localhost:8081` returned `HTTP/1.1 200 OK`. |

![Troubleshooting Diagnosis and Fix](screenshots/day34-05-troubleshooting-diagnosis-fix.png)

### Additional Diagnostic Observations

```bash
kubectl -n day34-revision describe deployment revision-app
kubectl -n day34-revision describe pod <POD_NAME>
kubectl -n day34-revision logs deployment/revision-app
kubectl -n day34-revision get events --sort-by=.lastTimestamp
```

- **App Logs:** Confirmed `Server is running on port 3000`.
- **Events:** Earlier `Warning Unhealthy` probe timeouts on `http://...:3000/health` (`context deadline exceeded`) were recorded prior to rollout; all current Pods (`revision-app-78754cb697-*`) stayed `Ready: True` with `0` restarts.

---

## 5. Key Takeaways (Interview Warm-Up)

- **Why use a `ConfigMap`?** Separates non-secret environment configuration (`APP_ENV=revision`) from the container image so config can change without rebuilding the image.
- **How does a `ClusterIP` Service route traffic?** It matches Pods via `selector` (`app=revision-app`) and forwards incoming traffic on `port` (`80`) to each Pod's `targetPort` (`3000`).
- **How does Kubernetes handle rollouts and rollbacks?** A `Deployment` manages `ReplicaSets`; changing the Pod template creates a new ReplicaSet, and `rollout undo` scales back to the previous revision's ReplicaSet cleanly.
- **What do you check first when `port-forward` fails with a bind error on Windows?** Check excluded port ranges (`netsh`) and active listeners (`netstat -ano`), then forward a free local port.

---

## 6. Completion Checklist

- [x] Created `day34-revision` namespace on Docker Desktop Kubernetes (`v1.36.1`)
- [x] Applied `k8s/configmap.yaml`, `k8s/deployment.yaml`, and `k8s/service.yaml`
- [x] Accessed the `ClusterIP` Service via `port-forward` (`8081:80`) and verified `HTTP/1.1 200 OK`
- [x] Scaled `revision-app` to `3/3` replicas and verified rollout history and `rollout undo`
- [x] Executed diagnostic commands (`describe`, `logs`, `get events`) and resolved local port `8080` conflict
- [x] Captured verification screenshots and architecture diagram under `screenshots/`
- [ ] Clean up namespace once deliverables are saved: `kubectl delete namespace day34-revision`