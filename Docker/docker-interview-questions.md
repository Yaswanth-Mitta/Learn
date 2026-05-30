# Docker Interview Questions
### End-to-End — From Beginner to Expert

> **How to use this guide:** Every question has a crisp, direct answer you can say out loud, followed by deeper detail. Read the answer first, understand it, then read the detail. Do NOT memorize — understand.

---

## Table of Contents

- [Fundamentals](#fundamentals)
- [Images & Dockerfile](#images--dockerfile)
- [Containers & Lifecycle](#containers--lifecycle)
- [Networking](#networking)
- [Volumes & Storage](#volumes--storage)
- [Docker Compose](#docker-compose)
- [Security](#security)
- [Performance & Resource Management](#performance--resource-management)
- [Production & Best Practices](#production--best-practices)
- [Advanced / System Internals](#advanced--system-internals)
- [Scenario-Based Questions](#scenario-based-questions)
- [Quick-Fire Round](#quick-fire-round)

---

## Fundamentals

---

### Q1. What is Docker and why do we use it?

**Answer:**
Docker is a platform for packaging applications and their dependencies into portable, isolated units called containers. It solves the "it works on my machine" problem by ensuring the app runs identically in development, staging, and production.

**Key benefits:**
- **Portability** — runs anywhere Docker is installed
- **Isolation** — containers don't interfere with each other
- **Speed** — starts in milliseconds vs minutes for VMs
- **Efficiency** — shares the host OS kernel, far less overhead than VMs
- **Reproducibility** — Dockerfile is version-controlled infrastructure-as-code

---

### Q2. What is the difference between a Docker Image and a Docker Container?

**Answer:**
An **image** is a read-only template (the blueprint). A **container** is a running instance of that image (the process).

| | Image | Container |
|---|---|---|
| State | Static, read-only | Dynamic, running |
| Analogy | Class definition | Object instance |
| Storage | Layered filesystem on disk | Image layers + writable layer on top |
| Lifetime | Persists until deleted | Ephemeral (data lost on `docker rm`) |

```
docker build → Image
docker run   → Container (from Image)
Multiple containers can run from the same image simultaneously.
```

---

### Q3. How is Docker different from a Virtual Machine?

**Answer:**
Docker containers share the host OS kernel. VMs run a full guest OS on top of a hypervisor. This makes containers dramatically lighter and faster.

| | Docker Container | Virtual Machine |
|---|---|---|
| OS | Shares host kernel | Full guest OS |
| Size | MBs | GBs |
| Boot time | Milliseconds | Minutes |
| Performance | Near-native | 5–15% overhead |
| Isolation | Process-level (namespaces) | Full hardware-level |
| Security | Kernel shared (escape risk) | Complete isolation |

**Use VMs when:** you need a different kernel, maximum security isolation, or Windows containers on a Linux host.

---

### Q4. What are the main components of Docker architecture?

**Answer:**

```
Docker CLI → (REST API over Unix socket) → Docker Daemon (dockerd)
                                                    ↓
                                              containerd
                                                    ↓
                                           containerd-shim (per container)
                                                    ↓
                                              runc (OCI runtime)
                                                    ↓
                                             Container (namespaces + cgroups)
```

- **Docker CLI** — what you type (`docker run`, `docker build`)
- **Docker Daemon (dockerd)** — manages images, containers, networks, volumes via REST API
- **containerd** — industry-standard container runtime, manages lifecycle
- **containerd-shim** — keeps container alive even if containerd restarts
- **runc** — actually creates the container using Linux namespaces and cgroups

---

### Q5. What Linux kernel features does Docker use internally?

**Answer:**
Docker is built on three core Linux primitives:

1. **Namespaces** — provide *isolation* (what a process can *see*)
   - `pid`: isolated process tree (PID 1 in container ≠ PID 1 on host)
   - `net`: own network interfaces, IPs, ports
   - `mnt`: own filesystem mount points
   - `uts`: own hostname
   - `ipc`: isolated inter-process communication
   - `user`: user/group ID mapping

2. **cgroups (control groups)** — provide *resource limits* (what a process can *use*)
   - CPU time, RAM, disk I/O, network bandwidth, process count

3. **OverlayFS / Union Filesystem** — stacks image layers into a single unified view with a writable container layer on top (copy-on-write)

> Without understanding these, you're just memorizing commands. Docker IS namespaces + cgroups + OverlayFS.

---

### Q6. What is a Docker Registry?

**Answer:**
A registry is a server that stores and distributes Docker images. When you do `docker pull nginx`, it fetches from a registry.

- **Docker Hub** — default public registry (`docker.io`)
- **AWS ECR** — Elastic Container Registry (AWS-native)
- **GCP Artifact Registry** — Google Cloud
- **GitHub GHCR** — GitHub Container Registry
- **Harbor** — self-hosted, enterprise-grade

```bash
docker push myuser/myapp:v1.0   # push to registry
docker pull myuser/myapp:v1.0   # pull from registry
```

---

## Images & Dockerfile

---

### Q7. What is a Dockerfile and what are its most important instructions?

**Answer:**
A Dockerfile is a text file with instructions to build a Docker image. Each instruction creates a new layer.

| Instruction | Purpose |
|---|---|
| `FROM` | Base image — must be first |
| `WORKDIR` | Set working directory |
| `COPY` | Copy files from build context |
| `RUN` | Execute command at build time (creates a layer) |
| `ENV` | Set environment variable (available in container) |
| `ARG` | Build-time variable (not available in running container) |
| `EXPOSE` | Document a port (doesn't actually publish) |
| `USER` | Switch to non-root user |
| `HEALTHCHECK` | Define how Docker tests container health |
| `ENTRYPOINT` | Main executable (not overridden by `docker run` args) |
| `CMD` | Default args to ENTRYPOINT (overridden by `docker run` args) |

---

### Q8. What is the difference between ENTRYPOINT and CMD?

**Answer:**
Both define what runs when the container starts, but they behave differently when you pass args to `docker run`.

```
CMD only:
  CMD ["python", "app.py"]
  docker run myimage          → python app.py
  docker run myimage bash     → bash    (CMD completely replaced)

ENTRYPOINT only:
  ENTRYPOINT ["python"]
  docker run myimage          → python  (no args)
  docker run myimage app.py   → python app.py

ENTRYPOINT + CMD (best pattern):
  ENTRYPOINT ["python"]
  CMD ["app.py"]
  docker run myimage          → python app.py
  docker run myimage other.py → python other.py  (CMD replaced, ENTRYPOINT kept)
```

**Rule of thumb:**
- Use `ENTRYPOINT` for the fixed executable
- Use `CMD` for default arguments that users might want to override
- Always use exec form `["cmd", "arg"]` not shell form `cmd arg` (for proper signal handling)

---

### Q9. What is Docker layer caching and how do you optimize for it?

**Answer:**
Docker caches each layer. A layer is rebuilt only when the instruction changes or files being copied change. All subsequent layers are also rebuilt. This means **layer order matters enormously** for build speed.

```dockerfile
# ❌ BAD — pip install re-runs every time any file changes
COPY . .
RUN pip install -r requirements.txt

# ✅ GOOD — pip install only re-runs when requirements.txt changes
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .           # App code changes don't invalidate pip layer above
```

**Key rules:**
- Put instructions that change least frequently first
- `COPY` invalidates cache if source files change (Docker checksums them)
- Combine `RUN` commands with `&&` to reduce layers and allow cleanup in same layer

---

### Q10. What is a .dockerignore file?

**Answer:**
A `.dockerignore` file tells Docker which files to exclude from the build context. The entire build context is sent to the Docker daemon before building — large excluded files (like `node_modules`, `.git`) would slow every build unnecessarily.

```
# .dockerignore
.git/
node_modules/
__pycache__/
*.pyc
.env
.env.*
tests/
dist/
build/
*.log
.DS_Store
```

**Impact:** A project with 500 MB `node_modules` — without `.dockerignore`, every `docker build` sends 500 MB to the daemon even if nothing changed.

---

### Q11. What is a multi-stage build and why is it important?

**Answer:**
Multi-stage builds use multiple `FROM` instructions in one Dockerfile. Each stage can copy artifacts from previous stages. The final image only contains what the last stage includes — build tools are discarded.

```dockerfile
# Stage 1: Build
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Production — only runtime, no build tools
FROM node:18-alpine AS production
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
USER node
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

**Why it matters:**
- Production image contains NO build tools (compiler, test frameworks, dev deps)
- Image size: 1 GB → 150 MB (typical)
- Smaller attack surface (fewer packages = fewer vulnerabilities)
- Faster pulls, faster deployments

---

### Q12. What is the difference between COPY and ADD?

**Answer:**
`COPY` is simple and explicit — copies files from the build context to the image.
`ADD` does everything `COPY` does PLUS:
- Auto-extracts `.tar.gz` archives
- Can fetch from URLs (though this is discouraged)

**Best practice:** Always use `COPY` unless you specifically need auto-extraction. `ADD` has unexpected behavior that can confuse others and break reproducibility.

```dockerfile
COPY app.py /app/         # Just copy the file
ADD archive.tar.gz /app/  # Extract archive (only legitimate ADD use case)
```

---

### Q13. What is the difference between ARG and ENV?

**Answer:**

| | `ARG` | `ENV` |
|---|---|---|
| Available during | Build time only | Build time AND runtime |
| Visible in running container | No | Yes |
| Overridden with | `docker build --build-arg NAME=val` | `docker run -e NAME=val` |
| Use for | Build-time config (version, build flags) | App config, connection strings |

```dockerfile
ARG APP_VERSION=1.0.0         # Only exists during build
ENV APP_ENV=production        # Persists in running container
LABEL version="${APP_VERSION}"
```

**Security note:** `ARG` values passed at build time appear in `docker history` — don't use `ARG` for secrets.

---

### Q14. How do you reduce Docker image size?

**Answer:** Six key techniques:

1. **Use slim/alpine base images**
   ```dockerfile
   FROM python:3.12-slim   # ~130MB vs python:3.12 at ~1GB
   FROM python:3.12-alpine # ~50MB but may have libc compatibility issues
   ```

2. **Multi-stage builds** — discard build tools from final image

3. **Combine RUN commands** — fewer layers, cleanup in same layer
   ```dockerfile
   RUN apt-get update && \
       apt-get install -y --no-install-recommends curl && \
       rm -rf /var/lib/apt/lists/*
   ```

4. **Use `.dockerignore`** — don't copy unnecessary files into image

5. **Use `--no-cache` flags**
   ```dockerfile
   RUN pip install --no-cache-dir -r requirements.txt
   ```

6. **Use `scratch` or `distroless` for compiled languages**
   ```dockerfile
   FROM scratch    # Empty image — only your binary
   ```

---

## Containers & Lifecycle

---

### Q15. What happens when you run `docker run -d -p 8080:80 nginx`?

**Answer:** Step by step:

1. Docker CLI sends request to daemon via Unix socket
2. Daemon checks if `nginx:latest` image is cached locally → if not, pulls from Docker Hub (layer by layer)
3. Daemon calls `containerd` to create a container
4. `containerd` calls `runc` to:
   - Create Linux namespaces (pid, net, mnt, uts, ipc)
   - Set up cgroups
   - Mount image layers using OverlayFS (read-only) + writable container layer on top
   - Create a virtual network interface (`veth` pair), assign IP
5. `runc` starts the nginx process as PID 1 inside container, then exits
6. `containerd-shim` becomes parent of the nginx process
7. Docker's iptables NAT rule maps `host:8080` → `container:80`
8. Container is running in the background (`-d` = detached)

---

### Q16. What is the difference between `docker stop` and `docker kill`?

**Answer:**

```
docker stop:
  1. Sends SIGTERM to the container's PID 1
  2. Waits up to 10 seconds (grace period) for clean shutdown
  3. If still running after grace period → sends SIGKILL
  → Use this: allows app to finish in-flight requests, close DB connections

docker kill:
  1. Sends SIGKILL immediately (no grace period)
  → Use when: container is stuck and stop isn't working

docker stop --time=30 my-container  # Custom grace period (30s)
```

---

### Q17. What are container restart policies?

**Answer:**

| Policy | Behavior |
|---|---|
| `no` (default) | Never restart |
| `on-failure` | Restart only on non-zero exit code |
| `on-failure:5` | Restart up to 5 times on failure |
| `always` | Always restart (even on clean exit); restarts on Docker daemon restart |
| `unless-stopped` | Always restart UNLESS explicitly stopped by user; does NOT restart if Docker daemon restarts while container was stopped |

```bash
docker run --restart unless-stopped nginx  # Recommended for production services
```

---

### Q18. What is `docker exec` vs `docker run`?

**Answer:**
- `docker run` — **creates and starts a new container** from an image
- `docker exec` — **runs a command inside an already running container**

```bash
docker run -it ubuntu bash       # Creates NEW ubuntu container, opens bash
docker exec -it myapp bash       # Opens bash in EXISTING running 'myapp' container

docker exec myapp ps aux         # Non-interactive: list processes in running container
docker exec -it -u root myapp bash  # Connect as root (even if USER is set)
```

---

### Q19. What is a dangling image?

**Answer:**
A dangling image is an image with no tag (`<none>:<none>`). It's created when you rebuild an image with the same tag — the old image becomes untagged (dangling).

```bash
docker images -f dangling=true    # List dangling images
docker image prune                # Remove all dangling images
docker image prune -a             # Remove all unused images (not just dangling)
```

---

### Q20. What is the difference between `docker rm` and `docker rmi`?

**Answer:**
- `docker rm` — removes a **container** (must be stopped first, or use `-f`)
- `docker rmi` — removes an **image** (fails if containers are using it)

```bash
docker rm my-container           # Remove stopped container
docker rm -f my-container        # Force remove running container
docker container prune           # Remove all stopped containers

docker rmi nginx:alpine          # Remove image
docker image prune -a            # Remove all unused images
```

---

## Networking

---

### Q21. What are Docker network drivers? Which do you use when?

**Answer:**

| Driver | Description | Use Case |
|---|---|---|
| **bridge** (default) | Private virtual network on host. Containers communicate by name (user-defined). | Most applications, local development |
| **host** | Container shares host's network stack. No namespace. | Performance-critical, network monitoring agents |
| **none** | No network (only loopback). | Batch jobs needing no network, maximum isolation |
| **overlay** | Multi-host networking using VXLAN tunneling. | Docker Swarm, containers across hosts |
| **macvlan** | Container appears as physical device on LAN. | Legacy apps needing direct LAN access |

```bash
docker network create --driver bridge my-net
docker run --network host nginx      # Uses host networking
docker run --network none my-job     # No network
```

---

### Q22. How do containers communicate with each other?

**Answer:**
Containers on the **same user-defined bridge network** can communicate using container names as hostnames (Docker's embedded DNS resolves them).

```bash
# Create network
docker network create app-network

# Start containers on same network
docker run -d --name db --network app-network postgres:15
docker run -d --name api --network app-network myapi:latest

# Inside 'api' container, "db" hostname resolves to db container's IP
# Works: psql -h db -U user mydb
```

**Important:** The **default bridge (docker0)** does NOT support DNS-based name resolution — only user-defined bridges do. This is why you should always create a named network.

---

### Q23. What is the difference between exposing and publishing a port?

**Answer:**

- **EXPOSE** (Dockerfile) — documentation only. Tells developers which port the app listens on. Does NOT make the port accessible from outside.
- **-p / --publish** (docker run) — actually maps a host port to a container port. Makes it accessible.

```bash
# EXPOSE in Dockerfile:
EXPOSE 8080        # Just metadata — no actual port binding

# -p at runtime:
docker run -p 8080:8080 myapp     # host:8080 → container:8080 (now accessible)
docker run -p 127.0.0.1:8080:8080 myapp  # Only accessible from localhost
docker run -P myapp               # Auto-publish all EXPOSE'd ports to random host ports
```

---

### Q24. What is a bridge network vs an overlay network?

**Answer:**

```
Bridge network:
  → Single Docker host only
  → Uses Linux bridge (docker0 or user-defined)
  → Containers communicate via IP within same host
  → Default and most common

Overlay network:
  → Spans multiple Docker hosts
  → Uses VXLAN tunneling (encapsulates container traffic in UDP packets)
  → Required for Docker Swarm services
  → Container on Host A can reach container on Host B by name
```

---

## Volumes & Storage

---

### Q25. What are the three types of mounts in Docker?

**Answer:**

```
1. Volume (--mount type=volume):
   → Docker manages storage in /var/lib/docker/volumes/
   → Best for: DB data, persistent app state
   → Portable, can be shared between containers
   → Recommended for production

2. Bind Mount (--mount type=bind):
   → Maps a specific host filesystem path to container path
   → Best for: local development (live code reload), host config injection
   → Depends on host filesystem structure

3. tmpfs mount (--mount type=tmpfs):
   → Stored in host RAM, NOT persisted to disk
   → Best for: secrets, temp files, high-speed scratch space
   → Data lost when container stops
```

---

### Q26. Why is a volume preferred over a bind mount for production databases?

**Answer:**
Volumes are managed by Docker and are:
- **Portable** — work the same on any Docker host without knowing host filesystem layout
- **Backed up** consistently using `docker volume` tools or volume drivers
- **More performant** on Docker Desktop (Mac/Windows) — bind mounts go through a filesystem translation layer
- **Isolated from host** — a bug in the container can't accidentally corrupt host files outside the volume
- **Volume drivers** — can use remote storage (NFS, AWS EBS, Ceph) transparently

Bind mounts tightly couple the container to a specific host path, which breaks portability.

---

### Q27. How do you share data between containers?

**Answer:** Use a shared named volume:

```bash
docker volume create shared-data

docker run -d --name writer \
  -v shared-data:/data \
  writer-app

docker run -d --name reader \
  -v shared-data:/data:ro \    # Read-only access
  reader-app
```

Both containers access `/data`, which maps to the same volume on disk. Changes by `writer` are immediately visible to `reader`.

---

### Q28. What happens to data when a container is removed?

**Answer:**
- Data in the **container's writable layer** is permanently lost.
- Data in **named volumes** — the volume persists even if all containers using it are removed. Volume must be explicitly deleted with `docker volume rm` or `docker compose down -v`.
- Data in **bind mounts** — the host filesystem is unaffected. Container removal has no effect on host files.

**This is why you MUST use volumes for any data you care about.**

---

## Docker Compose

---

### Q29. What is Docker Compose and when do you use it?

**Answer:**
Docker Compose defines multi-container applications as code in a `docker-compose.yaml` file. It manages starting, stopping, networking, and volumes for all containers together.

**Use when:** your application has multiple services (web + database + cache + worker). Without Compose, you'd need to manually start each container with the right flags and networks.

```bash
docker compose up -d     # Start entire stack
docker compose down      # Stop and remove
docker compose logs -f   # View all logs
docker compose exec web bash  # Shell into service
```

---

### Q30. What does `depends_on` do in Docker Compose? What is its limitation?

**Answer:**
`depends_on` controls startup order — the dependent service starts after the specified service.

**Critical limitation:** By default, `depends_on` only waits for the container to *start*, NOT for the service *inside* to be ready.

```yaml
# ❌ Problem: web starts as soon as db container starts
# but Postgres may need 10 seconds to initialize
services:
  web:
    depends_on:
      - db

# ✅ Solution: use healthcheck condition
services:
  web:
    depends_on:
      db:
        condition: service_healthy   # waits for db healthcheck to pass
  db:
    image: postgres:15
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "user"]
      interval: 5s
      retries: 5
```

---

### Q31. How do you manage environment-specific configs in Docker Compose?

**Answer:** Two approaches:

**1. Override files (recommended):**
```bash
# Auto-merged:
docker compose up                              # loads base + docker-compose.override.yaml

# Explicit:
docker compose -f docker-compose.yaml -f docker-compose.prod.yaml up
```

**2. Environment files:**
```yaml
services:
  web:
    env_file:
      - .env.production     # Load from file
    environment:
      - DEBUG=false          # Explicit override
```

Never commit `.env` files with secrets. Use `.env.example` as a template.

---

### Q32. What is the difference between `docker compose up`, `docker compose start`, and `docker compose run`?

**Answer:**

| Command | What it does |
|---|---|
| `docker compose up` | Creates AND starts containers. Creates networks and volumes if they don't exist. |
| `docker compose start` | Starts existing stopped containers. Does NOT create new ones. |
| `docker compose run web bash` | Runs a one-off command in a NEW container for that service. Doesn't start other services by default (unless `--service-ports`). |
| `docker compose exec web bash` | Runs command in an ALREADY RUNNING service container. |

---

## Security

---

### Q33. Why should you avoid running containers as root?

**Answer:**
If an attacker exploits a vulnerability in your app, they gain root access inside the container. If there's a container escape vulnerability (namespace bug), they're already root on the host — game over.

**Best practice:**
```dockerfile
RUN addgroup --system appgroup && \
    adduser --system --ingroup appgroup appuser
USER appuser
```

```bash
# Verify: should not be root
docker run my-app whoami
# → appuser (not root)
```

---

### Q34. What is the risk of mounting the Docker socket inside a container?

**Answer:**
Mounting `/var/run/docker.sock` gives the container full control over the Docker daemon — which means full root access to the host.

```bash
# ❌ DANGEROUS — container can create privileged containers, read host files
docker run -v /var/run/docker.sock:/var/run/docker.sock myapp
```

An attacker who compromises the app can run:
```bash
docker run -it --privileged -v /:/host alpine chroot /host
# → They now have a root shell on the HOST machine
```

**Only mount Docker socket when absolutely necessary** (e.g., Docker-in-Docker for CI). Prefer Docker-out-of-Docker patterns or rootless Docker.

---

### Q35. What is a privileged container? When is it dangerous?

**Answer:**
`--privileged` gives the container nearly all Linux capabilities and disables many security restrictions, including access to all host devices.

```bash
docker run --privileged my-container    # Nearly full host access
```

**Dangers:**
- Can mount host filesystem
- Can load kernel modules
- Can directly access host devices
- Can escape container isolation trivially

**Legitimate use cases:** Docker-in-Docker (DinD) in CI, network tooling, container runtime testing.

**Alternative:** Use specific `--cap-add` flags instead of full `--privileged`:
```bash
docker run --cap-drop=ALL --cap-add=NET_BIND_SERVICE nginx
```

---

### Q36. How do you handle secrets in Docker?

**Answer:** Never store secrets in images or Dockerfiles. Options:

```bash
# ❌ Never:
ENV DB_PASSWORD=supersecret   # Stored in image layer FOREVER in history

# ✅ Option 1: Environment variable at runtime
docker run -e DB_PASSWORD="$DB_PASSWORD" myapp

# ✅ Option 2: Docker Secrets (Swarm / Compose)
docker secret create db_pass ./password.txt
# Available at /run/secrets/db_pass inside container (tmpfs, not in image)

# ✅ Option 3: Vault / AWS Secrets Manager
# App fetches secret at startup via API call using IAM role (no secret in container config)

# ✅ Option 4: Build-time secrets (BuildKit) — not stored in layers
docker build --secret id=pip_token,src=./token.txt .
# In Dockerfile:
RUN --mount=type=secret,id=pip_token pip install ...
```

---

### Q37. What is Docker Content Trust (DCT)?

**Answer:**
Docker Content Trust uses digital signatures to ensure the authenticity and integrity of images. When enabled, Docker only pulls images that are signed by trusted publishers.

```bash
export DOCKER_CONTENT_TRUST=1
docker pull myapp:latest   # Will fail if image is not signed
docker push myapp:latest   # Automatically signs the image
```

Prevents supply chain attacks where a registry is compromised and malicious images are substituted.

---

## Performance & Resource Management

---

### Q38. How do you limit CPU and memory for a container?

**Answer:**

```bash
# Memory limit (hard limit — OOM killer if exceeded)
docker run --memory="512m" myapp

# Memory + swap
docker run --memory="512m" --memory-swap="1g" myapp

# CPU limit (fractional CPUs)
docker run --cpus="1.5" myapp       # Can use up to 1.5 CPU cores

# CPU pinning (use only specific cores)
docker run --cpuset-cpus="0,1" myapp  # Only cores 0 and 1

# In docker-compose.yaml:
services:
  app:
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 512M
        reservations:
          cpus: "0.5"
          memory: 256M
```

---

### Q39. How do you check resource usage of running containers?

**Answer:**

```bash
docker stats                         # Live CPU, memory, network, disk I/O for ALL containers
docker stats my-container            # Specific container
docker stats --no-stream             # One-time snapshot (not live)

# Output columns:
# CPU %  MEM USAGE / LIMIT  MEM %  NET I/O  BLOCK I/O  PIDS

docker top my-container              # Processes inside container (like ps aux)
docker inspect my-container          # Full metadata including resource config
```

---

### Q40. Container exits with code 137. What does that mean?

**Answer:**
Exit code 137 = 128 + 9 (SIGKILL). The container was killed by the OOM (Out of Memory) killer.

```
Exit code 0:   Clean exit
Exit code 1:   Application error
Exit code 137: Killed by SIGKILL (usually OOM killer — container exceeded memory limit)
Exit code 143: Killed by SIGTERM (graceful shutdown)
Exit code 130: Killed by Ctrl+C (SIGINT)
```

**Debugging OOM:**
```bash
docker inspect my-container | grep -i oom
# "OOMKilled": true
# → Increase --memory limit or fix memory leak in app
```

---

## Production & Best Practices

---

### Q41. What is a Docker HEALTHCHECK and why is it important?

**Answer:**
A HEALTHCHECK defines how Docker tests whether the container's application is actually working (not just running). Without it, Docker only knows if the process is alive — not if it's serving traffic correctly.

```dockerfile
HEALTHCHECK --interval=30s \
            --timeout=10s \
            --start-period=60s \
            --retries=3 \
    CMD curl -f http://localhost:8080/health || exit 1
```

**Health states:**
- `starting` — within `start_period`, not yet tested
- `healthy` — last N tests passed
- `unhealthy` — last N tests failed → orchestrator may restart

**Why it matters in production:** Kubernetes and Docker Swarm use health checks to route traffic and restart unhealthy containers. Without it, traffic goes to broken containers.

---

### Q42. What are Docker logging drivers and which do you use in production?

**Answer:**
Docker captures container stdout/stderr and routes it through a logging driver.

| Driver | Description | Use Case |
|---|---|---|
| `json-file` | Default. Writes JSON to disk. | Local dev, simple setups |
| `journald` | Writes to systemd journal | Linux servers using systemd |
| `fluentd` | Sends to Fluentd aggregator | Centralized logging pipelines |
| `awslogs` | Sends to AWS CloudWatch | AWS deployments |
| `splunk` | Sends to Splunk | Enterprise |
| `gelf` | Graylog Extended Log Format | Graylog setups |

```bash
docker run --log-driver=awslogs \
  --log-opt awslogs-region=us-east-1 \
  --log-opt awslogs-group=my-app \
  myapp
```

**Production recommendation:** Forward all logs to a centralized aggregator (CloudWatch, ELK, Datadog). Never rely solely on `json-file` — logs consume disk and are lost when container is removed.

---

### Q43. How do you do zero-downtime deployments with Docker?

**Answer:**

**1. With Docker Compose (simple rolling update):**
```bash
docker compose up -d --scale web=3   # Scale up first
# Deploy new image
docker compose pull web
docker compose up -d --no-deps web   # Update service
docker compose scale web=2           # Scale back
```

**2. With Docker Swarm:**
```bash
docker service update \
  --image myapp:v2 \
  --update-parallelism 1 \
  --update-delay 10s \
  --update-failure-action rollback \
  my-service
# Updates one replica at a time, 10s delay between each
```

**3. With Kubernetes (preferred for production):**
Use `RollingUpdate` deployment strategy — new pods come up before old ones go down, health checks gate progression.

**Key prerequisites:** Health checks must be defined, readiness probes configured, and load balancer must drain connections before removing old containers.

---

### Q44. How do you roll back a Docker deployment?

**Answer:**

```bash
# Docker Swarm:
docker service rollback my-service    # Rolls back to previous image

# Docker Compose:
# Keep previous image tag. Redeploy:
docker compose up -d   # after reverting docker-compose.yaml to previous image tag

# Manual:
docker run -d myapp:v1.0     # Run previous image
# Update load balancer to point to v1.0 container
docker rm my-app-v2          # Remove broken container
```

**Best practice:** Tag images with specific versions, never override `latest` in production. Always keep `N-1` image available for rollback.

---

### Q45. What is the difference between `docker build` cache and build kit?

**Answer:**

**Classic builder:**
- Sequential build
- Basic layer caching (file hash comparison)
- No parallel build of independent stages

**BuildKit (modern default in Docker 23+):**
- Parallel execution of independent build stages
- Better cache management (content-addressed)
- `--mount=type=cache` for persistent caches (e.g., pip/npm cache between builds)
- `--mount=type=secret` for build-time secrets (not stored in image)
- Faster overall

```dockerfile
# BuildKit cache mounts (pip cache persists between builds)
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install -r requirements.txt

# BuildKit secret (not in image layers)
RUN --mount=type=secret,id=mytoken \
    curl -H "Authorization: $(cat /run/secrets/mytoken)" https://...
```

```bash
# Enable BuildKit (default in Docker 23+)
DOCKER_BUILDKIT=1 docker build .
```

---

## Advanced / System Internals

---

### Q46. What is the difference between OverlayFS and DeviceMapper?

**Answer:**
These are different storage drivers for managing Docker image layers:

| | OverlayFS (overlay2) | DeviceMapper |
|---|---|---|
| **Mechanism** | Union filesystem (stacks directories) | Block device mapper |
| **Performance** | Excellent (page cache shared) | Good (block level) |
| **Copy-on-write** | File level (copies whole file) | Block level (only changed blocks) |
| **Default on** | Ubuntu, Debian, modern Linux | RHEL 6/7 (older) |
| **Recommendation** | Use this (modern, default) | Legacy systems only |

`overlay2` is the default and recommended storage driver. OverlayFS uses the host's page cache efficiently — the same file accessed from multiple containers is cached once.

---

### Q47. What is Docker Swarm and how does it differ from Kubernetes?

**Answer:**
Docker Swarm is Docker's native container orchestration. Multiple Docker hosts form a cluster; you deploy services that are automatically distributed and kept running.

| | Docker Swarm | Kubernetes |
|---|---|---|
| **Setup** | Very simple (`docker swarm init`) | Complex (kubeadm, managed services) |
| **Learning curve** | Low | High |
| **Features** | Basic orchestration | Full feature set (autoscaling, RBAC, CRDs) |
| **Community** | Declining | Dominant (industry standard) |
| **Auto-scaling** | Manual | HPA, KEDA, VPA |
| **Ecosystem** | Limited | Massive (Helm, Istio, Prometheus...) |

**Recommendation:** Use Kubernetes for production at scale. Use Swarm only for small, simple setups or if Kubernetes is overkill.

---

### Q48. What is the difference between `docker save` and `docker export`?

**Answer:**

```
docker save:
  → Saves an IMAGE to a tar archive
  → Includes ALL layers and metadata
  → Can be loaded with docker load
  → Use for: transferring images to air-gapped environments

docker export:
  → Exports a CONTAINER's filesystem to a tar archive
  → Flattens all layers into one (loses layer history)
  → Can be imported with docker import
  → Use for: creating a flat snapshot of a container's current state

docker save myimage:latest | gzip > myimage.tar.gz
docker load < myimage.tar.gz

docker export mycontainer > container.tar
docker import container.tar myimage:imported
```

---

### Q49. What is Docker's copy-on-write mechanism?

**Answer:**
When a container wants to modify a file that exists in a read-only image layer:

1. Docker copies the file **up** from the image layer to the container's writable layer (upperdir)
2. The container modifies the copy in the writable layer
3. The original file in the image layer is **never modified**
4. The container now sees the modified version (via OverlayFS merge)

**Performance implication:** First modification of a large file is slower (copy from lower layer to upper layer). Subsequent writes are fast (already in upper layer).

**This is why image layers are safe to share between containers.**

---

### Q50. What is Docker rootless mode?

**Answer:**
Rootless Docker runs the Docker daemon as a non-root user (no sudo, no root privileges required). Containers are still isolated but the daemon itself doesn't need root.

```bash
# Install rootless Docker
dockerd-rootless-setuptool.sh install

# Rootless containers map container root (UID 0) to the host user's UID
# Container thinks it's root but the process runs as your user on the host
```

**Security benefits:**
- Docker daemon vulnerability can't grant root on host
- Container escapes are limited to the user's own permissions
- Required for some high-security environments (PCI, SOC2)

**Limitations:** Some features don't work (certain network modes, cgroups v1 resource limits).

---

## Scenario-Based Questions

---

### Q51. Your container keeps restarting. How do you debug it?

**Answer:** Systematic debugging approach:

```bash
# 1. Check container status and exit code
docker ps -a
# Look for: Status "Exited (1)" or "Exited (137)"

# 2. Check logs (including logs from before restart)
docker logs my-container
docker logs --tail 100 my-container

# 3. If container exits immediately, override CMD to keep it running
docker run -it --entrypoint bash myimage
# → Now you can manually run the original command and see the error

# 4. Check resource limits (exit 137 = OOM killed)
docker inspect my-container | grep -i oom
docker stats my-container  # before it dies

# 5. Check the healthcheck (if defined)
docker inspect --format '{{json .State.Health}}' my-container

# 6. Check if it's a startup ordering problem
# (tried to connect to DB before DB was ready)
# → Add retry logic or use healthcheck + depends_on condition
```

---

### Q52. A container can't connect to the database. How do you troubleshoot?

**Answer:**

```bash
# 1. Verify both containers are on the same network
docker inspect web --format '{{json .NetworkSettings.Networks}}'
docker inspect db --format '{{json .NetworkSettings.Networks}}'
# → They must share a network

# 2. Test DNS resolution from inside the container
docker exec web ping db         # Can it resolve 'db' hostname?
docker exec web nslookup db     # DNS lookup

# 3. Test connectivity to DB port
docker exec web nc -zv db 5432
# or:
docker exec web telnet db 5432

# 4. Check if DB is actually listening
docker exec db ss -tlnp         # Check what ports DB is listening on
docker logs db                  # Check DB startup logs — did it fail?

# 5. Verify healthcheck — is DB ready?
docker inspect db | grep Health

# 6. Check DB credentials/config in environment
docker exec web env | grep DB
```

---

### Q53. Your Docker build is very slow. How do you optimize it?

**Answer:**

```bash
# 1. Diagnose: which step is slow?
docker build --progress=plain .  # Show timing per step

# 2. Fix cache invalidation order (most common issue)
# Move COPY of app code AFTER dependency installation
COPY requirements.txt .
RUN pip install -r requirements.txt   # Cached unless requirements change
COPY . .                              # Only invalidates this and below

# 3. Use .dockerignore to reduce build context size
echo "node_modules\n.git\n__pycache__" >> .dockerignore

# 4. Use BuildKit mount cache for package managers
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install -r requirements.txt

# 5. Use multi-stage builds — don't pull full build image if unneeded

# 6. Use a smaller base image (python:3.12-slim vs python:3.12)

# 7. Combine RUN commands to reduce layers

# 8. Enable BuildKit
DOCKER_BUILDKIT=1 docker build .
```

---

### Q54. How would you investigate high memory usage in a container?

**Answer:**

```bash
# 1. Check current usage
docker stats my-container --no-stream

# 2. Inspect memory config
docker inspect my-container | grep -i memory

# 3. Get process-level memory inside container
docker exec my-container ps aux --sort=-%mem | head -20

# 4. Check if OOM killed (exit 137)
docker inspect my-container | grep OOMKilled

# 5. Look for memory leak symptoms
docker stats --format "table {{.Name}}\t{{.MemUsage}}" my-container
# Watch if MemUsage grows over time without dropping

# 6. Heap dump (language-specific)
docker exec my-container kill -SIGUSR1 1  # Many JVMs dump heap on SIGUSR1

# 7. Increase limit or fix leak
docker run --memory="1g" my-container     # Increase limit
# OR fix the memory leak in the application
```

---

### Q55. How do you copy a Docker image to a machine with no internet access?

**Answer:**

```bash
# Machine WITH internet:
docker pull myapp:latest
docker save myapp:latest | gzip > myapp.tar.gz
# Transfer myapp.tar.gz to target machine (USB, SCP, etc.)

# Machine WITHOUT internet:
docker load < myapp.tar.gz
docker run myapp:latest

# Or pipe directly over SSH:
docker save myapp:latest | gzip | ssh user@remote-host "docker load"
```

---

## Quick-Fire Round

---

### Q: What is the default Docker network?

`bridge` — a network called `bridge` using the `docker0` interface.

### Q: What port does Docker daemon listen on by default?

Unix socket: `/var/run/docker.sock`. TCP port `2375` (unencrypted) or `2376` (TLS). Only Unix socket is enabled by default.

### Q: How do you pass environment variables to a container?

```bash
docker run -e KEY=value myapp
docker run --env-file .env myapp
```

### Q: How do you see the layers of an image?

```bash
docker image history myimage:latest
docker inspect myimage:latest
```

### Q: What is the Docker context?

The set of files sent to the Docker daemon when building. It's the directory (usually `.`) passed to `docker build`. Large build contexts slow builds — use `.dockerignore`.

### Q: What does `--rm` flag do?

Automatically removes the container when it exits. Useful for one-off commands.

### Q: How do you update a running container's environment variable?

You can't — containers are immutable. Stop, remove, and re-run with the new `-e` value.

### Q: What is the difference between `CMD ["sh","-c","cmd"]` and `CMD ["cmd"]`?

Shell form (`sh -c`) spawns a shell process — signals aren't forwarded to your app. Exec form runs your app directly as PID 1 — signals forwarded properly. Always prefer exec form.

### Q: How do you see all containers (including stopped)?

```bash
docker ps -a
```

### Q: What does `docker system prune` do?

Removes all stopped containers, unused networks, dangling images, and build cache. Add `-a` to also remove all unused images (not just dangling), and `--volumes` to also remove unused volumes.

### Q: What is a distroless image?

Google's base images that contain only the runtime (e.g., Java, Python) with no OS tools (no shell, no package manager). Smaller and fewer attack vectors.

```dockerfile
FROM gcr.io/distroless/java17
COPY myapp.jar /app/myapp.jar
CMD ["/app/myapp.jar"]
```

### Q: What is the difference between `overlay2` and `overlay` storage driver?

`overlay2` uses multiple lower directories natively (requires Linux kernel 4.0+). `overlay` (legacy) required a workaround using hard links. `overlay2` is the current standard — faster and more efficient.

### Q: What happens to a container's logs when it is removed?

For `json-file` driver: the log files stored in `/var/lib/docker/containers/<id>/` are also deleted when the container is removed. This is why you should ship logs to a centralized system.

### Q: What is `ONBUILD` in a Dockerfile?

`ONBUILD` instructions are triggered when the image is used as a base image in another Dockerfile. Used to create base images for frameworks.

```dockerfile
# Base image Dockerfile
ONBUILD COPY . /app
ONBUILD RUN npm install

# Child Dockerfile — just FROM inherits the ONBUILD triggers
FROM my-node-base
```

### Q: How do you tag an image with multiple tags?

```bash
docker tag myapp:v1.2.3 myapp:latest
docker tag myapp:v1.2.3 myapp:v1.2
docker tag myapp:v1.2.3 myuser/myapp:v1.2.3
```

### Q: What is the --init flag in docker run?

```bash
docker run --init myapp
```

Adds a minimal init process (tini) as PID 1, which properly handles signal forwarding and zombie process reaping. Recommended for apps that don't handle these themselves.

---

## Summary: What Every Docker Engineer Must Know

```
CORE CONCEPTS:
  ✅ Image = layered read-only template. Container = running instance with writable layer.
  ✅ Docker uses namespaces (isolation) + cgroups (limits) + OverlayFS (layers)
  ✅ Each Dockerfile instruction = one layer. Layers are cached.
  ✅ Order Dockerfile instructions: least-changing first (deps before code)

NETWORK:
  ✅ User-defined bridge networks support DNS by container name. Default bridge doesn't.
  ✅ EXPOSE = documentation. -p = actual port binding.
  ✅ Host networking = no isolation. None = no network.

STORAGE:
  ✅ Container writable layer is ephemeral. Always use volumes for data you need.
  ✅ Named volumes for production. Bind mounts for dev.

SECURITY:
  ✅ Never run as root. USER instruction.
  ✅ Never put secrets in Dockerfile/environment baked into image.
  ✅ Never mount Docker socket unless absolutely necessary.
  ✅ Use --cap-drop=ALL, --read-only, --security-opt no-new-privileges

PRODUCTION:
  ✅ Multi-stage builds to minimize image size and attack surface
  ✅ Healthchecks on every production container
  ✅ restart: unless-stopped for long-running services
  ✅ Resource limits (--memory, --cpus) to prevent noisy neighbors
  ✅ Tag images with specific versions. Never deploy :latest in production.
  ✅ Centralized logging (don't rely on json-file)
```

---

*Know the concepts, not just the commands. Every Docker command has a reason behind it — understand the reason and you'll never forget the command.*
