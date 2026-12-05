# AWS E-Commerce Infrastructure — Architecture

## 1. Project Overview

**Project ID:** AWS-ECOM-001

**Cloud Provider:** Amazon Web Services (AWS)

**Region:** ap-south-1 (Mumbai)

**Container Platform:** Amazon EKS

**Infrastructure as Code:** Terraform

**Package Management:** Helm

**GitOps:** Argo CD

**Load Balancing:** AWS Application Load Balancer

**Monitoring Metrics:** Kubernetes Metrics Server and HPA

This project demonstrates a production-oriented Kubernetes infrastructure on AWS, using private worker nodes, secure IAM integration, automated application deployment and horizontal scaling.

## 2. High-Level Architecture

```text
                         INTERNET
                            |
                            |
                  Application Load Balancer
                     (Public Subnets)
                            |
                            |
                  AWS Load Balancer Controller
                       (EKS Cluster)
                            |
                            |
                     Kubernetes Service
                            |
                            |
                    NGINX Application Pods
                     (Private Worker Nodes)
                            |
                  +---------+---------+
                  |                   |
               Pod 1                Pod 2
                  |                   |
                  +---------+---------+
                            |
                     Kubernetes HPA
                            |
                    Metrics Server
```

## 3. AWS Network Architecture

The infrastructure uses a dedicated Amazon VPC.

### Public Subnets

- Host internet-facing Application Load Balancer.
- Provide connectivity through an Internet Gateway.
- Distributed across multiple Availability Zones.

### Private Application Subnets

- Host EKS worker nodes.
- Run application workloads.
- Use NAT gateways for outbound internet access.

### Private Database Subnets

- Reserved for database-tier infrastructure.
- Kept separate from public load-balancer subnets.

### Network Security

- Security groups control network traffic.
- Kubernetes worker nodes do not require public IP addresses.
- Public ingress traffic enters through the Application Load Balancer.

## 4. Amazon EKS Architecture

Cluster: `aws-ecom-001-eks`

Kubernetes version: `1.36`

Worker node group: `aws-ecom-001-private-workers`

The cluster uses private worker nodes distributed across two Availability Zones.

Core components:

- EKS control plane
- Managed node group
- Kubernetes Deployments
- ClusterIP Services
- Horizontal Pod Autoscaler
- Pod Disruption Budget
- Metrics Server

## 5. IAM and Security Architecture

### OIDC and IRSA

IAM Roles for Service Accounts provides AWS permissions to Kubernetes workloads without storing long-lived AWS access keys in containers.

The AWS Load Balancer Controller uses:

- EKS OIDC identity provider
- Kubernetes ServiceAccount
- IAM role trust policy
- IAM permissions policy
- AWS STS AssumeRoleWithWebIdentity

CloudTrail verification confirmed a successful role-assumption event without an error.

### Container Security

The NGINX Helm chart configures:

- Non-root container execution
- Read-only root filesystem
- Disabled privilege escalation
- Dropped Linux capabilities
- CPU and memory resource requests and limits
- Liveness and readiness probes

## 6. Application Load Balancing

AWS Load Balancer Controller manages Kubernetes Ingress resources.

Traffic flow:

1. External client sends HTTP request.
2. Internet-facing ALB receives the request.
3. ALB forwards traffic to registered pod IP targets.
4. Kubernetes NGINX pods process the request.
5. Response returns through the ALB.

ALB target health was verified successfully.

The sample NGINX application returned HTTP 200 OK.

HTTPS configuration is pending domain ownership/DNS access and ACM certificate validation.

## 7. Application Deployment Architecture

The project uses a public prebuilt NGINX unprivileged container image.

Helm chart location:

`infrastructure/helm/nginx`

The chart manages:

- Deployment
- Service
- HorizontalPodAutoscaler
- PodDisruptionBudget

The Helm release was successfully deployed and verified.

## 8. GitOps Architecture

Argo CD continuously monitors the GitHub repository.

Repository:

`https://github.com/shabby0786/aws-ecom-001`

Branch: `main`

Chart path:

`infrastructure/helm/nginx`

Application: `nginx-gitops`

Deployment flow:

```text
Developer
    |
    v
GitHub Repository
    |
    v
Argo CD
    |
    v
Helm Chart
    |
    v
Kubernetes Resources
    |
    v
NGINX Application Pods
```

Automated synchronization and self-healing are enabled.

Argo CD application status was verified as Synced and Healthy.

## 9. Autoscaling Architecture

Metrics Server collects Kubernetes resource metrics.

Horizontal Pod Autoscaler uses CPU utilization to adjust application replicas.

NGINX HPA configuration:

- Minimum replicas: 2
- Maximum replicas: 5
- Target CPU utilization: 70%

Scaling was tested and replica count increased during a temporary load test before returning to the configured baseline.

## 10. Infrastructure Provisioning

Terraform provisions the AWS infrastructure.

Terraform-managed components include:

- VPC and subnets
- Internet Gateway
- NAT gateways
- Route tables
- Security groups
- EKS cluster
- EKS managed node group
- ECR repository
- OIDC provider
- IAM roles and policies
- AWS Load Balancer Controller IAM resources

Terraform state must be preserved and changes must be reviewed using `terraform plan` before applying.

## 11. Availability and Resilience

The architecture includes:

- Worker nodes distributed across two Availability Zones
- Multiple NGINX replicas
- Pod Disruption Budget
- Kubernetes health probes
- Horizontal Pod Autoscaler
- ALB health checks
- Argo CD self-healing

These features improve workload availability and recovery.

## 12. Future Enhancements

- HTTPS using ACM and a domain with DNS control
- Centralized application logging
- Prometheus and Grafana monitoring
- AWS CloudWatch dashboards and alarms
- CI pipeline for container image build and scanning
- Automated image updates through Git
