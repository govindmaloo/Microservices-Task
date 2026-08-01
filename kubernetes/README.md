# Microservices Kubernetes Deployment

Deploy four Node.js microservices on **Minikube** with ClusterIP service discovery, health probes, resource limits, and optional Ingress routing.

## Architecture

```text
                         ┌──────────────────────────────────────────────┐
                         │                   Minikube                   │
                         │                                              │
  Client ──curl/port-fwd─►│  gateway-service :3003 (ClusterIP)           │
                         │         │                                    │
                         │         ├── USER_SERVICE_URL ──► user :3000  │
                         │         ├── PRODUCT_SERVICE_URL ► product:3001│
                         │         └── ORDER_SERVICE_URL ──► order :3002 │
                         │                                              │
                         │  (Bonus) Ingress  microservices.local         │
                         │    /api/users    → user-service              │
                         │    /api/products → product-service           │
                         │    /api/orders   → order-service             │
                         │    /             → gateway-service           │
                         └──────────────────────────────────────────────┘
```

```mermaid
flowchart LR
  Client([Client]) --> GW[gateway-service :3003]
  Client -.->|optional Ingress| ING[Ingress]
  ING --> GW
  ING --> US[user-service :3000]
  ING --> PS[product-service :3001]
  ING --> OS[order-service :3002]
  GW -->|ClusterIP DNS| US
  GW -->|ClusterIP DNS| PS
  GW -->|ClusterIP DNS| OS
```



The gateway reaches backends using Kubernetes Service DNS names via environment variables (`USER_SERVICE_URL`, `PRODUCT_SERVICE_URL`, `ORDER_SERVICE_URL`).

## Application Components


| Service         | Port | Image                    | Endpoints                                    |
| --------------- | ---- | ------------------------ | -------------------------------------------- |
| User Service    | 3000 | `user-service:latest`    | `GET /health`, `GET /users`                  |
| Product Service | 3001 | `product-service:latest` | `GET /health`, `GET /products`               |
| Order Service   | 3002 | `order-service:latest`   | `GET /health`, `GET /orders`, `POST /orders` |
| Gateway Service | 3003 | `gateway-service:latest` | `GET /health`, `GET/POST /api/*`             |


## What Each Deployment Includes

Per assignment requirements, every Deployment has:

- Correct container image + `imagePullPolicy: Never` (local Minikube images)
- Resource **requests** and **limits**
- Environment variables
- Liveness and readiness probes on `/health`
- Labels and selectors (`app: <service-name>`)

Every Service is **ClusterIP** with matching selectors for in-cluster discovery.

## Prerequisites

- Docker Desktop (or Docker Engine)
- [Minikube](https://minikube.sigs.k8s.io/docs/start/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)

## Project Structure

```text
submission/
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
├── ingress/                 # Bonus
│   └── ingress.yaml
├── screenshots/
│   ├── pods.png
│   ├── logs.png
│   ├── service-test.png
│   ├── service-test-browser.png
│   ├── minikube-status.png
│   ├── ingress-enable.png
│   ├── ingress-port-forward.png
│   ├── ingress-curl-users.png
│   └── ingress-test.png
└── README.md
```

> In this repository: manifests under `kubernetes/`, screenshots under `screenshots/k8s/`. Source/Dockerfiles are in `Microservices/`.

## 1. Minikube Setup

```bash
# Start Minikube (Docker driver on macOS/Windows)
minikube start --driver=docker

# Use Minikube's Docker daemon so images are available to the cluster
eval $(minikube docker-env)

# Verify
kubectl cluster-info
kubectl get nodes
```

Minikube status - cluster Running and node Ready

## 2. Build Container Images

Run from the **repository root** (where `Microservices/` exists), with `eval $(minikube docker-env)` still active:

```bash
docker build -t user-service:latest ./Microservices/user-service
docker build -t product-service:latest ./Microservices/product-service
docker build -t order-service:latest ./Microservices/order-service
docker build -t gateway-service:latest ./Microservices/gateway-service
```

## 3. Deploy with kubectl

From the folder that contains `deployments/` and `services/` (this directory, or the unzipped submission):

```bash
kubectl apply -f deployments/
kubectl apply -f services/
```

From the repository root instead:

```bash
kubectl apply -f kubernetes/deployments/
kubectl apply -f kubernetes/services/
```

Check status:

```bash
kubectl get pods
kubectl get svc
kubectl get deployments
kubectl get endpoints
```

All pods should be `Running` and `Ready`.

Running pods, ClusterIP services, and endpoints

## 4. Test Service Communication

### Port-forward (recommended)

```bash
kubectl port-forward svc/gateway-service 3003:3003
```

In another terminal:

```bash
curl http://localhost:3003/health
curl http://localhost:3003/api/users
curl http://localhost:3003/api/products
curl http://localhost:3003/api/orders

curl -X POST http://localhost:3003/api/orders \
  -H "Content-Type: application/json" \
  -d '{"userId": 1, "productId": 2}'
```

Port-forward and curl tests via the gatewayBrowser check of localhost:3003/api/users

Direct services:

```bash
kubectl port-forward svc/user-service 3000:3000
# curl http://localhost:3000/users

kubectl port-forward svc/product-service 3001:3001
# curl http://localhost:3001/products

kubectl port-forward svc/order-service 3002:3002
# curl http://localhost:3002/orders
```

### In-cluster DNS (ClusterIP discovery)

```bash
kubectl run curl-test --rm -it --image=curlimages/curl --restart=Never -- sh
```

Inside the pod:

```sh
curl http://user-service:3000/users
curl http://product-service:3001/products
curl http://order-service:3002/orders
curl http://gateway-service:3003/api/users
```

### Logs

```bash
kubectl logs -l app=gateway-service
kubectl logs -l app=user-service
kubectl logs -l app=product-service
kubectl logs -l app=order-service
```

Logs and in-cluster ClusterIP communication

## 5. Bonus: Ingress

Enable the addon and apply rules:

```bash
minikube addons enable ingress

# Wait until the controller is Ready
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=180s

kubectl apply -f ingress/
# or from repo root: kubectl apply -f kubernetes/ingress/

kubectl get ingress
```

Enabling the Minikube ingress addon


| Path            | Backend                                         |
| --------------- | ----------------------------------------------- |
| `/api/users`    | user-service:3000 (rewritten to `/users`)       |
| `/api/products` | product-service:3001 (rewritten to `/products`) |
| `/api/orders`   | order-service:3002 (rewritten to `/orders`)     |
| `/`             | gateway-service:3003                            |


### Test with Host header (works on Docker driver)

```bash
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80
```

Port-forward of ingress-nginx-controller from 8080 to 80

```bash
curl -H "Host: microservices.local" http://127.0.0.1:8080/api/users
curl -H "Host: microservices.local" http://127.0.0.1:8080/api/products
curl -H "Host: microservices.local" http://127.0.0.1:8080/api/orders
curl -H "Host: microservices.local" http://127.0.0.1:8080/health
```

Ingress curl returning users JSONFull ingress route tests for users, products, orders and health

### Optional: /etc/hosts + tunnel

On the Docker driver, Minikube’s cluster IP is often unreachable from the host. Prefer:

```bash
echo "127.0.0.1 microservices.local" | sudo tee -a /etc/hosts
minikube tunnel   # separate terminal; may prompt for password
curl http://microservices.local/api/users
```

## Troubleshooting


| Symptom                             | Likely cause                 | Fix                                                                          |
| ----------------------------------- | ---------------------------- | ---------------------------------------------------------------------------- |
| `ImagePullBackOff` / `ErrImagePull` | Image not in Minikube Docker | `eval $(minikube docker-env)`, rebuild images, keep `imagePullPolicy: Never` |
| `CrashLoopBackOff`                  | App or probe failure         | `kubectl describe pod <name>` and `kubectl logs <name>`                      |
| Probe failures                      | Wrong path/port              | Confirm `/health` on the service port                                        |
| Gateway returns 500                 | Backend not Ready / bad URL  | Check Service names and `kubectl get endpoints`                              |
| Pods `Pending`                      | Not enough cluster resources | Restart Minikube with more CPU/memory                                        |
| Port-forward refused                | Pod not Ready                | Wait for Ready; re-check `kubectl get pods`                                  |
| Ingress 404 / no address            | Addon or tunnel missing      | `minikube addons enable ingress`; run `minikube tunnel`                      |


Useful commands:

```bash
kubectl describe pod <pod-name>
kubectl get events --sort-by='.lastTimestamp'
kubectl get endpoints
minikube dashboard
```

## Screenshots

All evidence lives in `screenshots/k8s/` and is embedded in the sections above.


| File                                                                    | What it shows                                               | Assignment |
| ----------------------------------------------------------------------- | ----------------------------------------------------------- | ---------- |
| [pods.png](../screenshots/k8s/pods.png)                                 | Pods Running, ClusterIP Services, Endpoints                 | Required   |
| [logs.png](../screenshots/k8s/logs.png)                                 | Service logs and in-cluster DNS curls                       | Required   |
| [service-test.png](../screenshots/k8s/service-test.png)                 | Gateway port-forward with curl health/users/products/orders | Required   |
| [minikube-status.png](../screenshots/k8s/minikube-status.png)           | Minikube Running, node Ready                                | Extra      |
| [service-test-browser.png](../screenshots/k8s/service-test-browser.png) | Browser view of localhost:3003/api/users                    | Extra      |
| [ingress-enable.png](../screenshots/k8s/ingress-enable.png)             | Enabling the Minikube ingress addon                         | Bonus      |
| [ingress-port-forward.png](../screenshots/k8s/ingress-port-forward.png) | Ingress controller port-forward 8080 to 80                  | Bonus      |
| [ingress-curl-users.png](../screenshots/k8s/ingress-curl-users.png)     | Ingress Host-header curl for /api/users                     | Bonus      |
| [ingress-test.png](../screenshots/k8s/ingress-test.png)                 | Full ingress route test suite                               | Bonus      |


## Cleanup

```bash
kubectl delete -f ingress/ --ignore-not-found
kubectl delete -f services/
kubectl delete -f deployments/
minikube stop
# Optional full reset: minikube delete
```

