# Docker Sample Voting App — Production-Ready Kubernetes

A fully improved Kubernetes deployment of the classic Docker Voting App, with a CI/CD pipeline, Kustomize overlays, and a one-command bootstrap.

---

## Architecture

```
                         ┌─────────────────────────────────────────────┐
                         │             kind Cluster                     │
                         │                                              │
  Browser  ──────────►  │  NGINX Ingress Controller                    │
  vote.local             │    │                                         │
  result.local           │    ├──► vote (Flask, 1–2 replicas)          │
                         │    │         │                               │
                         │    │         ▼                               │
                         │    │       Redis (queue)                     │
                         │    │         │                               │
                         │    │         ▼                               │
                         │    │       worker (.NET)                     │
                         │    │         │                               │
                         │    │         ▼                               │
                         │    │       db (Postgres StatefulSet)         │
                         │    │         ▲                               │
                         │    └──► result (Node.js, WebSocket)         │
                         │                                              │
                         └─────────────────────────────────────────────┘
```

**Data flow:** User votes via Flask → queued in Redis → .NET worker dequeues and writes to Postgres → result Node.js app reads Postgres via WebSocket and updates the browser in real time.

---

## What Changed vs. the Original Manifests

| Area | Original | Improved | Why |
|------|----------|----------|-----|
| **Postgres storage** | `emptyDir` (data lost on pod restart) | `StatefulSet` + `PersistentVolumeClaim` | Data survives pod restarts and rescheduling |
| **Postgres credentials** | Plain-text in Deployment env | `Secret` + `secretKeyRef` | Keeps secrets out of YAML; first step toward Sealed Secrets |
| **Postgres service** | ClusterIP | Headless (`clusterIP: None`) | Required for StatefulSet stable network IDs |
| **Liveness/readiness probes** | None on any workload | Added on all 5 components | Prevents traffic to unready pods; enables safe rolling updates |
| **Resource requests/limits** | None | Added on all workloads | Required for scheduler decisions and prevents noisy-neighbour OOM kills |
| **Ingress** | NodePort (ports 31000/31001) | NGINX Ingress + host-based routing | Standard, scalable; no fixed port mapping; enables TLS later |
| **Manifest structure** | Single flat files | Kustomize base + overlays | Environment-specific overrides without duplication |
| **Vote replicas** | 1 | 2 (base), 1 (local overlay) | Demonstrates HA; local overlay saves resources |
| **Redis image** | `redis:alpine` (mutable tag) | `redis:7-alpine` | Pinned major version for reproducibility |
| **Worker env** | No Postgres creds passed | Reads creds from Secret | Worker .NET code reads env vars for auth |

---

## Prerequisites

| Tool | Install |
|------|---------|
| Docker | https://docs.docker.com/get-docker/ |
| kind ≥ 0.20 | https://kind.sigs.k8s.io/docs/user/quick-start/ |
| kubectl | https://kubernetes.io/docs/tasks/tools/ |
| kustomize | https://kubectl.docs.kubernetes.io/installation/kustomize/ |

---

## Running the Demo Locally

### Option A — One command (recommended)

```bash
git clone https://github.com/YOUR_USERNAME/voting-app.git
cd voting-app
./bootstrap.sh
```

Or with Make:

```bash
make demo
```

The script will:
1. Create a two-node kind cluster with port-mappings for port 80
2. Install the NGINX Ingress Controller and wait for it to be ready
3. Apply all manifests via `kustomize build k8s-specifications/overlays/local`
4. Wait for every pod to become healthy
5. Add `vote.local` and `result.local` to `/etc/hosts`

When it finishes, open **http://vote.local** and **http://result.local** in your browser.

### Option B — Step by step

```bash
# 1. Create the cluster
kind create cluster --name voting-app --config - << 'EOF'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    kubeadmConfigPatches:
      - |
        kind: InitConfiguration
        nodeRegistration:
          kubeletExtraArgs:
            node-labels: "ingress-ready=true"
    extraPortMappings:
      - containerPort: 80
        hostPort: 80
        protocol: TCP
  - role: worker
EOF

# 2. Install NGINX Ingress
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.10.1/deploy/static/provider/kind/deploy.yaml
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=180s

# 3. Deploy the app
kustomize build k8s-specifications/overlays/local | kubectl apply -f -

# 4. Wait for readiness
kubectl wait --namespace voting --for=condition=available deployment/vote --timeout=240s
kubectl wait --namespace voting --for=condition=available deployment/result --timeout=240s
kubectl wait --namespace voting --for=condition=available deployment/redis --timeout=240s
kubectl wait --namespace voting --for=condition=available deployment/worker --timeout=240s
kubectl rollout status statefulset/db --namespace voting --timeout=120s

# 5. Add hosts entries
echo "127.0.0.1 vote.local result.local" | sudo tee -a /etc/hosts

# Done — open http://vote.local
```

### Useful Make targets

```bash
make status          # show pod/svc/ingress status
make logs            # tail all pod logs
make port-forward-vote    # forward vote to localhost:8080 (bypass Ingress)
make port-forward-result  # forward result to localhost:8081
make clean           # delete the kind cluster entirely
make restart         # rolling restart of all deployments
```

---

## CI/CD Pipeline (GitHub Actions)

The pipeline lives at `.github/workflows/vote-ci.yaml` and triggers on any change under `vote/**`.

```
push to vote/** ──► Lint ──► Build & Push ──► Smoke Test (kind)
                     │           │                 │
                  flake8    ghcr.io image    ephemeral cluster
                kubeconform   + SHA tag       port-forward vote
                                              curl → assert 200
```

### Jobs

| Job | What it does |
|-----|-------------|
| **lint** | `flake8` on `vote/`, `kubeconform` on `k8s-specifications/base/` |
| **build-and-push** | Docker Buildx → GHCR, tagged `sha-<commit>` + `latest` (on `main`) |
| **smoke-test** | Fresh `kind` cluster → deploy app → `kubectl port-forward` → `curl` → assert HTTP 200 |

The pipeline fails loudly at the first failing step; subsequent jobs don't run.

**Setup:** No secrets needed beyond the built-in `GITHUB_TOKEN` for pushing to GHCR.

---

## Troubleshooting

### Pods don't come up

```bash
# 1. Check pod status and events
kubectl get pods -n voting
kubectl describe pod -n voting <pod-name>

# 2. Check logs
kubectl logs -n voting <pod-name> --previous   # logs from crashed container

# 3. Common causes:
#    - ImagePullBackOff → check internet connectivity / image name
#    - CrashLoopBackOff → check liveness probe settings; app may need more time
#    - Pending → node has insufficient CPU/memory; run: kubectl describe node
```

### A vote doesn't appear in the result app

This is the most common end-to-end failure. Check each hop:

```bash
# 1. Is the vote actually hitting Redis?
kubectl logs -n voting -l app=vote --tail=30

# 2. Is the worker reading from Redis and writing to Postgres?
kubectl logs -n voting -l app=worker --tail=30

# 3. Is Postgres accepting connections?
kubectl exec -n voting statefulset/db -- pg_isready -U postgres

# 4. Is the result app connected to Postgres?
kubectl logs -n voting -l app=result --tail=30

# 5. Quick connectivity test from inside the cluster:
kubectl run debug --rm -it --image=busybox -n voting -- sh
# then: nc -zv redis 6379 / nc -zv db 5432
```

### Ingress returns 404 or connection refused

```bash
# 1. Check the Ingress Controller is running
kubectl get pods -n ingress-nginx

# 2. Check the Ingress resource was accepted
kubectl describe ingress voting-ingress -n voting

# 3. Check /etc/hosts has the entries
grep "vote.local" /etc/hosts

# 4. Verify NGINX is listening on port 80 on localhost
curl -v http://vote.local/

# 5. If using kind, ensure the cluster was created with extraPortMappings
#    (the bootstrap.sh does this automatically).
#    If you created the cluster manually without them, recreate it:
./bootstrap.sh --clean
```

### Postgres data not persisting after pod restart

```bash
# Verify the PVC is Bound (not Pending)
kubectl get pvc -n voting

# If Pending, the storage provisioner may be missing. On kind, local-path-provisioner
# is included by default. Check:
kubectl get storageclass

# Force-delete the db pod to test persistence:
kubectl delete pod -n voting db-0
# After it restarts, data should still be there.
kubectl exec -n voting db-0 -- psql -U postgres -c "SELECT * FROM votes LIMIT 5;"
```

---

## Trade-offs & What I'd Do Differently

### Trade-offs made

| Decision | Trade-off |
|----------|-----------|
| **Kustomize over Helm** | Simpler for this app; Helm's templating would add value with more environments or user-configurable values |
| **Secret as base64 in YAML** | Fine for local dev; in production, use [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets) or [External Secrets Operator](https://external-secrets.io/) — never commit real credentials |
| **Worker liveness via `ps`** | The .NET worker has no HTTP endpoint; process check is a pragmatic fallback. A custom `/healthz` HTTP endpoint in the worker code would be better |
| **Single Postgres replica** | StatefulSet with 1 replica gives persistence but not HA. A real setup would use a Postgres operator (CloudNativePG, Crunchy) for replication |
| **Redis with emptyDir** | Redis is used purely as a queue here; data loss on restart only loses in-flight votes. A production queue would use Redis with AOF persistence or switch to a managed MQ |
| **GitHub Actions only for vote** | Per spec. The same pipeline pattern applies to all services; it's copy-paste + path filter changes |

### With more time, I'd add

- **Helm chart** — parameterize image tags, replica counts, and storage sizes per environment
- **Sealed Secrets** — commit encrypted secrets safely to Git
- **HorizontalPodAutoscaler** on the vote service (CPU-based scale-out)
- **NetworkPolicy** — restrict pod-to-pod traffic; e.g. only worker should reach Postgres
- **Prometheus + Grafana** — scrape `/metrics` from all services; alert on vote latency
- **SOPS/Age** — encrypt secrets at rest in the repo
- **Multi-arch image build** — `linux/amd64,linux/arm64` for Apple Silicon dev laptops
- **E2E test** — Playwright test that actually casts a vote and asserts the result page updates, not just a 200 check
