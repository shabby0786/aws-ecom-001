# AWS-ECOM-001 | AWS EKS Infrastructure & GitOps

A hands-on AWS cloud infrastructure project demonstrating Amazon EKS, Terraform, Kubernetes, Helm, Argo CD, AWS Load Balancer Controller, IAM Roles for Service Accounts (IRSA), and autoscaling.

## Project Overview

AWS-ECOM-001 provisions and operates a Kubernetes environment on AWS using Infrastructure as Code and GitOps practices.

The project focuses on infrastructure engineering, Kubernetes operations, security, application delivery, and operational verification.

**AWS Region:** ap-south-1 (Mumbai)

## Architecture

```text
                    Internet
                       |
                       v
             Internet-facing AWS ALB
                 (Public Subnets)
                       |
                       v
           AWS Load Balancer Controller
                       |
                       v
              Kubernetes Service
                       |
                       v
                NGINX Pods
             (Private EKS Nodes)
                       |
              Metrics Server
                       |
                       v
              Horizontal Pod
                 Autoscaler

GitHub Repository --> Argo CD --> Helm Chart --> Kubernetes
```

For detailed architecture, see [Architecture Documentation](infrastructure/docs/architecture.md).

## Technology Stack

| Category | Technology |
|---|---|
| Cloud | AWS |
| Kubernetes | Amazon EKS |
| Infrastructure as Code | Terraform |
| Container Runtime | Docker |
| Container Registry | Amazon ECR |
| Load Balancing | AWS Application Load Balancer |
| Load Balancer Integration | AWS Load Balancer Controller |
| IAM Integration | OIDC / IRSA |
| Package Management | Helm |
| GitOps | Argo CD |
| Autoscaling | Kubernetes HPA |
| Metrics | Metrics Server |
| Sample Workload | NGINX |

## Infrastructure Features

- Custom VPC with public and private subnets across two Availability Zones
- Internet Gateway and NAT gateways
- Amazon EKS cluster with private worker nodes
- Managed node group
- Amazon ECR repository
- IAM roles and OIDC integration
- AWS Load Balancer Controller using IRSA
- Internet-facing Application Load Balancer
- Kubernetes Deployments, Services and Ingress
- Horizontal Pod Autoscaler
- Pod Disruption Budget
- Helm-based application packaging
- Argo CD automated synchronization and self-healing

## Repository Structure

```text
aws-ecom-001/
|
+-- infrastructure/
|   |
|   +-- terraform/       # AWS infrastructure definitions
|   |
|   +-- kubernetes/      # Kubernetes manifests
|   |
|   +-- helm/
|   |   +-- nginx/       # NGINX Helm chart
|   |
|   +-- argocd/          # Argo CD application configuration
|   |
|   +-- docs/            # Infrastructure documentation
|
+-- app/                 # Existing application source
+-- scripts/              # Project scripts
+-- Dockerfile
+-- compose.yaml
+-- requirements.txt
+-- README.md
```

## GitOps Workflow

The NGINX Helm chart is maintained in this GitHub repository.

Argo CD monitors:

- **Repository:** This project repository
- **Branch:** `main`
- **Path:** `infrastructure/helm/nginx`
- **Application:** `nginx-gitops`

Automated sync, pruning, and self-healing are enabled.

## Verification Results

| Component | Status |
|---|---|
| EKS Cluster | Operational |
| Private Worker Nodes | Ready |
| AWS Load Balancer Controller | Running |
| IRSA / OIDC | Role assumption verified |
| Application Load Balancer | Active |
| ALB Target Health | Healthy |
| Sample NGINX Workload | HTTP 200 verified |
| Metrics Server | Operational |
| HPA | Scaling tested |
| Helm Chart | Lint successful |
| Argo CD Application | Synced and Healthy |
| HTTPS | Pending domain/DNS access |

## Documentation

- [Infrastructure Architecture](infrastructure/docs/architecture.md)
- [Production Runbook](infrastructure/docs/production-runbook.md)

## Deployment Notes

Terraform is used to provision AWS resources.

Before making infrastructure changes:

```bash
cd infrastructure/terraform
terraform fmt -check
terraform validate
terraform plan
```

Review the Terraform plan before applying any changes.

Configure Kubernetes access:

```bash
aws eks update-kubeconfig \
  --region ap-south-1 \
  --name aws-ecom-001-eks
```

Check cluster nodes:

```bash
kubectl get nodes
```

Check Argo CD application:

```bash
argocd app get nginx-gitops
```

## Security Considerations

- EKS worker nodes run in private subnets.
- AWS permissions are provided through IAM roles and IRSA.
- The NGINX Helm workload uses a non-root container.
- Privilege escalation is disabled.
- Linux capabilities are dropped.
- Resource requests and limits are configured.
- Terraform plans should be reviewed before applying changes.
- Never commit AWS credentials, passwords, private keys, account identifiers, or sensitive configuration.

## Future Enhancements

- HTTPS with ACM and a domain under controlled DNS
- Centralized logging and monitoring
- Prometheus and Grafana
- CloudWatch dashboards and alarms
- CI pipeline for image build and security scanning
- Backup and disaster recovery improvements

## Project Goal

Demonstrate practical skills in AWS infrastructure engineering, Kubernetes administration, Terraform, Helm, IAM security, load balancing, autoscaling, and GitOps operations.

**Project:** AWS-ECOM-001
