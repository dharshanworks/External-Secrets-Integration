# External Secrets Integration with AWS Secrets Manager

## Project Overview

This project demonstrates how to securely integrate **AWS Secrets Manager** with **Amazon EKS** using the **External Secrets Operator (ESO)**.

Secrets are stored in AWS Secrets Manager and are automatically synchronized into Kubernetes as native Secrets without manually creating Kubernetes Secret resources.

---

# Objective

Integrate AWS Secrets Manager with Kubernetes.

Store the following secrets inside AWS Secrets Manager:

- DB_USERNAME
- DB_PASSWORD
- JWT_SECRET

Automatically create a Kubernetes Secret using External Secrets Operator.

---

# Architecture

```
                 AWS Secrets Manager
                         │
                         │
                  IAM Role (IRSA)
                         │
                         ▼
        External Secrets Operator (ESO)
                         │
                         ▼
                 ClusterSecretStore
                         │
                         ▼
                 ExternalSecret
                         │
                         ▼
                Kubernetes Secret
                         │
                         ▼
                 Sample Application
```

---

# Technologies Used

- Amazon EKS
- AWS Secrets Manager
- External Secrets Operator
- IAM Roles for Service Accounts (IRSA)
- Helm
- Kubernetes
- eksctl
- kubectl
- AWS CLI

---

# Project Structure

```
External Secrets Integration/
│
├── external-secrets-policy.json
├── clustersecretstore.yaml
├── externalsecret.yaml
├── secret-demo.yaml
└── README.md
```

---

# Prerequisites

- AWS CLI
- kubectl
- Helm
- eksctl
- Amazon EKS Cluster
- OIDC Provider
- IAM Role (IRSA)

---

# AWS Secrets Manager

Secret Name

```
customer-app-secret
```

Stored Secrets

```
DB_USERNAME
DB_PASSWORD
JWT_SECRET
```

---

# External Secrets Operator Installation

Add Helm Repository

```bash
helm repo add external-secrets https://charts.external-secrets.io
```

Update Repository

```bash
helm repo update
```

Install ESO

```bash
kubectl create namespace external-secrets

helm install external-secrets external-secrets/external-secrets \
-n external-secrets \
--set installCRDs=true
```

---

# IAM Policy

Permissions

- secretsmanager:GetSecretValue
- secretsmanager:DescribeSecret

Used through IRSA.

---

# ClusterSecretStore

Provider

- AWS Secrets Manager

Region

```
us-east-1
```

Authentication

```
IRSA
```

---

# ExternalSecret

Automatically synchronizes

```
AWS Secrets Manager
        │
        ▼
customer-app-secret
        │
        ▼
Kubernetes Secret
```

Generated Kubernetes Secret

```
customer-secret
```

---

# Sample Application

A sample Kubernetes Deployment consumes

- DB_USERNAME
- DB_PASSWORD
- JWT_SECRET

through Kubernetes Secret environment variables.

---

# Validation

Verify External Secret

```bash
kubectl get externalsecret
```

Verify Secret

```bash
kubectl get secret
```

Describe Secret

```bash
kubectl describe secret customer-secret
```

Decode Secret

```bash
kubectl get secret customer-secret \
-o jsonpath="{.data.DB_USERNAME}" | base64 --decode
```

Check Application

```bash
kubectl logs deployment/secret-demo
```

---

# Secret Rotation

Update secret in AWS Secrets Manager

```bash
aws secretsmanager update-secret
```

Wait for synchronization.

Verify Kubernetes Secret updates automatically.

No manual Secret recreation required.

---

# Security Features

- No AWS Access Keys
- No Kubernetes Secret created manually
- IAM Roles for Service Accounts (IRSA)
- Automatic Secret Synchronization
- Least Privilege IAM Policy
- Secure Secret Rotation

---

# Deliverables

- AWS Secrets Manager Secret
- External Secrets Operator
- ClusterSecretStore
- ExternalSecret
- Kubernetes Secret
- Sample Application
- Automatic Secret Rotation

---

# Learning Outcomes

- Amazon EKS
- AWS Secrets Manager
- External Secrets Operator
- IAM Roles for Service Accounts (IRSA)
- Helm
- Kubernetes Secrets
- Secret Rotation
- Cloud Native Security
- Zero Credential Architecture

---

# Future Enhancements

- Multiple SecretStores
- ClusterExternalSecret
- HashiCorp Vault Integration
- Azure Key Vault Integration
- Google Secret Manager Integration
- GitOps Deployment using ArgoCD
- Helm Chart for External Secrets

---

# Author

**Dharshan R**

B.Tech Information Technology

DevOps & Cloud Enthusiast

GitHub: https://github.com/dharshanworks
