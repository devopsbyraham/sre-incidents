Absolutely. For a **7-year DevOps/SRE profile**, the recruiter will expect more than “I checked logs and restarted the pod.” You should demonstrate **layer-by-layer troubleshooting, commands, signals, root-cause isolation, mitigation, and prevention**.

Here is a more technical, production-level version you can use for interviews.

# 🔥 Top 10 Production Troubleshooting Scenarios

### Senior DevOps / SRE Interview Perspective

The goal is not just to fix the incident — it is to demonstrate **how I isolate the failure domain, protect production, identify root cause, recover safely, and prevent recurrence.**

---

## 1. 🔴 502/503 — Application Unavailable

### Production Scenario

Users report that the application is returning `502 Bad Gateway` or `503 Service Unavailable`.

### Troubleshooting

First verify the issue from outside:

```bash
curl -vk https://app.example.com
```

Check the load balancer / ingress:

```bash
kubectl get ingress
kubectl describe ingress <ingress>
```

Check Services:

```bash
kubectl get svc
kubectl describe svc <service>
kubectl get endpoints <service>
```

Check Pods:

```bash
kubectl get pods -o wide
kubectl logs <pod>
kubectl describe pod <pod>
```

Test directly from inside the cluster:

```bash
kubectl run debug --rm -it --image=curlimages/curl -- sh

curl http://<service>:<port>
```

### Root Cause Examples

```text
Ingress → Service port mismatch
Service → wrong targetPort
Service selector → no matching Pods
Pod → application not listening
Container → crash
NetworkPolicy → traffic blocked
Load Balancer → unhealthy target
```

### Production Fix

Fix the failing layer, then validate:

```bash
kubectl get endpoints <service>
curl http://<service>:<port>
curl https://app.example.com
```

### Preventive Action

Add:

* Readiness probes
* Liveness probes
* Load-balancer health checks
* SLO-based alerts
* Synthetic monitoring

### Interview Learning

> **I don't treat 502 as an application error immediately. I trace the request path from Load Balancer → Ingress → Service → Endpoint → Pod → Application.**

---

# 2. 🔥 High CPU / Application Latency

### Production Scenario

CPU reaches 90–100% and application latency increases.

### Linux Investigation

```bash
uptime

top

ps aux --sort=-%cpu | head -20

pidstat -u 1 10
```

Check load:

```bash
cat /proc/loadavg
```

Kubernetes:

```bash
kubectl top nodes
kubectl top pods -A --sort-by=cpu
```

### Investigation

I correlate:

```text
CPU spike
    ↓
Which process?
    ↓
Which Pod?
    ↓
Which deployment?
    ↓
When did it start?
    ↓
What changed?
```

Check deployment history:

```bash
kubectl rollout history deployment/<app>
```

Check traffic:

```text
Requests/sec
Latency
Error rate
CPU
Memory
```

### Root Cause Examples

* Traffic spike
* Infinite/expensive loop
* Memory pressure causing CPU overhead
* Bad application release
* Excessive logging
* Inefficient database queries
* Incorrect HPA configuration

### Immediate Mitigation

Depending on the situation:

```bash
kubectl scale deployment <app> --replicas=10
```

or rollback:

```bash
kubectl rollout undo deployment/<app>
```

### Long-Term Fix

* Tune HPA
* Set realistic requests/limits
* Optimize application
* Add capacity
* Fix expensive queries
* Improve alerting

### Interview Learning

> **I separate mitigation from root-cause analysis. First stabilize production, then investigate why CPU increased.**

---

# 3. 💥 OOMKilled / Memory Leak

### Production Scenario

Pods repeatedly restart and Kubernetes reports:

```text
Reason: OOMKilled
Exit Code: 137
```

### Investigation

```bash
kubectl get pods

kubectl describe pod <pod>

kubectl get events --sort-by=.lastTimestamp

kubectl top pod <pod>
```

Check configured resources:

```bash
kubectl get deployment <app> -o yaml
```

Look for:

```yaml
resources:
  requests:
    memory: 512Mi
  limits:
    memory: 1Gi
```

### Root Cause Possibilities

```text
Application memory leak
Large request processing
Improper JVM configuration
Incorrect container limits
Traffic increase
Cache growth
```

### Important Distinction

I check whether:

```text
Container exceeded its memory limit
```

or:

```text
Node itself is under memory pressure
```

Check:

```bash
kubectl describe node <node>
kubectl top node
```

### Fix

Short term:

```text
Increase capacity
Scale replicas
Tune memory limits
Rollback bad release
```

Long term:

```text
Heap profiling
Memory leak investigation
Application optimization
Correct requests/limits
HPA/VPA where appropriate
```

### Interview Learning

> **OOMKilled doesn't automatically mean Kubernetes is broken; it usually means the workload exceeded its available memory boundary.**

---

# 4. 💾 Disk Full / Filesystem Exhaustion

### Production Scenario

Application starts returning errors because it cannot write logs, temporary files, or application data.

### Investigation

```bash
df -h

df -i

sudo du -xhd1 /var | sort -h

sudo du -xhd1 /var/log | sort -h
```

I check both:

```text
Disk capacity
+
Inode exhaustion
```

Because a filesystem can have free GBs but still fail if all inodes are consumed.

### Docker Investigation

```bash
docker system df
docker images
docker ps -a
```

### Kubernetes Investigation

```bash
kubectl describe node <node>
```

Look for:

```text
DiskPressure
```

### Root Causes

* Unrotated logs
* Docker images
* Temporary files
* Application-generated files
* Container logs
* Core dumps
* Inode exhaustion

### Fix

```text
Remove unnecessary files safely
Configure log rotation
Increase EBS volume
Expand filesystem
Clean unused container images
```

Then verify:

```bash
df -h
df -i
```

### Prevention

* Disk utilization alerts
* Log rotation
* Centralized logging
* EBS monitoring
* Container log limits

### Interview Learning

> **I check both disk space and inode utilization because `df -h` alone doesn't give the complete picture.**

---

# 5. 🔁 Kubernetes CrashLoopBackOff

### Production Scenario

A newly deployed application continuously restarts.

```bash
kubectl get pods
```

shows:

```text
CrashLoopBackOff
```

### Investigation

First:

```bash
kubectl logs <pod>
```

Then:

```bash
kubectl logs <pod> --previous
```

This is extremely important because the current container may already have restarted.

Then:

```bash
kubectl describe pod <pod>
```

Check Events.

### Typical Root Causes

```text
Missing environment variable
Wrong ConfigMap
Wrong Secret
Application startup failure
Database unavailable
Incorrect command/entrypoint
Bad image
Permission issue
Failed health probe
```

Check configuration:

```bash
kubectl get configmap
kubectl get secret
```

### Probe Failure

If the application is actually healthy but Kubernetes keeps restarting it:

```text
Check livenessProbe
Check readinessProbe
Check startupProbe
```

### Fix

Correct the configuration/application issue and monitor:

```bash
kubectl get pods -w
kubectl rollout status deployment/<app>
```

### Interview Learning

> **CrashLoopBackOff is not the root cause. I use previous logs and Pod events to identify why the container is terminating.**

---

# 6. 🌐 Kubernetes Service / Ingress Connectivity

### Production Scenario

Pods are `Running`, but the application is inaccessible.

This is a classic production troubleshooting scenario.

### Investigation

```bash
kubectl get pods -o wide

kubectl get svc

kubectl get endpoints

kubectl get endpointslices
```

Check Service:

```bash
kubectl describe svc <service>
```

Compare:

```yaml
# Pod
labels:
  app: payment
```

with:

```yaml
# Service
selector:
  app: payment
```

Then verify ports:

```text
Service port
     ↓
targetPort
     ↓
containerPort
     ↓
Application listening port
```

Test inside cluster:

```bash
kubectl run debug --rm -it \
  --image=curlimages/curl -- sh
```

Then:

```bash
curl http://payment-service:8080
```

### Root Causes

```text
Wrong selector
No endpoints
Wrong targetPort
Application listening on localhost
NetworkPolicy
Security Group
Ingress configuration
Load Balancer health check
```

### Interview Learning

> **A Pod being Running only proves that the container process is running. It does not prove that the application is reachable or healthy.**

---

# 7. 🚀 Production Deployment Caused Outage

### Production Scenario

Deployment completed successfully, but application errors increased immediately afterward.

### First Check

```bash
kubectl rollout status deployment/<app>

kubectl get pods

kubectl get rs
```

Check rollout history:

```bash
kubectl rollout history deployment/<app>
```

Compare:

```text
Previous image
Current image
Previous configuration
Current configuration
```

### Application Logs

```bash
kubectl logs <pod>
```

### Check Recent Changes

I correlate:

```text
Deployment timestamp
        ↓
Error increase
        ↓
Application logs
        ↓
Git commit
        ↓
Configuration change
```

### Common Root Causes

```text
Bad Docker image
Wrong environment variable
Incorrect Secret
Database schema mismatch
API compatibility issue
Wrong ConfigMap
Resource configuration
Application bug
```

### Mitigation

If customer impact is high:

```bash
kubectl rollout undo deployment/<app>
```

Then:

```bash
kubectl rollout status deployment/<app>
```

### Prevention

* Canary deployment
* Blue/Green deployment
* Automated smoke tests
* Readiness probes
* Progressive delivery
* Automatic rollback
* Deployment SLO monitoring

### Interview Learning

> **A successful deployment pipeline doesn't mean a successful production deployment. I always validate application health after release.**

---

# 8. ⚙️ CI/CD Pipeline Failure

### Production Scenario

GitHub Actions/Jenkins pipeline fails during production deployment.

### Troubleshooting Model

I divide the pipeline into stages:

```text
Source
 ↓
Build
 ↓
Unit Test
 ↓
Security Scan
 ↓
Docker Build
 ↓
Image Push
 ↓
Infrastructure
 ↓
Deployment
 ↓
Health Validation
```

Find the **first failing stage**.

### Docker Failure

```bash
docker build .
```

Check:

```text
Dockerfile
Build context
Dependencies
package.json / requirements.txt
Base image
Credentials
```

### Registry Failure

Check:

```text
Authentication
Repository
Image tag
Registry permissions
Network connectivity
```

### AWS Failure

Check:

```text
IAM permissions
OIDC trust policy
AWS account
Region
Cluster
ECS/EKS resources
```

### Kubernetes Deployment Failure

```bash
kubectl rollout status deployment/<app>

kubectl get events --sort-by=.lastTimestamp
```

### Interview Learning

> **I don't simply rerun the pipeline. I identify the first failed stage because downstream failures are often secondary symptoms.**

---

# 9. 🗄️ Application Cannot Connect to Database

### Production Scenario

Application Pods are healthy, but API requests return database connection errors.

### Step 1 — Test DNS

From the application Pod:

```bash
nslookup <db-host>
```

### Step 2 — Test Port

```bash
nc -vz <db-host> 5432
```

For MySQL:

```bash
nc -vz <db-host> 3306
```

### Step 3 — Check Network

I verify:

```text
Pod subnet
 ↓
Route table
 ↓
Security Group
 ↓
NACL
 ↓
Database subnet
 ↓
Database Security Group
```

### Step 4 — Check Application Configuration

```text
DB_HOST
DB_PORT
DB_NAME
DB_USER
Secret
Connection pool
```

### Root Cause Examples

```text
Wrong DB endpoint
DNS failure
Security Group
Network ACL
NetworkPolicy
Expired credential
Database unavailable
Connection pool exhaustion
Maximum connections reached
```

### Important Distinction

```text
Connection timeout
        ≠
Connection refused
        ≠
Authentication failure
```

Each points to a different failure domain.

### Interview Learning

> **I reproduce the database connection from inside the same Pod/network path as the application instead of testing from my laptop.**

---

# 🔟 🌐 DNS / Network Failure

### Production Scenario

Application cannot communicate with another internal service.

### DNS Investigation

```bash
nslookup service.example.com

dig service.example.com

getent hosts service.example.com
```

### Connectivity

```bash
curl -v https://service.example.com

nc -vz service.example.com 443
```

### Kubernetes

```bash
kubectl exec -it <pod> -- nslookup <service>
```

Check CoreDNS:

```bash
kubectl get pods -n kube-system | grep coredns

kubectl logs -n kube-system \
  -l k8s-app=kube-dns
```

### AWS Network Investigation

Check:

```text
VPC
 ↓
Subnet
 ↓
Route Table
 ↓
NACL
 ↓
Security Group
 ↓
Load Balancer
 ↓
Target
```

### Kubernetes Network Investigation

Check:

```text
DNS
 ↓
Service
 ↓
Endpoint
 ↓
NetworkPolicy
 ↓
Pod
```

### Root Causes

```text
Incorrect DNS record
CoreDNS issue
Wrong Service name
Missing route
Blocked port
Security Group
NACL
NetworkPolicy
Load Balancer issue
```

### Interview Learning

> **For network incidents, I troubleshoot from the source workload's network namespace rather than assuming the network is broken globally.**

---

# 🧠 My Production Troubleshooting Method

For every incident, I follow the same framework:

```text
1. DETECT
   ↓
2. CONFIRM CUSTOMER IMPACT
   ↓
3. IDENTIFY BLAST RADIUS
   ↓
4. CHECK METRICS
   ↓
5. CHECK LOGS
   ↓
6. CHECK EVENTS
   ↓
7. CHECK RECENT CHANGES
   ↓
8. ISOLATE FAILURE DOMAIN
   ↓
9. MITIGATE
   ↓
10. ROOT CAUSE
   ↓
11. VERIFY RECOVERY
   ↓
12. PREVENT RECURRENCE
```

---

# 🎯 What Makes This a Senior-Level Answer?

Instead of saying:

> "I checked the logs and fixed the issue."

Say:

> **"I first establish customer impact and blast radius, then correlate metrics, logs, Kubernetes events and recent deployment changes. I isolate the failure domain before making changes. If there is active customer impact, I prioritize mitigation through rollback, scaling or traffic isolation. Once the system is stable, I perform root-cause analysis and implement preventive controls such as better probes, SLO alerts, capacity limits, deployment safeguards or automation."**

---

# 🔥 Production Troubleshooting Cheat Sheet

| Incident         | Primary Signal    | Key Investigation                   |
| ---------------- | ----------------- | ----------------------------------- |
| 502/503          | HTTP errors       | LB → Ingress → Service → Pod        |
| High CPU         | CPU / latency     | Process → Pod → Deployment → Change |
| OOMKilled        | Memory / restarts | Container → Node → Application      |
| Disk Full        | DiskPressure      | Disk + Inodes + Logs                |
| CrashLoopBackOff | Restarts          | Previous logs + Events              |
| Service Failure  | No endpoints      | Selector + Ports + Endpoint         |
| Bad Deployment   | Error spike       | Release → Config → Logs → Rollback  |
| CI/CD Failure    | Pipeline stage    | First failed stage                  |
| DB Failure       | DB errors         | DNS → Port → Network → Auth         |
| DNS/Network      | Timeout           | DNS → Route → Security → Target     |

---

# 🏆 The One Sentence Recruiters Remember

> **"My troubleshooting approach is evidence-driven: I establish impact, isolate the failure domain using metrics, logs and events, correlate it with recent changes, mitigate safely, identify the root cause, verify recovery, and implement preventive controls so the incident doesn't repeat."**

### Senior DevOps mindset

```text
DON'T GUESS
     ↓
COLLECT EVIDENCE
     ↓
ISOLATE
     ↓
MITIGATE
     ↓
ROOT CAUSE
     ↓
VERIFY
     ↓
PREVENT
```
