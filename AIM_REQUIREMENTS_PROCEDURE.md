# Aim, Requirements and Procedure
## Aim
To deploy an Online Ticket Booking Fullstack Application (React frontend, Spring Boot backend, MySQL)
on a Kubernetes cluster using containerization and orchestration to achieve scalability, automation,
and high availability.

## Requirements
- Docker (or Docker Desktop)
- Kubernetes cluster (Minikube / kind / EKS / GKE / AKS)
- kubectl configured for the cluster
- Helm (optional)
- GitHub (or other) for CI/CD
- Prometheus/Grafana for monitoring (optional)

## Hardware (recommended for local testing)
- CPU: 4 cores
- RAM: 8 GB+
- Disk: 20 GB free

## Procedure (high-level)
1. Build and containerize frontend and backend using the provided Dockerfiles.
2. Push images to a container registry and update image fields in k8s manifests.
3. Create the namespace and secrets (`kubectl apply -f k8s/namespace.yaml`).
4. Deploy MySQL StatefulSet and wait for the PVC to be bound.
5. Deploy backend and frontend Deployments + Services.
6. Apply Ingress (configure DNS or /etc/hosts for local testing).
7. Configure HPA for backend and frontend as needed.
8. Integrate CI/CD (sample GitHub Actions provided) to automate builds and deployments.

## Verification
- `kubectl get pods -n ticketing`
- `kubectl get svc -n ticketing`
- Access the frontend via the ingress host or `minikube service` command.
