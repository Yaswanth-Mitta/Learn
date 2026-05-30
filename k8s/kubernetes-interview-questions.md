# Kubernetes Interview Questions — Complete Guide
### From Beginner to Principal Engineer

> **Instructor's Note:** These questions cover what is actually asked across Google, Amazon, Uber, Stripe, and every company using Kubernetes. Each answer starts with the crisp version — then goes deeper. In interviews, give the crisp answer first, then ask "would you like me to go deeper?"

---

## Table of Contents

1. [Fundamentals](#1-fundamentals)
2. [Architecture & Internals](#2-architecture--internals)
3. [Pods & Workloads](#3-pods--workloads)
4. [Services & Networking](#4-services--networking)
5. [Storage](#5-storage)
6. [Scheduling](#6-scheduling)
7. [ConfigMaps & Secrets](#7-configmaps--secrets)
8. [RBAC & Security](#8-rbac--security)
9. [Health Checks & Lifecycle](#9-health-checks--lifecycle)
10. [Autoscaling](#10-autoscaling)
11. [Troubleshooting Scenarios](#11-troubleshooting-scenarios)
12. [Advanced Topics](#12-advanced-topics)
13. [Quick-Fire Round](#13-quick-fire-round)
14. [What Every K8s Engineer Must Know](#14-what-every-k8s-engineer-must-know)

---

## 1. Fundamentals

### Q1. What is Kubernetes and why do we need it?

**Answer:** Kubernetes is a container orchestration platform that automates deployment, scaling, and management of containerized applications across a cluster of machines.

**Why it's needed:**
- Containers alone (Docker) can't restart themselves on crashes, reschedule on node failure, or load balance automatically
- Kubernetes provides: self-healing, auto-scaling, rolling updates, service discovery, secret management, and efficient bin-packing of containers onto nodes

---

### Q2. What is the difference between Kubernetes and Docker Swarm?

| Feature | Kubernetes | Docker Swarm |
|---|---|---|
| Complexity | Higher learning curve | Simpler |
| Ecosystem | Vast (CNCF) | Limited |
| Auto-scaling | Yes (HPA, VPA, KEDA) | Basic, no built-in HPA |
| Load balancing | Multiple options | Built-in, simpler |
| Networking | CNI plugins, flexible | Overlay network only |
| Storage | Extensive CSI support | Limited |
| Self-healing | Advanced (node recovery) | Basic |
| Community | Dominant industry standard | Declining |

**Answer:** Kubernetes is more complex but far more powerful and the industry standard. Swarm is simpler but lacks advanced features. Swarm is largely obsolete for new production workloads.

---

### Q3. Explain the Kubernetes control plane.

**Answer:** The control plane is the "brain" of Kubernetes — it makes global decisions about the cluster.

Components:
- **kube-apiserver** — REST API hub, only component that writes to etcd, all others talk through it
- **etcd** — Distributed key-value store, holds ALL cluster state
- **kube-scheduler** — Assigns unscheduled pods to nodes (filtering + scoring)
- **kube-controller-manager** — Runs all controllers (Deployment, ReplicaSet, Node, etc.) in one process
- **cloud-controller-manager** — Integrates with AWS/GCP/Azure for LBs, volumes, routes

---

### Q4. What runs on a worker node?

**Answer:**
- **kubelet** — Agent that talks to API server, ensures pods on the node run as declared
- **kube-proxy** — Programs iptables/ipvs rules to implement Kubernetes Services
- **Container runtime** — containerd or CRI-O that actually runs the containers

---

### Q5. What is a namespace and when would you use multiple namespaces?

**Answer:** Namespaces provide logical isolation within a cluster — virtual clusters within a cluster. They scope resource names, RBAC policies, and resource quotas.

**Use cases:**
- Environment isolation: `dev`, `staging`, `production`
- Team isolation: `team-frontend`, `team-backend`
- Application isolation with different resource quotas

**Note:** Namespaces do NOT isolate network by default — pods across namespaces can still talk. Use NetworkPolicy for network isolation.

---

## 2. Architecture & Internals

### Q6. What happens when you run `kubectl apply -f deployment.yaml`?

**Answer (full flow):**
1. `kubectl` sends HTTPS POST to kube-apiserver
2. API server: authenticates (cert/token), authorizes (RBAC), runs admission controllers (mutating then validating webhooks)
3. API server persists Deployment object to etcd
4. **Deployment controller** (watching API server) sees new Deployment → creates a ReplicaSet
5. **ReplicaSet controller** sees new ReplicaSet → creates N Pod objects (status: Pending, nodeName: "")
6. **Scheduler** (watching for pods with no nodeName) → filters nodes, scores them, sets `pod.spec.nodeName`
7. **kubelet** on the target node (watching API server for pods assigned to it) → instructs containerd to pull image and start container
8. kubelet updates pod status → Running
9. kube-proxy updates iptables rules when pod becomes ready

---

### Q7. What is etcd and why is it critical?

**Answer:** etcd is a distributed, strongly consistent key-value store. It stores ALL Kubernetes cluster state — every pod, deployment, service, secret, node registration, and configuration.

**Why critical:**
- If etcd is lost without backup, the entire cluster state is gone (workloads keep running but can't be managed)
- Run 3 or 5 etcd members for HA (odd number for Raft quorum)
- Only the API server talks to etcd directly

**Best practice:** Back up etcd regularly with `etcdctl snapshot save`. For production, use an external managed etcd cluster.

---

### Q8. Why does Kubernetes use a "watch" mechanism instead of polling?

**Answer:** The control plane uses `List + Watch` (long-lived HTTP connections with chunked streaming). When an object changes in etcd, API server pushes the event to all watchers immediately.

**Why:**
- Polling would create O(components × frequency) load on the API server
- Watch is event-driven — components react in milliseconds with minimal overhead
- This is how the entire reconciliation loop works: watch for changes, compare desired vs actual, act

---

### Q9. What is a controller and the reconciliation loop?

**Answer:** A controller watches for a specific type of object via the API server and reconciles actual state to match desired state. This loop runs forever.

```
Watch API server for changes →
Read desired state (what's in the spec) →
Read actual state (what's really running) →
Take action to close the gap (create/delete/update pods) →
Report status → Repeat
```

**Example:** Deployment controller sees desired replicas=3 but only 2 pods exist → creates 1 new Pod.

---

### Q10. What is the role of kube-proxy?

**Answer:** kube-proxy runs on every node and programs iptables (or ipvs) rules to implement Kubernetes Services.

When a Service is created:
- kube-proxy watches API server for Service and EndpointSlice objects
- Programs DNAT rules: `ClusterIP:port` → one of `[PodIP:port]` (randomly selected)

**Important:** kube-proxy doesn't proxy actual TCP connections (that's what iptables does). kube-proxy's job is just programming the rules.

**Modes:**
- `iptables` (default) — O(n) rule matching, random selection
- `ipvs` — O(1) via hash tables, multiple LB algorithms, better for 1000+ services

---

## 3. Pods & Workloads

### Q11. What is a Pod? Can you run multiple containers in a pod?

**Answer:** A Pod is the smallest deployable unit in Kubernetes. It wraps one or more containers that share:
- Network namespace (same IP, same port space)
- Storage volumes (can mount same volumes)
- Lifecycle (start/stop together)

**Multi-container patterns:**
- **Sidecar:** Main app + helper (e.g., nginx + log shipper Fluentd)
- **Init container:** Runs before main containers (DB migrations, wait for dependency)
- **Ambassador:** Proxy local connections (e.g., Envoy sidecar in service mesh)
- **Adapter:** Transform output format (e.g., normalize metrics for Prometheus)

---

### Q12. Why should you NOT run bare Pods in production?

**Answer:** Bare Pods (not managed by a Deployment/ReplicaSet) are NOT rescheduled if the node dies. If the node fails, the pod simply disappears.

Use Deployments instead — the ReplicaSet controller ensures the desired number of pods always exist, recreating them on other nodes if a node fails.

---

### Q13. What is the difference between Deployment and StatefulSet?

| | Deployment | StatefulSet |
|---|---|---|
| Pod names | Random (app-abc123) | Stable (postgres-0, postgres-1) |
| Start order | Parallel | Sequential (0 first) |
| Stop order | Parallel | Reverse sequential |
| Storage | Shared or no persistence | Individual PVC per pod |
| DNS | Service → any pod (round-robin) | pod-0.svc → always same pod |
| Updates | Rolling, all at once | One at a time, ordered |
| Use case | Stateless web servers, APIs | Databases, Kafka, ZooKeeper |

**When to use StatefulSet:** Any app that needs stable identity, ordered operations, or individual persistent storage — databases, message brokers, distributed systems where leader election matters.

---

### Q14. What is the purpose of init containers?

**Answer:** Init containers run sequentially and must all succeed before any main container starts. Uses:
- Wait for a dependency to be ready: `until nc -z postgres 5432; do sleep 2; done`
- Run database migrations before app starts
- Pre-populate volumes with data or configuration
- Clone a Git repository into a shared volume
- Perform secrets rotation or dynamic config generation

**Key difference from sidecar:** Init containers run to completion and stop. Sidecars run alongside the main container for the pod's lifetime.

---

### Q15. What is a DaemonSet? Give examples of its use.

**Answer:** A DaemonSet ensures exactly one Pod runs on each node (or each node matching a selector). When new nodes join the cluster, the DaemonSet automatically schedules a pod on them.

**Use cases:**
- Log collectors: Fluentd, Filebeat, Logstash
- Node monitoring: Prometheus node-exporter, Datadog agent
- CNI network plugins: Calico, Cilium, Flannel
- Storage drivers: Ceph, Longhorn
- Security agents: Falco, Aqua enforcer

---

### Q16. Explain Deployment rollout strategies. What is the default?

**Answer:**

**RollingUpdate (default):**
- Creates new pods gradually while terminating old ones
- `maxSurge`: how many extra pods allowed during update (default: 25%)
- `maxUnavailable`: how many pods can be down during update (default: 25%)
- Zero downtime IF readiness probes are configured
- Both versions run simultaneously briefly

**Recreate:**
- Terminates ALL old pods, THEN creates new ones
- Brief downtime
- Use when two versions can't coexist (incompatible DB schema changes)

**Canary (manual or via Argo Rollouts/Flagger):**
- Deploy small percentage to new version, monitor, gradually increase traffic

---

### Q17. How do you roll back a Deployment?

```bash
# Check rollout history
kubectl rollout history deployment/my-app

# Undo to previous revision
kubectl rollout undo deployment/my-app

# Undo to specific revision
kubectl rollout undo deployment/my-app --to-revision=3
```

**How it works:** Kubernetes keeps the previous ReplicaSet around (with 0 replicas). Rolling back scales the old ReplicaSet back up and scales the new one to 0.

Configure how many revisions to keep: `spec.revisionHistoryLimit: 5` (default 10)

---

## 4. Services & Networking

### Q18. Explain the 4 types of Kubernetes Services.

**Answer:**

| Type | Description | Use Case |
|---|---|---|
| `ClusterIP` | Internal-only virtual IP, only accessible in cluster | Service-to-service inside cluster |
| `NodePort` | Opens port 30000-32767 on every node | Dev/testing, no cloud LB |
| `LoadBalancer` | Provisions cloud LB (AWS ELB, GCP LB) | Production external access |
| `ExternalName` | DNS CNAME to external host | Pointing to external DB/API |

---

### Q19. How does a ClusterIP Service work internally?

**Answer:**
1. Service assigned a virtual IP from the service CIDR (e.g., `10.96.0.50`)
2. kube-proxy programs iptables DNAT rules on every node: `10.96.0.50:80` → one of `[pod1:8080, pod2:8080, pod3:8080]`
3. When a pod sends traffic to `10.96.0.50:80`, kernel intercepts via iptables, randomly selects a pod IP, rewrites destination (DNAT)
4. Connection tracking ensures reply packets are reverse-NATted back
5. The ClusterIP itself never actually receives packets — it's purely a iptables fiction

---

### Q20. What is the difference between a Service and an Ingress?

| | Service | Ingress |
|---|---|---|
| Layer | L4 (TCP/UDP) | L7 (HTTP/HTTPS) |
| Routing | By port/protocol | By hostname and URL path |
| TLS termination | No (LoadBalancer does it) | Yes |
| Cost | 1 cloud LB per LoadBalancer service | 1 cloud LB for all Ingress rules |
| Features | Simple port forwarding | Host-based routing, path routing, rewrite, auth |

**Answer:** Use Service for direct TCP access or internal traffic. Use Ingress for HTTP/HTTPS traffic that needs host/path routing — one Ingress replaces many LoadBalancer services, saving cost.

---

### Q21. How does DNS work in Kubernetes?

**Answer:** CoreDNS runs as a Deployment in `kube-system` and is the DNS server for all pods.

Each pod's `/etc/resolv.conf` is auto-configured to point to CoreDNS with search domains:
```
nameserver 10.96.0.10
search default.svc.cluster.local svc.cluster.local cluster.local
```

DNS records:
- Service: `my-svc.my-namespace.svc.cluster.local` → ClusterIP
- Headless StatefulSet pod: `postgres-0.postgres.default.svc.cluster.local` → Pod IP directly

Short names work because of search domains: `"db"` resolves to `db.default.svc.cluster.local`.

---

### Q22. What is a headless service?

**Answer:** A headless service has `clusterIP: None`. No virtual IP is assigned. DNS returns the actual Pod IPs directly (A records for all pods matching the selector).

**Why needed for StatefulSets:** Each pod needs a stable, individual DNS name for peer-to-peer communication (e.g., PostgreSQL primary knows replica addresses, Kafka brokers discover each other).

```
postgres-0.postgres.default.svc.cluster.local → 10.244.1.5 (Pod 0's IP)
postgres-1.postgres.default.svc.cluster.local → 10.244.2.8 (Pod 1's IP)
```

---

### Q23. What is a CNI plugin and name a few?

**Answer:** CNI (Container Network Interface) is a standard interface Kubernetes uses to set up pod networking. When a pod is created, kubelet calls the CNI plugin to configure the pod's network interface (veth pair, IP assignment, routes).

| Plugin | Technology | Strengths |
|---|---|---|
| **Calico** | BGP or VXLAN | NetworkPolicy support, widely used, production-grade |
| **Cilium** | eBPF | Highest performance, L7 NetworkPolicy, observability, no kube-proxy needed |
| **Flannel** | VXLAN | Simple, easy setup, no NetworkPolicy support |
| **Weave** | Mesh overlay | Auto-encrypted, simple setup |

---

## 5. Storage

### Q24. What is the difference between PV, PVC, and StorageClass?

**Answer:**

- **PersistentVolume (PV)** — A cluster-level resource representing actual storage (AWS EBS volume, NFS share, GCP PD). Can be manually provisioned by an admin or dynamically provisioned by a StorageClass.
- **PersistentVolumeClaim (PVC)** — A namespace-level request for storage by a developer. "I need 10GB of ReadWriteOnce SSD storage." The developer doesn't need to know where the storage comes from.
- **StorageClass** — A template that defines HOW to dynamically provision a PV (which CSI driver to use, volume type, parameters). When a PVC references a StorageClass, a PV is automatically created.

```
PVC (request) → matches StorageClass → dynamically creates PV → PVC bound to PV → Pod mounts PVC
```

---

### Q25. What are PVC access modes?

| Mode | Description | Supported by |
|---|---|---|
| `ReadWriteOnce (RWO)` | Read-write by ONE node | AWS EBS, GCP PD, Azure Disk |
| `ReadOnlyMany (ROX)` | Read-only by MANY nodes | NFS, EFS |
| `ReadWriteMany (RWX)` | Read-write by MANY nodes | NFS, AWS EFS, CephFS |
| `ReadWriteOncePod (RWOP)` | Read-write by exactly ONE pod | Newer CSI drivers |

**Note:** Most cloud block storage (EBS, GCP PD) is RWO only. If you need RWX (shared storage), use EFS, NFS, or CephFS.

---

### Q26. What happens to a PV when a PVC is deleted? (Reclaim policies)

**Answer:**

- **Delete** (default for dynamic provisioning) — PV and underlying storage (EBS volume, etc.) are automatically deleted. Beware data loss.
- **Retain** — PV is kept with "Released" status. Data preserved. Admin must manually delete or reclaim. Use for important data.
- **Recycle** (deprecated) — Scrubs data and makes PV available for new PVC.

**Best practice:** Set `reclaimPolicy: Retain` for databases and critical data. Set `Delete` for ephemeral workloads.

---

## 6. Scheduling

### Q27. What is the difference between nodeSelector, nodeAffinity, and taints/tolerations?

**Answer:**

| Mechanism | Direction | Hard/Soft |
|---|---|---|
| `nodeSelector` | Pod → Node (label match) | Hard (required) |
| `nodeAffinity` | Pod → Node (label match, complex expressions) | Hard or Soft |
| `podAffinity` | Pod → Node (co-locate with other pods) | Hard or Soft |
| `podAntiAffinity` | Pod → Node (avoid same node as other pods) | Hard or Soft |
| **Taints** | Node → repels Pods | Hard or Soft |
| **Tolerations** | Pod → overrides a node's taint | Enables scheduling |

**Simple rule:** Taints mark nodes as "not for general use." Tolerations are the pod's permission slip to run on a tainted node.

**Example:** GPU node tainted `gpu=true:NoSchedule`. Only pods with a matching toleration can land there.

---

### Q28. What is QoS Class and why does it matter?

**Answer:** Kubernetes assigns a Quality of Service class to pods based on resource configuration. This determines eviction order when the node is under memory pressure.

| QoS Class | Condition | Evicted When |
|---|---|---|
| **Guaranteed** | requests == limits for all containers | Last (only when node is critically pressured) |
| **Burstable** | requests or limits set (not equal) | Medium priority |
| **BestEffort** | No requests or limits | First |

**Why matters:** In a node memory crunch, BestEffort pods die first to protect Guaranteed pods. Critical services should be Guaranteed.

---

### Q29. What is resource preemption in Kubernetes?

**Answer:** When a high-priority pod can't be scheduled due to insufficient resources, the scheduler can **preempt** (evict) lower-priority pods to make room. The evicted pods are rescheduled elsewhere.

Configured via `PriorityClass` objects:
```yaml
kind: PriorityClass
value: 1000000          # Higher value = higher priority
```

**Use carefully:** Preemption can cause disruption. Combine with PodDisruptionBudgets to limit impact.

---

## 7. ConfigMaps & Secrets

### Q30. How do you inject configuration into a pod?

**Answer:** Three methods:

1. **Environment variables** (from ConfigMap or Secret)
   - Simple, widely supported
   - Changes require pod restart to pick up
   
2. **Volume mount** (files in container filesystem)
   - Config appears as files in a directory
   - ConfigMap changes auto-propagate to mounted files (within ~60s)
   - Perfect for config files (nginx.conf, app.yaml)
   
3. **Command-line arguments** (rare, via env var substitution)

---

### Q31. Are Kubernetes Secrets actually secure?

**Answer:** **By default, Secrets are only base64-encoded, not encrypted.** They are stored as plaintext in etcd.

To actually secure Secrets:
1. **Encrypt etcd at rest** using `EncryptionConfiguration` with AES-256 or KMS
2. **Restrict RBAC**: Limit who can `get`/`list`/`watch` secrets to minimum needed
3. **External Secret Management**: Use External Secrets Operator with AWS Secrets Manager, HashiCorp Vault, or GCP Secret Manager — secrets never stored in etcd
4. **Avoid `kubectl get secret -o yaml`** in audit logs

---

## 8. RBAC & Security

### Q32. Explain RBAC in Kubernetes.

**Answer:** RBAC (Role-Based Access Control) controls who can do what on which resources.

**Four objects:**

1. **Role** — namespace-scoped: defines allowed verbs on resources in a namespace
2. **ClusterRole** — cluster-scoped: same but applies across all namespaces, or on cluster-scoped resources (nodes, PVs)
3. **RoleBinding** — binds a Role (or ClusterRole) to subjects in a namespace
4. **ClusterRoleBinding** — binds a ClusterRole to subjects cluster-wide

**Subjects:** User, Group, or ServiceAccount

---

### Q33. What is a ServiceAccount and how does a pod use it?

**Answer:** A ServiceAccount is a Kubernetes identity for processes running in pods. It allows pods to authenticate with the Kubernetes API.

- Every namespace has a `default` ServiceAccount (with limited permissions)
- Pods auto-mount a JWT token at `/var/run/secrets/kubernetes.io/serviceaccount/token`
- The token is used to make authenticated API calls from inside the pod
- Grant RBAC permissions to the ServiceAccount (not the pod directly)

**Best practices:**
- Create dedicated ServiceAccounts per application
- Set `automountServiceAccountToken: false` if pod doesn't need API access
- Use minimal RBAC permissions (principle of least privilege)

---

### Q34. What is a NetworkPolicy?

**Answer:** NetworkPolicy is a Kubernetes resource that controls which pods can communicate with which other pods, namespaces, or external IPs. Like a firewall rule for pods.

**Key points:**
- By default, all pods can talk to all pods (no isolation)
- NetworkPolicy is **additive** — policies are OR'd together
- Requires a CNI that supports NetworkPolicy (Calico, Cilium, Weave — yes; Flannel alone — no)
- Can control ingress (incoming), egress (outgoing), or both

**Common pattern:** Default-deny-all NetworkPolicy first, then add explicit allow rules.

---

### Q35. How would you prevent a container from running as root?

```yaml
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000
  containers:
    - name: app
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop:
            - ALL
          add:
            - NET_BIND_SERVICE   # Only if needed
```

**Additional measures:**
- Pod Security Admission (PSA) with `restricted` policy enforces security defaults cluster-wide
- OPA/Gatekeeper or Kyverno for custom policy enforcement

---

## 9. Health Checks & Lifecycle

### Q36. What is the difference between liveness, readiness, and startup probes?

| Probe | Question | Action on Failure | When to Use |
|---|---|---|---|
| **Liveness** | "Is the container still alive?" | Restart the container | Detect deadlocks, infinite loops, broken state |
| **Readiness** | "Is the container ready for traffic?" | Remove from Service endpoints | During startup, maintenance, dependency outage |
| **Startup** | "Has the container finished starting?" | Restart if exceeds failureThreshold × periodSeconds | Slow-starting legacy apps |

**Critical distinction:** Readiness failure does NOT restart the container — it just removes it from load balancing. Liveness failure restarts the container.

---

### Q37. What happens if you set a liveness probe too aggressively?

**Answer:** If `initialDelaySeconds` is too short or `periodSeconds` too fast:
- Probe fires before app is ready → considers it dead
- Container gets restarted
- App starts again, probe fires again → restart loop (CrashLoopBackOff)

**Fix:** Use a **startup probe** with generous `failureThreshold × periodSeconds` to cover slow startup. Only after startup probe succeeds do liveness/readiness probes begin.

---

### Q38. How does a rolling deployment achieve zero downtime?

**Answer:** The combination of readiness probes + rolling update strategy:

1. New pod is created (surplus beyond desired replicas — `maxSurge`)
2. New pod must pass readiness probe before it enters the Service endpoints
3. Only THEN does the Deployment controller terminate an old pod
4. At no point are there fewer than `desired - maxUnavailable` ready pods

**If readiness probe is broken or missing:** Old pods get terminated before new ones are ready → downtime.

---

### Q39. Explain the pod termination sequence.

**Answer:**
1. Pod marked for deletion → pod deleted from Service endpoints (no new traffic)
2. `preStop` hook runs (use for graceful shutdown: `nginx -s quit`, drain connections)
3. `SIGTERM` sent to PID 1 of each container
4. `terminationGracePeriodSeconds` countdown starts (default: 30s)
5. If container hasn't stopped → `SIGKILL` (forced kill, no cleanup possible)
6. Pod deleted from API server

**For zero-downtime:** Add a `preStop` sleep (5-15s) to account for load balancer drain time, even if your app handles SIGTERM gracefully.

```yaml
lifecycle:
  preStop:
    exec:
      command: ["sleep", "10"]
```

---

## 10. Autoscaling

### Q40. How does HPA work?

**Answer:** HPA (HorizontalPodAutoscaler) runs every 15 seconds and scales pod replicas based on metrics.

**Algorithm:**
```
desiredReplicas = ceil(currentReplicas × (currentMetric / desiredMetric))
```

Example: 3 pods, CPU at 80%, target 60% → `ceil(3 × 80/60)` = `ceil(4)` = 4 pods

**Requires:** Metrics Server (for CPU/memory). For custom metrics: Prometheus Adapter or KEDA.

**Scale-down protection:** HPA has a stabilization window (default 5 min for scale-down) to prevent flapping.

---

### Q41. What is the difference between HPA and VPA?

| | HPA | VPA |
|---|---|---|
| What it scales | Number of replicas | Container resource requests/limits |
| Metric used | CPU, memory, custom | CPU, memory |
| Mechanism | Changes `spec.replicas` | Changes `spec.resources` (may restart pod) |
| Best for | Stateless apps with variable load | Right-sizing container resources |
| Conflict | Don't use HPA + VPA on same metric | — |

**Safe combination:** HPA (by custom metrics/RPS) + VPA (for resource right-sizing). Don't use both on CPU simultaneously.

---

### Q42. What is KEDA?

**Answer:** KEDA (Kubernetes Event-Driven Autoscaling) extends HPA to scale based on external event sources. Killer feature: **scale to zero**.

Examples:
- Kafka consumer: scale pods based on consumer group lag
- SQS queue: scale based on queue depth
- Cron trigger: scale up during business hours, to zero at night
- Prometheus metric: any custom metric as trigger

KEDA adds `ScaledObject` and `ScaledJob` CRDs and integrates with HPA internally.

---

## 11. Troubleshooting Scenarios

### Q43. A pod is stuck in `CrashLoopBackOff`. How do you debug it?

**Answer:**

```bash
# Step 1: Check pod events and status
kubectl describe pod my-pod -n production
# Look for: exit codes, OOM kills, image issues, probe failures

# Step 2: Check current logs
kubectl logs my-pod -n production

# Step 3: Check logs from previous (crashed) container
kubectl logs my-pod -n production --previous

# Step 4: Check exit code
kubectl get pod my-pod -o jsonpath='{.status.containerStatuses[0].state.terminated.exitCode}'
```

**Common causes:**
- `exit code 1`: Application startup error (check logs for stack trace)
- `exit code 137`: OOM kill — increase memory limit
- `exit code 143`: SIGTERM received — check if app handles it or if another container is failing
- Missing ConfigMap/Secret → `CreateContainerConfigError`
- Liveness probe too aggressive → container killed before it's ready

---

### Q44. A pod is in `Pending` state. What do you check?

**Answer:**

```bash
kubectl describe pod my-pod
# Look at "Events:" section at the bottom
```

**Common reasons:**
- `Insufficient cpu/memory` → No node has enough resources. Scale cluster or reduce requests.
- `No nodes matched nodeSelector/nodeAffinity` → Check label on nodes: `kubectl get nodes --show-labels`
- `PVC not bound` → Check `kubectl get pvc`. StorageClass missing or provisioner failing.
- `Taints not tolerated` → Node has a taint the pod doesn't tolerate
- `ImagePullBackOff` (if transitions to it) → wrong image name, registry auth issue

---

### Q45. A Service is not routing traffic to pods. How do you debug?

**Answer:**

```bash
# Step 1: Check if pods are ready
kubectl get pods -l app=my-app     # Are pods Running AND Ready?

# Step 2: Check endpoints (is the service selecting the right pods?)
kubectl get endpoints my-service
# If empty: label selector mismatch between Service and Pods

# Step 3: Verify labels match
kubectl get pods --show-labels
kubectl get service my-service -o yaml | grep selector

# Step 4: Check Service spec
kubectl describe service my-service
# Check port, targetPort, protocol

# Step 5: Test connectivity from inside cluster
kubectl run debug --image=nicolaka/netshoot -it --rm -- \
  curl http://my-service:80/health

# Step 6: Test DNS resolution
kubectl run debug --image=busybox -it --rm -- \
  nslookup my-service.default.svc.cluster.local
```

**Most common cause:** Label selector in Service doesn't match pod labels. Check both carefully.

---

### Q46. A node goes `NotReady`. What happens to pods on it?

**Answer:**

1. kubelet stops sending heartbeats (normally every 10s)
2. After **40 seconds**: API server marks node `NotReady`
3. Node controller starts a **5-minute eviction timer**
4. After **5 minutes**: Pods on that node marked `Unknown`, then evicted
5. Deployments and ReplicaSets reschedule the pods on other nodes
6. **StatefulSet pods** are NOT rescheduled automatically unless you force delete them (to prevent split-brain)

```bash
# Force delete stuck pod from dead node
kubectl delete pod my-pod --force --grace-period=0
```

---

### Q47. How do you debug an `OOMKilled` container?

**Answer:**

```bash
kubectl describe pod my-pod | grep -A5 "OOMKilled"
# Exit code 137 = OOM kill
kubectl top pods my-pod --containers
```

**Causes:**
- Memory limit too low → Increase `resources.limits.memory`
- Memory leak in application → Profile the app
- Unexpected load spike

**Fix:**
1. Increase `limits.memory` to match actual peak usage
2. Set `requests.memory` accurately (use metrics from `kubectl top`)
3. Ensure `requests != limits` for burstable QoS if the spike is temporary
4. Investigate memory leak if usage grows unboundedly

---

### Q48. A new deployment rolls out but pods keep failing their readiness probes. What do you do?

```bash
# Check rollout status
kubectl rollout status deployment/my-app

# Check probe configuration
kubectl describe pod <new-pod-name> | grep -A10 "Readiness"

# Check probe endpoint manually
kubectl exec -it <new-pod> -- curl localhost:8080/ready
# or
kubectl exec -it <new-pod> -- nc -zv localhost 8080

# If app is good but probe is wrong: update the probe
# If app is broken: rollback
kubectl rollout undo deployment/my-app
```

---

## 12. Advanced Topics

### Q49. What is etcd backup and restore?

```bash
# Backup
ETCDCTL_API=3 etcdctl snapshot save /backup/etcd-snapshot.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key

# Verify backup
etcdctl snapshot status /backup/etcd-snapshot.db

# Restore
etcdctl snapshot restore /backup/etcd-snapshot.db \
  --data-dir /var/lib/etcd-restored
```

**Best practice:** Automate with a CronJob. Store snapshots in S3/GCS. Test restores regularly.

---

### Q50. What are Admission Controllers?

**Answer:** Admission controllers intercept API requests AFTER authentication and authorization but BEFORE the object is persisted to etcd. Two types:

- **Mutating** — Can modify the request (e.g., auto-inject sidecar container, set default resource limits)
- **Validating** — Can approve or reject the request (e.g., deny if no resource limits set)

**Common built-in controllers:**
- `LimitRanger` — Sets default resource limits from LimitRange
- `ResourceQuota` — Enforces ResourceQuota
- `NamespaceLifecycle` — Prevents resources in terminating namespaces
- `PodSecurity` — Enforces Pod Security Standards

**Custom:**
- **OPA/Gatekeeper** — Policy as code (enforce no latest tag, require labels, etc.)
- **Kyverno** — Kubernetes-native policy engine (simpler than OPA)

---

### Q51. What is a CRD and Operator pattern?

**Answer:**

**CRD (Custom Resource Definition):** Extends the Kubernetes API with new resource types. Allows you to create resources like `kind: PostgreSQL` or `kind: RedisCluster`.

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: postgresqls.acid.zalan.do
spec:
  group: acid.zalan.do
  names:
    kind: postgresql
  scope: Namespaced
  versions:
    - name: v1
```

**Operator pattern:** A controller that watches a custom resource and automates complex, stateful application management (backups, failover, scaling, upgrades).

**Examples:** Prometheus Operator, Cert-Manager, Zalando Postgres Operator, ElasticSearch Operator.

Operators encode **Day-2 operations** (not just deployment, but ongoing management) into code.

---

### Q52. What is a Service Mesh? When would you use it?

**Answer:** A service mesh adds a sidecar proxy (Envoy/Linkerd2-proxy) to every pod. The proxy intercepts all network traffic, providing:

- **mTLS** — Automatic mutual TLS between all services (zero-trust security)
- **Observability** — Traffic metrics, distributed tracing, service topology maps
- **Traffic management** — Canary deployments, circuit breaking, retries, timeouts, traffic splitting
- **Load balancing** — More sophisticated algorithms than kube-proxy

**Popular:** Istio (Envoy sidecars), Linkerd (Rust-based, lighter), Cilium Service Mesh (eBPF, no sidecar).

**When to use:** Large organizations with many services where you need uniform security, observability, and traffic control without changing application code.

**Trade-off:** Adds latency (~1-5ms per hop), operational complexity, resource overhead.

---

### Q53. Explain the difference between `kubectl delete pod` and draining a node.

**Answer:**

`kubectl delete pod`: Deletes a specific pod. Deployment controller immediately creates a replacement (on any available node).

`kubectl drain node-1`:
1. `cordons` the node (marks unschedulable)
2. Evicts ALL pods gracefully (respecting PodDisruptionBudgets, preStop hooks, terminationGracePeriod)
3. If a pod is protected by PDB and evicting it would violate min available, drain waits or fails

Use drain before: node maintenance, OS upgrade, node replacement.

```bash
kubectl drain node-1 --ignore-daemonsets --delete-emptydir-data
# After maintenance:
kubectl uncordon node-1
```

---

### Q54. What is a PodDisruptionBudget?

**Answer:** PDB limits the disruption to a group of pods during **voluntary** disruptions (drains, rolling updates, evictions). It does NOT protect against involuntary disruptions (node hardware failure).

```yaml
spec:
  minAvailable: 2       # Keep at least 2 pods running
  # OR
  maxUnavailable: 1     # Allow at most 1 pod to be down
```

**Example:** App has 3 replicas. PDB `minAvailable: 2`. During drain, K8s will only evict 1 pod at a time (ensuring 2 are always up).

**Important:** Without PDB, a drain could evict all replicas of a Deployment simultaneously if they're on the same node.

---

### Q55. How does Kubernetes handle node failure in StatefulSets differently from Deployments?

**Answer:**

**Deployments:** When a node fails, pods are evicted and immediately rescheduled elsewhere. No data concerns because Deployments are stateless.

**StatefulSets:** Kubernetes does NOT automatically reschedule StatefulSet pods from a failed node.

**Why:** StatefulSet pods have stable identity and dedicated PVCs. If the node is just temporarily partitioned (not truly dead), rescheduling would cause two pods with the same identity to run simultaneously → data corruption (split-brain).

**To force reschedule a StatefulSet pod from a dead node:**
```bash
kubectl delete pod postgres-0 --force --grace-period=0
```
Then the StatefulSet controller creates a new `postgres-0` on a healthy node and attaches its PVC.

---

## 13. Quick-Fire Round

| Question | Answer |
|---|---|
| Default namespace | `default` |
| kubectl shorthand for deployments | `kubectl get deploy` |
| How many etcd members for HA? | 3 or 5 (odd number — Raft quorum) |
| What does `kubectl get all` show? | Pods, Deployments, ReplicaSets, Services, Jobs in current namespace |
| NodePort range | 30000-32767 |
| Pod CIDR default range | 10.244.0.0/16 (flannel), 192.168.0.0/16 (calico) |
| Default service CIDR | 10.96.0.0/12 |
| Exit code for OOM kill | 137 |
| Exit code for SIGKILL | 137 |
| Exit code for SIGTERM (if not caught) | 143 |
| What does cordon do? | Marks node unschedulable (existing pods stay, no new pods) |
| What does drain do? | Cordon + evict all pods gracefully |
| What does uncordon do? | Makes node schedulable again |
| Command to see pod resource usage | `kubectl top pods` |
| How to see pod YAML | `kubectl get pod my-pod -o yaml` |
| How to apply changes without restart for ConfigMap? | Mount as volume (auto-updates ~60s). Env vars need pod restart. |
| What is a Finalizer? | A marker that prevents resource deletion until cleanup logic completes |
| What generates EndpointSlice objects? | EndpointSlice Controller (part of kube-controller-manager) |
| Default terminationGracePeriodSeconds | 30 seconds |
| What is `kubelet --pod-manifest-path`? | Directory for static pods (used by control plane components) |
| Why are control plane pods running even without a scheduler? | They are static pods in `/etc/kubernetes/manifests/` |
| What is `kubectl diff` used for? | Shows difference between current cluster state and what would be applied |
| Storage class for no-provisioner | `local-storage` or `hostpath-provisioner` |
| How does HPA get metrics? | From Metrics Server (CPU/mem) or Prometheus Adapter (custom) |
| What is Horizontal vs Vertical scaling? | Horizontal = more pods; Vertical = bigger pods (more CPU/RAM) |
| `kubectl explain` | Shows documentation for any K8s resource field |
| Max pods per node (default) | 110 |
| What is `emptyDir`? | Temporary volume, lives as long as the pod, shared by containers in same pod |

---

### Scenario-Based Questions

**S1. You deploy a new version and users report 503 errors for 2 minutes. What went wrong?**
> Readiness probe not configured or too lenient. New pods started receiving traffic before app was ready. Fix: add proper readiness probe and ensure `maxUnavailable: 0` in rolling update strategy.

**S2. A pod has been running for weeks. Suddenly CPU spikes to limit and app slows down. How do you investigate?**
> `kubectl top pods` → identify pod. `kubectl top pods --containers` → which container. Check app logs for increased load. Check HPA if configured — did it not scale? Check if there's a traffic spike or a runaway goroutine/thread.

**S3. You need to deploy an app that stores session data in Redis. Redis must be available before the app starts. How?**
> Use an init container that polls Redis until it's ready: `until redis-cli -h redis ping; do sleep 2; done`. This blocks the main container from starting until Redis is reachable.

**S4. You have 3 replicas of a critical app. During cluster upgrade, all 3 land on nodes that get drained simultaneously. App goes down. How do you prevent this?**
> PodDisruptionBudget with `minAvailable: 2` (or `maxUnavailable: 1`). Also use `podAntiAffinity` to spread replicas across nodes so a single node drain doesn't take down most replicas.

**S5. An app needs to call the Kubernetes API from within a pod (e.g., watch ConfigMaps). How do you set this up securely?**
> Create a ServiceAccount. Create a Role with only the needed permissions (e.g., `get`/`watch` on ConfigMaps). Create a RoleBinding. Set `serviceAccountName` in the pod spec. The pod gets a token mounted at `/var/run/secrets/kubernetes.io/serviceaccount/token` automatically.

---

## 14. What Every K8s Engineer Must Know

### Architecture
- API server is the only component that talks to etcd. All others talk to API server.
- Every component runs a control loop: watch → compare → act
- kubelet is the node agent that makes pods actually run
- kube-proxy doesn't proxy traffic — it programs iptables rules

### Workloads
- Use Deployments for stateless, StatefulSets for stateful, DaemonSets for per-node agents
- Never run bare Pods in production
- Init containers: run to completion before main containers start
- Rolling update + readiness probes = zero-downtime deployments

### Networking
- Every pod gets a unique IP across the entire cluster (flat network)
- ClusterIP is a virtual IP that lives only in iptables — no process listens on it
- Services are stable — pod IPs change, service IPs don't
- CoreDNS provides `service.namespace.svc.cluster.local` resolution
- CNI plugins (Calico/Cilium) implement the actual pod networking

### Storage
- PVC = what you request. PV = what gets provisioned. StorageClass = how to provision.
- Access modes matter: EBS/GCP PD = RWO only. NFS/EFS = RWX.
- Reclaim policy: use `Retain` for databases, `Delete` for ephemeral storage

### Scheduling
- Requests = what you're guaranteed. Limits = the cap.
- Guaranteed QoS = requests == limits. BestEffort = no requests/limits set.
- Taints reject pods, tolerations allow pods onto tainted nodes.
- PDB protects against too much disruption during voluntary operations.

### Security
- RBAC = who can do what. Principle of least privilege.
- Secrets are base64 by default — encrypt etcd at rest.
- Never run containers as root if avoidable.
- NetworkPolicy requires CNI support (Calico/Cilium — yes, Flannel alone — no).

### Operations
- `kubectl drain` before node maintenance. `kubectl uncordon` after.
- `kubectl rollout undo` for immediate rollback.
- `kubectl describe` + `kubectl logs --previous` for debugging.
- Back up etcd. Test restores. This is how you restore a dead cluster.
- HPA scales replicas. VPA right-sizes resources. KEDA scales to zero.

### The Mental Model
```
Desired State (stored in etcd)
        ↕  reconciliation loop (controllers)
Actual State (what's running)

Every K8s feature is a controller watching for divergence and acting.
```

---

*"Understanding the reconciliation loop explains 80% of Kubernetes behavior. Everything else is configuration."*
