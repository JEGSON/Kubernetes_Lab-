# Kubernetes Lab Snapshot

A compact Kubernetes practice environment showcasing production-minded patterns:
- MongoDB with persistent storage, readiness probes, and credentials from `Secret`.
- Mongo Express UI wired via `ConfigMap` and exposed through a `LoadBalancer`.
- Kubernetes Dashboard secured by an NGINX ingress, HTTPS termination, and custom TLS.
- Automated debugging workflow that resolves ingress 502s and validates end-to-end traffic inside the cluster.

## Quick Start (Minikube)

```bash
minikube start
minikube addons enable ingress
minikube addons enable dashboard

kubectl create namespace database
kubectl apply -n database -f mongo-secret.yaml -f mongo-config.yaml -f mongo.yaml -f mongo-express.yaml

openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout dashboard.key -out dashboard.crt \
  -subj "/CN=dashboard.example.com" \
  -addext "subjectAltName=DNS:dashboard.example.com"

kubectl -n kubernetes-dashboard create secret tls dashboard-tls \
  --cert=dashboard.crt --key=dashboard.key --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -f dashboard-ingress.yaml

minikube tunnel    # keep this running in a new terminal
```

Update `/etc/hosts` with the tunnel IP from `kubectl -n ingress-nginx get svc ingress-nginx-controller`, then visit `https://dashboard.example.com` (trust the self-signed cert) or launch the Mongo Express UI via `minikube service -n database mongo-express-service`.

## Key Assets

| File | Focus |
| --- | --- |
| `mongo.yaml` | PVC + Deployment + Service for MongoDB 6.0 |
| `mongo-express.yaml` | Mongo Express deployment and external service |
| `mongo-secret.yaml` / `mongo-config.yaml` | App config separation via Kubernetes primitives |
| `dashboard-ingress.yaml` | TLS-enabled ingress for the Kubernetes Dashboard |
| `dashboard.crt` / `dashboard.key` | Generate locally for TLS (gitignored) |

## Tech Story For Recruiters

- **Infrastructure as Code:** plain YAML manifests model a multi-service stack with persistence, secrets management, and observability.
- **Platform Operations:** demonstrates troubleshooting of ingress routing, TLS validation, and pod-level health using `kubectl` and ad-hoc curl pods.
- **Security & Access:** enforces HTTPS to the dashboard, stores credentials securely, and documents certificate regeneration steps.
