# Docker — Complete Concepts Guide
### Internals, Architecture, Everything End-to-End

> **Instructor's Note:** This guide teaches Docker from the ground up — starting with *why* Docker exists, then *how* it works internally, then *how* to use every feature correctly. After this you will understand Docker, not just memorize commands.

---

## Table of Contents

1. [Why Docker Exists — The Problem It Solves](#1-why-docker-exists)
2. [Docker Architecture — Internals](#2-docker-architecture--internals)
3. [Linux Primitives — What Docker Is Built On](#3-linux-primitives--what-docker-is-built-on)
4. [Images — Layered Filesystem](#4-images--layered-filesystem)
5. [Dockerfile — Writing & Best Practices](#5-dockerfile--writing--best-practices)
6. [Containers — Lifecycle & Internals](#6-containers--lifecycle--internals)
7. [Networking](#7-networking)
8. [Volumes & Storage](#8-volumes--storage)
9. [Docker Compose](#9-docker-compose)
10. [Container Registry](#10-container-registry)
11. [Multi-Stage Builds](#11-multi-stage-builds)
12. [Security](#12-security)
13. [Resource Limits & cgroups](#13-resource-limits--cgroups)
14. [Docker in Production — Patterns](#14-docker-in-production--patterns)
15. [Docker vs Virtual Machines](#15-docker-vs-virtual-machines)
16. [Quick Reference](#16-quick-reference)

---

## 1. Why Docker Exists

### The Problem Before Docker

```
Developer's laptop:        "It works on my machine!"
Staging server:            App crashes
Production server:         Different OS, different library versions
Colleague's machine:       Missing dependency, wrong Python version
```

Every deployment was a manual ritual:
- Install runtime (Node 16? 18?)
- Install exact library versions
- Set environment variables
- Hope the OS matches

### Docker's Solution

Package the **application + all its dependencies + runtime + configuration** into a single portable unit called a **container**. The container runs identically everywhere Docker is installed.

```mermaid
graph LR
    subgraph "Without Docker"
        Dev["Dev Machine\n(Node 18, Ubuntu)"] -->|"works"| A[" "]
        Prod["Prod Server\n(Node 16, CentOS)"] -->|"crashes"| B[" "]
    end

    subgraph "With Docker"
        Image["Docker Image\n(App + Node 18 + Ubuntu + deps)"]
        Image -->|"identical"| DevD["Dev Machine"]
        Image -->|"identical"| StagingD["Staging"]
        Image -->|"identical"| ProdD["Production"]
    end
```

### Key Benefits

| Benefit | Explanation |
|---|---|
| **Portability** | Same image runs on any OS with Docker installed |
| **Isolation** | Containers don't interfere with each other or the host |
| **Speed** | Starts in milliseconds (vs minutes for VMs) |
| **Efficiency** | Share OS kernel — less overhead than VMs |
| **Reproducibility** | Dockerfile is code — version-controllable |
| **Scalability** | Spin up 100 identical containers in seconds |

---

## 2. Docker Architecture — Internals

```mermaid
graph TD
    subgraph "Docker Client (CLI)"
        CLI["docker build / run / pull\ndocker compose up"]
    end

    subgraph "Docker Host"
        Daemon["Docker Daemon\n(dockerd)\n[REST API server]"]

        subgraph "containerd"
            CT["Container Runtime\n(containerd)"]
            Shim["containerd-shim\n(per container process)"]
        end

        subgraph "runc"
            RunC["runc\n(OCI runtime — creates container)"]
        end

        subgraph "Containers Running"
            C1["Container 1\n(nginx)"]
            C2["Container 2\n(postgres)"]
        end
    end

    subgraph "Registry"
        Reg["Docker Hub /\nECR / GCR"]
    end

    CLI -- "REST API (unix socket)" --> Daemon
    Daemon -- "manages" --> CT
    CT --> Shim
    Shim --> RunC
    RunC --> C1
    RunC --> C2
    Daemon -- "push/pull images" --> Reg

    style Daemon fill:#1a73e8,color:#fff
    style CT fill:#0d7a0d,color:#fff
    style RunC fill:#b8460b,color:#fff
```

### Component Breakdown

#### Docker Client (`docker` CLI)
- What you type: `docker run`, `docker build`
- Communicates with the daemon via REST API over a Unix socket (`/var/run/docker.sock`)
- Can connect to remote Docker daemons too

#### Docker Daemon (`dockerd`)
- The long-running background service
- Manages: images, containers, networks, volumes
- Listens on Unix socket (local) or TCP socket (remote/TLS)
- Delegates container execution to containerd

#### containerd
- Industry-standard container runtime (CNCF project)
- Manages the complete container lifecycle: image pull, storage, execution, networking
- Docker extracted this as a separate project — Kubernetes also uses containerd directly

#### containerd-shim
- One shim process per container
- Allows `dockerd`/`containerd` to restart without killing running containers
- The container's parent process — when shim is killed, container dies

#### runc
- The actual OCI (Open Container Initiative) runtime
- Creates the container using Linux kernel features (namespaces + cgroups)
- Short-lived: runs, creates container, exits — shim takes over

### Request Flow: `docker run nginx`

```
docker CLI
  → REST API call to dockerd (/var/run/docker.sock)
  → dockerd checks local image cache (does nginx image exist?)
  → if not: pulls layers from Docker Hub
  → dockerd calls containerd: create container
  → containerd calls runc: create namespaces + cgroups
  → runc: create root filesystem, configure network
  → runc: exec nginx process, exit
  → containerd-shim: becomes parent of nginx process
  → nginx is running in isolated container
```

---

## 3. Linux Primitives — What Docker Is Built On

Docker is **not magic** — it uses existing Linux kernel features. Understanding these explains how isolation works.

### 3.1 Namespaces (Isolation)

Namespaces limit what a process can **see**.

```mermaid
graph TD
    Host["Linux Host"]
    subgraph "Container 1 Namespaces"
        PID1["PID namespace\n(sees PID 1 = nginx\nnot host's PID 1)"]
        Net1["Network namespace\n(has own eth0\nown IP address)"]
        MNT1["Mount namespace\n(sees own filesystem\nnot host /etc)"]
        UTS1["UTS namespace\n(has own hostname)"]
        IPC1["IPC namespace\n(isolated shared memory)"]
        USR1["User namespace\n(UID mapping)"]
    end

    subgraph "Container 2 Namespaces"
        PID2["PID namespace\n(sees PID 1 = python)"]
        Net2["Network namespace\n(different IP)"]
        MNT2["Mount namespace\n(different filesystem)"]
    end

    Host --> PID1
    Host --> Net1
    Host --> MNT1
    Host --> PID2
    Host --> Net2
    Host --> MNT2
```

| Namespace | Isolates | Effect |
|---|---|---|
| `pid` | Process IDs | Container's PID 1 is its first process (not host's init) |
| `net` | Network interfaces, routes, ports | Each container has its own IP, ports |
| `mnt` | Mount points, filesystems | Container sees its own root filesystem |
| `uts` | Hostname, domain name | Container has its own hostname |
| `ipc` | Inter-process communication | Isolated shared memory, semaphores |
| `user` | User/Group IDs | UID 0 inside container ≠ UID 0 on host |
| `cgroup` | cgroup root | Container can't see host's cgroups |

### 3.2 cgroups (Resource Limits)

cgroups (control groups) limit what a process can **use**.

```
Without cgroups:
  Container can use 100% CPU and all RAM → starves other containers

With cgroups:
  Container 1: max 2 CPU cores, max 512 MB RAM
  Container 2: max 1 CPU core, max 256 MB RAM
  Host: always has reserved capacity for critical processes

cgroup subsystems:
  cpu     → CPU time allocation, CPU pinning
  memory  → RAM limit, swap limit, OOM killer behavior
  blkio   → Disk I/O bandwidth limits
  net_cls → Network traffic class tags
  pids    → Maximum number of processes
```

### 3.3 Union Filesystem (OverlayFS)

Enables Docker's layered image system.

```mermaid
graph BT
    Base["Layer 0: Ubuntu base\n(read-only)"]
    L1["Layer 1: apt-get install python\n(read-only)"]
    L2["Layer 2: COPY app.py\n(read-only)"]
    L3["Layer 3: RUN pip install\n(read-only)"]
    RW["Container Layer\n(read-write, ephemeral)"]

    Base --> L1 --> L2 --> L3 --> RW
    style RW fill:#b8460b,color:#fff
    style Base fill:#555,color:#fff
```

```
OverlayFS mounts:
  lowerdir:  image layers (read-only, stacked)
  upperdir:  container's writable layer
  workdir:   OverlayFS internal use
  merged:    what the container sees (unified view)

When a container reads a file:
  → Check upperdir (container layer) first
  → If not there: look in lower layers (image layers)
  → Show the merged result

When a container writes a file:
  → Copy the file from lowerdir to upperdir (copy-on-write)
  → Write change to upperdir
  → Image layer is NEVER modified

When the container is deleted:
  → upperdir is discarded
  → lowerdir (image layers) remain untouched
```

**This is why containers are fast and images are shared efficiently.**

---

## 4. Images — Layered Filesystem

### What Is a Docker Image?

An image is a **read-only, ordered stack of filesystem layers** plus metadata (environment variables, exposed ports, default command).

```mermaid
graph BT
    L0["Layer 0 (Image ID: sha256:abc)\nDebian Slim 12 base\n77 MB"]
    L1["Layer 1 (Image ID: sha256:def)\napt-get install python3\n120 MB"]
    L2["Layer 2 (Image ID: sha256:ghi)\nCOPY requirements.txt\n1 KB"]
    L3["Layer 3 (Image ID: sha256:jkl)\npip install -r requirements.txt\n45 MB"]
    L4["Layer 4 (Image ID: sha256:mno)\nCOPY app.py\n5 KB"]

    L0 --> L1 --> L2 --> L3 --> L4

    style L0 fill:#555,color:#fff
    style L1 fill:#444,color:#fff
    style L2 fill:#333,color:#fff
    style L3 fill:#222,color:#fff
    style L4 fill:#111,color:#fff
```

### Layer Sharing Between Images

```
Image A (nginx):
  Layer 1: Ubuntu base (sha256:aaa)  ← shared
  Layer 2: nginx install

Image B (python-app):
  Layer 1: Ubuntu base (sha256:aaa)  ← same layer! Not downloaded twice
  Layer 2: python install
  Layer 3: app files

On disk, Ubuntu base layer is stored ONCE and shared between both images.
Docker Hub pull only downloads layers you don't already have.
```

### Image Naming & Tags

```
REGISTRY/NAMESPACE/REPOSITORY:TAG

Examples:
  nginx                           → docker.io/library/nginx:latest
  python:3.12-slim                → docker.io/library/python:3.12-slim
  mycompany/my-app:v1.2.3         → docker.io/mycompany/my-app:v1.2.3
  gcr.io/my-project/api:v1.0.0    → GCP Container Registry
  123456789.dkr.ecr.us-east-1.amazonaws.com/my-app:latest → AWS ECR
```

### Image Digest vs Tag

```
Tag (mutable):   nginx:latest     → can point to different image over time
Digest (immutable): nginx@sha256:abc123...  → always same exact image

For production:  pin to digest for reproducibility
  FROM python:3.12-slim@sha256:b54e0a...
```

### Useful Image Commands

```bash
docker image ls                    # List local images
docker image pull nginx:alpine     # Pull from registry
docker image inspect nginx:alpine  # Full metadata JSON
docker image history nginx:alpine  # Show all layers and commands
docker image rm nginx:alpine       # Remove local image
docker image prune                 # Remove dangling images
docker image prune -a              # Remove all unused images
```

---

## 5. Dockerfile — Writing & Best Practices

A Dockerfile is the **recipe** to build an image — a series of instructions, each creating a new layer.

### All Dockerfile Instructions

```dockerfile
# ─────────────────────────────────────────
# FROM — Base image (MUST be first instruction)
# ─────────────────────────────────────────
FROM python:3.12-slim

# ─────────────────────────────────────────
# ARG — Build-time variable (not available in running container)
# ─────────────────────────────────────────
ARG APP_VERSION=1.0.0
ARG BUILD_ENV=production

# ─────────────────────────────────────────
# ENV — Environment variable (available in container)
# ─────────────────────────────────────────
ENV APP_ENV=production \
    PORT=8080 \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

# ─────────────────────────────────────────
# LABEL — Metadata (doesn't create new layer)
# ─────────────────────────────────────────
LABEL maintainer="team@company.com" \
      version="${APP_VERSION}" \
      description="My Python App"

# ─────────────────────────────────────────
# WORKDIR — Set working directory (creates if not exists)
# ─────────────────────────────────────────
WORKDIR /app

# ─────────────────────────────────────────
# COPY — Copy files from build context to image
# ─────────────────────────────────────────
COPY requirements.txt .
# COPY src/ ./src/
# COPY --chown=appuser:appuser app.py .   ← set file ownership

# ─────────────────────────────────────────
# ADD — Like COPY but also: unpacks .tar.gz, fetches URLs
# (Prefer COPY unless you specifically need ADD's extras)
# ─────────────────────────────────────────
# ADD https://example.com/config.tar.gz /tmp/

# ─────────────────────────────────────────
# RUN — Execute command in a new layer (build time)
# ─────────────────────────────────────────
RUN pip install --no-cache-dir -r requirements.txt

# ─────────────────────────────────────────
# COPY the actual app AFTER installing deps (cache optimization!)
# ─────────────────────────────────────────
COPY . .

# ─────────────────────────────────────────
# USER — Switch to non-root user (security!)
# ─────────────────────────────────────────
RUN addgroup --system appgroup && adduser --system --ingroup appgroup appuser
USER appuser

# ─────────────────────────────────────────
# EXPOSE — Document which port the container listens on
# (Does NOT actually publish the port — just documentation)
# ─────────────────────────────────────────
EXPOSE 8080

# ─────────────────────────────────────────
# VOLUME — Declare a mount point (anonymous volume)
# ─────────────────────────────────────────
VOLUME ["/app/data"]

# ─────────────────────────────────────────
# HEALTHCHECK — How Docker tests container health
# ─────────────────────────────────────────
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8080/health || exit 1

# ─────────────────────────────────────────
# ENTRYPOINT — The main command (not overridden by docker run args)
# CMD args are appended to ENTRYPOINT
# ─────────────────────────────────────────
ENTRYPOINT ["python"]

# ─────────────────────────────────────────
# CMD — Default arguments to ENTRYPOINT (overridden by docker run args)
# If no ENTRYPOINT, CMD is the command
# ─────────────────────────────────────────
CMD ["app.py"]
# Combined: executes → python app.py
```

### ENTRYPOINT vs CMD — The Critical Distinction

```
CMD only:
  CMD ["nginx", "-g", "daemon off;"]
  docker run myimage              → runs nginx -g "daemon off;"
  docker run myimage bash         → runs bash (CMD completely replaced)

ENTRYPOINT only:
  ENTRYPOINT ["python"]
  docker run myimage              → runs python (with no args)
  docker run myimage app.py       → runs python app.py

ENTRYPOINT + CMD (most flexible):
  ENTRYPOINT ["python"]
  CMD ["app.py"]
  docker run myimage              → runs python app.py
  docker run myimage other.py     → runs python other.py (CMD replaced)
  docker run --entrypoint bash myimage  → runs bash (ENTRYPOINT replaced)

Shell form vs Exec form:
  Shell form: CMD python app.py          → /bin/sh -c "python app.py"
                                            signals not forwarded properly
  Exec form:  CMD ["python", "app.py"]   → python app.py directly
                                            signals forwarded (preferred)
```

### Layer Caching — How to Write Efficient Dockerfiles

```mermaid
graph LR
    subgraph "❌ Bad — Rebuilds deps on every code change"
        B1["FROM python:3.12"] --> B2["COPY . ."] --> B3["RUN pip install"] --> B4["CMD python app.py"]
    end

    subgraph "✅ Good — Dependencies cached"
        G1["FROM python:3.12"] --> G2["COPY requirements.txt ."] --> G3["RUN pip install"] --> G4["COPY . ."] --> G5["CMD python app.py"]
    end
```

```
Docker caches each layer. A layer is invalidated when:
  1. The instruction itself changes
  2. Any preceding layer changes
  3. Files being COPY'd change (Docker checksums source files)

COPY requirements.txt .          ← Only invalidated if requirements.txt changes
RUN pip install ...               ← Only re-runs if requirements.txt changed
COPY . .                          ← Invalidated whenever ANY file changes
                                     But pip install above is already cached!

Result: pip install only re-runs when dependencies change, not on every code edit.
This turns a 2-minute build into a 5-second build for code-only changes.
```

### .dockerignore

Like `.gitignore` — prevents files from being sent to the build context.

```
# .dockerignore
.git/
.gitignore
node_modules/
__pycache__/
*.pyc
.env
.env.*
*.log
tests/
docs/
README.md
Dockerfile
.dockerignore
.DS_Store
coverage/
dist/
build/
```

**Why it matters:** The entire build context is sent to the Docker daemon before build starts. A large `node_modules/` (500MB) sent every build = slow.

### Best Practices Summary

```
✅ Use specific base image tags (python:3.12-slim NOT python:latest)
✅ Use slim/alpine variants to minimize image size
✅ Copy deps file first, install, THEN copy app code (cache optimization)
✅ Combine RUN commands with && to reduce layers
✅ Clean up in same RUN layer (apt-get clean, rm -rf /var/lib/apt/lists/*)
✅ Run as non-root user (USER instruction)
✅ Use multi-stage builds to separate build and runtime
✅ Set WORKDIR (don't rely on default /)
✅ Use HEALTHCHECK
✅ Use exec form (["cmd"]) not shell form for CMD/ENTRYPOINT
✅ Pin base image digest for reproducibility in production
✅ Always have .dockerignore

❌ Don't store secrets in Dockerfile (they end up in image layers forever)
❌ Don't run as root unless absolutely necessary
❌ Don't use ADD when COPY is sufficient
❌ Don't install debugging tools in production images
```

### Combining RUN Commands

```dockerfile
# ❌ Bad — 3 separate layers
RUN apt-get update
RUN apt-get install -y curl wget
RUN rm -rf /var/lib/apt/lists/*

# ✅ Good — 1 layer, cleanup included
RUN apt-get update && \
    apt-get install -y --no-install-recommends curl wget && \
    rm -rf /var/lib/apt/lists/*
```

---

## 6. Containers — Lifecycle & Internals

### Container Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Created : docker create
    Created --> Running : docker start
    Running --> Paused : docker pause
    Paused --> Running : docker unpause
    Running --> Stopped : docker stop (SIGTERM → SIGKILL after grace period)
    Running --> Stopped : process exits (exit code 0 or non-zero)
    Running --> Dead : docker kill (SIGKILL immediate)
    Stopped --> Running : docker start
    Stopped --> [*] : docker rm
    Dead --> [*] : docker rm
    Created --> [*] : docker rm
```

### Key Container Commands

```bash
# Create and start (most common)
docker run -d --name my-nginx -p 8080:80 nginx

# Flags explained:
# -d              → detached mode (background)
# --name          → assign a name
# -p 8080:80      → map host port 8080 to container port 80
# -e KEY=value    → set environment variable
# -v /host:/container → bind mount volume
# --rm            → auto-remove container when it exits
# --network       → connect to specific network
# --memory 512m   → limit RAM
# --cpus 1.5      → limit CPU

# Lifecycle
docker start my-nginx          # Start a stopped container
docker stop my-nginx           # Graceful stop (SIGTERM, then SIGKILL after 10s)
docker kill my-nginx           # Immediate kill (SIGKILL)
docker restart my-nginx        # Stop + start
docker pause my-nginx          # Freeze (SIGSTOP)
docker unpause my-nginx        # Unfreeze

# Inspect running container
docker ps                      # List running containers
docker ps -a                   # List all containers (including stopped)
docker inspect my-nginx        # Full metadata JSON
docker logs my-nginx           # View stdout/stderr
docker logs -f my-nginx        # Follow logs (tail -f)
docker logs --tail 100 my-nginx

# Execute commands inside running container
docker exec -it my-nginx bash          # Interactive shell
docker exec my-nginx nginx -t          # Non-interactive command
docker exec -it -u root my-nginx bash  # As root

# Copy files
docker cp my-nginx:/etc/nginx/nginx.conf ./nginx.conf  # Container → host
docker cp ./config.conf my-nginx:/etc/nginx/           # Host → container

# Stats
docker stats my-nginx          # Live CPU/memory/network metrics
docker top my-nginx            # Processes inside container

# Cleanup
docker rm my-nginx             # Remove stopped container
docker rm -f my-nginx          # Force remove running container
docker container prune         # Remove all stopped containers
```

### Container vs Image

```
Image:     Read-only template.  Like a class definition in OOP.
Container: Running instance.    Like an object created from a class.

Multiple containers from same image:
  docker run nginx  → Container 1 (gets writable layer, own IP, own PID space)
  docker run nginx  → Container 2 (separate writable layer, different IP)
  docker run nginx  → Container 3 (separate writable layer, different IP)
  All 3 share the same nginx image layers on disk → disk efficient
```

### What Happens When a Container Starts

```
1. Docker daemon creates namespaces (pid, net, mnt, uts, ipc)
2. runc sets up cgroups (CPU, memory limits)
3. OverlayFS mounts image layers + creates writable layer on top
4. Network interface created (veth pair: container eth0 ↔ host docker0 bridge)
5. IP address assigned (DHCP from Docker's subnet)
6. Entrypoint / CMD process started as PID 1 inside container

Total time: ~100-500 milliseconds
```

### PID 1 in Containers — Critical Concept

```
In Linux, PID 1 is init/systemd — handles orphan processes and signals.
In a container, YOUR application becomes PID 1.

Problem: Most apps don't handle SIGTERM → SIGKILL forwarding properly
         Zombie processes from child processes not reaped

Solution 1: Use tini as init system
  ENTRYPOINT ["/usr/bin/tini", "--", "python", "app.py"]
  docker run --init nginx   ← Docker's built-in init

Solution 2: Properly handle signals in your application
  import signal
  signal.signal(signal.SIGTERM, lambda *_: shutdown())
```

---

## 7. Networking

### Docker Networking Architecture

```mermaid
graph TD
    subgraph "Host Machine"
        HostNIC["Host NIC\n(eth0: 192.168.1.100)"]

        subgraph "Docker Bridge: docker0 (172.17.0.1)"
            Veth1["veth pair"]
            Veth2["veth pair"]
            Veth3["veth pair"]
        end

        C1["Container 1\n(eth0: 172.17.0.2)\nnginx:80"]
        C2["Container 2\n(eth0: 172.17.0.3)\napp:8080"]
        C3["Container 3\n(eth0: 172.17.0.4)\ndb:5432"]

        NAT["iptables NAT\n(port mapping)"]
    end

    Internet["Internet"] --> HostNIC
    HostNIC --> NAT
    NAT --> Veth1 --> C1
    Veth2 --> C2
    Veth3 --> C3
    C1 <--> Veth1
    C2 <--> Veth2
    C3 <--> Veth3
    style HostNIC fill:#1a73e8,color:#fff
    style NAT fill:#b8460b,color:#fff
```

### Network Drivers

#### Bridge (Default)

```
Private internal network created on the Docker host.
Containers on same bridge can communicate by IP.
User-defined bridges also support DNS (container name → IP).

docker network create my-network
docker run --network my-network --name api app:latest
docker run --network my-network --name db postgres:15

→ Container "api" can reach "db" at hostname "db"
→ DNS resolution built-in for user-defined bridges
→ Default bridge (docker0) does NOT support DNS by container name
```

#### Host

```
Container shares the host's network stack entirely.
No network namespace — container IS on the host network.
Port 80 in container = port 80 on host (no -p needed).

docker run --network host nginx

Pros:  Lowest latency (no network virtualization overhead)
Cons:  No isolation — port conflicts, security risk
Use:   Performance-critical apps, host-level monitoring agents
```

#### None

```
No network interface (except loopback lo).
Complete network isolation.

docker run --network none my-secure-app

Use: Batch jobs that don't need network access, security-sensitive containers
```

#### Overlay

```
Multi-host networking — connects containers across different Docker hosts.
Used by Docker Swarm and Kubernetes (partially).
Uses VXLAN tunneling to overlay virtual network over physical network.

docker network create --driver overlay my-swarm-network

Use: Distributed applications, Docker Swarm
```

#### Macvlan

```
Assigns a MAC address to container — appears as physical device on network.
Container gets IP from the same subnet as physical network.

Use: Legacy apps that need to be on physical network, network appliances
```

### Port Mapping

```
docker run -p 8080:80 nginx
          ↑host ↑container

Traffic flow:
  Browser → host:8080
  iptables NAT → container:80
  Response: container:80 → iptables NAT → browser

docker run -p 127.0.0.1:8080:80 nginx  ← only bind on localhost
docker run -p 80 nginx                  ← random host port assigned
docker run -P nginx                     ← publish all EXPOSE'd ports randomly
```

### Container DNS

```
User-defined bridge networks have automatic DNS:
  Container name → Container IP
  Service discovery within Docker Compose uses this

/etc/resolv.conf inside container:
  nameserver 127.0.0.11     ← Docker's embedded DNS resolver
  options ndots:0

This DNS resolver handles:
  "db"            → resolves to container "db"'s IP on same network
  "google.com"    → forwards to host's DNS
```

### Network Commands

```bash
docker network ls                          # List networks
docker network create my-net               # Create bridge network
docker network create --driver overlay my-overlay
docker network inspect my-net             # Inspect network (IPs, containers)
docker network connect my-net container1  # Connect running container to network
docker network disconnect my-net container1
docker network rm my-net
docker network prune                       # Remove all unused networks
```

---

## 8. Volumes & Storage

Containers are **ephemeral** — all data in the writable layer is lost when the container is removed. Volumes solve this.

```mermaid
graph TD
    subgraph "Storage Options"
        A["Docker Volume\n(managed by Docker\n/var/lib/docker/volumes/)"]
        B["Bind Mount\n(specific host path)"]
        C["tmpfs Mount\n(RAM — not persisted)"]
    end

    subgraph "Container"
        CT["Container Filesystem\n(/data, /app/uploads, etc.)"]
    end

    A --> CT
    B --> CT
    C --> CT

    style A fill:#0d7a0d,color:#fff
    style B fill:#1a73e8,color:#fff
    style C fill:#b8460b,color:#fff
```

### Docker Volumes (Recommended)

```bash
# Create named volume
docker volume create my-data

# Use volume in container
docker run -v my-data:/app/data postgres:15
# or (preferred syntax):
docker run --mount type=volume,source=my-data,target=/app/data postgres:15

# Volume is stored at: /var/lib/docker/volumes/my-data/_data
# NOT at a user-specified path — Docker manages it

# Volume commands
docker volume ls
docker volume inspect my-data
docker volume rm my-data
docker volume prune           # Remove unused volumes
```

**When to use Docker Volumes:**
- Database data (PostgreSQL, MySQL)
- Application state that must survive container restarts
- Sharing data between containers
- Production environments (portable, Docker manages backup)

### Bind Mounts

```bash
# Map specific host path to container path
docker run -v /host/path:/container/path nginx
docker run --mount type=bind,source=/host/path,target=/container/path nginx

# Common uses
docker run -v $(pwd):/app node:18 npm test         # Dev: live code reload
docker run -v /var/log/myapp:/app/logs myapp        # Share logs with host
docker run -v /etc/ssl/certs:/etc/ssl/certs:ro nginx # Read-only config
```

**When to use Bind Mounts:**
- Local development (mount source code for live reloading)
- Config files from host
- Sharing host files with container

### tmpfs Mounts

```bash
docker run --mount type=tmpfs,target=/tmp,tmpfs-size=100m myapp
```

**When to use tmpfs:**
- Sensitive data that must NOT persist (secrets, temp tokens)
- High-speed scratch space (RAM-backed, very fast)
- Non-sensitive temporary files

### Volume vs Bind Mount vs tmpfs

| | Docker Volume | Bind Mount | tmpfs |
|---|---|---|---|
| **Location** | Docker manages `/var/lib/docker/volumes/` | Any host path | RAM |
| **Portability** | High (works same on any host) | Low (path must exist on host) | N/A |
| **Performance** | High | High on Linux, lower on Mac/Win | Fastest |
| **Persistence** | Yes (until `docker volume rm`) | Yes (host file persists) | No (RAM, lost on restart) |
| **Use Case** | Production DB data, shared state | Dev: live code, config files | Secrets, temp scratch space |

### Volume Sharing Between Containers

```bash
docker volume create shared-data

docker run -d --name writer -v shared-data:/data writer-app
docker run -d --name reader -v shared-data:/data:ro reader-app
# reader has read-only access to same volume
```

---

## 9. Docker Compose

Docker Compose defines and runs **multi-container applications** using a YAML file.

### Docker Compose Architecture

```mermaid
graph TD
    ComposeFile["docker-compose.yaml"]
    ComposeFile --> WebSvc["Service: web\n(Flask app)"]
    ComposeFile --> DdSvc["Service: db\n(PostgreSQL)"]
    ComposeFile --> RedisSvc["Service: redis\n(Redis)"]
    ComposeFile --> WorkerSvc["Service: worker\n(Celery)"]
    ComposeFile --> Net["Network: app-network\n(all services connected)"]
    ComposeFile --> Vol["Volume: postgres-data"]

    WebSvc --> Net
    DdSvc --> Net
    RedisSvc --> Net
    WorkerSvc --> Net
    DdSvc --> Vol

    style ComposeFile fill:#1a73e8,color:#fff
    style Net fill:#0d7a0d,color:#fff
```

### Complete docker-compose.yaml Example

```yaml
version: "3.9"

services:
  # ─────────────────── Web Application ───────────────────
  web:
    build:
      context: .
      dockerfile: Dockerfile
      args:
        - APP_VERSION=1.0.0
    image: my-app:latest
    container_name: my-web
    ports:
      - "8080:8080"
    environment:
      - DATABASE_URL=postgresql://user:password@db:5432/mydb
      - REDIS_URL=redis://redis:6379
    env_file:
      - .env.production        # Load from file (don't commit secrets!)
    depends_on:
      db:
        condition: service_healthy   # Wait until DB is healthy
      redis:
        condition: service_started
    volumes:
      - ./uploads:/app/uploads      # Bind mount for uploads
      - app-logs:/app/logs          # Named volume for logs
    networks:
      - app-network
    restart: unless-stopped         # Restart policy
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 512M
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

  # ─────────────────── PostgreSQL Database ───────────────────
  db:
    image: postgres:15-alpine
    container_name: my-db
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
      POSTGRES_DB: mydb
    volumes:
      - postgres-data:/var/lib/postgresql/data    # Persist DB data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql  # Auto-run on init
    networks:
      - app-network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U user -d mydb"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped

  # ─────────────────── Redis Cache ───────────────────
  redis:
    image: redis:7-alpine
    container_name: my-redis
    command: redis-server --appendonly yes --requirepass myredispassword
    volumes:
      - redis-data:/data
    networks:
      - app-network
    restart: unless-stopped

  # ─────────────────── Background Worker ───────────────────
  worker:
    build: .
    command: celery -A app.celery worker --loglevel=info
    environment:
      - DATABASE_URL=postgresql://user:password@db:5432/mydb
      - REDIS_URL=redis://:myredispassword@redis:6379
    depends_on:
      - db
      - redis
    networks:
      - app-network
    restart: unless-stopped
    deploy:
      replicas: 2     # Run 2 worker instances

  # ─────────────────── Nginx Reverse Proxy ───────────────────
  nginx:
    image: nginx:alpine
    container_name: my-nginx
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./ssl:/etc/nginx/ssl:ro
    depends_on:
      - web
    networks:
      - app-network
    restart: unless-stopped

# ─────────────────── Named Volumes ───────────────────
volumes:
  postgres-data:
    driver: local
  redis-data:
    driver: local
  app-logs:
    driver: local

# ─────────────────── Networks ───────────────────
networks:
  app-network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.28.0.0/16
```

### Docker Compose Commands

```bash
docker compose up                      # Start all services (foreground)
docker compose up -d                   # Start in background (detached)
docker compose up --build              # Rebuild images before starting
docker compose up web                  # Start only 'web' service

docker compose down                    # Stop and remove containers + networks
docker compose down -v                 # Also remove volumes (careful!)

docker compose ps                      # List service status
docker compose logs                    # View all logs
docker compose logs -f web             # Follow web service logs
docker compose logs --tail 50

docker compose exec web bash          # Shell into running web service
docker compose exec db psql -U user mydb

docker compose build                   # Build all services
docker compose build web               # Build specific service

docker compose scale worker=5          # Scale worker to 5 replicas
# OR in v3: docker compose up --scale worker=5

docker compose pull                    # Pull latest images
docker compose restart web             # Restart a service
docker compose stop                    # Stop without removing containers
docker compose start                   # Start stopped containers
docker compose run web python manage.py migrate   # One-off command
```

### Depends_on and Health Checks

```yaml
# depends_on with condition (recommended)
web:
  depends_on:
    db:
      condition: service_healthy    # Wait for DB healthcheck to pass
    redis:
      condition: service_started    # Just wait for it to start (no healthcheck)

# Without conditions, depends_on only waits for container to START
# NOT for the service to be ready — use healthcheck + condition!
```

### Override Files

```bash
# Default: loads docker-compose.yaml
# Override: docker-compose.override.yaml is auto-loaded

docker-compose.yaml           # Base config (production-ready)
docker-compose.override.yaml  # Dev overrides (auto-merged)
docker-compose.prod.yaml      # Production overrides (explicit)

# Usage:
docker compose up                                    # base + override (dev)
docker compose -f docker-compose.yaml \
               -f docker-compose.prod.yaml up        # base + prod
```

---

## 10. Container Registry

A registry stores and distributes Docker images.

```mermaid
graph LR
    Dev["Developer\n(docker build)"]
    Registry["Container Registry\n(Docker Hub / ECR / GCR)"]
    CI["CI/CD Pipeline\n(GitHub Actions)"]
    K8s["Kubernetes / Server\n(docker pull)"]

    Dev -- "docker push" --> Registry
    CI -- "docker push" --> Registry
    Registry -- "docker pull" --> K8s
    style Registry fill:#1a73e8,color:#fff
```

### Registry Workflow

```bash
# Authenticate
docker login                             # Docker Hub
docker login ghcr.io                     # GitHub Container Registry
docker login 123456789.dkr.ecr.us-east-1.amazonaws.com  # AWS ECR

# Build and tag for registry
docker build -t myapp:latest .
docker tag myapp:latest myusername/myapp:latest
docker tag myapp:latest myusername/myapp:v1.2.3

# Push
docker push myusername/myapp:latest
docker push myusername/myapp:v1.2.3

# Pull
docker pull myusername/myapp:v1.2.3

# Tag naming convention for ECR:
docker tag myapp:latest 123456789.dkr.ecr.us-east-1.amazonaws.com/my-repo:v1.0
docker push 123456789.dkr.ecr.us-east-1.amazonaws.com/my-repo:v1.0
```

### Registry Options

| Registry | Best For | Cost | Features |
|---|---|---|---|
| **Docker Hub** | Public images, open source | Free (with limits) | Automated builds, webhooks |
| **AWS ECR** | AWS deployments | Pay per GB stored | IAM auth, vulnerability scanning |
| **GCP Artifact Registry** | GCP deployments | Pay per GB | Fine-grained IAM |
| **GitHub GHCR** | GitHub-integrated projects | Free for public, included with GH | CI/CD integration |
| **Harbor** | Self-hosted | Free (self-hosted) | RBAC, vulnerability scanning, replication |

---

## 11. Multi-Stage Builds

Produce small production images by separating build environment from runtime.

### The Problem Without Multi-Stage

```dockerfile
# ❌ Single stage — build tools end up in production image
FROM node:18
WORKDIR /app
COPY package*.json ./
RUN npm install                    # 200 MB of dev dependencies
COPY . .
RUN npm run build                  # Build TypeScript
CMD ["node", "dist/server.js"]
# Final image: ~1 GB (includes npm, TypeScript, webpack, source maps, dev deps)
```

### Multi-Stage Build Solution

```dockerfile
# ✅ Stage 1: BUILD (has all tools, throws away after build)
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci                         # install ALL deps including devDependencies
COPY . .
RUN npm run build                  # compile TypeScript → dist/
RUN npm prune --omit=dev           # remove devDependencies


# ✅ Stage 2: PRODUCTION (only runtime needed)
FROM node:18-alpine AS production
WORKDIR /app

# Copy only what's needed from builder stage
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json .

# Run as non-root
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser

EXPOSE 3000
HEALTHCHECK --interval=30s CMD wget -qO- http://localhost:3000/health || exit 1
CMD ["node", "dist/server.js"]

# Final image: ~180 MB (vs 1 GB) — 5x smaller!
```

### Go Application (Extreme Size Reduction)

```dockerfile
# Stage 1: Build — needs Go compiler
FROM golang:1.22-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-w -s" -o server .
#   CGO_ENABLED=0 → static binary, no C dependencies
#   -ldflags="-w -s" → strip debug symbols


# Stage 2: Runtime — scratch (empty!) or distroless
FROM scratch AS production
# No OS at all! Only the statically compiled binary.
COPY --from=builder /app/server /server
# Copy SSL certs if making HTTPS calls
COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
EXPOSE 8080
ENTRYPOINT ["/server"]

# Final image: 10-20 MB (vs 1+ GB with full Go image)
```

### Python Multi-Stage Build

```dockerfile
# Stage 1: Build wheels
FROM python:3.12-slim AS builder
WORKDIR /app
RUN pip install --upgrade pip
COPY requirements.txt .
RUN pip wheel --no-cache-dir --wheel-dir /wheels -r requirements.txt


# Stage 2: Production
FROM python:3.12-slim AS production
WORKDIR /app
COPY --from=builder /wheels /wheels
RUN pip install --no-cache --no-index /wheels/* && rm -rf /wheels
COPY . .
RUN addgroup --system app && adduser --system --ingroup app appuser
USER appuser
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

## 12. Security

### Run as Non-Root User

```dockerfile
# ❌ Default: runs as root (UID 0) — huge security risk
FROM python:3.12-slim
COPY app.py .
CMD ["python", "app.py"]

# ✅ Create and use non-root user
FROM python:3.12-slim
WORKDIR /app
RUN addgroup --system appgroup && \
    adduser --system --ingroup appgroup --no-create-home appuser
COPY --chown=appuser:appgroup app.py .
USER appuser
CMD ["python", "app.py"]
```

### Read-Only Filesystem

```bash
docker run --read-only --tmpfs /tmp my-app
# Container filesystem is read-only
# /tmp is writable (in-memory tmpfs) for temp files
```

### No New Privileges

```bash
docker run --security-opt no-new-privileges my-app
# Prevents privilege escalation via setuid/setgid binaries
```

### Limit Capabilities

```bash
# Drop ALL Linux capabilities, add only what's needed
docker run --cap-drop=ALL --cap-add=NET_BIND_SERVICE nginx
# NET_BIND_SERVICE: allow binding to port < 1024

Common capabilities:
  CHOWN:           change file ownership
  NET_BIND_SERVICE: bind to privileged ports (< 1024)
  SETUID/SETGID:   change process user/group
  SYS_ADMIN:       many things — avoid this!
```

### Secrets Management

```bash
# ❌ Never hardcode secrets in Dockerfile (persists in image layers!)
ENV DB_PASSWORD=mysecretpassword

# ✅ Use environment variables at runtime
docker run -e DB_PASSWORD=$DB_PASSWORD myapp

# ✅ Use Docker Secrets (Docker Swarm)
docker secret create db_password ./password.txt
docker service create --secret db_password myapp
# Secret available at /run/secrets/db_password inside container

# ✅ Use secret mount (BuildKit) for build-time secrets
# (Secret not stored in image layers)
RUN --mount=type=secret,id=pip_token \
    pip install --extra-index-url https://$(cat /run/secrets/pip_token)@...
```

### Image Scanning

```bash
# Scan image for known vulnerabilities
docker scout cves my-image:latest         # Docker Scout
trivy image my-image:latest              # Trivy (open source)
snyk container test my-image:latest      # Snyk
```

### Docker Bench for Security

```bash
docker run --rm --net host --pid host --userns host --cap-add audit_control \
  -v /etc:/etc:ro -v /lib/systemd/system:/lib/systemd/system:ro \
  -v /usr/lib/systemd:/usr/lib/systemd:ro -v /var:/var:ro \
  -v /run/containerd/runtime-runc:/run/containerd/runtime-runc:ro \
  -v $(which docker):/usr/bin/docker:ro \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  docker/docker-bench-security
```

---

## 13. Resource Limits & cgroups

### CPU Limits

```bash
# Limit to 1.5 CPUs
docker run --cpus="1.5" my-app

# Limit to specific CPU cores (pin)
docker run --cpuset-cpus="0,1" my-app     # Only use CPU 0 and 1

# CPU shares (relative weight, not hard limit)
docker run --cpu-shares=512 app1         # Lower priority (default 1024)
docker run --cpu-shares=2048 app2        # Higher priority
```

### Memory Limits

```bash
# Hard memory limit (container killed if exceeded)
docker run --memory="512m" my-app

# Memory + swap limit
docker run --memory="512m" --memory-swap="1g" my-app
# → 512m RAM + 512m swap = 1g total

# Soft limit (throttled before hard limit)
docker run --memory-reservation="256m" --memory="512m" my-app

# Disable OOM killer (container never killed, host may crash!)
docker run --oom-kill-disable my-app   # USE WITH EXTREME CAUTION
```

### What Happens on OOM (Out of Memory)

```
Container exceeds memory limit
→ Linux OOM Killer activated
→ Kills the process consuming most memory (usually your app)
→ Container exits with exit code 137 (128 + SIGKILL=9)
→ Docker restart policy may restart the container

docker ps shows: Status "Exited (137)"
→ You've hit the memory limit!
```

### Viewing Resource Usage

```bash
docker stats                         # Live resource usage (all containers)
docker stats my-container            # Specific container
docker stats --no-stream             # One-time snapshot (no live update)

# Output columns:
# CONTAINER ID  NAME    CPU %  MEM USAGE/LIMIT  MEM %  NET I/O  BLOCK I/O  PIDS
```

---

## 14. Docker in Production — Patterns

### Restart Policies

```yaml
# docker-compose.yaml
services:
  app:
    restart: "no"             # Never restart (default)
    restart: always           # Always restart (even on clean exit)
    restart: on-failure       # Restart only on non-zero exit
    restart: unless-stopped   # Restart unless explicitly stopped (recommended)
```

### Health Checks in Production

```dockerfile
HEALTHCHECK --interval=30s \
            --timeout=10s \
            --start-period=60s \
            --retries=3 \
    CMD curl -f http://localhost:8080/health || exit 1
```

```
States:
  starting  → Within start_period, not yet checking
  healthy   → Last N checks passed
  unhealthy → Last N checks failed → orchestrator may restart container

docker inspect --format='{{.State.Health.Status}}' my-container
```

### Logging Best Practices

```bash
# Configure log driver per container
docker run --log-driver json-file \
           --log-opt max-size=10m \
           --log-opt max-file=3 \
           my-app

# Forward logs to centralized system
docker run --log-driver=fluentd \
           --log-opt fluentd-address=localhost:24224 \
           my-app

# Available log drivers:
#   json-file (default)
#   syslog
#   journald
#   fluentd
#   awslogs (AWS CloudWatch)
#   splunk
#   gelf (Graylog)
```

### Environment-Specific Configs

```bash
# Development
docker compose -f docker-compose.yaml -f docker-compose.dev.yaml up

# Production
docker compose -f docker-compose.yaml -f docker-compose.prod.yaml up

# docker-compose.dev.yaml (add dev tools, bind mounts)
services:
  web:
    volumes:
      - .:/app        # live code reload
    command: flask run --debug

# docker-compose.prod.yaml (hardened settings)
services:
  web:
    restart: unless-stopped
    read_only: true
    security_opt:
      - no-new-privileges:true
```

---

## 15. Docker vs Virtual Machines

```mermaid
graph TD
    subgraph "Virtual Machines"
        HW2["Physical Hardware"]
        HO2["Host OS (Linux)"]
        HYP["Hypervisor\n(VMware / KVM / VirtualBox)"]
        VM1["VM 1\nGuest OS (Ubuntu)\nApp 1\n(1-2 GB each)"]
        VM2["VM 2\nGuest OS (Windows)\nApp 2"]
        HW2 --> HO2 --> HYP --> VM1
        HYP --> VM2
    end

    subgraph "Docker Containers"
        HW1["Physical Hardware"]
        HO1["Host OS (Linux)"]
        DRT["Docker Runtime\n(containerd + runc)"]
        C1d["Container 1\nApp 1\n(MBs)"]
        C2d["Container 2\nApp 2"]
        C3d["Container 3\nApp 3"]
        HW1 --> HO1 --> DRT --> C1d
        DRT --> C2d
        DRT --> C3d
    end
```

| Feature | Docker Container | Virtual Machine |
|---|---|---|
| **OS** | Shares host kernel | Full guest OS |
| **Size** | MBs | GBs |
| **Startup** | Milliseconds | Minutes |
| **Performance** | Near-native | 5-15% overhead |
| **Isolation** | Process-level (namespaces) | Full hardware isolation |
| **Security** | Shares kernel (namespace escape possible) | Complete isolation |
| **Portability** | Any OS with Docker | Hypervisor-dependent |
| **Resource overhead** | Very low | High (full OS per VM) |
| **Use case** | Microservices, cloud-native | Strong isolation, different OS |

> **When to use VMs over Docker:** Running different kernels (Linux container on Windows without WSL), maximum security isolation, legacy applications requiring full OS.

---

## 16. Quick Reference

### Essential Commands Cheat Sheet

```bash
# ─── Images ───────────────────────────────────────
docker build -t myapp:latest .              # Build image
docker build -t myapp:latest -f Prod.dockerfile . # Custom Dockerfile
docker pull nginx:alpine                    # Pull from registry
docker push myuser/myapp:v1.0              # Push to registry
docker images / docker image ls             # List images
docker rmi nginx:alpine                     # Remove image
docker image prune -a                       # Remove all unused images
docker image history myapp:latest           # Show layers

# ─── Containers ───────────────────────────────────
docker run -d -p 8080:80 --name web nginx   # Run container
docker run -it ubuntu:22.04 bash            # Interactive
docker run --rm alpine echo "hello"         # Auto-remove on exit
docker ps                                   # Running containers
docker ps -a                                # All containers
docker start/stop/restart/kill web          # Lifecycle
docker logs -f web                          # Follow logs
docker exec -it web bash                    # Shell into container
docker inspect web                          # Full metadata
docker stats                                # Resource usage
docker rm -f web                            # Force remove
docker container prune                      # Remove all stopped

# ─── Volumes ──────────────────────────────────────
docker volume create mydata                 # Create volume
docker volume ls                            # List volumes
docker volume inspect mydata                # Inspect
docker volume rm mydata                     # Remove
docker volume prune                         # Remove unused

# ─── Networks ─────────────────────────────────────
docker network create mynet                 # Create network
docker network ls                           # List networks
docker network inspect mynet               # Inspect
docker network connect mynet web           # Connect container
docker network disconnect mynet web        # Disconnect
docker network prune                        # Remove unused

# ─── Compose ──────────────────────────────────────
docker compose up -d                        # Start all
docker compose down                         # Stop and remove
docker compose down -v                      # Also remove volumes
docker compose ps                           # Status
docker compose logs -f                      # Follow all logs
docker compose exec web bash               # Shell into service
docker compose build                        # Rebuild images
docker compose pull                         # Pull latest images
docker compose restart web                 # Restart service
docker compose run web python migrate.py   # One-off command

# ─── System ───────────────────────────────────────
docker system df                            # Disk usage
docker system prune                         # Remove all unused
docker system prune -a --volumes           # Nuclear cleanup
docker info                                 # Docker system info
docker version                              # Client + server version
```

### Dockerfile Quick Reference

```dockerfile
FROM image:tag                  # Base image
ARG NAME=default                # Build argument
ENV KEY=value                   # Environment variable
WORKDIR /path                   # Working directory
COPY src dest                   # Copy from build context
ADD src dest                    # Copy + extract tar/url
RUN command                     # Build-time command
USER username                   # Switch user
EXPOSE port                     # Document port
VOLUME ["/path"]                # Declare mount point
HEALTHCHECK CMD command         # Health check
ENTRYPOINT ["cmd"]              # Main command
CMD ["args"]                    # Default args (overrideable)
LABEL key=value                 # Metadata
ONBUILD instruction             # Trigger on child build
```

### Common Patterns

```bash
# Dev environment with live reload
docker run -it --rm \
  -v $(pwd):/app \
  -w /app \
  -p 3000:3000 \
  node:18 npm run dev

# Run one-off command in container
docker run --rm -v $(pwd):/app -w /app python:3.12 python script.py

# Export container filesystem
docker export my-container > container.tar

# Save/load image (for air-gapped environments)
docker save myapp:latest | gzip > myapp.tar.gz
docker load < myapp.tar.gz

# Inspect specific field
docker inspect my-container --format '{{.NetworkSettings.IPAddress}}'
docker inspect my-container --format '{{.State.Health.Status}}'

# Remove all stopped containers
docker rm $(docker ps -a -q -f status=exited)

# Kill all running containers
docker kill $(docker ps -q)
```

---

*Understanding Docker means understanding Linux namespaces, cgroups, and overlay filesystems. The Docker CLI is just the friendly wrapper on top.*
