# AWS EKS Production Runbook

## 1. Project Overview

Project: AWS E-Commerce Infrastructure (AWS-ECOM-001)

Region: `ap-south-1`

Kubernetes platform: Amazon EKS

Cluster: `aws-ecom-001-eks`

Deployment platform: Helm

GitOps platform: Argo CD

Container image: `nginxinc/nginx-unprivileged:stable-alpine`

## 2. Architecture Components

- Amazon VPC with public and private subnets
- NAT gateways for private subnet outbound connectivity
- Amazon EKS control plane
- Private EKS worker nodes
- Amazon ECR container registry
- AWS Load Balancer Controller
- IAM Roles for Service Accounts (IRSA) using OIDC
- Application Load Balancer (ALB)
- Kubernetes Metrics Server
- Horizontal Pod Autoscaler (HPA)
- Helm application chart
- Argo CD automated GitOps deployment

## 3. Connect to EKS

```bash
aws eks update-kubeconfig \
  --region ap-south-1 \
  --name aws-ecom-001-eks
```

Verify cluster access:

```bash
kubectl get nodes
kubectl get pods -A
```

## 4. Application Health Checks

Sample application:

```bash
kubectl get pods -n sample-web
kubectl get svc -n sample-web
kubectl get ingress -n sample-web
kubectl get hpa -n sample-web
kubectl get pdb -n sample-web
```

GitOps application:

```bash
kubectl get pods -n gitops-nginx
kubectl get svc -n gitops-nginx
kubectl get hpa -n gitops-nginx
kubectl get pdb -n gitops-nginx
```

## 5. Helm Operations

Check Helm release:

```bash
helm list -n helm-demo
helm status nginx -n helm-demo
```

Validate chart:

```bash
helm lint infrastructure/helm/nginx
```

Render Kubernetes manifests:

```bash
helm template nginx infrastructure/helm/nginx
```

## 6. Argo CD GitOps Operations

Check application:

```bash
argocd app get nginx-gitops
```

Check synchronization:

```bash
argocd app sync nginx-gitops
```

Check application health:

```bash
argocd app get nginx-gitops
```

Argo CD port-forward:

```bash
kubectl port-forward svc/argocd-server \
  -n argocd 8081:443
```

Argo CD UI:

`https://localhost:8081`

## 7. Horizontal Pod Autoscaler

Check HPA:

```bash
kubectl get hpa -A
```

Check resource metrics:

```bash
kubectl top nodes
kubectl top pods -A
```

Current NGINX HPA configuration:

- Minimum replicas: 2
- Maximum replicas: 5
- Target CPU utilization: 70%

## 8. AWS Load Balancer Controller and IRSA

Check controller:

```bash
kubectl get pods -n kube-system \
  -l app.kubernetes.io/name=aws-load-balancer-controller
```

Check ServiceAccount:

```bash
kubectl get sa aws-load-balancer-controller \
  -n kube-system
```

Check controller logs:

```bash
kubectl logs -n kube-system \
  deployment/aws-load-balancer-controller \
  --since=30m
```

IRSA uses the EKS OIDC provider and the IAM role associated with the controller ServiceAccount.

## 9. Troubleshooting

### Pods are not starting

```bash
kubectl get pods -A
kubectl describe pod POD_NAME -n NAMESPACE
kubectl get events -n NAMESPACE --sort-by=.lastTimestamp
```

### Deployment is unhealthy

```bash
kubectl rollout status deployment/DEPLOYMENT_NAME \
  -n NAMESPACE

kubectl describe deployment DEPLOYMENT_NAME \
  -n NAMESPACE
```

### ALB is not provisioning

```bash
kubectl describe ingress nginx-public \
  -n sample-web

kubectl logs -n kube-system \
  deployment/aws-load-balancer-controller \
  --since=30m
```

### HPA metrics unavailable

```bash
kubectl get pods -n kube-system | grep metrics-server
kubectl top nodes
kubectl top pods -A
kubectl describe hpa -n sample-web
```

### Argo CD is OutOfSync

```bash
argocd app get nginx-gitops
argocd app diff nginx-gitops
```

## 10. Rollback and Recovery

Check rollout history:

```bash
kubectl rollout history deployment/nginx -n sample-web
```

Rollback to previous revision only after reviewing the deployment history:

```bash
kubectl rollout undo deployment/nginx -n sample-web
```

For Helm-managed applications, inspect release history before rollback:

```bash
helm history nginx -n helm-demo
```

Rollback requires selecting a known-good revision:

```bash
helm rollback nginx REVISION -n helm-demo
```

For Argo CD-managed applications, prefer reverting the Git commit and allowing Argo CD to synchronize the corrected desired state.

## 11. Security Practices

- Worker nodes run in private subnets.
- IAM permissions follow least-privilege principles.
- IRSA is used instead of distributing AWS credentials to pods.
- Kubernetes containers use non-root execution where configured.
- Container privilege escalation is disabled in the NGINX Helm chart.
- Sensitive credentials and account identifiers must not be committed to Git.
- HTTPS is a pending enhancement requiring domain control and a trusted certificate.

## 12. Operational Notes

- Do not run Terraform apply without reviewing the execution plan.
- Do not run Terraform destroy in the production lab.
- Preserve Terraform state and backups.
- Review AWS resource costs regularly.
- Verify pod, node, HPA, ALB and Argo CD health after changes.

## 13. Verification Evidence

Verified project milestones:

- EKS worker nodes Ready
- NGINX application responds with HTTP 200
- ALB targets healthy
- Metrics Server operational
- HPA configured and scaling tested
- Helm chart lint successful
- Argo CD application Synced and Healthy
- IRSA trust policy and IAM permissions verified
- CloudTrail records successful AssumeRoleWithWebIdentity without an error

HTTPS remains pending until a domain with DNS control is available.
