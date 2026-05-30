# Kubernetes — Complete Concepts Guide
### Architecture, Internals, Communication, Everything End-to-End

> **Instructor's Note:** This guide teaches Kubernetes from first principles. Start with *why* it exists, understand *how every component communicates*, then learn each concept with its real-world purpose. After this you will understand Kubernetes — not just apply YAML.

---

## Table of Contents

1. [Why Kubernetes Exists](#1-why-kubernetes-exists)
2. [Kubernetes Architecture — Full Internals](#2-kubernetes-architecture--full-internals)
3. [Control Plane Components](#3-control-plane-components)
4. [Node Components](#4-node-components)
5. [How Communication Works — End-to-End Flow](#5-how-communication-works--end-to-end-flow)
6. [Core Objects — Workloads](#6-core-objects--workloads)
7. [Services — Networking](#7-services--networking)
8. [Kubernetes Networking — How Pods Talk](#8-kubernetes-networking--how-pods-talk)
9. [DNS in Kubernetes](#9-dns-in-kubernetes)
10. [Ingress](#10-ingress)
11. [ConfigMaps & Secrets](#11-configmaps--secrets)
12. [Storage — PV, PVC, StorageClass](#12-storage--pv-pvc-storageclass)
13. [Scheduling & Node Selection](#13-scheduling--node-selection)
14. [Resource Requests & Limits](#14-resource-requests--limits)
15. [Health Probes — Liveness, Readiness, Startup](#15-health-probes--liveness-readiness-startup)
16. [Autoscaling — HPA, VPA, KEDA](#16-autoscaling--hpa-vpa-keda)
17. [RBAC — Security & Access Control](#17-rbac--security--access-control)
18. [Namespaces](#18-namespaces)
19. [NetworkPolicy](#19-networkpolicy)
20. [StatefulSets, DaemonSets, Jobs, CronJobs](#20-statefulsets-daemonsets-jobs-cronjobs)
21. [Helm](#21-helm)
22. [Pod Lifecycle & Container Hooks](#22-pod-lifecycle--container-hooks)
23. [Cluster Upgrades & Maintenance](#23-cluster-upgrades--maintenance)
24. [Quick Reference](#24-quick-reference)

---

## 1. Why Kubernetes Exists

### The Problem Before Kubernetes

Running containers with Docker is great for one machine. But in production you need:

```
❓ If a container crashes, who restarts it?
❓ If a server dies, who moves containers to another?
❓ How do 10 copies of the same container share traffic?
❓ How do you roll out a new version with zero downtime?
❓ How do you scale from 3 to 30 containers on high traffic?
❓ How does Container A find Container B when IPs change constantly?
```

Kubernetes answers all of these — it is a **container orchestration system**.

### What Kubernetes Provides

| Capability | What It Means |
|---|---|
| **Self-healing** | Restart crashed containers, replace failed nodes |
| **Auto-scaling** | Scale up/down based on CPU/memory/custom metrics |
| **Rolling updates** | Deploy new versions with zero downtime, roll back on failure |
| **Service discovery** | Containers find each other by name, not IP |
| **Load balancing** | Distribute traffic across multiple container instances |
| **Secret management** | Securely inject credentials without hardcoding |
| **Storage orchestration** | Automatically mount storage from cloud providers |
| **Bin packing** | Efficiently place containers on nodes based on resources |

---

## 2. Kubernetes Architecture — Full Internals

```mermaid
graph TD
    subgraph "CONTROL PLANE (Master)"
        API["kube-apiserver\n(REST API — single source of truth)"]
        ETCD["etcd\n(Distributed KV store\nall cluster state lives here)"]
        SCHED["kube-scheduler\n(decides which node a pod runs on)"]
        CM["kube-controller-manager\n(runs all controllers in one process)"]
        CCM["cloud-controller-manager\n(integrates with cloud: LB, volumes)"]

        API --> ETCD
        CM --> API
        SCHED --> API
        CCM --> API
    end

    subgraph "WORKER NODE 1"
        KL1["kubelet\n(agent — ensures pods run as declared)"]
        KP1["kube-proxy\n(iptables/ipvs rules for Services)"]
        CR1["Container Runtime\n(containerd / CRI-O)"]
        P1["Pod A\n(nginx)"]
        P2["Pod B\n(redis)"]

        KL1 --> CR1
        CR1 --> P1
        CR1 --> P2
    end

    subgraph "WORKER NODE 2"
        KL2["kubelet"]
        KP2["kube-proxy"]
        CR2["Container Runtime"]
        P3["Pod C\n(app)"]
    end

    API <--> KL1
    API <--> KL2
    API <--> KP1
    API <--> KP2

    User["kubectl / Client"] --> API

    style API fill:#1a73e8,color:#fff
    style ETCD fill:#b8460b,color:#fff
    style SCHED fill:#0d7a0d,color:#fff
    style CM fill:#555,color:#fff
```

### The Golden Rule

> **Every component only talks to the API server. No component talks directly to another component.**
>
> - kubelet doesn't talk to the scheduler
> - scheduler doesn't talk to etcd
> - ALL state goes through the API server, which persists it in etcd

---

## 3. Control Plane Components

### 3.1 kube-apiserver

The **front door** of Kubernetes. All operations (from kubectl, internal components, or external clients) go through it.

```
What it does:
  → Validates and processes all REST API requests
  → Reads and writes cluster state to etcd
  → Authenticates and authorizes every request
  → Runs admission controllers (validating/mutating webhooks)
  → The ONLY component that reads/writes etcd

API request lifecycle:
  kubectl apply -f pod.yaml
    → TLS authentication (client cert / Bearer token)
    → Authorization (RBAC check)
    → Admission controllers (mutate/validate)
    → Persist to etcd
    → Notify watching components (scheduler, controllers)
```

### 3.2 etcd

A **distributed, consistent key-value store** that holds ALL cluster state.

```
What is stored:
  → All Kubernetes objects (pods, deployments, services, configmaps, secrets...)
  → Node registration info
  → Leader election tokens
  → Service endpoints

Key properties:
  → Uses Raft consensus algorithm (majority quorum for writes)
  → Strong consistency (no stale reads)
  → For HA: run 3 or 5 etcd members (always odd number for quorum)
  → ONLY the API server reads/writes etcd

Data format: /registry/{resource-type}/{namespace}/{name}
  Example: /registry/pods/default/nginx-abc123
```

```mermaid
graph LR
    A["API Server"] --> E1["etcd member 1\n(Leader)"]
    E1 <--> E2["etcd member 2"]
    E1 <--> E3["etcd member 3"]
    style E1 fill:#b8460b,color:#fff
```

### 3.3 kube-scheduler

Watches for newly created Pods with no assigned node, and selects a node for them to run on.

```
Scheduling process (two phases):

1. FILTERING (Predicates):
   → NodeSelector / nodeAffinity — does node match labels?
   → ResourceFit — does node have enough CPU/memory?
   → Taints/Tolerations — does pod tolerate node's taints?
   → PodAffinity/AntiAffinity — spread or co-locate pods?
   Result: A list of "feasible" nodes

2. SCORING (Priorities):
   → LeastRequestedPriority: prefer nodes with most free resources
   → BalancedResourceAllocation: prefer nodes with balanced CPU/memory
   → InterPodAffinityPriority: score based on soft affinity rules
   Result: Highest-scored node wins → pod.spec.nodeName is set
```

### 3.4 kube-controller-manager

Runs all **controllers** as goroutines in a single process. A controller watches for the actual state to diverge from desired state and acts to reconcile them.

```
Key controllers:

Node Controller:
  → Watches node health (via kubelet heartbeats)
  → If node stops reporting for 40s → marks NotReady
  → If NotReady for 5 min → evicts pods, reschedules elsewhere

Deployment Controller:
  → Watches Deployment objects
  → Creates/updates ReplicaSets to match desired replicas
  → Manages rollout strategy

ReplicaSet Controller:
  → Watches ReplicaSets
  → Ensures actual pod count matches desired replicas
  → Creates or deletes Pods as needed

Endpoint Slice Controller:
  → Watches Services and Pods
  → Maintains EndpointSlice objects (pod IPs + ports for each service)

Job Controller:
  → Watches Jobs
  → Creates pods until the required completions are met

The reconciliation loop (every controller follows this):
  1. Watch API server for object changes (List + Watch)
  2. Compare current state vs desired state
  3. Take action to close the gap
  4. Repeat forever
```

### 3.5 cloud-controller-manager

Bridges Kubernetes with cloud provider APIs (AWS, GCP, Azure).

```
What it manages:
  Node controller:        Adds cloud metadata to nodes (instance type, zone)
  Route controller:       Sets up network routes in cloud VPC
  Service controller:     Creates cloud load balancers for Service type=LoadBalancer
  Volume controller:      Creates/attaches cloud block volumes (EBS, GCP PD)
```

---

## 4. Node Components

### 4.1 kubelet

The agent that runs on every node. The control plane's representative on each node.

```
What kubelet does:
  → Registers node with API server
  → Watches API server for pods assigned to its node
  → Instructs container runtime to create/start/stop containers
  → Reports pod and node status back to API server
  → Runs liveness/readiness/startup probes
  → Manages pod volumes (mounts)
  → Collects container metrics (CPU, memory)
  → Sends "heartbeat" to API server every 10 seconds (node lease)

kubelet does NOT manage containers it didn't create via Kubernetes
  (exception: static pods defined in /etc/kubernetes/manifests/)
```

```mermaid
sequenceDiagram
    participant API as kube-apiserver
    participant KL as kubelet
    participant CR as containerd
    participant P as Pod

    API->>KL: Pod assigned to this node (Watch event)
    KL->>CR: Create container(s) per PodSpec
    CR->>P: Start container
    P-->>KL: Running
    KL->>API: Report pod status: Running
    loop Heartbeat every 10s
        KL->>API: Node lease renewal
    end
    loop Probe every N seconds
        KL->>P: liveness/readiness probe
        P-->>KL: HTTP 200 / TCP OK / exec exit 0
        KL->>API: Update pod condition
    end
```

### 4.2 kube-proxy

Runs on every node. Maintains network rules (iptables/ipvs) that implement Kubernetes Services.

```
What it does:
  → Watches Services and EndpointSlices from API server
  → Programs iptables/ipvs rules to forward Service IP traffic to Pod IPs
  → Does NOT proxy actual traffic (it's the RULES that route traffic)

Mode: iptables (default) vs ipvs
  iptables:
    → NAT rules per Service/Endpoint
    → O(n) rule matching — slows with many services (10K+)
    → Random selection across pods

  ipvs:
    → Uses Linux IPVS (IP Virtual Server — kernel load balancer)
    → O(1) lookup via hash tables
    → More LB algorithms (round-robin, least-conn, weighted)
    → Recommended for large clusters (>1000 services)
```

### 4.3 Container Runtime

The software that actually runs containers. Kubernetes uses the **CRI (Container Runtime Interface)** to talk to any compliant runtime.

```
Common runtimes:
  containerd: Default in most distributions (K8s, EKS, GKE, AKS)
  CRI-O:      Designed specifically for Kubernetes, used by OpenShift
  Docker:     Removed in K8s 1.24 (used containerd underneath anyway)

CRI flow:
  kubelet → CRI gRPC API → containerd → runc → container
```

---

## 5. How Communication Works — End-to-End Flow

### Flow 1: `kubectl apply -f deployment.yaml`

```mermaid
sequenceDiagram
    participant KCT as kubectl
    participant API as kube-apiserver
    participant ETCD as etcd
    participant DC as Deployment Controller
    participant RSC as ReplicaSet Controller
    participant SCHED as kube-scheduler
    participant KL as kubelet
    participant CR as containerd

    KCT->>API: POST /apis/apps/v1/deployments (YAML payload)
    API->>API: Authenticate, Authorize, Admission Webhooks
    API->>ETCD: Write Deployment object
    ETCD-->>API: OK
    API-->>KCT: 201 Created

    Note over DC: Watching Deployments via Watch
    API->>DC: Deployment created event
    DC->>API: Create ReplicaSet (desired replicas: 3)
    API->>ETCD: Write ReplicaSet
    API->>RSC: ReplicaSet created event

    Note over RSC: Watching ReplicaSets
    RSC->>API: Create 3 Pod objects (status: Pending)
    API->>ETCD: Write 3 Pod objects

    Note over SCHED: Watching Pods with nodeName=""
    SCHED->>API: Pod A → bind to Node 1
    SCHED->>API: Pod B → bind to Node 2
    SCHED->>API: Pod C → bind to Node 1
    API->>ETCD: Update Pod objects (nodeName set)

    Note over KL: Watching Pods assigned to its node
    API->>KL: Pod A assigned to Node 1 (Watch event)
    KL->>CR: Create and start containers
    CR-->>KL: Containers running
    KL->>API: Update Pod status: Running
    API->>ETCD: Persist Running status
```

### Flow 2: A Request from Browser to a Pod

```mermaid
graph LR
    Browser["Browser\n(external)"]
    LB["Cloud Load Balancer\n(AWS ALB / GCP LB)"]
    Node1["Node 1\n(kube-proxy: iptables)"]
    Node2["Node 2\n(kube-proxy: iptables)"]
    Pod1["Pod: app-abc\n(10.244.1.5)"]
    Pod2["Pod: app-def\n(10.244.2.3)"]
    Svc["Service\n(ClusterIP: 10.96.0.50\nport: 80)"]

    Browser --> LB
    LB --> Node1
    LB --> Node2
    Node1 -->|"iptables NAT\nClusterIP → Pod IP"| Pod1
    Node2 -->|"iptables NAT\nClusterIP → Pod IP"| Pod2
    Svc -.->|"defines rules\n(label selector)"| Pod1
    Svc -.->|"defines rules"| Pod2

    style Svc fill:#1a73e8,color:#fff
```

### Flow 3: Pod A talks to Pod B via Service

```
Pod A (10.244.1.5) wants to reach Service "db" (ClusterIP: 10.96.0.50)

1. Pod A makes a DNS lookup: "db.default.svc.cluster.local"
2. CoreDNS (running as pods) resolves: → 10.96.0.50
3. Pod A sends packet to 10.96.0.50:5432
4. Packet hits Node's iptables rules (programmed by kube-proxy)
5. iptables DNAT rule: 10.96.0.50:5432 → 10.244.2.8:5432 (one of the db pods)
6. Packet routed to the correct node (via CNI overlay)
7. Pod B (db) receives connection as if it came from Pod A directly
```

---

## 6. Core Objects — Workloads

### 6.1 Pod

The smallest deployable unit. A Pod wraps one or more containers that share:
- Network namespace (same IP, same ports)
- Storage (volumes)
- Lifecycle (start/stop together)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
    env: production
spec:
  containers:
    - name: nginx
      image: nginx:1.25-alpine
      ports:
        - containerPort: 80
      resources:
        requests:
          memory: "64Mi"
          cpu: "250m"
        limits:
          memory: "128Mi"
          cpu: "500m"
      livenessProbe:
        httpGet:
          path: /healthz
          port: 80
        initialDelaySeconds: 10
        periodSeconds: 30
      readinessProbe:
        httpGet:
          path: /ready
          port: 80
        initialDelaySeconds: 5
        periodSeconds: 10
      env:
        - name: ENV
          value: "production"
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: password
      volumeMounts:
        - name: config-volume
          mountPath: /etc/config
  volumes:
    - name: config-volume
      configMap:
        name: app-config
  initContainers:
    - name: init-db-check
      image: busybox
      command: ["sh", "-c", "until nc -z db 5432; do sleep 2; done"]
```

**Why not run bare Pods in production?**
Bare Pods are not rescheduled if a node dies. Use Deployments instead.

### 6.2 ReplicaSet

Ensures a specified number of pod replicas are running at all times.

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: nginx-rs
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx        # Manages pods with this label
  template:
    metadata:
      labels:
        app: nginx      # Must match selector
    spec:
      containers:
        - name: nginx
          image: nginx:1.25
```

You rarely create ReplicaSets directly — Deployments create and manage them.

### 6.3 Deployment

The standard way to run stateless applications. Manages ReplicaSets and provides:
- Declarative updates
- Rolling updates with zero downtime
- Rollback to previous versions
- Pause and resume rollouts

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  strategy:
    type: RollingUpdate          # or Recreate
    rollingUpdate:
      maxSurge: 1                # Create 1 extra pod above desired during update
      maxUnavailable: 0          # Never have fewer than desired (zero downtime)
  template:
    metadata:
      labels:
        app: my-app
        version: v2
    spec:
      containers:
        - name: app
          image: myapp:v2
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
```

```bash
# Deployment operations
kubectl apply -f deployment.yaml          # Create or update
kubectl rollout status deployment/my-app  # Watch rollout progress
kubectl rollout history deployment/my-app # See revision history
kubectl rollout undo deployment/my-app    # Roll back to previous revision
kubectl rollout undo deployment/my-app --to-revision=2  # Specific revision
kubectl scale deployment/my-app --replicas=5            # Manual scale
kubectl set image deployment/my-app app=myapp:v3        # Update image
```

#### Deployment Strategy: RollingUpdate vs Recreate

```mermaid
gantt
    title RollingUpdate (maxSurge=1, maxUnavailable=0)
    dateFormat X
    axisFormat %s

    section v1 Pods
    Pod-v1-1 :0, 4
    Pod-v1-2 :1, 5
    Pod-v1-3 :2, 6

    section v2 Pods
    Pod-v2-1 :2, 9
    Pod-v2-2 :3, 9
    Pod-v2-3 :4, 9
```

```
RollingUpdate:
  → Starts new pods while old ones still serve traffic
  → Zero downtime IF readiness probes are correct
  → Both v1 and v2 serve traffic briefly during rollout
  → Use for: stateless apps, web services

Recreate:
  → Kills ALL old pods, THEN creates new ones
  → Brief downtime (gap between kill and new pods ready)
  → Use for: stateful apps that can't run two versions simultaneously,
             DB schema migrations that are incompatible with old version
```

### 6.4 StatefulSet

For **stateful** applications that require stable identity and persistent storage.

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: "postgres"        # Headless service — provides DNS per pod
  replicas: 3
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:15
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:           # Creates a PVC per pod (individual storage)
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: fast-ssd
        resources:
          requests:
            storage: 10Gi
```

| Feature | Deployment | StatefulSet |
|---|---|---|
| Pod names | Random (app-abc123) | Stable (postgres-0, postgres-1) |
| Pod start order | Parallel | Sequential (0, then 1, then 2) |
| Pod stop order | Parallel | Reverse sequential (2, 1, 0) |
| Storage | Shared or none | Individual PVC per pod |
| DNS | Service → any pod | pod-0.service.namespace.svc → specific pod |
| Use case | Web servers, APIs | Databases, Kafka, Zookeeper |

### 6.5 DaemonSet

Ensures **one pod per node** (or one per selected node). Used for node-level infrastructure.

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluentd
spec:
  selector:
    matchLabels:
      app: fluentd
  template:
    metadata:
      labels:
        app: fluentd
    spec:
      tolerations:
        - key: node-role.kubernetes.io/control-plane
          effect: NoSchedule           # Run on control plane nodes too
      containers:
        - name: fluentd
          image: fluentd:v1.16
          volumeMounts:
            - name: varlog
              mountPath: /var/log
      volumes:
        - name: varlog
          hostPath:
            path: /var/log
```

**Common uses:** Log collectors (Fluentd, Filebeat), monitoring agents (node-exporter), network plugins (Calico, Cilium), security agents.

### 6.6 Job & CronJob

```yaml
# Job — run to completion
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migration
spec:
  completions: 1           # Number of successful completions needed
  parallelism: 1           # Run N pods simultaneously
  backoffLimit: 3          # Retry up to 3 times on failure
  template:
    spec:
      restartPolicy: Never  # Never or OnFailure (required for Jobs)
      containers:
        - name: migrator
          image: myapp:latest
          command: ["python", "manage.py", "migrate"]
```

```yaml
# CronJob — run on schedule
apiVersion: batch/v1
kind: CronJob
metadata:
  name: nightly-report
spec:
  schedule: "0 2 * * *"        # Every day at 2am (standard cron syntax)
  concurrencyPolicy: Forbid     # Skip if previous job still running
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: report
              image: reporter:latest
```

---

## 7. Services — Networking

A Service provides a **stable IP address and DNS name** for a set of pods. Pod IPs change constantly — Service IP never changes.

```mermaid
graph LR
    subgraph "Without Service (IPs change)"
        C1["Client"] -->|"10.244.1.5?"| P1["Pod (dies)"]
        C1 -->|"need to find new IP"| P2["New Pod (10.244.3.8)"]
    end

    subgraph "With Service (stable)"
        C2["Client"] -->|"db:5432 always works"| SVC["Service\n(ClusterIP: 10.96.0.50)\n(stable forever)"]
        SVC -->|"load balance"| P3["Pod 1"]
        SVC -->|"load balance"| P4["Pod 2"]
        SVC -->|"load balance"| P5["Pod 3"]
    end
    style SVC fill:#1a73e8,color:#fff
```

### Service Types

#### ClusterIP (Default)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app
spec:
  type: ClusterIP             # Only accessible within cluster
  selector:
    app: my-app               # Routes to pods with this label
  ports:
    - port: 80                # Service port (what clients connect to)
      targetPort: 8080        # Container port (what pods listen on)
      protocol: TCP
```

```
ClusterIP:
  → Assigned a virtual IP from the service CIDR range (e.g., 10.96.0.0/12)
  → Accessible ONLY from inside the cluster
  → kube-proxy programs iptables rules: ClusterIP:port → PodIP:targetPort
  → Use for: internal service-to-service communication
```

#### NodePort

```yaml
spec:
  type: NodePort
  ports:
    - port: 80          # ClusterIP port
      targetPort: 8080  # Pod port
      nodePort: 30080   # Port on EVERY node (range 30000-32767)
```

```
NodePort:
  → Opens port 30080 on EVERY node's external IP
  → Traffic flow: external → NodeIP:30080 → ClusterIP:80 → PodIP:8080
  → Use for: development, when you don't have a cloud LB
  → Not suitable for production (exposes random high ports)
```

#### LoadBalancer

```yaml
spec:
  type: LoadBalancer
  ports:
    - port: 80
      targetPort: 8080
```

```
LoadBalancer:
  → Provisions a cloud load balancer (AWS NLB/ELB, GCP LB, Azure LB)
  → Gets an external IP (assigned by cloud)
  → Traffic: Internet → Cloud LB → NodePort → ClusterIP → Pod
  → Each LoadBalancer service = one cloud LB = costs money
  → Use Ingress + one LoadBalancer for many services (more cost-efficient)
```

#### ExternalName

```yaml
spec:
  type: ExternalName
  externalName: my-rds-instance.abc.us-east-1.rds.amazonaws.com
```

```
ExternalName:
  → DNS CNAME alias to external service
  → No proxying — just DNS
  → Use for: external databases, legacy services outside cluster
```

#### Headless Service (for StatefulSets)

```yaml
spec:
  clusterIP: None      # No ClusterIP assigned — headless
  selector:
    app: postgres
```

```
Headless:
  → No ClusterIP, no load balancing
  → DNS returns A records for ALL pod IPs directly
  → DNS: postgres-0.postgres.default.svc.cluster.local → 10.244.1.5
  → Use for: StatefulSets (each pod needs individual addressing)
             client-side load balancing, service discovery by app
```

---

## 8. Kubernetes Networking — How Pods Talk

### The Kubernetes Networking Model

Three fundamental rules:

```
1. Every Pod gets its own IP address
2. Pods can communicate with ALL other pods on any node WITHOUT NAT
3. Agents on a node can communicate with all pods on that node
```

### CNI (Container Network Interface)

Kubernetes doesn't implement networking itself — it delegates to CNI plugins.

```mermaid
graph TD
    kubelet["kubelet"] --> CNI["CNI Plugin\n(Calico / Cilium / Flannel / Weave)"]
    CNI --> VXLAN["Overlay Network\n(VXLAN / BGP / eBPF)"]
    VXLAN --> Pod1["Pod on Node 1\n10.244.1.5"]
    VXLAN --> Pod2["Pod on Node 2\n10.244.2.8"]
    Pod1 <-->|"direct communication\n(no NAT)"| Pod2
    style CNI fill:#1a73e8,color:#fff
```

```
Popular CNI plugins:
  Flannel:  Simple overlay (VXLAN), easy setup, limited features
  Calico:   BGP routing + iptables, supports NetworkPolicy, widely used
  Cilium:   eBPF-based, highest performance, L7 NetworkPolicy, observability
  Weave:    Mesh overlay, automatic encryption

CIDR allocation:
  Cluster pod CIDR: 10.244.0.0/16 (entire cluster)
  Node 1:          10.244.1.0/24 (pods on this node)
  Node 2:          10.244.2.0/24 (pods on this node)
```

### Pod-to-Pod Communication Within a Node

```
Pod A (veth0: 10.244.1.5) → Linux bridge (cbr0) → Pod B (veth0: 10.244.1.6)

Each pod has a veth pair:
  - One end inside the pod (eth0)
  - Other end connected to the node's bridge (cbr0)
  
Same node: ARP + bridge forwarding (fast, no tunnel)
```

### Pod-to-Pod Communication Across Nodes

```
With VXLAN overlay (Flannel):
  Pod A (10.244.1.5) on Node 1 → sends packet to Pod B (10.244.2.8) on Node 2
  → Kernel sees: dest 10.244.2.8 → route to flannel0 interface
  → VXLAN encapsulation: original packet wrapped in UDP packet
  → Sent to Node 2's physical IP (192.168.1.2)
  → Node 2: decapsulates VXLAN → routes to Pod B via bridge

With BGP (Calico):
  → No encapsulation — uses BGP routing to advertise pod CIDRs
  → Node 1's pod CIDR (10.244.1.0/24) advertised to all nodes
  → Packet routes directly without tunnel overhead (lower latency)
  → Requires L3 network between nodes
```

### Service to Pod (iptables/ipvs)

```
kube-proxy watches Services + EndpointSlices
Programs iptables DNAT rules on every node:

Rule for Service "my-app" (10.96.0.50:80):
  PREROUTING: dest 10.96.0.50:80 → randomly choose one of:
    DNAT to 10.244.1.5:8080  (Pod 1)
    DNAT to 10.244.2.8:8080  (Pod 2)
    DNAT to 10.244.1.9:8080  (Pod 3)

Connection tracking: reply packets are reverse-NATted back to original source
```

---

## 9. DNS in Kubernetes

**CoreDNS** runs as a Deployment in `kube-system` namespace and serves DNS for the cluster.

### DNS Record Format

```
Pods:
  <pod-ip-dashes>.<namespace>.pod.cluster.local
  10-244-1-5.default.pod.cluster.local → 10.244.1.5

Services:
  <service-name>.<namespace>.svc.cluster.local
  my-app.default.svc.cluster.local → 10.96.0.50  (ClusterIP)

StatefulSet Pods (via headless service):
  <pod-name>.<service-name>.<namespace>.svc.cluster.local
  postgres-0.postgres.default.svc.cluster.local → 10.244.1.5
```

### DNS Resolution Search Domains

Each pod has `/etc/resolv.conf` automatically configured:

```
nameserver 10.96.0.10          # CoreDNS ClusterIP
search default.svc.cluster.local svc.cluster.local cluster.local
options ndots:5
```

This allows short-name resolution:
```
"db"           → tries db.default.svc.cluster.local → resolves
"db.prod"      → tries db.prod.svc.cluster.local → resolves
"google.com"   → not in cluster DNS → CoreDNS forwards to upstream
```

---

## 10. Ingress

An Ingress exposes HTTP/HTTPS routes from outside the cluster to services within the cluster using a single LoadBalancer and L7 routing rules.

```mermaid
graph LR
    Internet["Internet"]
    LB["Cloud LB\n(1 external IP)"]
    IC["Ingress Controller\n(nginx / traefik / AWS ALB)"]

    subgraph "Rules"
        R1["api.example.com → api-service:80"]
        R2["app.example.com → app-service:80"]
        R3["app.example.com/admin → admin-service:80"]
    end

    API["api-service"]
    APP["app-service"]
    ADM["admin-service"]

    Internet --> LB
    LB --> IC
    IC --> R1 --> API
    IC --> R2 --> APP
    IC --> R3 --> ADM

    style IC fill:#1a73e8,color:#fff
```

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  ingressClassName: nginx                  # Which Ingress Controller to use
  tls:
    - hosts:
        - api.example.com
      secretName: api-tls-cert            # TLS cert stored in Secret
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /v1
            pathType: Prefix
            backend:
              service:
                name: api-service
                port:
                  number: 80
          - path: /v2
            pathType: Prefix
            backend:
              service:
                name: api-v2-service
                port:
                  number: 80
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80
```

**Ingress Controller** is the actual implementation that reads Ingress rules and configures the proxy (nginx, traefik, etc.). You must deploy one — Kubernetes doesn't include it.

Popular choices: `ingress-nginx`, `Traefik`, `AWS Load Balancer Controller`, `Kong`.

---

## 11. ConfigMaps & Secrets

### ConfigMap

Store non-sensitive configuration data as key-value pairs.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: "production"
  LOG_LEVEL: "info"
  config.yaml: |             # Multi-line value (a whole file)
    server:
      port: 8080
    database:
      pool_size: 10
```

**Using ConfigMap in pods:**

```yaml
# Method 1: As environment variables
envFrom:
  - configMapRef:
      name: app-config        # All keys become env vars

# Method 2: Specific key as env var
env:
  - name: LOG_LEVEL
    valueFrom:
      configMapKeyRef:
        name: app-config
        key: LOG_LEVEL

# Method 3: Mount as files
volumes:
  - name: config
    configMap:
      name: app-config
volumeMounts:
  - name: config
    mountPath: /etc/config    # config.yaml appears at /etc/config/config.yaml
```

### Secret

Store sensitive data (passwords, tokens, keys). Base64-encoded (NOT encrypted by default — enable etcd encryption at rest).

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  password: cGFzc3dvcmQxMjM=   # base64("password123")
  username: YWRtaW4=           # base64("admin")
```

```bash
# Create secret imperatively (values auto-base64 encoded)
kubectl create secret generic db-secret \
  --from-literal=password=password123 \
  --from-literal=username=admin

kubectl create secret tls my-tls-secret \
  --cert=tls.crt --key=tls.key
```

```yaml
# Using in Pod:
env:
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: db-secret
        key: password

# Mount as files (e.g., TLS certs)
volumes:
  - name: tls
    secret:
      secretName: my-tls-secret
volumeMounts:
  - name: tls
    mountPath: /etc/tls
    readOnly: true
```

**Secret security best practices:**
- Enable etcd encryption at rest (`EncryptionConfiguration`)
- Use external secret stores: AWS Secrets Manager (External Secrets Operator), HashiCorp Vault
- Restrict RBAC access to secrets (`get`, `list`, `watch` on secrets should be minimal)
- Secrets are base64, not encrypted — treat them as sensitive infrastructure

---

## 12. Storage — PV, PVC, StorageClass

```mermaid
graph TD
    SC["StorageClass\n(defines storage provisioner + params)"]
    PVC["PersistentVolumeClaim\n(developer: 'I need 10GB of fast storage')"]
    PV["PersistentVolume\n(admin / dynamic: actual storage resource)"]
    POD["Pod\n(mounts PVC)"]
    Storage["Physical Storage\n(AWS EBS / GCP PD / NFS / Ceph)"]

    PVC -- "requests" --> SC
    SC -- "dynamically provisions" --> PV
    PVC -- "bound to" --> PV
    POD -- "uses" --> PVC
    PV -- "backed by" --> Storage
    style SC fill:#0d7a0d,color:#fff
    style PVC fill:#1a73e8,color:#fff
```

### StorageClass

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: ebs.csi.aws.com           # AWS EBS CSI driver
parameters:
  type: gp3                            # EBS volume type
  iops: "3000"
  throughput: "125"
reclaimPolicy: Delete                  # Delete PV when PVC deleted (or Retain)
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer  # Don't provision until Pod needs it
```

### PersistentVolumeClaim (PVC)

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-data
spec:
  accessModes:
    - ReadWriteOnce       # RWO: one node read-write
                          # ROX: many nodes read-only
                          # RWX: many nodes read-write (NFS, EFS)
  storageClassName: fast-ssd
  resources:
    requests:
      storage: 10Gi
```

### PersistentVolume (PV) — Manual provisioning

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-nfs
spec:
  capacity:
    storage: 100Gi
  accessModes:
    - ReadWriteMany
  persistentVolumeReclaimPolicy: Retain
  nfs:
    server: nfs-server.example.com
    path: /exported/path
```

### Storage in Pod

```yaml
volumes:
  - name: data
    persistentVolumeClaim:
      claimName: postgres-data
containers:
  - name: postgres
    volumeMounts:
      - name: data
        mountPath: /var/lib/postgresql/data
```

### Volume Types

| Volume Type | Description | Use Case |
|---|---|---|
| `emptyDir` | Temp dir, lives as long as pod | Shared scratch space between containers |
| `hostPath` | Mount host directory | Node-level agents, dangerous for most apps |
| `configMap` | Mount ConfigMap as files | App configuration |
| `secret` | Mount Secret as files | Certs, keys |
| `persistentVolumeClaim` | Use a PVC | All persistent data |
| `projected` | Combine multiple volumes | ServiceAccount token + ConfigMap + Secret |
| CSI volumes | Cloud provider storage | AWS EBS, GCP PD, Azure Disk, Ceph |

---

## 13. Scheduling & Node Selection

### nodeSelector (Simple)

```yaml
spec:
  nodeSelector:
    disktype: ssd               # Pod only scheduled on nodes with this label
    kubernetes.io/arch: amd64
```

### Node Affinity (Advanced nodeSelector)

```yaml
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:  # HARD rule
        nodeSelectorTerms:
          - matchExpressions:
              - key: disktype
                operator: In
                values: ["ssd", "nvme"]
      preferredDuringSchedulingIgnoredDuringExecution:  # SOFT rule
        - weight: 80
          preference:
            matchExpressions:
              - key: zone
                operator: In
                values: ["us-east-1a"]
```

### Pod Affinity & Anti-Affinity

```yaml
spec:
  affinity:
    podAntiAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        - labelSelector:
            matchLabels:
              app: my-app          # Don't place two my-app pods on same node
          topologyKey: kubernetes.io/hostname

    podAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 100
          podAffinityTerm:
            labelSelector:
              matchLabels:
                app: cache         # Prefer to be on same node as cache pods
            topologyKey: kubernetes.io/hostname
```

### Taints & Tolerations

Taints **repel** pods from nodes. Tolerations allow pods to **tolerate** (override) taints.

```bash
# Add a taint to a node (ops: set node aside for GPU workloads)
kubectl taint nodes gpu-node-1 gpu=true:NoSchedule
# Effects: NoSchedule | PreferNoSchedule | NoExecute
```

```yaml
# Pod must tolerate the taint to be scheduled on gpu-node-1
spec:
  tolerations:
    - key: "gpu"
      operator: "Equal"
      value: "true"
      effect: "NoSchedule"
```

```
Common taint use cases:
  control-plane taint: node-role.kubernetes.io/control-plane:NoSchedule
    → Prevents regular workloads on master nodes
    → System pods (CoreDNS, kube-proxy) tolerate this

  dedicated nodes: dedicated=high-memory:NoSchedule
    → Reserve specific nodes for specific workloads

  NoExecute: evicts already-running pods that don't tolerate the taint
    → Automatically set when node becomes NotReady
```

### Priority & Preemption

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 1000000
globalDefault: false
---
spec:
  priorityClassName: high-priority    # Pod uses this priority
```

High-priority pods can **preempt** (evict) lower-priority pods to get scheduled when resources are scarce.

---

## 14. Resource Requests & Limits

```yaml
resources:
  requests:
    cpu: "250m"       # 0.25 CPU cores — what the pod is GUARANTEED
    memory: "128Mi"   # 128 MiB RAM — used for scheduling decisions
  limits:
    cpu: "500m"       # 0.5 CPU cores — maximum CPU (throttled if exceeded)
    memory: "256Mi"   # 256 MiB RAM — container killed (OOM) if exceeded
```

### How Requests & Limits Work

```
CPU Requests:  Scheduler uses requests to find a node with enough capacity.
               Kernel's CFS scheduler gives CPU time proportional to requests.
               CPU throttling occurs at limit — never OOM-killed for CPU.

Memory Requests: Scheduler ensures node has enough RAM.
                 Container uses RAM freely up to the limit.
                 At limit: OOM Killer kills the container (exit code 137).

Units:
  cpu: 1000m = 1 core. 500m = 0.5 core. 100m = 0.1 core
  memory: Mi (mebibyte), Gi (gibibyte), M (megabyte)
```

### Quality of Service (QoS) Classes

Kubernetes assigns a QoS class based on resource config. Higher QoS = last evicted under pressure.

```
Guaranteed (highest):
  requests == limits for ALL containers in pod
  → First choice for critical apps
  → Last to be evicted

Burstable (medium):
  At least one container has requests or limits
  → Middle ground

BestEffort (lowest):
  No requests or limits set
  → First to be evicted when node is under memory pressure
  → Never use in production

kubectl describe pod my-pod | grep "QoS Class"
```

### LimitRange (Namespace defaults)

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limits
  namespace: default
spec:
  limits:
    - type: Container
      default:
        cpu: "500m"
        memory: "256Mi"
      defaultRequest:
        cpu: "100m"
        memory: "128Mi"
      max:
        cpu: "2"
        memory: "1Gi"
```

### ResourceQuota (Namespace total)

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: namespace-quota
  namespace: team-a
spec:
  hard:
    requests.cpu: "10"          # Total CPU requests in namespace
    requests.memory: "20Gi"
    limits.cpu: "20"
    limits.memory: "40Gi"
    pods: "50"                  # Max pods in namespace
    services: "10"
    persistentvolumeclaims: "5"
```

---

## 15. Health Probes — Liveness, Readiness, Startup

```mermaid
sequenceDiagram
    participant K as kubelet
    participant P as Pod

    Note over K,P: startupProbe runs first
    loop Until success (failureThreshold times)
        K->>P: startupProbe
        P-->>K: fail
    end
    K->>P: startupProbe
    P-->>K: success ✅

    Note over K,P: livenessProbe + readinessProbe run together
    loop Every periodSeconds
        K->>P: livenessProbe
        P-->>K: success (container stays running)
        K->>P: readinessProbe
        P-->>K: success (pod in Service endpoints)
    end
    K->>P: livenessProbe
    P-->>K: FAIL (3 times)
    K->>P: RESTART container
    K->>P: readinessProbe
    P-->>K: FAIL
    Note over K,P: Pod removed from Service endpoints (no traffic)
```

### Liveness Probe

*"Is the container still alive? Should I restart it?"*

```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  initialDelaySeconds: 30     # Wait 30s after start before checking
  periodSeconds: 15            # Check every 15s
  timeoutSeconds: 5            # Fail if no response in 5s
  failureThreshold: 3          # Restart after 3 consecutive failures
  successThreshold: 1          # Only 1 success needed to be considered live
```

**Failure action:** Container is restarted (per `restartPolicy`).

### Readiness Probe

*"Is the container ready to serve traffic? Should I send requests to it?"*

```yaml
readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 10
  failureThreshold: 3
```

**Failure action:** Pod is removed from Service endpoints (no traffic sent). Container is NOT restarted.

**Critical use case:** During rolling updates, new pods must pass readiness probes before old pods are removed. This is how zero-downtime deployments work.

### Startup Probe

*"Has the application finished initializing? (For slow-starting apps)*

```yaml
startupProbe:
  httpGet:
    path: /health
    port: 8080
  failureThreshold: 30          # Allow up to 30*10s = 5 minutes to start
  periodSeconds: 10
```

- Runs until success, then stops
- liveness/readiness probes only start AFTER startupProbe succeeds
- Use for legacy apps with long startup times (prevents liveness killing them during startup)

### Probe Methods

```yaml
# HTTP GET
httpGet:
  path: /health
  port: 8080
  httpHeaders:
    - name: Custom-Header
      value: health-check

# TCP socket — just check if port is open
tcpSocket:
  port: 5432

# Exec — run a command, 0 exit = success
exec:
  command: ["pg_isready", "-U", "postgres"]

# gRPC (K8s 1.24+)
grpc:
  port: 8080
```

---

## 16. Autoscaling — HPA, VPA, KEDA

### Horizontal Pod Autoscaler (HPA)

Scales the number of pod replicas based on observed metrics.

```mermaid
graph LR
    HPA["HPA Controller\n(runs every 15s)"]
    MS["Metrics Server\n(CPU/memory from kubelet)"]
    DEP["Deployment\n(replicas: 3)"]

    HPA -->|"reads metrics"| MS
    HPA -->|"scale up/down"| DEP
    MS -->|"aggregated metrics"| HPA

    style HPA fill:#0d7a0d,color:#fff
```

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  minReplicas: 2
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60    # Target 60% CPU utilization
    - type: Resource
      resource:
        name: memory
        target:
          type: AverageValue
          averageValue: 200Mi
    - type: Pods                    # Custom metric per pod
      pods:
        metric:
          name: requests_per_second
        target:
          type: AverageValue
          averageValue: "1000"
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 0      # Scale up immediately
    scaleDown:
      stabilizationWindowSeconds: 300    # Wait 5 min before scaling down
```

```
HPA Algorithm:
  desiredReplicas = ceil(currentReplicas × (currentMetric / desiredMetric))
  CPU 80%, target 60%, current replicas 3:
  → 3 × (80/60) = 3 × 1.33 = ceil(4) = 4 replicas
```

### Vertical Pod Autoscaler (VPA)

Automatically adjusts CPU/memory requests and limits for containers.

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: my-app-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  updatePolicy:
    updateMode: "Auto"       # Off | Initial | Recreate | Auto
  resourcePolicy:
    containerPolicies:
      - containerName: app
        minAllowed:
          cpu: 100m
          memory: 50Mi
        maxAllowed:
          cpu: 2
          memory: 1Gi
```

**VPA modes:**
- `Off` — only recommendations, no changes
- `Initial` — set at pod creation only
- `Recreate` — evicts and recreates pods with new requests
- `Auto` — same as Recreate currently

**Note:** VPA + HPA on CPU/memory simultaneously causes conflicts. Use HPA for replicas, VPA for right-sizing, or use HPA on custom metrics + VPA on resources.

### KEDA (Kubernetes Event-Driven Autoscaling)

Scales to zero and scales based on event sources (queue length, Kafka lag, cron, etc.).

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: kafka-consumer-scaler
spec:
  scaleTargetRef:
    name: kafka-consumer
  minReplicaCount: 0          # Scale to ZERO when no messages
  maxReplicaCount: 50
  triggers:
    - type: kafka
      metadata:
        bootstrapServers: kafka:9092
        consumerGroup: my-group
        topic: orders
        lagThreshold: "10"    # Scale up when lag > 10 messages per partition
```

---

## 17. RBAC — Security & Access Control

Who can do what to which resources.

```mermaid
graph LR
    User["User / ServiceAccount"] -->|"bound to"| RB["RoleBinding\n(ClusterRoleBinding)"]
    RB -->|"references"| Role["Role\n(ClusterRole)\n(what actions are allowed)"]
    Role -->|"on"| Resources["Kubernetes Resources\n(pods, secrets, deployments...)"]
    style RB fill:#1a73e8,color:#fff
    style Role fill:#0d7a0d,color:#fff
```

### Role (namespace-scoped)

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: production
rules:
  - apiGroups: [""]               # "" = core API group (pods, services, etc.)
    resources: ["pods", "pods/log"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch", "update", "patch"]
```

### ClusterRole (cluster-scoped)

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: secret-reader
rules:
  - apiGroups: [""]
    resources: ["secrets"]
    verbs: ["get"]             # Can read secrets across all namespaces
```

### RoleBinding

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods-binding
  namespace: production
subjects:
  - kind: User
    name: alice
    apiGroup: rbac.authorization.k8s.io
  - kind: ServiceAccount
    name: my-service-account
    namespace: production
  - kind: Group
    name: dev-team
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

### ServiceAccount

```yaml
# ServiceAccount for a pod
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-app-sa
  namespace: production
automountServiceAccountToken: false   # Don't auto-mount token (security)
```

```yaml
# Bind ServiceAccount to Role
kind: RoleBinding
subjects:
  - kind: ServiceAccount
    name: my-app-sa
    namespace: production
```

```yaml
# Pod uses ServiceAccount
spec:
  serviceAccountName: my-app-sa
  automountServiceAccountToken: true  # Mount token at /var/run/secrets/kubernetes.io/serviceaccount/
```

**Verbs cheat sheet:**
```
get      → read a single resource
list     → read a list of resources
watch    → watch for changes
create   → create a resource
update   → replace entire resource
patch    → partial update
delete   → delete a resource
exec     → kubectl exec (on pods)
```

---

## 18. Namespaces

Namespaces provide logical isolation within a cluster — like separate "virtual clusters".

```bash
kubectl get namespaces
# NAME              STATUS   AGE
# default           Active   10d    ← Default namespace
# kube-system       Active   10d    ← Kubernetes system components
# kube-public       Active   10d    ← Publicly readable, rarely used
# kube-node-lease   Active   10d    ← Node heartbeat leases

kubectl create namespace production
kubectl apply -f deployment.yaml -n production    # Deploy to specific namespace
kubectl config set-context --current --namespace=production  # Set default namespace
```

### What Namespaces Isolate (and What They Don't)

```
✅ Namespaces isolate:
  Resource names (same pod name in different namespaces is fine)
  RBAC (Roles and RoleBindings are namespace-scoped)
  ResourceQuota (per-namespace resource limits)
  NetworkPolicy (scoped to namespace)

❌ Namespaces do NOT isolate:
  Network (pods in different namespaces can communicate by default)
  Nodes (workloads share nodes)
  ClusterRoles and ClusterRoleBindings
  PersistentVolumes (cluster-scoped)
  StorageClasses (cluster-scoped)
```

### DNS across Namespaces

```
From pod in "default" namespace:
  "my-service"            → my-service.default.svc.cluster.local
  "my-service.prod"       → my-service.prod.svc.cluster.local
  "my-service.prod.svc.cluster.local" → explicit full name
```

---

## 19. NetworkPolicy

Controls which pods can communicate with which other pods/namespaces/external IPs.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-network-policy
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: postgres            # This policy applies to postgres pods

  policyTypes:
    - Ingress
    - Egress

  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: api-server  # Only api-server pods can connect to postgres
        - namespaceSelector:
            matchLabels:
              name: monitoring  # Allow monitoring namespace
      ports:
        - protocol: TCP
          port: 5432

  egress:
    - to:
        - namespaceSelector: {}  # Allow all namespaces for DNS
      ports:
        - protocol: UDP
          port: 53              # DNS
```

**Important:** NetworkPolicy is only enforced if your CNI plugin supports it (Calico, Cilium, Weave — yes. Flannel alone — no).

**Default deny all** pattern:

```yaml
# Deny all ingress and egress for all pods in namespace
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
spec:
  podSelector: {}        # Select ALL pods
  policyTypes:
    - Ingress
    - Egress
```

---

## 20. StatefulSets, DaemonSets, Jobs, CronJobs

(Deep dive on StatefulSets)

### StatefulSet Stable Network Identity

```
StatefulSet "postgres" with 3 replicas creates pods:
  postgres-0   (always first — becomes leader/primary)
  postgres-1
  postgres-2

Each pod gets a stable DNS entry via headless service:
  postgres-0.postgres.default.svc.cluster.local
  postgres-1.postgres.default.svc.cluster.local
  postgres-2.postgres.default.svc.cluster.local

Each pod gets its own PVC:
  postgres-data-postgres-0    (10 GB)
  postgres-data-postgres-1    (10 GB)
  postgres-data-postgres-2    (10 GB)

If postgres-1 is rescheduled to another node:
  → It gets the SAME name (postgres-1)
  → It gets the SAME PVC (postgres-data-postgres-1)
  → It gets the SAME DNS name
  → Other pods can rely on this stability
```

### DaemonSet Node Selection

```yaml
spec:
  selector:
    matchLabels:
      app: log-collector
  template:
    spec:
      tolerations:
        - key: node-role.kubernetes.io/control-plane
          operator: Exists
          effect: NoSchedule      # Also run on control-plane nodes
      nodeSelector:
        logging: enabled          # Only on nodes with this label
```

---

## 21. Helm

Kubernetes package manager. A Helm **chart** is a collection of YAML templates with values.

```mermaid
graph LR
    Chart["Helm Chart\n(templates/ + values.yaml)"]
    Values["values.yaml\n(user customization)"]
    Render["Helm Template\nEngine"]
    K8s["kubectl apply\n(rendered YAML to K8s)"]
    Release["Release\n(named instance of chart)"]

    Chart --> Render
    Values --> Render
    Render --> K8s
    K8s --> Release
    style Render fill:#1a73e8,color:#fff
```

```bash
# Add a chart repository
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# Install (creates a Release)
helm install my-postgres bitnami/postgresql \
  --namespace production \
  --set auth.postgresPassword=mysecret \
  --set primary.persistence.size=20Gi

# Install from custom values file
helm install my-postgres bitnami/postgresql \
  -f my-values.yaml

# List releases
helm list -n production

# Upgrade
helm upgrade my-postgres bitnami/postgresql --set image.tag=15.2.0

# Rollback
helm rollback my-postgres 1   # Roll back to revision 1

# Uninstall
helm uninstall my-postgres -n production

# Render templates without applying (dry run / debug)
helm template my-postgres bitnami/postgresql -f values.yaml
helm install --dry-run --debug my-postgres bitnami/postgresql
```

### Chart Structure

```
mychart/
├── Chart.yaml          # Chart metadata (name, version, appVersion)
├── values.yaml         # Default values
├── templates/
│   ├── deployment.yaml # Template with {{ .Values.xxx }} placeholders
│   ├── service.yaml
│   ├── configmap.yaml
│   ├── _helpers.tpl    # Reusable template snippets
│   └── NOTES.txt       # Post-install instructions
└── charts/             # Subchart dependencies
```

---

## 22. Pod Lifecycle & Container Hooks

```mermaid
stateDiagram-v2
    [*] --> Pending : Pod created
    Pending --> Running : Containers starting
    Running --> Succeeded : All containers exited 0
    Running --> Failed : At least one container exited non-zero
    Running --> Unknown : Node communication lost

    state Running {
        [*] --> Init : Init containers run
        Init --> PostStart : Main containers start
        PostStart --> Ready : Readiness probe passes
        Ready --> NotReady : Readiness fails
        NotReady --> Ready : Readiness passes again
        Ready --> PreStop : Pod terminating
        PreStop --> [*] : Container stopped
    }
```

### Container Lifecycle Hooks

```yaml
lifecycle:
  postStart:
    exec:
      command: ["/bin/sh", "-c", "echo 'started' >> /logs/startup.log"]
    # Runs AFTER container starts. NOT guaranteed to run before CMD.
    # If postStart fails → container killed and restarted.

  preStop:
    exec:
      command: ["/bin/sh", "-c", "nginx -s quit; sleep 5"]
    # Runs BEFORE container receives SIGTERM
    # Allows graceful shutdown — drain connections, flush buffers
    # terminationGracePeriodSeconds countdown starts
```

### Pod Termination Sequence

```
1. Pod marked for deletion (kubectl delete pod)
2. Pod removed from Service endpoints (no new traffic)
3. preStop hook runs
4. SIGTERM sent to container's PID 1
5. terminationGracePeriodSeconds countdown (default 30s)
6. If container still running → SIGKILL (forced kill)
7. Pod removed from API server

For zero-downtime:
  → preStop: add sleep to wait for load balancer to drain (sleep 5-15)
  → Handle SIGTERM in app: stop accepting new requests, finish in-flight
  → Set terminationGracePeriodSeconds to cover your drain time
```

### Init Containers

```yaml
initContainers:
  - name: init-wait-for-db
    image: busybox
    command: ["sh", "-c", "until nc -z db 5432; do echo waiting; sleep 2; done"]

  - name: init-migrate
    image: myapp:latest
    command: ["python", "manage.py", "migrate"]

# Init containers run sequentially, in order
# All must succeed before main containers start
# If init container fails, pod restarts
# Use for: dependency checks, DB migrations, volume pre-population
```

---

## 23. Cluster Upgrades & Maintenance

### Node Drain

```bash
# Safely evict all pods from a node (before maintenance/upgrade)
kubectl drain node-1 \
  --ignore-daemonsets \       # Don't evict DaemonSet pods
  --delete-emptydir-data      # Allow deletion of pods using emptyDir

# Mark node unschedulable (no new pods scheduled, existing stay)
kubectl cordon node-1

# Mark node schedulable again
kubectl uncordon node-1
```

### PodDisruptionBudget (PDB)

Limits disruption during voluntary operations (drain, rolling update).

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: my-app-pdb
spec:
  minAvailable: 2           # At least 2 pods must be running at all times
  # OR:
  maxUnavailable: 1         # At most 1 pod can be down at once
  selector:
    matchLabels:
      app: my-app
```

Prevents `kubectl drain` from evicting a pod that would violate the PDB.

---

## 24. Quick Reference

### Essential kubectl Commands

```bash
# ─── Cluster ─────────────────────────────────────────────
kubectl cluster-info
kubectl get nodes -o wide
kubectl describe node node-1
kubectl top nodes                     # CPU/memory (needs metrics-server)

# ─── Pods ────────────────────────────────────────────────
kubectl get pods -A                   # All namespaces
kubectl get pods -n production -w     # Watch live
kubectl get pods -o wide              # Show IP and node
kubectl describe pod my-pod
kubectl logs my-pod -c container-name
kubectl logs my-pod --previous        # Logs from previous (crashed) container
kubectl exec -it my-pod -- bash
kubectl exec -it my-pod -c sidecar -- sh   # Specific container
kubectl port-forward pod/my-pod 8080:80    # Local port forwarding

# ─── Deployments ─────────────────────────────────────────
kubectl apply -f deployment.yaml
kubectl rollout status deployment/my-app
kubectl rollout history deployment/my-app
kubectl rollout undo deployment/my-app
kubectl scale deployment/my-app --replicas=5
kubectl set image deployment/my-app container=image:tag

# ─── Services & Networking ───────────────────────────────
kubectl get svc -A
kubectl describe svc my-service
kubectl get endpoints my-service      # See which pod IPs the service routes to
kubectl port-forward svc/my-service 8080:80

# ─── Resources ───────────────────────────────────────────
kubectl get all -n production
kubectl get events -n production --sort-by='.lastTimestamp'
kubectl top pods -n production --sort-by=memory
kubectl api-resources                  # All resource types
kubectl explain pod.spec.containers    # Built-in docs for any field

# ─── Debugging ───────────────────────────────────────────
kubectl get pod my-pod -o yaml        # Full resource YAML
kubectl diff -f deployment.yaml       # What would change
kubectl apply --dry-run=server -f deployment.yaml
kubectl debug node/node-1 -it --image=ubuntu  # Debug a node

# ─── Contexts ─────────────────────────────────────────────
kubectl config get-contexts
kubectl config use-context prod-cluster
kubectl config set-context --current --namespace=production
```

### Kubernetes Object Relationships

```mermaid
graph TD
    NS["Namespace"]
    DEP["Deployment"]
    RS["ReplicaSet"]
    POD["Pod"]
    SVC["Service"]
    CM["ConfigMap"]
    SEC["Secret"]
    PVC["PersistentVolumeClaim"]
    PV["PersistentVolume"]
    SA["ServiceAccount"]
    ING["Ingress"]

    NS --> DEP
    NS --> SVC
    NS --> CM
    NS --> SEC
    NS --> PVC
    NS --> SA
    NS --> ING
    DEP --> RS
    RS --> POD
    SVC -->|"selects"| POD
    POD -->|"uses"| CM
    POD -->|"uses"| SEC
    POD -->|"mounts"| PVC
    PVC -->|"bound to"| PV
    POD -->|"uses"| SA
    ING -->|"routes to"| SVC
    style NS fill:#555,color:#fff
    style POD fill:#1a73e8,color:#fff
    style SVC fill:#0d7a0d,color:#fff
```

---

*Understanding Kubernetes means understanding the reconciliation loop: everything is a controller watching for divergence between desired and actual state and acting to close the gap.*
