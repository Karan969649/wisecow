# Wisecow on Kubernetes

Containerised deployment of the [Wisecow](https://github.com/nyrahul/wisecow) app on Kubernetes, with an automated GitHub Actions CI/CD pipeline and TLS.

## What's in this repo
- `wisecow.sh`: the application (fortune + cowsay served over netcat on port 4499)
- `Dockerfile`: container image for the app
- `k8s/deployment.yaml`: Deployment (2 replicas)
- `k8s/service.yaml`: ClusterIP Service exposing the app (port 80 -> 4499)
- `k8s/ingress.yaml`: NGINX Ingress with TLS for `wisecow.local`
- `.github/workflows/ci-cd.yaml`: CI/CD pipeline

## Run locally
```bash
docker build -t wisecow:local .
docker run -p 4499:4499 wisecow:local
curl localhost:4499
```

## Deploy on Kubernetes (kind)
```bash
kind create cluster --name wisecow
kubectl apply -f k8s/deployment.yaml -f k8s/service.yaml
kubectl port-forward svc/wisecow-service 8080:80
curl localhost:8080
```

## CI/CD
On every push to `main`, GitHub Actions:
1. Builds the Docker image and pushes it to Docker Hub (`karansingh1469/wisecow`) tagged `latest` and with the commit SHA.
2. Deploys the manifests to a temporary kind cluster inside the runner and waits for the rollout to succeed.

Required repository secrets: `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`.

## TLS
Wisecow itself speaks plain TCP, so TLS is terminated at the NGINX Ingress controller:
1. Self-signed certificate for `wisecow.local`:
   ```bash
   openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
     -keyout tls.key -out tls.crt \
     -subj "/CN=wisecow.local" -addext "subjectAltName=DNS:wisecow.local"
   ```
2. Stored as a Kubernetes secret: `kubectl create secret tls wisecow-tls --cert=tls.crt --key=tls.key`
3. Referenced by `k8s/ingress.yaml`.

Test:
```bash
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8443:443
curl -vk --resolve wisecow.local:8443:127.0.0.1 https://wisecow.local:8443
```
The key and certificate are git-ignored and never committed.

## Screenshots
![Pipeline](screenshots/actions.png)
![TLS](screenshots/tls.png)
