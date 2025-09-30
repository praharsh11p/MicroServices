# MicroApp — Kubernetes Microservices Demo (Auth + Tasks + Web)

A minimal but professional microservice application demonstrating:
- Two distinct microservices (Auth, Tasks) + a Web (reverse proxy + static UI) + a PostgreSQL database
- REST APIs on each microservice
- Horizontal scalability via Kubernetes Deployments
- External access via a NodePort Service (port **30090**) mapping to container port **9090**
- Container images intended for Docker Hub
- Persistent storage for PostgreSQL (StatefulSet with PVC)
- Security: JWT-based auth, hashed passwords, service-to-service traffic through an internal Nginx gateway

## Architecture

**Services**
- **auth-service (FastAPI, port 8000)**: Register, login (JWT), get current user.
- **tasks-service (FastAPI, port 8001)**: CRUD for tasks (linked to user via JWT).
- **web (Nginx + React, port 9090)**: Serves the frontend and reverse-proxies /api/auth → auth-service, /api/tasks → tasks-service.
- **postgres (5432)**: Stateful database with persistent volume.

**Data flow**
- Browser → `web` NodePort `30090` → Nginx (listening on **9090**) →
  - `/api/auth/*` → `auth-service:8000`
  - `/api/tasks/*` → `tasks-service:8001`

**Scalability**
- `auth-service`, `tasks-service`, and `web` are stateless Deployments with `replicas: 2` (tweak as needed). PostgreSQL runs as a StatefulSet with persistent storage.

**Security**
- Passwords hashed using bcrypt via `passlib`.
- JWT signed using `JWT_SECRET` (Kubernetes Secret).
- Database credentials provided via Kubernetes Secret.
- All cross-origin requests flow through the `web` pod to avoid CORS complexity.

## Prerequisites

- **Windows with VS Code (PowerShell)** (or macOS/Linux—commands are similar).
- **Docker** installed and running.
- A Kubernetes environment (choose one):
  - **Minikube** (recommended for local demo): https://minikube.sigs.k8s.io/
  - or Docker Desktop's built-in Kubernetes.
- A **Docker Hub** account. You'll push images so Kubernetes can pull them.

## Quick Start (Step-by-step in VS Code PowerShell)

> Replace `yourdockerhubname` with your actual Docker Hub username.

1) **Open this folder** in VS Code. Your structure should look like:
```
services/
  auth-service/
  tasks-service/
web/
k8s/
README.md
```

2) **Set your Docker Hub username**:
```powershell
$env:DOCKERHUB_USERNAME="yourdockerhubname"
```

3) **Build & push images** (run from repo root):
```powershell
# AUTH
docker build -t $env:DOCKERHUB_USERNAME/microapp-auth:1.0.0 -f services/auth-service/Dockerfile services/auth-service
docker push $env:DOCKERHUB_USERNAME/microapp-auth:1.0.0

# TASKS
docker build -t $env:DOCKERHUB_USERNAME/microapp-tasks:1.0.0 -f services/tasks-service/Dockerfile services/tasks-service
docker push $env:DOCKERHUB_USERNAME/microapp-tasks:1.0.0

# WEB (React build + Nginx 9090)
docker build -t $env:DOCKERHUB_USERNAME/microapp-web:1.0.0 -f web/Dockerfile web
docker push $env:DOCKERHUB_USERNAME/microapp-web:1.0.0
```

4) **Update image names in Kubernetes YAMLs**:
```powershell
Get-ChildItem -Path k8s -Filter *.yaml | ForEach-Object {
  (Get-Content $_.FullName) -replace "DOCKERHUB_USERNAME", $env:DOCKERHUB_USERNAME | Set-Content $_.FullName
}
```

5) **Start your Kubernetes cluster** (Minikube example):
```powershell
minikube start
```

6) **Apply manifests**:
```powershell
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/secrets.yaml
kubectl apply -f k8s/postgres-statefulset.yaml
kubectl apply -f k8s/auth-deployment.yaml
kubectl apply -f k8s/tasks-deployment.yaml
kubectl apply -f k8s/web-deployment.yaml

kubectl get pods -n microapp
```

7) **Wait for pods to be Ready**:
```powershell
kubectl get pods -n microapp -w
```

8) **Access the app** (NodePort **30090** → container port **9090**):
- If using Minikube:
  ```powershell
  minikube service web -n microapp --url
  # It will print a URL like http://127.0.0.1:30090 — open it in the browser
  ```
- Or open: `http://localhost:30090` (Docker Desktop with Kubernetes often works with localhost).

9) **Use the app**
- Click **Register** to create a user.
- **Login** and you'll be redirected to **Tasks**.
- Create / edit / delete tasks (this exercises both microservices).

10) **Show logs (for your video)**:
```powershell
kubectl logs -n microapp deploy/auth-service
kubectl logs -n microapp deploy/tasks-service
kubectl logs -n microapp deploy/web
kubectl get all -n microapp
```

11) **Scale (horizontal scaling demo)**:
```powershell
kubectl scale deployment auth-service -n microapp --replicas=3
kubectl scale deployment tasks-service -n microapp --replicas=3
kubectl get pods -n microapp
```

12) **Tear down**:
```powershell
kubectl delete -f k8s --ignore-not-found
```

## API (for verification)

- Auth:
  - `POST /api/auth/register` → `{ email, password }`
  - `POST /api/auth/login` → `{ email, password }` → `{ access_token, token_type }`
  - `GET /api/auth/me` → `Authorization: Bearer <token>` → current user

- Tasks (all require `Authorization: Bearer <token>`):
  - `GET /api/tasks/tasks`
  - `POST /api/tasks/tasks` → `{ title, description }`
  - `GET /api/tasks/tasks/{id}`
  - `PUT /api/tasks/tasks/{id}` → `{ title?, description?, done? }`
  - `DELETE /api/tasks/tasks/{id}`

## Notes
- External port **30090** is used; internal web container listens on **9090** (your 8080 constraint is avoided).
- PostgreSQL data persists across restarts via PVC.
- For a cloud demo, you can switch `web` Service to `LoadBalancer` (if your cluster supports it).

## Security Discussion (for your report)
- **Benefits**: clear separation of concerns (auth vs business logic), least privilege DB users, stateless pods for scaling, single ingress point via Nginx reduces exposed surface, JWT avoids sticky sessions.
- **Challenges**: token theft risk (mitigated by HTTPS/Ingress + short token TTL + refresh tokens—out of scope for this demo), database single point (mitigate with backups/read replicas), secret management (consider external secret manager), zero-downtime migrations (introduce Alembic and versioned migrations).
- **Mitigations** implemented here: hashed passwords (bcrypt), non-root containers (inherited from base images but you can harden further), liveness/readiness probes, isolated namespace, Secrets for credentials.

---

Happy hacking. Tweak freely, but don’t puncture the invariants: clean boundaries, reproducible builds, boring reliability.
# MicroServices
# MicroServices
# MicroServices
