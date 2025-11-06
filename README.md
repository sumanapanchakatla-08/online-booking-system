# Online Ticket Booking - Kubernetes Deployment (Cloud-Native)
This archive contains Dockerfiles, Kubernetes manifests, a sample CI/CD workflow, and lab documentation
to deploy an Online Ticket Booking fullstack application (React frontend + Spring Boot backend + MySQL)
on a Kubernetes cluster with scalability, automation, and high availability in mind.

## Contents
- Dockerfile.frontend
- Dockerfile.backend
- k8s/namespace.yaml
- k8s/mysql-secret.yaml
- k8s/mysql-statefulset.yaml
- k8s/backend-deployment.yaml
- k8s/backend-service.yaml
- k8s/frontend-deployment.yaml
- k8s/frontend-service.yaml
- k8s/ingress.yaml
- k8s/backend-hpa.yaml
- k8s/backend-pdb.yaml
- .github/workflows/ci-cd.yaml
- AIM_REQUIREMENTS_PROCEDURE.md

## Usage
1. Edit the image references in the deployment YAMLs to point to your container registry.
2. Create secrets (mysql-secret) or use sealed-secrets/Vault in production.
3. Apply manifests: `kubectl apply -f k8s/ -n ticketing`
4. Use the provided GitHub Actions workflow as a starting point for CI/CD.
