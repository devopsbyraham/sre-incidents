# 🚀 Production EKS — Interview Guide

## 🏗️ Architecture

* **EKS:** Use managed EKS so AWS manages the highly available Kubernetes control plane.
* **Multi-AZ:** Deploy across at least 3 Availability Zones for fault tolerance.
* **VPC:** Use a dedicated VPC with public and private subnets across all AZs.
* **Private Nodes:** Keep worker nodes and workloads in private subnets.
* **Load Balancer:** Use ALB/NLB to expose applications instead of exposing worker nodes directly.
* **NAT Gateway:** Use NAT per AZ when workloads require outbound internet access.

---

## 🖥️ Compute & HA

* **Node Groups:** Separate system workloads from application workloads.
* **Karpenter:** Dynamically provision EC2 capacity based on pending Pods.
* **Replicas:** Run multiple replicas for critical applications.
* **Pod Distribution:** Spread Pods across nodes and AZs using topology spread constraints.
* **PDB:** Use PodDisruptionBudgets to maintain availability during maintenance.
* **Health Checks:** Use readiness, liveness, and startup probes.
* **Autoscaling:** Use HPA for Pods and Karpenter/Cluster Autoscaler for nodes.

---

## 🔐 Security

* **IAM:** Follow least-privilege IAM for users, nodes, and workloads.
* **Pod Identity:** Give Pods dedicated AWS permissions instead of relying on broad node permissions.
* **RBAC:** Control Kubernetes access using Role/RoleBinding and least privilege.
* **NetworkPolicy:** Restrict unnecessary Pod-to-Pod communication.
* **Secrets:** Store secrets in AWS Secrets Manager rather than Git or manifests.
* **Encryption:** Use KMS/encryption for Kubernetes and application data.
* **Container Security:** Scan images and avoid running privileged/root containers.

---

## 📊 Observability

* **Metrics:** Monitor cluster, node, Pod, and application metrics.
* **Logs:** Centralize Kubernetes and application logs.
* **Tracing:** Use distributed tracing for complex applications.
* **Monitoring Stack:** Use Prometheus/Grafana and/or CloudWatch.
* **Alerting:** Alert based on SLOs, errors, latency, and resource saturation.

---

## 🔄 Deployment & Operations

* **Terraform:** Provision AWS and EKS infrastructure using Infrastructure as Code.
* **CI/CD:** Build, test, scan, and deploy applications through an automated pipeline.
* **GitOps:** Use Argo CD or Flux when Git-driven deployment is appropriate.
* **Helm:** Package and manage Kubernetes applications using Helm.
* **Upgrades:** Test EKS, node, and add-on upgrades before production.
* **Rollback:** Always maintain a tested rollback strategy.

---

## 💾 Backup & DR

* **Backup:** Back up application data and persistent volumes and regularly test restores.
* **RTO:** Define how quickly the application must recover.
* **RPO:** Define how much data the business can afford to lose.
* **Multi-Region:** Use multi-region DR only when business RTO/RPO requirements justify the additional complexity.

---

# 🎯 60-Second Interview Answer

> **"For production EKS, I would design a multi-AZ architecture across three Availability Zones with worker nodes in private subnets and ALB/NLB for application traffic. EKS provides the highly available managed control plane, while I use Managed Node Groups and Karpenter for the data plane. Critical applications run multiple replicas with topology spread, PDBs, and proper health probes. HPA handles Pod scaling and Karpenter handles node scaling. For security, I use least-privilege IAM, Pod Identity, RBAC, NetworkPolicies, Secrets Manager, encryption, and container image scanning. For observability, I implement centralized logs, Prometheus/Grafana or CloudWatch, and SLO-based alerts. Infrastructure is managed with Terraform and deployments through CI/CD or GitOps. Finally, I define backup, RTO, RPO, and DR based on business requirements."**

---

# 🧠 Easy Interview Memory

```text
EKS Production
│
├── 3 AZs
├── Private Nodes
├── ALB/NLB
├── Managed Control Plane
├── Karpenter
├── Multiple Replicas
├── HPA
├── PDB
├── IAM + RBAC
├── NetworkPolicy
├── Secrets + KMS
├── Prometheus + Grafana
├── Terraform
├── CI/CD / GitOps
└── Backup + DR
```

### One-line answer

> **"Production EKS means Multi-AZ + Private Nodes + HA Workloads + Autoscaling + Security + Observability + IaC + Backup/DR."**
