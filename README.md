# EKS Interview Guide for 10+ Years DevOps Engineers

Questions and model answers, organised by topic. Answers are written the way a senior engineer should speak in an interview: short, with trade-offs and real-world detail. Replace the generic examples with your own numbers and stories.

**How to answer any question:** Context → What I did → Trade-offs → Result (with numbers).

## Table of Contents
1. [Architecture and Cluster Fundamentals](#1-architecture-and-cluster-fundamentals)
2. [Networking](#2-networking)
3. [Security and IAM](#3-security-and-iam)
4. [Compute, Scaling and Cost](#4-compute-scaling-and-cost)
5. [Storage and Stateful Workloads](#5-storage-and-stateful-workloads)
6. [Deployments, CI/CD and GitOps](#6-deployments-cicd-and-gitops)
7. [Observability](#7-observability)
8. [Reliability and Operations](#8-reliability-and-operations)
9. [Real-Time Troubleshooting Scenarios](#9-real-time-troubleshooting-scenarios)
10. [Behavioral and Leadership](#10-behavioral-and-leadership)
11. [Quick Command Cheat Sheet](#11-quick-command-cheat-sheet)
12. [Final Preparation Checklist](#12-final-preparation-checklist)

---

## 1. Architecture and Cluster Fundamentals

### Q1. Walk me through EKS architecture. What does AWS manage and what do you manage?
**AWS manages the control plane:** the API server, etcd, scheduler and controller manager, run across multiple AZs in an AWS-owned VPC. AWS handles patching, availability (SLA 99.95%), and etcd backups.

**You manage the data plane:** worker nodes (EC2, Fargate, or Auto Mode), the OS/AMI, node upgrades, add-ons (CNI, CoreDNS, kube-proxy, CSI drivers), networking design, IAM, workloads, and observability.

Shared responsibility point: AWS secures the control plane; you secure everything running on nodes, the RBAC, the network policy, the images and the secrets.

### Q2. How do the control plane and your VPC communicate?
- EKS creates **cross-account ENIs** in subnets you specify (at least 2 AZs). The kubelet on your nodes talks to the API server through these ENIs.
- The API endpoint can be **public**, **private**, or **public + private**. For production, prefer **private only** (access via VPN, Direct Connect, or bastion/SSM) or public restricted by CIDR allow-list.
- With a private endpoint you need DNS resolution enabled in the VPC. The control plane also needs to reach kubelets for `exec`/`logs`, which goes through those ENIs.
- Keep dedicated, sufficiently large subnets for the control plane ENIs.

### Q3. Managed node groups vs self-managed vs Fargate vs Karpenter vs Auto Mode?
| Option | Use when | Trade-offs |
|---|---|---|
| Managed node groups | Default for most workloads | AWS handles AMI rollout and drain; less flexible, scaling via Cluster Autoscaler |
| Self-managed | Custom AMI, special kernel, unusual bootstrap | You own lifecycle, upgrades and drain |
| Fargate | Isolation per pod, no node management, bursty small jobs | No DaemonSets, no privileged pods, no GPU, higher cost per vCPU, limited storage (EFS only) |
| Karpenter | Dynamic, cost-optimised, diverse instance types, fast scale-up | Needs a small managed node group for itself; careful NodePool design |
| EKS Auto Mode | Teams who want AWS to manage compute, storage, LB and networking components | Less control and customisation; check feature fit and cost premium |

My typical pattern: a small managed node group for system add-ons (CoreDNS, Karpenter, controllers) and Karpenter for application nodes.

### Q4. Multi-account, multi-cluster strategy
- **Accounts:** separate prod and non-prod accounts at minimum (AWS Organizations, SCPs, centralised logging and security accounts).
- **Clusters:** one cluster per environment per region. Avoid sharing prod and non-prod in one cluster.
- **One big cluster vs many small:** one big cluster is cheaper and simpler to operate but has a larger blast radius, noisy neighbours, and upgrade risk. Many clusters give isolation (compliance, team ownership, regional) at the cost of operational overhead. Use a fleet approach (GitOps with ArgoCD ApplicationSets, Terraform modules) to keep many clusters manageable.
- Split by compliance boundary (PCI vs non-PCI), by latency/region, and by team maturity.

### Q5. How do you upgrade EKS with zero downtime?
**Pre-checks:**
1. Read the Kubernetes and EKS release notes; check removed APIs (use `kubent`, `pluto`, or the EKS Upgrade Insights).
2. Verify add-on compatibility (VPC CNI, CoreDNS, kube-proxy, EBS CSI, controllers like ALB controller, Karpenter, cert-manager).
3. Check PDBs, replicas ≥ 2, and that nothing relies on a single pod.
4. Confirm backups (Velero, etcd is AWS-managed) and test in a lower environment first.

**Order:** control plane → add-ons → data plane (nodes). EKS upgrades one minor version at a time. Nodes can lag the control plane by a few minor versions (check the current skew policy), but don't stay there long.

**Nodes:** with managed node groups use rolling update (`maxUnavailable`). With Karpenter, use drift/AMI changes with disruption budgets. Alternative: blue/green node groups (create new group, cordon and drain old).

**Common breakages:** removed/deprecated APIs, webhooks that fail on the new version, add-on version mismatch, strict PDBs blocking drains, and CRDs from third-party operators.

### Q6. What is EKS extended support?
Standard support gives about 14 months per Kubernetes version. **Extended support** adds another 12 months for an additional per-cluster-hour fee. It buys time but is not a strategy: it costs more and you still need security patches planned. I plan a regular cadence (upgrade 2-3 times a year) so no cluster ever drifts into extended support unplanned.

---

## 2. Networking

### Q7. How does the VPC CNI assign pod IPs? Max pods formula?
The VPC CNI gives each pod a **real VPC IP** from the node's ENIs. Each ENI has a set of secondary IPs; `ipamd` (the L-IPAM daemon) pre-warms IPs.

**Max pods (non-prefix mode):**
`max pods = (number of ENIs × (IPv4 addresses per ENI − 1)) + 2`

Example: m5.large has 3 ENIs and 10 IPs each → 3 × 9 + 2 = 29 pods.

With **prefix delegation**, each ENI slot holds a /28 prefix (16 IPs), raising the ceiling a lot (commonly capped at 110 or 250 pods per node, depending on instance size and settings).

### Q8. Running out of subnet IPs. Options?
1. **Secondary CIDR (100.64.0.0/10)** attached to the VPC, with **custom networking** (ENIConfig) so pods use the new subnets while nodes keep primary ones.
2. **Prefix delegation** to use IPs more efficiently per ENI (needs contiguous /28 blocks in the subnet).
3. **IPv6 cluster**: pods get IPv6 addresses, eliminating IPv4 exhaustion (needs ecosystem checks).
4. Add larger subnets and move node groups.
5. Tune `WARM_IP_TARGET`, `MINIMUM_IP_TARGET`, `WARM_ENI_TARGET` to stop over-allocating.
6. Reduce pod density by right-sizing, or use fewer larger nodes.

### Q9. Traffic flow from the internet to a pod. Instance vs IP mode?
Internet → Route 53 → ALB/NLB (in public subnets) → target group → pod.

- **Instance mode:** LB sends to NodePort on any node, then kube-proxy forwards to a pod (extra hop, possible cross-node and cross-AZ traffic, source IP lost unless preserved).
- **IP mode:** LB sends straight to pod IPs (works with VPC CNI). Fewer hops, better latency, better health checks per pod, and works with Fargate. This is my default.

Use readiness gates (`elbv2.k8s.aws/pod-readiness-gate-inject`) so a pod only receives traffic after the target is healthy, which prevents dropped requests during rollouts.

### Q10. AWS Load Balancer Controller vs NGINX Ingress? Sharing one ALB?
- **ALB Controller:** managed L7 on AWS, integrates with WAF, ACM certs, Cognito, shield, and IP-mode targets. Less custom routing flexibility, an ALB per ingress unless grouped.
- **NGINX Ingress:** runs in-cluster behind an NLB, rich annotations, rewrites, rate limiting, custom plugins; you manage scaling and patching.

**Share one ALB** using `alb.ingress.kubernetes.io/group.name: shared` and set `group.order`. All ingresses with the same group name merge into one ALB, saving cost. Also consider **Gateway API** for the longer term.

### Q11. Network policies, and what options exist?
By default, all pods can talk to all pods. Options:
- **VPC CNI network policy** (native eBPF-based support in recent versions of the VPC CNI).
- **Calico** (mature, supports global policies).
- **Cilium** (eBPF, L7 policies, observability via Hubble, can replace kube-proxy).

Pattern: default-deny in every namespace, then allow explicitly (ingress from the ingress controller namespace, egress to DNS and required services). Test with a policy simulator or tools like `netpol-analyzer`.

### Q12. CoreDNS and `ndots:5` issues
Pods default to `ndots:5`, so a lookup like `api.example.com` gets tried with several search suffixes first, multiplying DNS queries. Under load, this causes latency and CoreDNS/VPC DNS throttling (each ENI is limited to 1024 packets/sec to the VPC resolver).

**Fixes:**
- Use fully qualified names with a trailing dot, or lower `ndots` to 2 in `dnsConfig`.
- Scale CoreDNS (proportional autoscaler or HPA) and spread across AZs.
- Deploy **NodeLocal DNSCache** to cache on every node and reduce conntrack/UDP issues.
- Enable CoreDNS caching and check `forward` upstreams.
- Monitor `coredns_dns_request_duration_seconds` and the SERVFAIL rate.

### Q13. Security Groups for Pods
Assigns a dedicated SG to a pod via the `SecurityGroupPolicy` CRD (uses branch ENIs / trunk ENI). Use when you need AWS-native, per-pod network controls, for example allowing only specific pods to reach an RDS instance whose SG allows only that pod SG. Limits: supported on Nitro instances only, reduced pod density, extra setup. Often network policies plus IRSA are enough.

### Q14. Cross-cluster and cross-VPC communication
- **VPC peering:** simple, non-transitive, no overlapping CIDRs.
- **Transit Gateway:** hub and spoke at scale, transitive routing.
- **PrivateLink:** expose a single service privately without full network access (best for least privilege and overlapping CIDRs).
- **VPC Lattice:** service-to-service connectivity with auth policies across VPCs and accounts.
- **Service mesh** (Istio multi-cluster, Cilium Cluster Mesh) for cross-cluster service discovery and mTLS.

### Q15. Egress control and a fixed outbound IP
- Pods in private subnets egress via **NAT Gateway**, whose Elastic IP is the fixed outbound IP (one per AZ, so you whitelist all of them).
- For per-workload IPs, use **egress gateway** solutions (Cilium egress gateway) or dedicated node groups with specific NAT paths.
- Add **AWS Network Firewall** or a proxy for domain-based egress filtering, and VPC endpoints (S3, ECR, STS) to cut NAT cost and keep traffic private.

---

## 3. Security and IAM

### Q16. IRSA end to end, and EKS Pod Identity
**IRSA:**
1. The cluster has an **OIDC issuer URL**; you register it as an IAM OIDC identity provider.
2. Create an IAM role whose **trust policy** allows `sts:AssumeRoleWithWebIdentity` from that provider with a condition on `sub` = `system:serviceaccount:<ns>:<sa>`.
3. Annotate the ServiceAccount with `eks.amazonaws.com/role-arn`.
4. The EKS pod identity webhook injects a projected token and env vars (`AWS_ROLE_ARN`, `AWS_WEB_IDENTITY_TOKEN_FILE`); the AWS SDK exchanges the token with STS for temporary credentials.

**EKS Pod Identity (newer):** install the Pod Identity Agent add-on and create an association between a role, namespace and service account via the EKS API. Benefits: no per-cluster OIDC provider and no trust policy edits per cluster (one trust principal `pods.eks.amazonaws.com`), easier at scale, supports role session tags for ABAC, and avoids the IAM OIDC provider limit. Migrate for simplicity at scale; keep IRSA where SDK versions or Fargate or other constraints need it.

### Q17. aws-auth ConfigMap vs Access Entries, managing 200 engineers
- **aws-auth** is a ConfigMap; easy to break (one bad edit can lock everyone out), not auditable via IAM, and hard to manage in IaC.
- **Access Entries** (EKS API): map IAM principals to access policies (AmazonEKSClusterAdminPolicy, AmazonEKSViewPolicy, etc.) or Kubernetes groups, managed through Terraform/API, auditable, no ConfigMap risk.

For 200 engineers: use **AWS IAM Identity Center (SSO)** permission sets, map each to an access entry (role-based: admin, dev, read-only), scope with namespaces, bind to Kubernetes groups with RBAC for fine control, and require MFA. Keep a break-glass role. Use short-lived credentials only.

### Q18. Locking a cluster down for compliance (PCI, SOC2, HIPAA)
- Private API endpoint, restricted CIDRs, control plane logging on (audit, authenticator, API).
- Envelope encryption of Secrets with KMS; encrypted EBS/EFS; TLS everywhere (mTLS via mesh).
- Least-privilege IAM (IRSA/Pod Identity), RBAC with no cluster-admin for humans in prod, SSO and MFA.
- Pod Security Standards (restricted), policy engine (Kyverno/Gatekeeper), network policies default-deny.
- Hardened OS (Bottlerocket), IMDSv2 with hop limit 1, no SSH (use SSM).
- Image scanning, signing and admission verification; private ECR; no `latest` tags.
- GuardDuty EKS protection, Security Hub, CloudTrail, Config rules, centralised immutable logs.
- Documented change control, evidence via IaC and GitOps audit trail.

### Q19. Policy enforcement
- **Pod Security Admission:** built-in, namespace labels (privileged/baseline/restricted). Coarse.
- **Kyverno:** YAML-native policies, validate/mutate/generate/verify images; easy for platform teams.
- **OPA Gatekeeper:** Rego-based constraint templates; powerful, steeper learning curve.

Examples: block privileged containers, require resource limits, require labels, allow only approved registries, disallow `hostPath`, require signed images. Roll out in **audit mode** first, then enforce.

### Q20. Secrets management
- **Kubernetes Secrets:** base64, not encrypted by default in etcd unless KMS envelope encryption is enabled; avoid committing to Git.
- **Secrets Manager / Parameter Store with the Secrets Store CSI Driver** (ASCP): mount secrets as volumes, optionally sync to K8s Secrets; rotation supported.
- **External Secrets Operator:** syncs from Secrets Manager/Vault into K8s Secrets, GitOps friendly, refresh interval handles rotation.
- **Sealed Secrets / SOPS** for encrypted secrets in Git.

My choice: ESO or CSI driver with IRSA/Pod Identity, KMS envelope encryption on, and rotation with reloader (Stakater Reloader) so pods pick up changes.

### Q21. Image security
Scan on push (ECR enhanced scanning with Inspector) and in CI (Trivy/Grype); use minimal/distroless base images; generate **SBOM** (Syft); **sign** with cosign (keyless via OIDC) and verify in admission (Kyverno verifyImages or Sigstore policy-controller); immutable tags, lifecycle policies, pull-through cache, block unscanned or critical-CVE images.

### Q22. Runtime security and detecting a compromised pod
- **GuardDuty EKS Runtime Monitoring** and audit log analysis.
- **Falco** for syscall-level detection (shell in container, crypto-miner behaviour, writes to /etc).
- Signals: unusual egress, CPU spikes, unexpected processes, new ServiceAccount token use, suspicious API calls in audit logs.
- Response: isolate (network policy deny-all or SG change), snapshot evidence, cordon node, rotate credentials, kill and redeploy from a clean image, investigate with audit and CloudTrail.

### Q23. A pod accessed an S3 bucket it shouldn't
1. Identify the pod's identity: ServiceAccount, annotation, role ARN. Check CloudTrail for the principal and source.
2. Common causes: pod inherited the **node instance role** (IMDS reachable), a shared ServiceAccount, an overly broad role policy, or a bucket policy allowing the node role.
3. Fix: block IMDS from pods (IMDSv2, hop limit 1), use per-workload roles with scoped policies, tighten the bucket policy (`aws:PrincipalArn` conditions, VPC endpoint conditions), remove permissions from the node role, add a Kyverno policy requiring dedicated service accounts.

### Q24. Restricting IMDS from pods
Set instance metadata options: **IMDSv2 required** (`HttpTokens=required`) and **`HttpPutResponseHopLimit=1`** so containers (one extra hop) can't reach it. Pods needing AWS access use IRSA/Pod Identity. Optionally add a network policy that blocks 169.254.169.254.

---

## 4. Compute, Scaling and Cost

### Q25. Cluster Autoscaler vs Karpenter
- **Cluster Autoscaler:** scales pre-defined Auto Scaling Groups; limited to node group instance types; slower; relies on ASG.
- **Karpenter:** watches unschedulable pods, picks the best instance types dynamically (right-sized, Spot/On-Demand, Graviton), launches nodes directly via EC2 Fleet API in seconds, **consolidates** underused nodes, handles expiry/drift for AMI updates.

**Design:** separate **NodePools** by workload class (general, GPU, Spot-only batch, critical on-demand) with requirements (arch, instance-category, capacity-type), limits, taints, and **disruption budgets** (consolidation policy, `expireAfter`). **EC2NodeClass** defines AMI family, subnets/SG selectors, block devices, user data. Run Karpenter on a managed node group or Fargate so it doesn't depend on itself.

### Q26. HPA vs VPA vs KEDA
- **HPA:** scales replicas on CPU/memory/custom metrics.
- **VPA:** adjusts requests/limits (recommendation mode is safest in prod; auto mode restarts pods).
- **KEDA:** event-driven scaling (SQS depth, Kafka lag, cron) including scale to zero.

Conflict: HPA and VPA both acting on CPU/memory will fight. Use VPA in recommend-only mode (or VPA on memory and HPA on custom metrics). KEDA creates and manages an HPA for you.

### Q27. Running Spot safely
- Diversify across many instance types and AZs (Karpenter does this well).
- Run the **Spot interruption handling** (Karpenter native, or AWS Node Termination Handler) for the 2-minute notice.
- Use **PDBs**, topology spread constraints, replicas ≥ 3, graceful shutdown hooks, and stateless workloads.
- Keep critical and stateful workloads on On-Demand; mix capacity types with weights.
- Use capacity-optimised/price-capacity-optimised allocation.

### Q28. Cutting the EKS bill by 30%
1. **Right-size** requests (VPA recommendations, Goldilocks, Kubecost).
2. **Karpenter consolidation** and bin packing.
3. **Spot** for stateless/batch (50-70% savings), **Graviton** (~20% better price-performance).
4. **Savings Plans / Reserved** for baseline.
5. Shut down dev/test clusters off-hours (KEDA cron, scheduled scaling).
6. Reduce **data transfer**: keep traffic in-AZ (topology-aware routing), VPC endpoints instead of NAT for S3/ECR, avoid cross-AZ chatter.
7. Trim logs and metrics volume; set retention.
8. Remove idle load balancers, orphaned EBS volumes, unused snapshots and old images.
9. Namespace-level cost allocation and showback.

### Q29. Requests and limits, QoS classes
- **Requests** drive scheduling; **limits** cap usage.
- No limits: pod can consume the node (noisy neighbour), may be evicted under pressure.
- **CPU limit too low:** throttling (CFS), latency spikes even when the node is idle. Many teams set CPU requests but no CPU limit.
- **Memory limit too tight:** OOMKilled. Memory is incompressible, so set limit = request for predictable behaviour.
- **QoS:** *Guaranteed* (requests = limits for all containers), *Burstable*, *BestEffort* (no requests/limits, evicted first).

### Q30. GPU/ML workloads
Use GPU AMIs (AL2023/Bottlerocket NVIDIA variants), install the **NVIDIA device plugin** (or GPU Operator), request `nvidia.com/gpu`, taint GPU nodes and add tolerations, use **time-slicing** or **MIG** for sharing, Karpenter NodePool for GPU instance families, EFA for distributed training, and consider Spot with checkpointing. Watch cost closely: idle GPUs are expensive, so scale to zero.

### Q31. Fargate limitations and fit
No DaemonSets, no privileged pods, no hostNetwork/hostPath, no GPUs, EBS not supported (EFS only), pod-level billing at higher unit cost, fixed vCPU/memory combos, slower start. Fits: low-ops teams, isolated multi-tenant pods, bursty small workloads, CoreDNS/Karpenter system pods. Not a fit: cost-sensitive steady workloads or anything needing host access.

---

## 5. Storage and Stateful Workloads

### Q32. EBS CSI vs EFS CSI vs FSx
- **EBS (gp3):** block, single-AZ, one node at a time (RWO); databases, low-latency. 
- **EFS:** shared NFS, multi-AZ, RWX; shared content, CMS, ML shared datasets; higher latency, throughput modes matter.
- **FSx for Lustre:** HPC/ML high throughput, S3 integration; **FSx for NetApp ONTAP/OpenZFS:** enterprise features, multi-protocol.

### Q33. EBS pod rescheduled to another AZ and stuck Pending
EBS volumes live in one AZ. If the pod is scheduled in a different AZ, it can't attach: error `volume node affinity conflict`. 

Fixes: use a StorageClass with **`volumeBindingMode: WaitForFirstConsumer`** so the volume is created in the AZ where the pod lands; ensure nodes exist in the volume's AZ (Karpenter/ASG per-AZ capacity); use topology spread; for cross-AZ mobility use EFS or app-level replication. For recovery, restore from a snapshot into the new AZ.

### Q34. Backup and restore of PVs
- **CSI VolumeSnapshots** (VolumeSnapshotClass) for point-in-time EBS snapshots.
- **Velero** with the AWS plugin: backs up Kubernetes objects plus volume snapshots (or file-system backup with Kopia), restores into the same or a different cluster, scheduled backups with TTL.
- **AWS Backup** supports EBS/EFS policies centrally.
- Test restores regularly; app-consistent backups need pre/post hooks (flush/quiesce).

### Q35. Would you run databases on EKS?
It depends. **Against:** managed services (RDS/Aurora, DynamoDB) remove operational burden: backups, patching, failover, scaling. **For:** operators (CloudNativePG, Strimzi for Kafka, Percona, Elastic) are mature, needed when you need engines or versions RDS doesn't offer, cost control at scale, portability, or tight co-location. My default: managed service for primary databases, EKS for caches, queues and dev/test, with operators only when the team has real stateful-ops skills and tested DR.

### Q36. Expanding a PVC in place
The StorageClass must have `allowVolumeExpansion: true`. Edit the PVC's `spec.resources.requests.storage` to a larger value; the EBS CSI driver resizes the volume and the filesystem expands online (usually without a restart). Limitations: you can't shrink, and EBS allows one modification per volume about every 6 hours.

---

## 6. Deployments, CI/CD and GitOps

### Q37. CI/CD for 100 microservices
- **CI** (GitHub Actions/GitLab/Jenkins): build, unit tests, SAST, dependency and image scan, SBOM, sign, push to ECR with immutable tags (git SHA). Use reusable pipeline templates to avoid 100 bespoke pipelines.
- **CD via GitOps:** CI updates an image tag in a config repo (or Image Updater), ArgoCD syncs to the cluster.
- **Standardise:** a shared Helm chart/library chart or Kustomize base, a golden path template, and ApplicationSets generating apps per service/env.
- **Gates:** policy checks (Kyverno/conftest), progressive delivery with automated rollback on SLO breach, environment promotion by PR.
- Monorepo vs polyrepo: path-based triggers if mono; keep deployment config separate from app code.

### Q38. ArgoCD vs Flux
- **ArgoCD:** UI, app-of-apps, ApplicationSets (cluster, git, matrix generators), SSO/RBAC, diff and sync waves, strong multi-cluster story.
- **Flux:** Kubernetes-native controllers, Git/OCI sources, Helm/Kustomize controllers, lightweight, great image automation, no built-in UI.

Drift detection: both continuously reconcile; use `selfHeal` and `prune` carefully. Multi-cluster: ArgoCD hub managing spokes (register clusters) with ApplicationSets, or one Argo per cluster for blast radius isolation.

### Q39. Rolling vs blue/green vs canary
- **Rolling:** default, simple, gradual; slower rollback; mixed versions during rollout.
- **Blue/green:** two full environments, instant switch and instant rollback, double the resources.
- **Canary:** shift a small percentage of traffic, analyse metrics, promote or abort.

**Argo Rollouts/Flagger:** define steps (5% → 25% → 50% → 100%), traffic routing through ALB, Istio or NGINX, and **AnalysisTemplates** querying Prometheus (error rate, latency); automatic abort and rollback on failure.

### Q40. Helm vs Kustomize and Helm pitfalls
- **Helm:** templating, packaging, versioning, dependencies; powerful but templates get complex.
- **Kustomize:** overlay-based patching, no templating, plain YAML.
- Common combo: Helm for third-party charts, Kustomize for environment overlays, or a values-per-env structure (`values-base.yaml` + `values-prod.yaml`).

**Pitfalls:** CRDs in `crds/` aren't upgraded by Helm; hooks failing and leaving stuck releases; `helm upgrade` failing with "another operation in progress"; drift from manual changes; unpinned chart versions; large release secrets hitting size limits.

### Q41. Terraform for EKS
- **State:** separate state per layer (network, cluster, add-ons, apps) and per environment/account, remote state in S3 with locking (DynamoDB/S3 native locking), restricted access.
- **Modules:** use well-maintained community modules (terraform-aws-modules/eks) pinned by version, wrap in your own module.
- **Chicken and egg:** don't create the cluster and Kubernetes/Helm resources in the same apply when providers depend on cluster outputs. Split into stacks or use data sources, and bootstrap add-ons via EKS add-ons API or GitOps.
- **Upgrades:** plan carefully, review diffs, use `moved` blocks, test in lower environments, and avoid replacing node groups blindly.

### Q42. Promotion and rollback
Promote via Git: PR from the dev overlay to staging to prod with the same immutable image digest. Gates: automated tests, approvals, and metrics checks. **Rollback:** `git revert` in GitOps (preferred, keeps audit trail), Argo Rollouts abort, or `helm rollback`. Keep DB migrations backward compatible (expand/contract) so rollback is safe.

---

## 7. Observability

### Q43. Full observability stack
- **Metrics:** Prometheus (kube-prometheus-stack) or **Amazon Managed Prometheus**, Grafana (or Amazon Managed Grafana), kube-state-metrics, node-exporter.
- **Logs:** Fluent Bit DaemonSet to CloudWatch, OpenSearch, or Loki; structured JSON logs; retention policies.
- **Traces:** OpenTelemetry collector, Tempo/Jaeger/X-Ray.
- **Correlation:** shared trace IDs in logs, exemplars in metrics.
- **Alerting:** Alertmanager/PagerDuty with SLO-based alerts and runbooks.

### Q44. Production alerts
Node: NotReady, memory/disk/PID pressure, high CPU saturation. Pods: restart rate, CrashLoopBackOff, OOMKilled, pending too long, deployment replica mismatch. Cluster: API server latency and error rate, etcd/control plane errors (via control plane logs), CoreDNS errors and latency, HPA at max, IP exhaustion (VPC CNI metrics). Storage: PVC > 80-85% full. Certificates expiring. Business: SLO burn rate (error budget), latency p95/p99.

### Q45. Controlling Prometheus cardinality and cost
Drop unused metrics and high-cardinality labels via `metric_relabel_configs`; avoid labels like user IDs, request IDs, full URLs; set scrape intervals sensibly (30-60s); use recording rules for expensive queries; shard/federate or use remote write with a managed service; set sample limits per scrape; track `prometheus_tsdb_head_series`; review top series regularly.

### Q46. Debugging latency across 15 microservices
Start from the symptom with RED metrics (rate, errors, duration) per service; use **distributed traces** to find the slow span; check dependencies (DB, cache, third-party), saturation (CPU throttling, connection pools, thread pools), network (DNS, retries, cross-AZ), recent deploys and config changes, and the service mesh metrics. Look for retry storms and timeouts that amplify. Then confirm with logs filtered by trace ID.

### Q47. EKS control plane logging
Enable log types: `api`, `audit`, `authenticator`, `controllerManager`, `scheduler`; they go to CloudWatch Logs (`/aws/eks/<cluster>/cluster`). Use CloudWatch Logs Insights to query audit logs (who deleted what, failed auth, webhook latency). Costs add up, so pick types and retention deliberately; always enable audit and authenticator in production.

---

## 8. Reliability and Operations

### Q48. High availability design
- Nodes across ≥ 3 AZs; **topologySpreadConstraints** on zone and hostname; pod anti-affinity for critical services.
- **PDBs** (minAvailable/maxUnavailable), replicas ≥ 2-3, **PriorityClasses** so critical pods preempt less important ones.
- Correct readiness/liveness/startup probes, graceful shutdown, resource requests to avoid eviction.
- Multi-AZ data stores, redundant ingress, spare capacity (overprovisioning with low-priority pause pods).
- Remove single points of failure (single NAT per AZ, single CoreDNS replica).

### Q49. DR strategy
Define **RTO/RPO** with the business. Options: **Backup and restore** (cheapest, slowest), **pilot light**, **warm standby**, **active-active** (most expensive). Typical: cluster rebuilt from Terraform + GitOps in a second region, container images replicated (ECR replication), data replicated (Aurora Global, S3 CRR, DynamoDB global tables), DNS failover via Route 53 health checks, Velero for state that isn't in Git. **Test DR regularly** with game days.

### Q50. Draining and patching nodes, AMI strategy
Cordon, drain with respect to PDBs, and replace nodes rather than patch in place (immutable infrastructure). Managed node groups roll AMIs; Karpenter uses **drift** and `expireAfter` to rotate nodes (e.g. every 14-30 days) so they pick up the latest AMI. **Bottlerocket:** minimal, immutable, API-driven, faster boot, smaller attack surface; **AL2023:** more familiar, full package manager. Test AMIs in non-prod first and stage the rollout.

### Q51. Pod lifecycle and graceful shutdown
On termination: pod marked Terminating, removed from Service endpoints (asynchronous), `preStop` hook runs, SIGTERM sent, wait up to `terminationGracePeriodSeconds`, then SIGKILL.

To avoid dropped requests: handle SIGTERM (stop accepting new connections, finish in-flight), add `preStop: sleep 10-15` so endpoints/LB deregistration propagates before the app stops, set the ALB deregistration delay to match, set a proper grace period, and use readiness gates. Make sure PID 1 handles signals (use `tini` or exec form).

### Q52. API server throttling and etcd limits in big clusters
Symptoms: 429s, slow `kubectl`, controller lag. Causes: controllers/operators doing full lists, aggressive polling, too many CRDs/objects, large Secrets/ConfigMaps (etcd object size ~1.5MB, total etcd size limit), chatty webhooks. **Fixes:** use watch/informers not polling, enable API Priority and Fairness tuning, reduce object counts (clean up old Jobs, ReplicaSets via `revisionHistoryLimit`, TTL for Jobs), shard into more clusters, and monitor `apiserver_request_duration_seconds` and `etcd_db_total_size_in_bytes` metrics from EKS.

### Q53. Do you need a service mesh?
Use a mesh when you need **mTLS everywhere, fine-grained traffic management (canary, retries, timeouts), and uniform telemetry** across many services. Cost: complexity, resource overhead, upgrade burden. **Istio** (feature-rich, ambient mode reduces sidecar cost), **Linkerd** (lightweight, simple), **App Mesh** (AWS announced end of support, so avoid for new work), **VPC Lattice** (managed, no sidecars, cross-VPC). For fewer than ~20 services, I would often skip the mesh and use network policies plus app-level TLS.

### Q54. Onboarding a new team or tenant
Create a namespace via GitOps template with: **ResourceQuota** and **LimitRange**, **RBAC** (RoleBindings to SSO groups), default-deny **NetworkPolicy**, Pod Security label, dedicated IRSA/Pod Identity roles, cost-allocation labels, ingress/domain setup, observability dashboards, and alert routing. Consider hard multi-tenancy needs (separate nodes by taints, or separate clusters) if isolation requirements are strict.

---

## 9. Real-Time Troubleshooting Scenarios

General approach: **scope → check recent changes → events/logs → metrics → hypothesis → fix → postmortem.**

### S1. Pods stuck in Pending
```
kubectl describe pod <pod>        # read Events
kubectl get events -A --sort-by=.lastTimestamp
```
Causes:
1. Insufficient CPU/memory (no node fits requests).
2. Taints without matching tolerations.
3. Node selector/affinity can't be satisfied.
4. PVC unbound or volume AZ conflict.
5. IP exhaustion (VPC CNI can't assign IPs; check `ipamd` logs).
6. ResourceQuota exceeded or no autoscaler capacity (Karpenter errors, EC2 limits/quotas, no Spot capacity).
Also: max pods per node reached, PriorityClass preemption.

### S2. CrashLoopBackOff / OOMKilled after deployment
```
kubectl logs <pod> --previous
kubectl describe pod <pod>        # Last State, Exit Code (137 = OOM/SIGKILL)
kubectl rollout history deploy/<name>
```
Check: exit code, recent config/secret changes, failing probes (liveness too aggressive), missing env/secret, dependency unavailable, memory limit too low or a leak (compare against metrics). **Immediate action:** `kubectl rollout undo`. Root cause: diff the release, load-test memory, fix limits, add a startup probe.

### S3. ImagePullBackOff from ECR
```
kubectl describe pod <pod>
```
Check: wrong image/tag; node role lacks `ecr:GetAuthorizationToken` and pull permissions (AmazonEC2ContainerRegistryReadOnly); cross-account ECR repository policy; no route to ECR (private subnet without NAT or VPC endpoints for `ecr.api`, `ecr.dkr` and the S3 gateway endpoint); VPC endpoint policies/SG; Docker Hub rate limits (use ECR pull-through cache); imagePullSecret missing on Fargate/other registries; ARM/x86 architecture mismatch.

### S4. Nodes NotReady
```
kubectl describe node <node>
# On node (via SSM): systemctl status kubelet; journalctl -u kubelet
```
Check: kubelet down or cannot reach the API server (SG, endpoint access, ENI), CNI (`aws-node`) crashing, disk/memory/PID pressure, instance status checks failed, clock skew or expired credentials, IP/ENI limits, kernel panic, bad AMI/bootstrap. **Action:** cordon, drain, replace the node (auto-repair via node auto repair or terminate the instance).

### S5. Intermittent 502/504 through the ALB
Check: target health and the reasons in the target group; **readiness probes** wrong (traffic sent to a not-ready pod); **pod shutdown** (no preStop, abrupt termination while deregistering); ALB idle timeout vs app keep-alive (app keep-alive should be **longer** than ALB idle timeout, which is 60s by default); deregistration delay; max connections or app thread exhaustion; SG rules blocking the ALB to pod port; unhealthy threshold and health check path misconfig; slow upstream causing 504.

### S6. DNS failures under load
Check CoreDNS pods (CPU throttling, replicas, restarts) and logs; CoreDNS metrics (SERVFAIL, latency); ENI-level DNS packet limit (1024 pps) throttling to the VPC resolver; conntrack table full (`conntrack -S`, UDP races); `ndots:5` amplification. **Fixes:** scale CoreDNS, NodeLocal DNSCache, lower `ndots`, use FQDNs, spread CoreDNS across nodes/AZs.

### S7. Control plane upgrade went wrong
EKS **control plane upgrades can't be rolled back**. So prevention matters: pre-checks (deprecated APIs, add-ons, webhooks), test in staging, and a maintenance window. If something breaks after the upgrade: identify the failing component (often an add-on or incompatible controller/webhook), upgrade or fix the add-on to a compatible version, scale or patch the controller, and for workload issues redeploy with updated manifests. If the cluster is unrecoverable, fail over to a standby cluster or rebuild from IaC and GitOps and restore data from backups. Run a blameless postmortem and add the missing check to the upgrade checklist.

### S8. Cluster out of IPs, pods can't schedule
**Immediate:** free IPs (scale down non-critical workloads, delete failed/completed pods and Jobs), add new subnets with a secondary CIDR, tune warm-pool settings so nodes hold fewer spare IPs, and add nodes in subnets with free IPs. **Long-term:** secondary CIDR + custom networking, prefix delegation, IPv6, subnet sizing standards, monitoring of subnet free IPs and CNI metrics with alerts.

### S9. Node down, StatefulSet pod won't move
The EBS volume is still attached to the dead node, so the attach to a new node fails (Multi-Attach error), or the pod is stuck Terminating because the kubelet can't confirm. Steps: confirm the node is truly down (instance state), then delete the node object or the stuck pod (`kubectl delete pod --force --grace-period=0` only when sure it's dead), wait for the volume to detach (or detach it manually via the EC2 API), and verify the replacement node exists **in the same AZ** as the volume. Note Kubernetes' non-graceful node shutdown handling (taint `node.kubernetes.io/out-of-service`) helps in newer versions.

### S10. Karpenter/Cluster Autoscaler not scaling up
Karpenter: check controller logs and NodeClaim status; NodePool `limits` reached; requirements too restrictive (instance types, arch, AZ); subnet or SG selectors matching nothing; no IP space; EC2 quotas (vCPU limits) or insufficient capacity; IAM permissions on the Karpenter role; pods have constraints (affinity, topology spread) that no node shape can satisfy; taints/tolerations. Cluster Autoscaler: ASG max size reached, pod request larger than any node group instance, node group selectors/tags missing (`k8s.io/cluster-autoscaler/enabled`), expander configuration, scale-down blocked by annotations or PDBs.

### S11. kubectl returns Unauthorized/Forbidden for the whole team
Think: what changed? Check: **SSO permission set role ARN changed** (IAM Identity Center roles get a new random suffix if recreated, breaking access entries/aws-auth mappings); someone edited `aws-auth` incorrectly; access entries deleted or authentication mode changed; kubeconfig token/exec plugin problems (AWS CLI version, expired SSO session); API endpoint access changed to private or CIDR allow-list updated; RBAC bindings removed. Use the break-glass role or the cluster creator identity to fix it, check CloudTrail for what changed, then restore mappings via IaC.

### S12. Crypto miner found in a pod
1. **Contain:** apply a deny-all NetworkPolicy/SG to isolate, cordon the node; don't delete the pod yet if evidence is needed.
2. **Preserve evidence:** snapshot the volume, capture logs, process list, network connections.
3. **Eradicate:** rotate every credential the pod could reach (IRSA role sessions, secrets, tokens), review CloudTrail and audit logs for lateral movement, check other pods for the same image, then terminate the node and redeploy from a trusted image.
4. **Find the entry point:** vulnerable image/dependency, exposed dashboard or API, leaked credentials, overly permissive RBAC.
5. **Prevent:** image scanning and signing, policy enforcement (non-root, read-only filesystem, drop capabilities), default-deny egress with allow-listed domains, Falco/GuardDuty alerts, least-privilege IAM, resource limits.

### S13. API server latency high, control plane slow
Check EKS control plane metrics and audit logs: top clients by request volume and by verb (look for LIST on large resources without pagination), controllers or operators in tight loops, **slow admission webhooks** (webhook latency adds to every request), a large number of CRs or events, many watchers, and `kubectl get -A` abuse in scripts. Fixes: rate-limit or fix the offending client, tune webhook timeouts and failure policy, clean up objects, use APF to protect critical traffic, and consider splitting clusters. Contact AWS support with the time range if the control plane itself looks unhealthy.

### S14. A webhook is blocking all deployments
Symptoms: errors like "failed calling webhook ... context deadline exceeded" or "no endpoints available". The webhook service is down (often the policy engine's pods are unschedulable) and `failurePolicy: Fail` blocks everything, including the pods the webhook itself needs. **Recovery:** with admin access, delete or patch the offending `ValidatingWebhookConfiguration`/`MutatingWebhookConfiguration` (or set `failurePolicy: Ignore`), restore the webhook workload, then re-apply. **Prevention:** exclude `kube-system` and the webhook's own namespace via `namespaceSelector`, run multiple replicas with PDBs, use short timeouts, and set `failurePolicy: Ignore` for non-critical webhooks.

### S15. Monthly bill doubled
Use Cost Explorer / CUR grouped by service and usage type, then drill down:
- **Cross-AZ data transfer** (chatty services, mesh, logs).
- **NAT Gateway data processing** (pulling images, S3 access without VPC endpoints, big downloads).
- Idle or duplicated **load balancers**, orphaned EBS volumes/snapshots, unattached IPs.
- Log volume explosion (CloudWatch ingestion), debug logging left on.
- Node count growth: oversized requests, autoscaler not consolidating, Spot fallback to On-Demand, a runaway HPA.
- New GPU/large instance usage, extended support charges on old clusters.
Use Kubecost/OpenCost for namespace/workload attribution, then fix and set **budgets and anomaly alerts**.

### S16. Zero-downtime migration from self-managed Kubernetes or ECS to EKS
1. **Assess:** inventory workloads, dependencies, state, networking, secrets, and CI/CD.
2. **Build the landing zone:** EKS via Terraform, networking, IAM, observability, GitOps, and policies in place first.
3. **Containerise/convert** manifests (ECS task definitions → Helm/Kustomize), move secrets and configuration.
4. **Connectivity:** connect old and new environments (shared VPC or peering) so services can talk across during migration.
5. **Migrate incrementally** (lowest-risk services first): deploy in parallel, use **weighted DNS (Route 53)** or ALB weighted target groups to shift 5% → 25% → 100%, with metrics comparison and an instant rollback path.
6. **Data:** keep databases external (RDS) so there's no data migration; for stateful sets use replication and a cutover window.
7. **Decommission** the old platform only after a stability period.
8. Runbooks, training, and a communication plan.

---

## 10. Behavioral and Leadership

Use the **STAR** format and keep each story to 2 minutes. Prepare real stories; below are the structures and what interviewers look for.

### B1. Worst production outage on EKS
Structure: impact (customers, duration, revenue) → timeline (detection, mitigation, resolution) → root cause (technical + process) → what you changed (automation, alerts, guardrails, runbooks) → the lasting lesson. Show **blameless** thinking and ownership. Example angle: an upgrade-time webhook or add-on incompatibility caused failed deployments; you added Upgrade Insights checks, pre-prod soak tests, and webhook exclusions.

### B2. Standardising EKS across teams
Talk about **golden paths**: a platform team providing Terraform modules, a Helm chart template, a pipeline template, default policies and observability out of the box; self-service via an internal developer portal (Backstage); versioned and documented; adoption through enablement, not mandates; metrics such as time-to-first-deploy, number of snowflake clusters, and incident rate.

### B3. Pushing back on a risky decision
Show that you listened, quantified risk with data, proposed an alternative (phased rollout, feature flag, pilot), escalated appropriately, and committed once the decision was made. Outcome and relationship matter.

### B4. Mentoring and on-call fatigue
Mentoring: pairing, shadow-then-lead on-call, runbook reviews, post-incident learning sessions. On-call health: reduce noisy alerts (alert on symptoms/SLOs), fair rotation, follow-the-sun if possible, automation for toil, post-incident action items actually tracked, and protected recovery time.

### B5. A technology you chose and regretted
Be honest: what you chose and why it looked right, which signals you missed, how you detected the problem, the migration or mitigation, and the **decision framework** you adopted (proof of concept, exit criteria, total cost of ownership, community health). Interviewers value self-awareness here.

---

## 11. Quick Command Cheat Sheet

```bash
# Cluster info and access
aws eks update-kubeconfig --name <cluster> --region <region>
aws eks describe-cluster --name <cluster>
aws eks list-access-entries --cluster-name <cluster>

# Workload debugging
kubectl get pods -A -o wide
kubectl describe pod <pod> -n <ns>
kubectl logs <pod> -n <ns> --previous
kubectl get events -A --sort-by=.lastTimestamp
kubectl top nodes; kubectl top pods -A
kubectl rollout status|history|undo deploy/<name>
kubectl debug -it <pod> --image=busybox --target=<container>

# Nodes
kubectl get nodes -o wide
kubectl describe node <node>
kubectl cordon|drain|uncordon <node> --ignore-daemonsets --delete-emptydir-data

# Networking
kubectl get svc,ingress,endpoints -A
kubectl get pods -n kube-system -l k8s-app=aws-node
kubectl logs -n kube-system -l k8s-app=kube-dns

# Auth and RBAC
kubectl auth can-i <verb> <resource> --as <user> -n <ns>
kubectl get clusterrolebinding -o wide

# Webhooks and API
kubectl get validatingwebhookconfigurations,mutatingwebhookconfigurations
kubectl get --raw /metrics | head
kubectl api-resources

# Karpenter
kubectl get nodepools,nodeclaims,ec2nodeclasses
kubectl logs -n kube-system -l app.kubernetes.io/name=karpenter
```

---

## 12. Final Preparation Checklist

- [ ] Can you draw the **packet flow** (client → ALB → pod) and the **IRSA/Pod Identity** flow from memory?
- [ ] Do you have 2-3 real **incident stories** with numbers (impact, MTTR, fix)?
- [ ] Can you explain **why** you chose each tool (Karpenter, ArgoCD, Kyverno), not just what it is?
- [ ] Do you know current topics: **Karpenter, Pod Identity, Access Entries, EKS Auto Mode, Gateway API, Cilium, Bottlerocket/AL2023, Upgrade Insights**?
- [ ] Do you have **cost-saving results** as percentages or dollar amounts?
- [ ] Can you explain an **upgrade** end to end, including what you'd check and the rollback story?
- [ ] Are you ready for "what would you do differently?" on every answer?

> Tip: Verify version-specific details (support windows, add-on behaviour, feature availability) against the current AWS EKS documentation before the interview, since these change frequently.
