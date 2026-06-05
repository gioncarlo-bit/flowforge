# FlowForge

A production-grade GitOps platform built with ArgoCD, Helm, Terraform, Jenkins, and a full Prometheus/Grafana/Loki observability stack.

## Stack
- **App**: Python/Flask microservices (gateway, processor, notifier)
- **Containers**: Docker + DockerHub
- **Orchestration**: Kubernetes (Minikube) + Helm
- **GitOps**: ArgoCD
- **CI/CD**: Jenkins + GitHub Actions
- **IaC**: Terraform (reusable modules)
- **Observability**: Prometheus + Grafana + Loki + Alertmanager
- **Security**: Trivy + pre-commit

## Structure
See the project spec in Confluence for full documentation.
