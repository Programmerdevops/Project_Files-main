# Kubernetes Architecture

This folder contains architecture diagrams illustrating the Kubernetes infrastructure design used across this repository — covering cluster topology, networking, storage, and CI/CD integration patterns.

---

## Diagrams

| File | Format | Description |
|---|---|---|
| `Untitled diagram _ Mermaid Chart-2025-08-26-175719.png` | PNG | Kubernetes cluster architecture overview |
| `Untitled diagram _ Mermaid Chart-2025-08-26-183253.svg` | SVG | Detailed infrastructure topology (scalable vector) |

The SVG diagram is scalable and best viewed in a browser for full detail. The PNG is suitable for documentation and presentations.

---

## Architecture Overview

### Cluster Topology

```
┌─────────────────────────────────────────────────────┐
│                   GKE Cluster                       │
│                                                     │
│  ┌──────────────────────────────────────────────┐   │
│  │              Control Plane                   │   │
│  │  API Server │ etcd │ Scheduler │ Controllers  │   │
│  └──────────────────────────────────────────────┘   │
│                                                     │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐    │
│  │  Node 1    │  │  Node 2    │  │  Node 3    │    │
│  │ ┌────────┐ │  │ ┌────────┐ │  │ ┌────────┐ │    │
│  │ │ Pod    │ │  │ │ Pod    │ │  │ │ Pod    │ │    │
│  │ │Spring  │ │  │ │Spring  │ │  │ │MongoDB │ │    │
│  │ │Boot    │ │  │ │Boot    │ │  │ │StatefulSet│    │
│  │ └────────┘ │  │ └────────┘ │  │ └────────┘ │    │
│  │ kubelet    │  │ kubelet    │  │ kubelet    │    │
│  │ kube-proxy │  │ kube-proxy │  │ kube-proxy │    │
│  └────────────┘  └────────────┘  └────────────┘    │
└─────────────────────────────────────────────────────┘
```

### Traffic Flow

```
User Request
     │
     ▼
NGINX Ingress Controller (LoadBalancer Service)
     │
     ├── /api/*  → Spring Boot Service (ClusterIP)
     │                  └── Spring Boot Pods (2 replicas)
     │                          └── MongoDB Service (ClusterIP)
     │                                  └── MongoDB StatefulSet (1 replica)
     │                                          └── PersistentVolume (1Gi)
     │
     └── /       → Frontend Service (ClusterIP)
                       └── Frontend Pods
```

### CI/CD Flow (GitOps Pattern)

```
Developer pushes code
        │
        ▼
Jenkins Pipeline
  1. Compile (mvn compile)
  2. Test (mvn test)
  3. Scan (Trivy filesystem)
  4. Analyze (SonarQube)
  5. Quality Gate
  6. Build JAR (mvn package)
  7. Publish to Nexus
  8. Build Docker image
  9. Scan Docker image (Trivy)
 10. Push to GCP Artifact Registry
 11. Update K8s manifest image tag
 12. Push manifest to Git
        │
        ▼
ArgoCD (GitOps controller)
  Detects manifest change in Git
        │
        ▼
GKE Cluster
  kubectl apply → Rolling update / Blue-Green / Canary
```

### Deployment Strategies Used

```
Blue-Green Deployment:
┌────────────────────┐    ┌────────────────────┐
│   Active Service   │    │  Preview Service    │
│   (100% traffic)   │    │  (0% traffic/QA)    │
│                    │    │                    │
│  Blue Pods (v1)   │    │  Green Pods (v2)   │
└────────────────────┘    └────────────────────┘
         ↑ Manual promote → traffic switches instantly

Canary Deployment (weighted):
All Traffic ─────────────────────────────► 100% Stable (v1)
                │
                ├─ Step 1: 20% → Canary (v2)  [manual approve]
                ├─ Step 2: 40% → Canary (v2)  [10s pause]
                ├─ Step 3: 60% → Canary (v2)  [20s pause]
                ├─ Step 4: 80% → Canary (v2)  [1m pause]
                └─ Step 5: 100% → v2 becomes stable
```

### Storage Architecture

```
StorageClass (dynamic provisioner)
        │
        ▼ (auto-provisioned)
PersistentVolume (actual disk — cloud or NFS)
        │
        ▼ (claimed by)
PersistentVolumeClaim (namespace-level request)
        │
        ▼ (mounted by)
Pod Volume Mount (/data/db, /app/data, etc.)
```

### Network Policy (Zero-Trust Model)

```
Default: ALL pod-to-pod traffic DENIED
        │
        ├── NetworkPolicy A: Allow frontend → backend (port 8080)
        ├── NetworkPolicy B: Allow backend → mongodb (port 27017)
        ├── NetworkPolicy C: Allow monitoring → all pods (port 9090)
        └── NetworkPolicy D: Allow ingress → frontend (port 80)

Any communication not explicitly allowed is DROPPED.
```

---

## Key Design Decisions

| Decision | Rationale |
|---|---|
| StatefulSet for MongoDB | Stable hostname (`mongo-0`) needed for replica set formation; ordered scaling |
| Anti-affinity for Spring Boot | Spread replicas across nodes — single node failure doesn't take down the service |
| ResourceRequests + Limits on all pods | Guarantees scheduling quality; prevents noisy-neighbor CPU/memory starvation |
| Readiness + Liveness probes | Traffic only sent to healthy pods; unhealthy containers restarted automatically |
| ClusterIP for internal services | Services not exposed externally; only Ingress has external access |
| Namespace isolation | Each application in its own namespace — separate RBAC, quotas, and network policies |
| ConfigMap + Secret separation | Non-sensitive config in ConfigMap; passwords/tokens in Secret (can integrate with Vault) |

---

## How to Read the Diagrams

The Mermaid-generated diagrams follow this convention:
- **Rectangles**: Kubernetes resources (Deployments, Services, etc.)
- **Arrows**: Traffic flow or dependency relationships
- **Groups/Subgraphs**: Namespaces or cluster boundaries
- **Labels on arrows**: Port numbers or protocol (HTTP, TCP, gRPC)

Open the SVG in any modern browser (`File → Open`) for full interactive zoom capability.

To regenerate or edit diagrams, paste the Mermaid source into [mermaid.live](https://mermaid.live).
