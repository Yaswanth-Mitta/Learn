# Prometheus & Grafana — The Complete Observability Guide

> **Goal:** After reading this, you should understand what Prometheus and Grafana are, how they work internally, how they're deployed in Kubernetes, how they scrape metrics from nodes/pods/apps, how alerts flow, and be able to answer **any** interview question on the topic.

---

## Table of Contents

1. [Why Observability? The 3 Pillars](#1-why-observability)
2. [What Is Prometheus?](#2-what-is-prometheus)
3. [What Is Grafana?](#3-what-is-grafana)
4. [Why Prometheus + Grafana Together?](#4-why-prometheus--grafana-together)
5. [Prometheus Architecture (Deep Dive)](#5-prometheus-architecture-deep-dive)
6. [The Pull Model — Why Prometheus Pulls Instead of Push](#6-the-pull-model)
7. [Prometheus Data Model & Metric Types](#7-prometheus-data-model--metric-types)
8. [PromQL — The Query Language](#8-promql--the-query-language)
9. [Storage Engine (TSDB) Internals](#9-storage-engine-tsdb-internals)
10. [Alertmanager](#10-alertmanager)
11. [Service Discovery](#11-service-discovery)
12. [Exporters (How Metrics Reach Prometheus)](#12-exporters)
13. [Grafana Architecture](#13-grafana-architecture)
14. [Prometheus + Grafana on Kubernetes — Full Setup](#14-prometheus--grafana-on-kubernetes)
15. [How K8s Node, Pod, and Cluster Metrics Are Collected](#15-how-k8s-metrics-are-collected)
16. [Recording Rules, Federation & Long‑Term Storage](#16-recording-rules-federation--long-term-storage)
17. [High Availability & Scaling Prometheus](#17-high-availability--scaling-prometheus)
18. [Security Best Practices](#18-security-best-practices)
19. [Common Real‑World Problems & Fixes](#19-common-realworld-problems--fixes)
20. [Interview Questions (with Answers)](#20-interview-questions)
21. [Cheat Sheet](#21-cheat-sheet)

---

## 1. Why Observability?

**Monitoring** tells you *something is wrong*. **Observability** tells you *why*.

The **3 pillars**:
| Pillar | What | Tool examples |
|--------|------|---------------|
| **Metrics** | Numeric measurements over time (CPU%, RPS, latency) | **Prometheus**, Datadog, CloudWatch |
| **Logs** | Discrete event records | Loki, ELK (Elasticsearch+Logstash+Kibana), Splunk |
| **Traces** | End‑to‑end request flow across services | Jaeger, Tempo, Zipkin |

Prometheus + Grafana primarily own **metrics** (and Grafana visualizes the other two via plugins).

---

## 2. What Is Prometheus?

> **Prometheus** is an open‑source, **pull‑based**, **time‑series** monitoring system originally built at SoundCloud (2012), now a CNCF graduated project (alongside Kubernetes).

**Core features:**
- Multi‑dimensional data model — metrics + labels.
- Powerful query language: **PromQL**.
- Built‑in **time‑series database (TSDB)** — no external DB needed.
- Pull model over HTTP — Prometheus *scrapes* targets.
- Service discovery for dynamic environments (K8s, EC2, Consul).
- Alertmanager for routing alerts (email, Slack, PagerDuty).
- Single binary, no dependencies → easy to run.

**What Prometheus is NOT:**
- ❌ Not for logs (use Loki/ELK).
- ❌ Not for traces (use Tempo/Jaeger).
- ❌ Not a long‑term archive out of the box (default retention 15 days).
- ❌ Not multi‑tenant (vanilla Prometheus). Use Cortex/Mimir/Thanos.
- ❌ Not for billing/audit (eventual consistency).

---

## 3. What Is Grafana?

> **Grafana** is an open‑source **visualization and dashboarding** platform. It connects to many data sources (Prometheus, Loki, Tempo, Elasticsearch, MySQL, CloudWatch, etc.) and renders dashboards, alerts, and explorable panels.

**Core features:**
- Pluggable data sources (50+).
- Dashboards with panels (graphs, tables, heatmaps, gauges).
- Variables / templating → one dashboard works across clusters, namespaces, etc.
- Alerts (Grafana‑native or read from Prometheus).
- User auth, teams, folders, RBAC.
- Open‑source core + paid Grafana Cloud.

**What Grafana does NOT do:**
- ❌ It does **not collect or store** metrics — it only reads from data sources.
- ❌ It does not run rules (Prometheus does).

---

## 4. Why Prometheus + Grafana Together?

| Job | Done by |
|-----|---------|
| Scrape metrics | Prometheus |
| Store metrics | Prometheus TSDB |
| Query metrics (PromQL) | Prometheus |
| Evaluate alert rules | Prometheus |
| Route/notify alerts | Alertmanager |
| Beautiful dashboards | **Grafana** |
| Mix metrics + logs + traces in one UI | **Grafana** |

Prometheus has a built‑in basic UI (`http://prom:9090`) for ad‑hoc PromQL queries — but it's ugly and lacks dashboards. Grafana is the standard UI.

> **Together:** Prometheus is the *brain* (collect + store + query + alert). Grafana is the *face* (visualize + correlate).

---

## 5. Prometheus Architecture (Deep Dive)

```
                    ┌────────────────────────────────────────────┐
                    │            Prometheus Server               │
                    │                                            │
   Service          │   ┌────────────┐    ┌─────────────────┐    │
   Discovery ─────▶ │   │  Retrieval │───▶│  Storage (TSDB) │    │
   (K8s API,        │   │  (scraper) │    │  local disk     │    │
    Consul, EC2)    │   └────────────┘    └────────┬────────┘    │
                    │          ▲                   │             │
                    │          │                   ▼             │
                    │   /metrics endpoints   ┌────────────┐      │
                    │   on targets           │  PromQL    │◀──── HTTP API
                    │                        │  engine    │      │
                    │                        └─────┬──────┘      │
                    │                              │             │
                    │                        ┌─────▼──────┐      │
                    │                        │ Rule eval  │      │
                    │                        │ (alerts +  │      │
                    │                        │  recording)│      │
                    │                        └─────┬──────┘      │
                    └──────────────────────────────┼─────────────┘
                                                   │ fires
                                                   ▼
                                            ┌─────────────┐
                                            │ Alertmanager│──▶ Slack/Email/PagerDuty
                                            └─────────────┘
                            ▲
                            │ reads (PromQL)
                            │
                       ┌────┴─────┐
                       │ Grafana  │
                       └──────────┘
```

**Components inside Prometheus:**
| Component | Role |
|-----------|------|
| **Retrieval** | Scrapes `/metrics` endpoints on a schedule |
| **TSDB** | Time‑series database on local disk (chunks + WAL) |
| **PromQL engine** | Executes queries |
| **Rules manager** | Evaluates alerting & recording rules |
| **HTTP server** | Exposes UI + API on :9090 |
| **Service discovery** | Finds targets dynamically |

**Companion services (separate binaries):**
- **Alertmanager** — receives, dedupes, groups, routes alerts.
- **Exporters** — translate non‑native systems into `/metrics`.
- **Pushgateway** — accepts pushed metrics from short‑lived jobs.

---

## 6. The Pull Model

> **Q (always asked):** Why does Prometheus pull, not push?

| Pull advantages | Why it matters |
|----------------|----------------|
| Health of the target is implicit | If scrape fails → target is down → instant `up=0` signal |
| Easy to run multiple Prometheus servers scraping the same target | HA without coordination |
| Centralized config | Operators control scrape intervals, no per‑service config |
| Targets stay simple | Just expose `/metrics`; no auth tokens / endpoints to manage |
| No "thundering herd" on receivers | Prometheus paces itself |
| Easy debugging | `curl http://app:8080/metrics` and you see exactly what Prom sees |

| Pull disadvantages | Mitigation |
|--------------------|------------|
| Doesn't work for batch jobs that finish before Prom scrapes | **Pushgateway** |
| Hard with NAT / firewalls | Reverse tunnels / Pushgateway / Prometheus near targets |
| Hard with very short‑lived jobs | Pushgateway |

> **Bottom line:** Pull is right for **long‑running services**; Pushgateway covers the edge cases.

---

## 7. Prometheus Data Model & Metric Types

A time series is identified by a **metric name** + **labels**:

```
http_requests_total{method="GET", status="200", handler="/api/users"}  1287  @ 1717245600
http_requests_total{method="GET", status="500", handler="/api/users"}     4  @ 1717245600
```

Same metric name, different label sets = different time series.

### 4 Metric Types

| Type | Use | Example |
|------|-----|---------|
| **Counter** | Monotonically increasing (resets to 0 only on restart) | `http_requests_total`, `errors_total` |
| **Gauge** | Goes up and down | `memory_used_bytes`, `temperature_celsius`, `queue_depth` |
| **Histogram** | Samples observations into pre‑defined buckets + sum + count | Latency, request size |
| **Summary** | Like histogram but computes quantiles client‑side | Latency (when you need exact quantiles per instance) |

**Counter vs Gauge — most common interview trap:**
- Counter: always use `rate()` or `increase()` to get a meaningful per‑second value.
- Gauge: query directly.

**Histogram vs Summary:**
| | Histogram | Summary |
|---|-----------|---------|
| Where quantile is computed | Server (Prometheus, via `histogram_quantile()`) | Client |
| Can aggregate across instances? | ✅ Yes | ❌ No (averaging quantiles is invalid) |
| Cost | More buckets = more series | Cheaper storage but more client CPU |
| Modern default | ✅ Histogram (use it) | Avoid unless you specifically need client‑side quantiles |

---

## 8. PromQL — The Query Language

### Basic selectors
```promql
http_requests_total                                  # all series of this metric
http_requests_total{status="500"}                    # filter by label
http_requests_total{status=~"5.."}                   # regex
http_requests_total{status!="200"}                   # negative match
```

### Range vectors (for rates over time)
```promql
http_requests_total[5m]            # values in last 5 minutes
```

### Common functions
```promql
rate(http_requests_total[5m])                        # per-second rate over 5m
increase(http_requests_total[1h])                    # total added in 1h
sum by (status)(rate(http_requests_total[5m]))       # group by label
histogram_quantile(0.99,
  sum by (le)(rate(http_request_duration_seconds_bucket[5m]))   # p99 latency
)
```

### Real‑world cheat sheet

```promql
# CPU usage % per node
100 - (avg by (instance)(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Memory used %
(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100

# Disk filling — predict 4h ahead
predict_linear(node_filesystem_avail_bytes{mountpoint="/"}[6h], 4*3600) < 0

# Pod restart count in last hour
increase(kube_pod_container_status_restarts_total[1h]) > 0

# Request error rate %
sum(rate(http_requests_total{status=~"5.."}[5m]))
/ sum(rate(http_requests_total[5m])) * 100

# Top 5 slowest endpoints (p95)
topk(5, histogram_quantile(0.95,
  sum by (le, handler)(rate(http_request_duration_seconds_bucket[5m]))
))
```

### Aggregation operators
`sum`, `avg`, `min`, `max`, `count`, `topk`, `bottomk`, `quantile` — with `by(...)` or `without(...)`.

---

## 9. Storage Engine (TSDB) Internals

Prometheus stores data in its own **embedded TSDB** on local disk.

```
data/
├── 01HKJX...   <- 2h block (immutable)
│   ├── chunks/
│   ├── index
│   ├── meta.json
│   └── tombstones
├── 01HKJY...
├── wal/        <- write-ahead log (recent samples not yet in a block)
└── chunks_head/
```

**Write path:**
1. Sample arrives → appended to in‑memory **head block** + WAL (durability).
2. Every 2 hours → head block is flushed as a new on‑disk block.
3. Compactor merges small blocks into bigger ones over time.

**Compression:** Prometheus uses **delta‑of‑delta** + **XOR** encoding (Facebook Gorilla paper). Avg ~1.3 bytes per sample on disk — extremely efficient.

**Retention:** default `--storage.tsdb.retention.time=15d`. Beyond that → use remote storage (Thanos / Mimir / VictoriaMetrics).

**Cardinality** is the killer:
- Cardinality = number of unique label combinations.
- A label like `user_id` with 1M values × 50 metrics = **50M time series** → OOM.
- **Rule:** label values should be **bounded** (status codes, methods, regions) — never high‑cardinality (user IDs, request IDs, traces).

---

## 10. Alertmanager

Prometheus *evaluates* alert rules; **Alertmanager** *delivers* them.

```yaml
# prometheus.yml — alert rule
groups:
- name: api.rules
  rules:
  - alert: HighErrorRate
    expr: sum(rate(http_requests_total{status=~"5.."}[5m])) 
        / sum(rate(http_requests_total[5m])) > 0.05
    for: 10m                       # must be true for 10m
    labels:
      severity: critical
    annotations:
      summary: "Error rate >5% on {{ $labels.service }}"
      runbook: "https://wiki/runbooks/high-error-rate"
```

Alertmanager features:
- **Grouping** — combine related alerts into one notification.
- **Inhibition** — suppress alert A if alert B is firing (e.g., suppress "high error rate" when "service down" is firing).
- **Silencing** — temporarily mute (during deploys/maintenance).
- **Routing tree** — send by team/severity to Slack/PagerDuty/email.
- **HA** — run ≥2 instances in a mesh; they coordinate to dedupe notifications.

---

## 11. Service Discovery

In static config, you list targets. In dynamic environments (K8s), targets come and go.

```yaml
scrape_configs:
- job_name: kubernetes-pods
  kubernetes_sd_configs:
  - role: pod
  relabel_configs:
  - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
    action: keep
    regex: "true"
  - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_port]
    action: replace
    target_label: __address__
```

Supported SDs: **kubernetes, ec2, gce, azure, consul, dns, file, eureka, openstack, lightsail, marathon, zookeeper, …**

**Relabeling** is how you filter/rename labels from SD output → final scrape config. Most powerful and most confusing Prometheus feature.

---

## 12. Exporters

Most systems don't natively expose `/metrics`. Exporters bridge them.

| Exporter | Exposes | Where it runs |
|----------|---------|---------------|
| **node_exporter** | Linux/Mac host metrics (CPU, mem, disk, net) | DaemonSet on every K8s node |
| **kube-state-metrics** | K8s object state (pods, deployments, jobs) | Deployment in cluster |
| **cAdvisor** | Container CPU/mem/IO — built into **kubelet** | Every node (no separate install) |
| **blackbox_exporter** | Probe HTTP/TCP/DNS endpoints | Deployment |
| **mysqld_exporter / postgres_exporter** | DB metrics | Sidecar or standalone |
| **redis_exporter / kafka_exporter** | Their respective systems | Standalone |
| **nginx-exporter** | Nginx | Sidecar |
| **jmx_exporter** | Java apps via JMX | Java agent |

Your own apps → use **client libraries** (Go, Java, Python, Node, .NET) to expose `/metrics`.

```go
// Go example
import "github.com/prometheus/client_golang/prometheus/promhttp"
http.Handle("/metrics", promhttp.Handler())
```

---

## 13. Grafana Architecture

```
   Browser
      │
      ▼
  ┌──────────────────────────────┐
  │  Grafana Server (Go)         │
  │  ┌────────┐  ┌────────────┐  │
  │  │ HTTP   │─▶│ Dashboard  │  │
  │  │ API    │  │ engine     │  │
  │  └────┬───┘  └─────┬──────┘  │
  │       │            │         │
  │       ▼            ▼         │
  │  ┌────────────────────────┐  │
  │  │ Datasource plugins     │──┼──▶ Prometheus, Loki, Tempo,
  │  │ (proxy or browser)     │  │     Elastic, MySQL, etc.
  │  └────────────────────────┘  │
  │           │                  │
  │           ▼                  │
  │   SQLite / MySQL / Postgres  │  ← Grafana's own metadata (dashboards, users)
  └──────────────────────────────┘
```

- Grafana stores **dashboards + users + orgs** in its own DB (SQLite by default; Postgres/MySQL in production).
- Datasource calls go through Grafana (server proxy) → Prometheus HTTP API → PromQL.
- Dashboards are **JSON** (versionable in Git).

### Key Grafana concepts
- **Data Source** — Prometheus, Loki, etc.
- **Dashboard** — collection of panels.
- **Panel** — one visualization with its own query.
- **Variable** — dropdown values (cluster, namespace) that templatize queries.
- **Annotation** — markers on graphs (e.g., deploy events).
- **Alert (Grafana Unified Alerting)** — define alerts in Grafana UI; can target any data source.

---

## 14. Prometheus + Grafana on Kubernetes

In K8s, **don't install components one by one**. Use the **kube-prometheus-stack** Helm chart — it bundles:

- Prometheus Operator
- Prometheus
- Alertmanager
- Grafana
- node-exporter (DaemonSet)
- kube-state-metrics
- Pre‑built dashboards and alert rules for K8s

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace
```

What this creates:

```
namespace: monitoring
├── deploy/prometheus-operator             (controller)
├── statefulset/prometheus-monitoring-...  (Prometheus pods with PVC)
├── statefulset/alertmanager-monitoring... (Alertmanager pods)
├── deploy/grafana                          (Grafana pod)
├── daemonset/node-exporter                 (one per node)
└── deploy/kube-state-metrics
```

### Prometheus Operator — Why It Matters
Managing Prometheus config (`prometheus.yml`) by hand in K8s is painful. The **Operator** introduces Custom Resources (CRDs):

| CRD | Purpose |
|-----|---------|
| `Prometheus` | Spec for a Prometheus instance |
| `Alertmanager` | Spec for Alertmanager |
| `ServiceMonitor` | "Scrape this Service" — replaces static scrape configs |
| `PodMonitor` | "Scrape these Pods" directly |
| `PrometheusRule` | Alert/recording rules as a K8s object |
| `Probe` | Black‑box probe targets |

Example `ServiceMonitor`:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: my-app
  namespace: monitoring
  labels:
    release: monitoring         # must match Prometheus selector
spec:
  selector:
    matchLabels:
      app: my-app
  namespaceSelector:
    matchNames: [default]
  endpoints:
  - port: http-metrics          # named port on the Service
    interval: 15s
    path: /metrics
```

The Operator watches `ServiceMonitor` objects and rebuilds Prometheus's scrape config automatically. **You never edit `prometheus.yml` by hand.**

---

## 15. How K8s Metrics Are Collected

```
                       ┌──────────────── Prometheus ────────────────┐
                       │ scrapes every 15s the following targets:    │
                       └────────┬──────────────┬──────────────┬──────┘
                                │              │              │
                ┌───────────────┘              │              └──────────────┐
                ▼                              ▼                             ▼
   ┌──────────────────────┐   ┌──────────────────────────┐   ┌──────────────────────────┐
   │ node-exporter (DS)   │   │ kubelet:10250/metrics    │   │ kube-state-metrics       │
   │ on each node         │   │   /metrics/cadvisor      │   │ (Deployment)             │
   │                      │   │   /metrics/resource      │   │                          │
   │ Host: CPU, mem, disk,│   │ Container CPU/mem/IO     │   │ Object state:            │
   │ network, filesystem  │   │ (from cAdvisor in        │   │ Pod phase, restarts,     │
   │                      │   │  kubelet)                │   │ Deployment replicas,     │
   │                      │   │                          │   │ Job/CronJob status, etc. │
   └──────────────────────┘   └──────────────────────────┘   └──────────────────────────┘

   Plus:
   ┌──────────────────────┐   ┌──────────────────────────┐
   │ API server :443      │   │ Your app pods            │
   │ /metrics (controlPlane│   │ /metrics via             │
   │  metrics)            │   │ ServiceMonitor/PodMonitor│
   └──────────────────────┘   └──────────────────────────┘
```

### Who reports what?

| Layer | Component | Metrics it exposes |
|-------|-----------|--------------------|
| **Node (host)** | `node-exporter` | CPU, load, memory, disk I/O, network, filesystem |
| **Container runtime** | `cAdvisor` (inside `kubelet`) | Per‑container CPU/mem/network/IO |
| **K8s objects** | `kube-state-metrics` | `kube_pod_status_phase`, `kube_deployment_status_replicas`, `kube_node_status_condition`, etc. |
| **Control plane** | `kube-apiserver`, `kube-scheduler`, `kube-controller-manager`, `etcd` | Their own `/metrics` |
| **Kubelet itself** | `kubelet` | Volume mounts, runtime ops, image pulls |
| **Application** | Your code (Prometheus client lib) | Business metrics, request counts, latency |

### So when you ask: *"How do I see CPU of a node in Grafana?"*
1. `node-exporter` runs as DaemonSet → exposes `:9100/metrics` with `node_cpu_seconds_total`.
2. A `ServiceMonitor` tells Prometheus to scrape it every 15s.
3. Prometheus stores it.
4. Grafana queries Prometheus with PromQL:
   ```promql
   100 - (avg by (instance)(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
   ```
5. The pre‑built **Node Exporter Full** dashboard (ID 1860) shows it visually.

### Useful pre‑built dashboard IDs

| Dashboard | ID |
|-----------|----|
| Node Exporter Full | 1860 |
| Kubernetes Cluster | 7249 |
| Kubernetes Pods | 6417 |
| Kubernetes Deployment | 8588 |
| K8s API Server | 12006 |

Import in Grafana → Dashboards → Import → enter ID.

---

## 16. Recording Rules, Federation & Long‑Term Storage

### Recording Rules
Pre‑compute expensive PromQL queries and store the result as a new series.

```yaml
groups:
- name: api.recording
  interval: 30s
  rules:
  - record: job:http_requests:rate5m
    expr: sum by (job)(rate(http_requests_total[5m]))
```

Now dashboards query `job:http_requests:rate5m` instead of running the heavy aggregation every refresh.

### Federation
Hierarchical scraping: a "global" Prometheus scrapes aggregated metrics from "regional" Prometheuses via `/federate`. Used to centralize across clusters/DCs. (Largely superseded by Thanos/Mimir.)

### Long‑Term Storage
Vanilla Prometheus = 15‑day local disk. For longer:

| Solution | What it does |
|----------|--------------|
| **Thanos** | Sidecars ship 2h blocks to S3; query layer fans out across them. Most popular. |
| **Cortex / Grafana Mimir** | Horizontally scalable, multi‑tenant. Mimir = modern Cortex. |
| **VictoriaMetrics** | Drop‑in TSDB, way more efficient on disk and CPU. Single binary, easy ops. |
| **Remote write** to TimescaleDB / InfluxDB | Older approach. |

**Choosing:** Single team / small? Thanos. Many tenants / very large? Mimir or VictoriaMetrics.

---

## 17. High Availability & Scaling Prometheus

### HA Prometheus
Run **two identical Prometheus servers** scraping the same targets.
- They don't talk to each other.
- Grafana queries either (load‑balanced).
- Alertmanager dedupes the alerts (which is why you need the **Alertmanager cluster** at ≥2 instances in mesh mode).

```
                 ┌─ Prometheus-A ─┐
   targets ─────▶                  ├──▶ Alertmanager cluster ──▶ Slack
                 └─ Prometheus-B ─┘
                          ▲
                          │
                       Grafana
```

### Sharding
At thousands of targets, a single Prom can't keep up. Shard by **target hash**:
- N Prom instances; each scrapes `hash(target) mod N`.
- Aggregator (Thanos Query / Mimir) fans out queries.

### Capacity rules of thumb
- 1 Prometheus instance: comfortable up to ~1–2M active time series.
- Memory: roughly 3 KB per active series.
- 100M samples ingested → ~130MB on disk after compression.

---

## 18. Security Best Practices

- **Don't expose `/metrics` publicly.** Network policies / mTLS / auth proxy.
- **Auth on Prometheus UI and API** — Prom has *no auth*; put it behind oauth2‑proxy or ingress with basic auth.
- **Grafana** — enforce SSO/SAML/OAuth, disable anonymous, set strong admin password, enable HTTPS.
- **Don't put secrets in labels** — they're stored forever and visible in scrape responses.
- **Limit cardinality** — review with `topk(10, count by (__name__)({__name__=~".+"}))`.
- **Rate‑limit ingestion** in remote‑write paths (Mimir/Cortex have built‑in limits).
- **RBAC for ServiceMonitor** — limit who can create scrape configs (they can hit internal endpoints).

---

## 19. Common Real‑World Problems & Fixes

| Problem | Likely cause | Fix |
|---------|--------------|-----|
| Prometheus pod OOM‑killed | Cardinality explosion (a label like `request_id`) | Find offending metric: `topk(10, count by (__name__)({__name__=~".+"}))`; drop bad labels via `metric_relabel_configs` |
| Scrape failures `up=0` | Network, wrong port, wrong path, TLS | `kubectl exec -it prom-pod -- wget -O- http://target:port/metrics` |
| Grafana shows "No Data" | Wrong datasource, wrong namespace label, time range too short | Run query in Prom UI first; check labels |
| Alert never fires | `for:` window too long, expression wrong, Alertmanager route wrong | Check `ALERTS` series in Prom UI |
| Disk filling up on Prometheus | Retention too long for cardinality; no compaction headroom | Tune retention, move to remote storage |
| Counter "drops" suddenly | Pod restart resets counter to 0; `rate()` handles this — but `increase()` over restart boundary may undercount | Use `rate()` not raw diff |
| `histogram_quantile` returns weird high values | Buckets too coarse, or aggregating without `le` | Always `sum by (le, ...)` before histogram_quantile |
| Multi‑cluster — dashboards mix data | No `cluster` label | Add `external_labels: { cluster: prod-east }` in each Prom |

---

## 20. Interview Questions

### Basics

**1. What is Prometheus?**
Open‑source, pull‑based, time‑series monitoring + alerting system. CNCF graduated. Stores numeric metrics + labels, queried with PromQL.

**2. Why pull and not push?**
Health‑check is implicit (failed scrape = `up=0`); easy HA (run two Proms); simpler targets; centralized config. Pushgateway covers short‑lived jobs.

**3. Counter vs Gauge?**
Counter only increases (resets on restart) — use with `rate()`. Gauge goes up/down — query directly.

**4. Histogram vs Summary?**
Histogram = server‑side quantile (aggregatable across instances). Summary = client‑side quantile (cannot be averaged across instances). Use histograms by default.

**5. What is cardinality and why does it matter?**
Unique label‑value combinations per metric. High cardinality (e.g., `user_id` label) explodes memory and disk. Keep label values bounded.

**6. What's a recording rule?**
Pre‑computed PromQL stored as a new series, used to speed up dashboards.

**7. What is Alertmanager?**
Separate component that receives alerts from Prometheus, groups/dedupes/inhibits/silences them, and routes to notifiers (Slack, PagerDuty, email).

**8. What's the default retention? How to extend?**
15 days local. Extend via remote_write to Thanos / Mimir / VictoriaMetrics for long‑term S3‑backed storage.

### Architecture

**9. Walk me through a metric's journey from a Go app to a Grafana panel.**
- App uses `prometheus/client_golang`, exposes `/metrics`.
- ServiceMonitor selects the Service; Prometheus Operator generates scrape config.
- Prometheus scrapes every 15s, appends to head block + WAL.
- After 2h, head flushed as an immutable block.
- Grafana sends PromQL via HTTP API → Prometheus PromQL engine queries blocks + head → returns matrix.
- Grafana renders.

**10. How does Prometheus achieve HA?**
Two identical instances scrape the same targets independently. Alertmanager in cluster mode dedupes. Grafana load‑balances between Proms.

**11. How would you scale Prometheus to 10M series?**
Either VictoriaMetrics single‑node (handles 10M comfortably), or shard Prometheus by `hashmod` and aggregate via Thanos/Mimir.

**12. What happens during a Prometheus restart? Do we lose data?**
No — the WAL is replayed on startup. Recent in‑memory head is reconstructed.

### Kubernetes

**13. How do you monitor a Kubernetes cluster end‑to‑end?**
Install kube‑prometheus‑stack → node‑exporter (host), cAdvisor (containers, via kubelet), kube‑state‑metrics (object state), control plane endpoints, app `/metrics`. Visualize with Grafana dashboards 1860, 7249, 6417.

**14. Difference between cAdvisor and node‑exporter?**
- `cAdvisor` (in kubelet): per‑container resource usage (CPU/mem/network).
- `node‑exporter`: host‑level (CPU per core, RAM, disk, network device, filesystem).
They're complementary.

**15. Difference between metrics‑server and Prometheus?**
- `metrics-server`: lightweight, in‑memory, only current CPU/mem per pod/node — powers `kubectl top` and HPA. **No history.**
- Prometheus: full historical TSDB, custom metrics, alerts, dashboards.

**16. What is kube‑state‑metrics? Why separate from metrics‑server?**
KSM exposes the *state* of K8s objects (e.g., "this deployment has 3 desired / 2 ready"). Metrics‑server reports *resource usage*. Different jobs.

**17. What is a ServiceMonitor?**
A CRD from the Prometheus Operator that says "scrape this set of K8s Services." The operator translates it into scrape config.

**18. How does the Prometheus Operator work?**
Watches CRDs (`Prometheus`, `Alertmanager`, `ServiceMonitor`, `PrometheusRule`) and reconciles the actual Prometheus/Alertmanager StatefulSets, ConfigMaps, and rule files.

**19. How would you set up auto‑scaling pods based on a custom Prometheus metric?**
Install Prometheus Adapter → exposes Prometheus queries as Kubernetes custom metrics API → HPA with `type: Pods` or `type: External` referencing the metric.

**20. How do you know if a node is unhealthy from Prometheus?**
`up{job="node-exporter"} == 0` or `kube_node_status_condition{condition="Ready",status="true"} == 0`. Alert with `for: 5m`.

### PromQL

**21. Write a PromQL to get the p95 latency per endpoint.**
```promql
histogram_quantile(0.95,
  sum by (le, handler)(rate(http_request_duration_seconds_bucket[5m]))
)
```

**22. Why `rate()` and not raw counter difference?**
`rate()` handles counter resets (pod restart) and returns per‑second average over the window. Raw subtraction would go negative on resets.

**23. Difference between `rate()` and `irate()`?**
- `rate()`: average over the window — smoother, good for alerts.
- `irate()`: instantaneous (last 2 samples) — spikier, good for fast‑moving graphs.

**24. What does `up` metric mean?**
A built‑in metric per scraped target. `1` = scrape succeeded, `0` = scrape failed. Foundation of all "service down" alerts.

### Operational

**25. What's the difference between `for:` in an alert and the evaluation interval?**
- `evaluation_interval` (global) = how often Prom evaluates rules.
- `for:` in a rule = the alert must remain true for this duration before firing. Reduces flapping.

**26. How do you silence alerts during a deploy?**
Create a silence in Alertmanager UI/API with matching labels and a TTL. Or use inhibition rules.

**27. What's a PromQL "subquery"?**
Inner range query inside an outer one, e.g., `max_over_time( rate(x[5m])[1h:1m] )`. Useful but expensive — avoid in dashboards.

**28. How would you debug a Prometheus OOM?**
- Check active series: `prometheus_tsdb_head_series`.
- Find top metrics by cardinality.
- Look for label sets with unbounded values (request IDs, user IDs, paths with IDs in them).
- Drop them with `metric_relabel_configs` or fix the app.

**29. Pushgateway — when to use it?**
Short‑lived batch jobs (CronJobs, CI pipelines) that finish before Prometheus can scrape them. They push the final metric value to Pushgateway, which Prometheus then scrapes. **Don't use it for long‑running services.**

**30. Grafana — how do dashboard variables work?**
A variable runs a query against the datasource (e.g., `label_values(kube_namespace_labels, namespace)`), producing a dropdown. Panels reference it as `$namespace`, making one dashboard reusable.

### Scenario

**31. Latency went up at 14:00. Walk me through investigation.**
1. Open API dashboard → confirm latency spike, identify which endpoint.
2. Check error rate at the same time.
3. Cross‑reference with deploy annotations (did we ship at 14:00?).
4. Drill into node/pod CPU + memory.
5. Check downstream: DB latency, cache hit ratio, external API latency.
6. Logs (Loki) and traces (Tempo) from Grafana to pinpoint the slow span.

**32. We're paying too much for Prometheus storage. What do you do?**
- Audit cardinality, drop unused labels/metrics.
- Reduce scrape interval where 1s precision isn't needed.
- Move long‑term storage to S3 via Thanos/Mimir (cheap).
- Consider VictoriaMetrics — typically 7×+ less disk for same data.

**33. You added a new label `customer_id` and Prom OOM'd. What happened and how do you recover?**
Cardinality exploded (one series per customer per metric). Recover by:
1. Drop the label via `metric_relabel_configs: action: labeldrop`.
2. Restart Prom; old data still bad — let retention age it out or wipe TSDB.
3. Future fix: aggregate per‑customer in your app and only expose top‑N or bucketed values.

---

## 21. Cheat Sheet

```
PROMETHEUS = scrape + store + query + alert  (single binary, pull model)
GRAFANA    = visualize (no storage)

DATA MODEL: metric_name{label="value", ...}  value  @ timestamp
TYPES:      Counter | Gauge | Histogram | Summary

K8S SETUP:  helm install kube-prometheus-stack
            -> Prometheus + Alertmanager + Grafana + node-exporter + KSM

K8S METRICS SOURCES:
  node-exporter        -> host CPU/mem/disk/net
  cAdvisor (kubelet)   -> per-container usage
  kube-state-metrics   -> K8s object state
  app /metrics         -> business metrics

SCRAPE:     ServiceMonitor / PodMonitor CRDs (managed by Operator)

QUERY:      PromQL
  Counter -> rate()/increase()
  Latency -> histogram_quantile(0.99, sum by (le)(rate(..._bucket[5m])))
  CPU%    -> 100 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m]))*100

ALERTING:   Prom evaluates rule -> Alertmanager groups/dedupes/routes

HA:         2 Prom + Alertmanager cluster
LONG-TERM:  Thanos / Mimir / VictoriaMetrics
SCALE:      Shard by hashmod; aggregate via Thanos Query

GOTCHAS:
  - High cardinality kills Prometheus
  - Always rate() on counters
  - Don't put secrets/IDs in labels
  - Grafana doesn't store metrics — Prom does
  - kube-state-metrics ≠ metrics-server
```

---

### You now know:
- What Prometheus and Grafana are, and how they fit together.
- The architecture, pull model, data model, TSDB internals, and PromQL.
- How they're deployed in Kubernetes via the Operator + kube‑prometheus‑stack.
- How node, pod, cluster, control‑plane, and app metrics are collected.
- HA, scaling, long‑term storage, security, common failures.
- 30+ interview questions with crisp answers.

If you can answer §20 fluently and read a dashboard in §15 without thinking, you're ready for any 1–3 year backend / DevOps / SRE interview on observability.
