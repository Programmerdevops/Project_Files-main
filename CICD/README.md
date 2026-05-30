# CI/CD Pipelines

This folder contains Jenkins declarative pipelines and ArgoCD rollout manifests for automated building, testing, scanning, and deploying containerized applications to Google Kubernetes Engine (GKE).

---

## Files Overview

| File | Purpose |
|---|---|
| `springbootjenkinspipline` | Full 10-stage pipeline for Spring Boot app → GCP Artifact Registry → GKE |
| `jenkinsgkemultibranch` | Multi-branch pipeline — auto-builds any branch pushed to Git |
| `multibranchpipline` | Generic multi-branch pipeline template |
| `bluegreendeployment.yaml` | ArgoCD Rollout for Blue-Green strategy |
| `Canarydeployment.yaml` | ArgoCD Rollout for Canary strategy (3 variants) |

---

## Jenkins Pipelines

### Spring Boot Pipeline (`springbootjenkinspipline`)

A complete, production-grade CI/CD pipeline with the following stages:

```
Git Checkout
    └── Init Variables (branch name, build tag, image name)
        └── Compile (mvn compile)
            └── Test (mvn test)
                └── File System Scan (Trivy - finds CVEs in source/deps)
                    └── SonarQube Analysis (code quality, coverage, bugs)
                        └── Quality Gate (fail pipeline if gate not passed)
                            └── Build (mvn package → JAR)
                                └── Publish to Nexus (artifact repository)
                                    └── Build & Tag Docker Image
                                        └── Docker Image Scan (Trivy - scan final image)
                                            └── Push to GCP Artifact Registry
                                                └── Update K8s Manifest in Git (GitOps)
                                                    └── Deploy to GKE (kubectl apply)
                                                        └── Verify Deployment (kubectl get pods/svc)
```

**Key features:**
- Image tag = `{branch-name}-{build-number}` (e.g., `master-42`) — unique and traceable
- Trivy scans both the filesystem AND the final Docker image
- SonarQube quality gate is checked before any packaging
- Pipeline auto-updates the `deployment-service.yaml` image tag and pushes back to Git (GitOps pattern)
- Deploys to the `webapps` namespace on GKE

**Required Jenkins credentials:**
```
git-cred         → GitHub username/password
sonar-token      → SonarQube authentication token
k8-cred          → Kubernetes cluster kubeconfig
```

**Required Jenkins tools:**
```
jdk17            → JDK 17 installation
maven3           → Maven 3 installation
sonar-scanner    → SonarQube scanner
```

**Usage:**
```groovy
// Configure Jenkins job:
// 1. Create Pipeline job
// 2. Set SCM to your Git repo
// 3. Set script path to: springbootjenkinspipline
// 4. Add credentials listed above
// 5. Build!
```

---

### GKE Multi-Branch Pipeline (`jenkinsgkemultibranch`)

Identical security and quality stages as the Spring Boot pipeline but designed for multi-branch workflows:

- Uses `checkout scm` instead of hardcoded branch — Jenkins detects the branch automatically
- Image tag format: `{branch}-{build-number}` (e.g., `feature-login-7`)
- Pushes to GCP Artifact Registry under repo `springbootdockerrepo`
- Deploys to GKE cluster `gke_devops-practices-2025_us-central1_cluster-1`
- Each branch gets its own Docker image version

**Create a Jenkins Multi-branch Pipeline job and point it to your Git repo. Jenkins will automatically discover and build all branches that have the Jenkinsfile.**

---

## ArgoCD Deployment Strategies

### Blue-Green Deployment (`bluegreendeployment.yaml`)

```
Traffic → [Active Service] → Blue Pods (current version)
                    
New version pushed →
Traffic → [Preview Service] → Green Pods (new version) ← test here

Manual promote → Traffic switches from Active → Green instantly
```

**Architecture:**
- **Active Service** (`rollout-bluegreen-active`): receives 100% live traffic
- **Preview Service** (`rollout-bluegreen-preview`): receives 0% traffic — used for QA/testing
- `autoPromotionEnabled: false` — requires manual approval before traffic switches
- Zero-downtime: old pods stay live until promotion is confirmed

**Deploy and use:**
```bash
kubectl apply -f bluegreendeployment.yaml

# Watch rollout status
kubectl argo rollouts get rollout blue-green-deployment --watch

# After verifying the preview service manually:
kubectl argo rollouts promote blue-green-deployment

# Abort if something is wrong:
kubectl argo rollouts abort blue-green-deployment
```

---

### Canary Deployment (`Canarydeployment.yaml`)

Three canary variants are defined in this single file:

#### 1. Basic Rolling Update with Canary
```yaml
maxSurge: 2       # spin up 2 extra pods during update
maxUnavailable: 2 # allow 2 pods to be down during update
```
Suitable for fast rolling updates without traffic control.

#### 2. Weighted Canary with Pause Steps (`rollouts-setweight`)
Gradually shifts traffic in controlled steps with automated pauses:

```
20% → wait for manual approval
40% → auto-advance after 10s  
60% → auto-advance after 20s
80% → auto-advance after 1m
100% → full rollout complete
```

```bash
kubectl apply -f Canarydeployment.yaml

# Watch progress
kubectl argo rollouts get rollout rollouts-setweight --watch

# Manually promote at the first pause step
kubectl argo rollouts promote rollouts-setweight
```

#### 3. NGINX Traffic Management Canary (`rollouts-traffic-management`)
Uses NGINX Ingress Controller for precise traffic splitting at the load balancer level:

- **Canary Service**: receives new version traffic
- **Stable Service**: receives existing version traffic
- `SetCanaryScale`: controls the number of canary pods (40% of replicas)
- `SetWeight`: controls the percentage of traffic routed to canary (40%)
- Pauses for manual approval before full promotion

```bash
# Requires NGINX Ingress Controller installed
helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx

kubectl apply -f Canarydeployment.yaml

# Promote after verification
kubectl argo rollouts promote rollouts-traffic-management
```

---

## Tools & Integrations

| Tool | Role | Configuration |
|---|---|---|
| **Jenkins** | Orchestrates all pipeline stages | Declarative pipeline DSL |
| **Maven** | Build, test, package Java apps | `pom.xml` in app repo |
| **SonarQube** | Static code analysis, code coverage | `sonar` server configured in Jenkins |
| **Trivy** | CVE scanning — source + container | Runs as shell stage, outputs HTML report |
| **Nexus** | Artifact repository for built JARs | `global-settings` configured in Maven |
| **Docker** | Builds and tags container images | Docker daemon on Jenkins agent |
| **GCP Artifact Registry** | Container image registry | `us-central1-docker.pkg.dev` |
| **GKE** | Kubernetes runtime | `k8-cred` kubeconfig in Jenkins |
| **ArgoCD** | GitOps-based deployment controller | Installed in Kubernetes cluster |
| **NGINX Ingress** | Traffic routing for canary | `ingress-nginx` Helm chart |

---

## Environment Variables Reference

| Variable | Value | Description |
|---|---|---|
| `GCP_PROJECT` | `devops-practices-2025` | GCP project ID |
| `GCP_LOCATION` | `us-central1` | GCP region |
| `GCP_REPO` | `springbootdockerrepo` | Artifact Registry repo name |
| `DOCKER_IMAGE` | `{location}-docker.pkg.dev/{project}/{repo}/{app}:{tag}` | Full image path |
| `SCANNER_HOME` | Set by Jenkins tool config | SonarQube scanner home |
 
---

## Security Scanning Reports

Both Trivy scans produce HTML reports saved as Jenkins build artifacts:
- `trivy-fs-report.html` — filesystem/dependency vulnerability scan
- `trivy-image-report.html` — final Docker image vulnerability scan

These reports are accessible from the Jenkins build page after each run.
