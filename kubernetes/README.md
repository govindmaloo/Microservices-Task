# Microservices Kubernetes Deployment

Deploy four Node.js microservices on Kubernetes using Minikube, with ClusterIP service discovery and optional Ingress routing.

All Kubernetes artifacts for this task live in this folder (`kubernetes/`), except screenshots which stay under `../screenshots/k8s/`. Planning docs stay in `../docs/`.

| Service         | Port | Role                                      |
|-----------------|------|-------------------------------------------|
| User Service    | 3000 | Returns list of users                     |
| Product Service | 3001 | Returns list of products                  |
| Order Service   | 3002 | Manages orders (GET/POST)                 |
| Gateway Service | 3003 | Proxies `/api/*` to backend services      |

Gateway calls backends by Kubernetes DNS names (`user-service`, `product-service`, `order-service`) — the same hostnames used in Docker Compose.

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (or Docker Engine)
- [Minikube](https://minikube.sigs.k8s.io/docs/start/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)

## Folder Structure

```
kubernetes/                 # manifests + this README
├── deployments/
│   ├── user-service.yaml
│   ├── product-service.yaml
│   ├── order-service.yaml
│   └── gateway-service.yaml
├── services/
│   ├── user-service.yaml
│   ├── product-service.yaml
│   ├── order-service.yaml
│   └── gateway-service.yaml
├── ingress/                  # Bonus (optional)
│   └── ingress.yaml
└── README.md

screenshots/                # shared evidence folder (repo root)
├── *.png                   # Docker Compose screenshots
└── k8s/                    # this assignment (Minikube / kubectl)
    ├── pods.png
    ├── logs.png
    └── service-test.png
```

App source and Dockerfiles: `../Microservices/`. Optional Compose smoke test: `../docker-compose.yml` (see `../docs/docker-compose.md`).

Commands below assume the **repository root** as the working directory.

## 1. Minikube Setup

```bash
minikube start --driver=docker
eval $(minikube docker-env)
kubectl cluster-info
kubectl get nodes
```

## 2. Build Images Inside Minikube

```bash
docker build -t user-service:latest ./Microservices/user-service
docker build -t product-service:latest ./Microservices/product-service
docker build -t order-service:latest ./Microservices/order-service
docker build -t gateway-service:latest ./Microservices/gateway-service
```

In each Deployment, set `imagePullPolicy: Never` (or `IfNotPresent`) so Kubernetes uses the locally built images.

## 3. Deploy with kubectl

```bash
kubectl apply -f kubernetes/deployments/
kubectl apply -f kubernetes/services/

# Bonus: Ingress (optional)
minikube addons enable ingress
kubectl apply -f kubernetes/ingress/
```

```bash
kubectl get pods
kubectl get svc
kubectl get deployments
```

All pods should reach `Running` / `Ready`.

## 4. Validate Inter-Service Communication

### Option A — Port-forward

```bash
kubectl port-forward svc/gateway-service 3003:3003
```

```bash
curl http://localhost:3003/health
curl http://localhost:3003/api/users
curl http://localhost:3003/api/products
curl http://localhost:3003/api/orders

curl -X POST http://localhost:3003/api/orders \
  -H "Content-Type: application/json" \
  -d '{"userId": 1, "productId": 2}'
```

```bash
kubectl port-forward svc/user-service 3000:3000
kubectl port-forward svc/product-service 3001:3001
kubectl port-forward svc/order-service 3002:3002
```

### Option B — In-cluster DNS

```bash
kubectl run curl-test --rm -it --image=curlimages/curl --restart=Never -- sh
```

```sh
curl http://user-service:3000/users
curl http://product-service:3001/products
curl http://order-service:3002/orders
curl http://gateway-service:3003/api/users
```

### Option C — Logs

```bash
kubectl logs -l app=gateway-service
kubectl logs -l app=user-service
kubectl logs -l app=order-service
```

## 5. Bonus: Ingress

```bash
minikube tunnel
echo "$(minikube ip) microservices.local" | sudo tee -a /etc/hosts
```

Routes (see `ingress/ingress.yaml`):

| Path            | Backend              |
|-----------------|----------------------|
| `/api/users`    | user-service:3000    |
| `/api/products` | product-service:3001 |
| `/api/orders`   | order-service:3002   |
| `/`             | gateway-service:3003 |

```bash
curl http://microservices.local/api/users
curl http://microservices.local/api/products
curl http://microservices.local/
```

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `ImagePullBackOff` / `ErrImagePull` | Image not in Minikube Docker | Re-run `eval $(minikube docker-env)`, rebuild, set `imagePullPolicy: Never` |
| Pod `CrashLoopBackOff` | App error or bad probe | `kubectl describe pod <name>` and `kubectl logs <name>` |
| Probe failures | Wrong path/port | Use `/health` on the service port |
| Gateway returns 500 | Backend not Ready / wrong Service name | Ensure Service names match DNS (`user-service`, etc.) and pods are Ready |
| `Pending` pods | Insufficient resources | `minikube status`; increase `--memory` / `--cpus` and restart |
| Port-forward connection refused | Service/pod not ready | Wait for Ready; check `kubectl get endpoints` |
| Ingress 404 / no address | Addon or tunnel missing | `minikube addons enable ingress`; run `minikube tunnel` |

```bash
kubectl describe pod <pod-name>
kubectl get events --sort-by='.lastTimestamp'
kubectl get endpoints
minikube dashboard
```

## Screenshots

Place under `screenshots/k8s/` (repo root):

| File | Evidence |
|------|----------|
| `pods.png` | `kubectl get pods` |
| `logs.png` | Logs showing service communication |
| `service-test.png` | Port-forward / curl results |

Docker Compose evidence stays in `screenshots/` (not under `k8s/`).

## Cleanup

```bash
kubectl delete -f kubernetes/ingress/ --ignore-not-found
kubectl delete -f kubernetes/services/
kubectl delete -f kubernetes/deployments/
minikube stop
```

## Submission zip

```bash
mkdir -p /tmp/submission/screenshots
cp -R kubernetes/deployments kubernetes/services kubernetes/README.md /tmp/submission/
cp -R kubernetes/ingress /tmp/submission/ 2>/dev/null || true
cp screenshots/k8s/*.png /tmp/submission/screenshots/
(cd /tmp/submission && zip -r "$OLDPWD/submission.zip" .)
```
## Marks Overview

| Area | Marks |
|------|-------|
| Deployments (images, resources, env, probes, labels) | 18 |
| Services (ports, ClusterIP discovery) | 12 |
| Minikube setup & validation | 15 |
| Documentation & testing (this README + screenshots) | 5 |
| Bonus: Ingress | Optional |

See [../docs/checklist.md](../docs/checklist.md) and [../docs/k8s-plan.md](../docs/k8s-plan.md).
