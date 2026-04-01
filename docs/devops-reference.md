# HipsterShop — Complete DevOps Study Reference

> Your personal knowledge guide for the presentation. All examples reference actual manifests in this project.

---

## Chapter 1 — Cluster Architecture & kubeadm

### What is kubeadm?
`kubeadm` is the official Kubernetes cluster bootstrapping tool. It automates the setup of control-plane and worker nodes.

### Cluster Components

| Component | Runs On | Role |
|-----------|---------|------|
| `kube-apiserver` | Control plane | Central REST API for all cluster operations |
| `etcd` | Control plane | Key-value store — stores ALL cluster state |
| `kube-scheduler` | Control plane | Assigns pods to nodes based on resources/affinity |
| `kube-controller-manager` | Control plane | Runs controllers: ReplicaSet, Node, Job, HPA etc. |
| `kubelet` | Every node | Node agent — pulls images, starts containers, reports health |
| `kube-proxy` | Every node | Manages iptables/IPVS rules for Service routing |
| `CoreDNS` | kube-system | In-cluster DNS — resolves `service.namespace.svc.cluster.local` |
| `metrics-server` | kube-system | Collects CPU/MEM from kubelets — **required for HPA to work** |

### HAProxy Role in This Project
HAProxy runs **outside the cluster** (on the master or a dedicated VM). It acts as the entry point:
- Listens on port 80/443 externally
- Forwards traffic to the **NodePort** of the kgateway Service inside the cluster
- HAProxy config: `frontend → backend → balance roundrobin → server node1:NODEPORT`
- Users never directly hit a pod; all traffic goes: `User → HAProxy → kgateway → Service → Pod`

### kubeadm Setup Commands (reference)
```bash
# Control plane init
kubeadm init --pod-network-cidr=10.244.0.0/16 --control-plane-endpoint=<HAPROXY_IP>

# Worker join
kubeadm join <CONTROL_PLANE_IP>:6443 --token <TOKEN> --discovery-token-ca-cert-hash sha256:<HASH>
```

---

## Chapter 2 — Namespace & RBAC

### Namespace: `hipster`
A namespace is a **virtual cluster** inside the physical cluster. It provides:
- **Isolation**: resources in `hipster` don't conflict with `monitoring` or `kube-system`
- **Scope**: most resources (Pod, Service, ConfigMap, Secret, Deployment) are namespaced
- **RBAC target**: you can grant permissions scoped to a namespace

```yaml
# From base/namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: hipster
```

### RBAC (Role-Based Access Control)
RBAC controls **who (subject) can do what (verb) on which resources**.

| Resource | Scope | Purpose |
|----------|-------|---------|
| `Role` | Namespace | Grants permissions within one namespace |
| `ClusterRole` | Cluster-wide | Grants permissions across all namespaces |
| `RoleBinding` | Namespace | Binds Role to a subject in a namespace |
| `ClusterRoleBinding` | Cluster-wide | Binds ClusterRole to subjects everywhere |

**Subjects**: User, Group, ServiceAccount

**Verbs**: `get`, `list`, `watch`, `create`, `update`, `patch`, `delete`

```yaml
# Example: Role for reading pods in hipster namespace
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: hipster
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch"]
```

**ServiceAccount in Pods**: Every pod runs as a ServiceAccount (`default` unless specified). The SA's token is mounted at `/var/run/secrets/kubernetes.io/serviceaccount/token`.

### RBAC Improvements (what to add)
This project currently uses the default SA. Improvements:
- Create dedicated ServiceAccounts per service
- Create Roles with least-privilege (only the verbs each service actually needs)
- Bind them with RoleBindings

---

## Chapter 3 — Workload Types

### Deployment (12 application services)
- **Use**: Stateless applications that can tolerate restarts/rescheduling
- **Features**: ReplicaSet management, rolling updates, rollbacks
- **All 12 services** use Deployment with `replicas: 2`

```yaml
spec:
  replicas: 2
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
```

### StatefulSet (MongoDB)
- **Use**: Stateful applications needing stable identity and persistent storage
- **Key differences from Deployment**:
  - Pods get **stable names**: `mongodb-0`, `mongodb-1`, `mongodb-2`
  - Pods start/stop **in ORDER** (0 before 1 before 2)
  - Each pod gets its own **PVC** via `volumeClaimTemplates`
  - DNS is stable: `mongodb-0.mongo-headless.hipster.svc.cluster.local`

```yaml
kind: StatefulSet
spec:
  serviceName: mongo-headless   # MUST reference headless service
  replicas: 3
  volumeClaimTemplates:         # Creates PVC per pod automatically
  - metadata:
      name: mongo-data
    spec:
      storageClassName: "nfs"
      resources:
        requests:
          storage: 5Gi
```

### Job (MongoDB bootstrapping)
- **Use**: One-time or batch tasks
- **`backoffLimit: 10`**: retry up to 10 times on failure
- **`restartPolicy: OnFailure`**: restart the pod (not the job) on failure
- This project has 3 Jobs: `mongo-init-replicaset`, `mongo-seed-products`, `mongo-migrate-shopdb-data`
- In Helm, these are `post-install` hooks with weights 1, 2, 3 (run in order)

### InitContainer
- Runs **before** the main container
- Must complete **successfully** for the main container to start
- Used in `cartservice` and `authservice` to wait for MongoDB to be ready
- Failure causes the pod to restart the initContainer, not the main container

```yaml
initContainers:
- name: wait-for-cart-mongo-auth
  image: mongo:7.0
  command:
  - bash
  - -c
  - |
    until mongosh "mongodb://..." --eval "db.adminCommand('ping')"; do
      sleep 3
    done
```

---

## Chapter 4 — ConfigMaps & Secrets

### ConfigMaps in This Project (5 total)

| ConfigMap | Purpose |
|-----------|---------|
| `hipster-config` | Global app settings: tracing, messages |
| `service-addresses` | Service DNS addresses for inter-service calls |
| `service-ports` | Port numbers for each service |
| `mongodb-config` | Database names and collection names |
| `app-features` | Feature flags and model names |

### How ConfigMaps are consumed

**`envFrom`** — inject ALL keys as env vars:
```yaml
envFrom:
- configMapRef:
    name: hipster-config
# → ENABLE_TRACING=1, COLLECTOR_SERVICE_ADDR=jaeger:4317 etc. in env
```

**`valueFrom.configMapKeyRef`** — inject ONE specific key:
```yaml
env:
- name: PORT
  valueFrom:
    configMapKeyRef:
      name: service-ports
      key: CARTSERVICE_PORT
# → PORT=7070 in env
```

### Secrets in This Project (3 total)

| Secret | Keys |
|--------|------|
| `app-secrets` | JWT_SECRET, GEMINI_API_KEY |
| `mongodb-root` | MONGO_ROOT_USERNAME, MONGO_ROOT_PASSWORD |
| `mongodb-users` | 14 keys: per-service username+password |

### Secret injection:
```yaml
- name: JWT_SECRET
  valueFrom:
    secretKeyRef:
      name: app-secrets
      key: JWT_SECRET
```

### `stringData` vs `data`
- `stringData`: plain text (Kubernetes encodes to base64 internally)
- `data`: must be base64-encoded manually: `echo -n "value" | base64`

### Best Practices (Production)
- **Sealed Secrets**: encrypt secrets with a public key; only the cluster can decrypt
- **Vault (HashiCorp)**: external secret store with dynamic credentials
- **SOPS**: file-level encryption for GitOps workflows
- **Never commit real credentials to Git**

---

## Chapter 5 — Resource Requests & Limits

### What they do

| Field | Effect |
|-------|--------|
| `requests.cpu` | Minimum CPU guaranteed; used for **scheduling** decisions |
| `requests.memory` | Minimum memory guaranteed; used for **scheduling** |
| `limits.cpu` | CPU **throttled** if exceeded (container does NOT die) |
| `limits.memory` | Container **OOM-killed** if it exceeds this |

### From actual manifests:
```yaml
# cartservice (ASP.NET Core — heavier)
resources:
  requests:
    cpu: 200m      # 0.2 cores guaranteed
    memory: 256Mi  # 256MB guaranteed
  limits:
    cpu: 300m      # throttled above 0.3 cores
    memory: 512Mi  # killed if exceeds 512MB

# Most services (lightweight)
resources:
  requests:
    cpu: 100m
    memory: 64Mi
  limits:
    cpu: 200m
    memory: 128Mi

# adservice (JVM-based — needs more)
resources:
  requests:
    cpu: 200m
    memory: 180Mi
  limits:
    cpu: 300m
    memory: 512Mi
```

### QoS Classes (determined automatically by K8s)
| Class | Condition | Eviction Priority |
|-------|-----------|-------------------|
| **Guaranteed** | requests == limits for ALL containers | Last to be evicted |
| **Burstable** | requests < limits (our case) | Evicted when node is under pressure |
| **BestEffort** | No requests or limits set | First to be evicted |

> Our services are **Burstable** — they can burst CPU but memory is capped.

---

## Chapter 6 — Health Probes

### Three Probe Types

| Probe | When Used | On Failure |
|-------|-----------|------------|
| **readinessProbe** | Pod is ready to receive traffic | Removed from Service endpoints (not restarted) |
| **livenessProbe** | Container is alive | Container is **restarted** |
| **startupProbe** | Slow-starting apps (not used here) | Delays liveness checking |

### Three Probe Mechanisms

| Mechanism | How It Works | Used By |
|-----------|-------------|---------|
| `httpGet` | Makes HTTP GET, expects 2xx/3xx | frontend, authservice, checkout, catalog, email, recommendation, currency, shipping, ad, assistant |
| `tcpSocket` | Checks if port is open | **cartservice** (ASP.NET Core doesn't expose HTTP healthz) |
| `exec` | Runs command inside container | **MongoDB** (`mongosh --eval "db.adminCommand('ping')"`) |

### Cart service uses tcpSocket (unique in this project):
```yaml
readinessProbe:
  initialDelaySeconds: 30    # wait 30s before first check
  periodSeconds: 10          # check every 10s
  failureThreshold: 6        # fail 6 times before marking unready
  tcpSocket:
    port: 7070               # just tries to connect to TCP port

livenessProbe:
  initialDelaySeconds: 60    # ASP.NET Core takes longer to start
  periodSeconds: 10
  failureThreshold: 6
  tcpSocket:
    port: 7070
```

### Auth and frontend use httpGet:
```yaml
readinessProbe:
  initialDelaySeconds: 10
  httpGet:
    path: "/_healthz"
    port: 8081
    # frontend also sends Cookie header in probe
    httpHeaders:
    - name: "Cookie"
      value: "shop_session-id=x-readiness-probe"
```

### MongoDB uses exec:
```yaml
readinessProbe:
  exec:
    command:
    - mongosh
    - --eval
    - "db.adminCommand('ping')"
  initialDelaySeconds: 20
  periodSeconds: 10
  timeoutSeconds: 5
```

---

## Chapter 7 — Deployment Strategies

### RollingUpdate (used by ALL services in this project)
Gradually replaces old pods with new ones. Zero downtime if `maxUnavailable < replicas`.

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 1   # At most 1 pod can be unavailable during update
    maxSurge: 1         # At most 1 extra pod can be created above desired count
```

**With `replicas: 2, maxUnavailable: 1, maxSurge: 1`:**
1. K8s creates 1 new pod (total: 3 pods, 2 old + 1 new)
2. New pod passes readinessProbe → gets traffic
3. K8s terminates 1 old pod (total: 2 pods, 1 old + 1 new)
4. K8s creates another new pod (total: 3)
5. Old pod terminated → 2 new pods running

### Other Strategies (not used here but important to know)

**Recreate**: Kill ALL old pods, then create new. Causes downtime.
```yaml
strategy:
  type: Recreate
```

**Blue/Green**: Have two identical environments (blue=live, green=new). Switch traffic at once via Service selector update.

**Canary**: Route a small % of traffic to the new version. In K8s: manual (adjust replica counts) or use Argo Rollouts / Flagger.

### Rolling Update with `kubectl`:
```bash
# Trigger update by changing image
kubectl set image deployment/frontend server=cazzzzz/trf-frontend-hipster:v3 -n hipster

# Watch rollout
kubectl rollout status deployment/frontend -n hipster

# Rollback if something goes wrong
kubectl rollout undo deployment/frontend -n hipster

# See history
kubectl rollout history deployment/frontend -n hipster
```

---

## Chapter 8 — Kubernetes Services & Networking

### Service Types

| Type | Description | Used In |
|------|-------------|---------|
| `ClusterIP` | Virtual IP only accessible inside cluster | All 12 app services + mongodb |
| `Headless` | `clusterIP: None`, DNS returns Pod IPs directly | `mongo-headless` |
| `NodePort` | Exposes on a static port on every node | kgateway exposes itself this way |
| `LoadBalancer` | Provisions external LB (cloud only) | Not used (we use HAProxy manually) |

### ClusterIP — How it works
1. Service gets a virtual IP (VIP) from the `10.96.0.0/12` range
2. `kube-proxy` on every node programs **iptables** or **IPVS** rules
3. Traffic to VIP:PORT gets DNAT'd to a random healthy Pod IP:PORT
4. The pod sees traffic from the original client (or from kube-proxy IP)

### Headless Service — Why MongoDB uses it
A headless service (`clusterIP: None`) tells CoreDNS to return **individual Pod IPs** when queried, not a VIP.

This gives MongoDB clients stable per-pod DNS names:
- `mongodb-0.mongo-headless.hipster.svc.cluster.local` → always the IP of mongodb-0 pod
- MongoDB replica set driver uses this to connect directly to PRIMARY/SECONDARY as needed

### CoreDNS — Service Discovery
Every Service gets a DNS entry: `<service-name>.<namespace>.svc.cluster.local`

From `service-addresses` ConfigMap:
```yaml
CART_SERVICE_ADDR: "cartservice:7070"
# CoreDNS resolves to: cartservice.hipster.svc.cluster.local:7070
```
> Short form `cartservice:7070` works because all pods are in the same namespace.

### kube-proxy modes
- **iptables** (default): programs iptables NAT rules, random pod selection
- **IPVS**: uses Linux IP Virtual Server, faster for large clusters, multiple LB algorithms

---

## Chapter 9 — Data Persistence (PV, PVC, NFS, StatefulSet)

### The Storage Stack

```
NFS Server (external)
    ↓ provides
PersistentVolume (PV) — cluster-level resource representing actual storage
    ↑ claimed by
PersistentVolumeClaim (PVC) — namespace-level request for storage
    ↑ used by
Pod (via volumeMounts)
```

### StorageClass: `nfs`
Allows **dynamic provisioning** — PVs are created automatically when a PVC is created.
```yaml
# PVC auto-created by StatefulSet volumeClaimTemplates
storageClassName: "nfs"
accessModes: ["ReadWriteOnce"]
storage: 5Gi
```

### StatefulSet `volumeClaimTemplates`
This is special to StatefulSets — it's a **template** that K8s uses to create a separate PVC for each pod:
- `mongo-data-mongodb-0` (5Gi, bound to mongodb-0 pod)
- `mongo-data-mongodb-1` (5Gi, bound to mongodb-1 pod)
- `mongo-data-mongodb-2` (5Gi, bound to mongodb-2 pod)

**Key behaviour**: if mongodb-0 pod restarts, it **re-attaches to the same PVC** → data is preserved.

### Access Modes
| Mode | Description | MongoDB uses |
|------|-------------|-------------|
| `ReadWriteOnce` (RWO) | One node can mount read-write | ✅ NFS `mongo-data-*` |
| `ReadOnlyMany` (ROX) | Many nodes can mount read-only | No |
| `ReadWriteMany` (RWX) | Many nodes can mount read-write | No |

### NFS in kubeadm Setup
NFS is ideal for bare-metal kubeadm clusters because:
- Cloud StorageClasses (EBS, GCE PD) aren't available
- NFS is accessible from all nodes
- The NFS server can be on the master node or a separate server
- A CSI driver like `nfs.csi.k8s.io` or `nfs-subdir-external-provisioner` handles dynamic provisioning

---

## Chapter 10 — Routing & Gateway (kgateway + Envoy)

### The Kubernetes Gateway API (vs Ingress)
The Gateway API is the **next-generation** ingress standard:

| Concept | Old (Ingress) | New (Gateway API) |
|---------|--------------|-------------------|
| Controller binding | `kubernetes.io/ingress.class` annotation | `GatewayClass` resource |
| Entry point | Ingress resource | `Gateway` resource |
| Routing rules | Ingress rules | `HTTPRoute`, `TCPRoute` etc. |
| URL rewrite | Annotation (fragile) | Native `URLRewrite` filter |

### kgateway (Envoy-based)
`kgateway` is an **Envoy proxy** managed by the kgateway controller.

Three required resources:

**1. GatewayClass** — "who is the controller?"
```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: kgateway
spec:
  controllerName: kgateway.dev/kgateway   # This controller watches for Gateways of this class
```

**2. Gateway** — "spin up an Envoy proxy that listens on port 80"
```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: hipstershop-gateway
  namespace: hipster
spec:
  gatewayClassName: kgateway
  listeners:
  - name: http
    protocol: HTTP
    port: 80
    allowedRoutes:
      namespaces:
        from: Same    # Only HTTPRoutes from 'hipster' namespace can attach
```

**3. HTTPRoute** — "route this path to that service"
```yaml
# URL Rewrite example (auth-route)
- matches:
  - path:
      type: Exact
      value: /api/auth/login
  filters:
  - type: URLRewrite
    urlRewrite:
      path:
        type: ReplaceFullPath
        replaceFullPath: /login      # Strip /api/auth prefix
  backendRefs:
  - name: authservice
    port: 8081
```

### URL Rewrite Types
| Type | Example | Result |
|------|---------|--------|
| `ReplaceFullPath` | `/api/auth/login` → `/login` | Entire path replaced |
| `ReplacePrefixMatch` | `/api/cart/items` → `/cart/items` | Prefix portion replaced |

### Envoy Proxy Internals
Envoy is an L7 proxy that:
- Listens for connections on port 80
- Evaluates routes in order (most specific first)
- Applies filters (URL rewrite, header manipulation, auth)
- Load-balances across pod endpoints
- Collects detailed metrics and traces

---

## Chapter 11 — HAProxy as External Load Balancer

### Why HAProxy in kubeadm?
Cloud Kubernetes (EKS, GKE, AKS) provides managed LoadBalancer services. **kubeadm does NOT**. You need a separate load balancer to expose services externally.

### HAProxy Configuration Pattern
```
# /etc/haproxy/haproxy.cfg
frontend hipstershop_frontend
    bind *:80
    default_backend kgateway_backend

backend kgateway_backend
    balance roundrobin
    server node1 <NODE1_IP>:<KGATEWAY_NODEPORT> check
    server node2 <NODE2_IP>:<KGATEWAY_NODEPORT> check
    server node3 <NODE3_IP>:<KGATEWAY_NODEPORT> check
```

### Traffic Flow
```
User:80 → HAProxy:80 → NodePort:3xxxx → kgateway pod:80 → Services
```

### Why not use NodePort directly?
- NodePort range is `30000-32767` (not user-friendly)
- NodePort is on a specific node; if that node dies, traffic fails
- HAProxy handles health checks and distributes load across nodes
- HAProxy can also do SSL termination

---

## Chapter 12 — Network Policies

### Default Behavior (this project)
**With NO NetworkPolicy, all pods can talk to all pods** (within or across namespaces). This project doesn't implement NetworkPolicies — that's an improvement area.

### What NetworkPolicy does
```yaml
# Example: Allow only checkout to reach paymentservice
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: payment-allow-only-checkout
  namespace: hipster
spec:
  podSelector:
    matchLabels:
      app: paymentservice     # This policy targets paymentservice pods
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: checkoutservice  # Only checkoutservice pods can reach it
    ports:
    - port: 50051
```

### Types
- **Ingress**: controls incoming traffic TO the selected pods
- **Egress**: controls outgoing traffic FROM the selected pods

### Improvement for this project
Implement micro-segmentation:
- `cartservice` should only receive from `frontend` and `checkoutservice`
- `mongodb` should only receive from the 7 application services
- `paymentservice` should only receive from `checkoutservice`

---

## Chapter 13 — Horizontal Pod Autoscaler (HPA)

### autoscaling/v2 API
This project uses `autoscaling/v2` which supports **multiple metrics** (CPU AND memory).

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: frontend-hpa
  namespace: hipster
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: frontend
  minReplicas: 2
  maxReplicas: 5
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70    # Scale up if average CPU > 70%
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80    # Scale up if average memory > 80%
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 20    # Wait 20s before scaling down
      policies:
      - type: Percent
        value: 50                        # Scale down max 50% of pods per period
        periodSeconds: 15
    scaleUp:
      stabilizationWindowSeconds: 5     # Only 5s wait before scaling up (fast)
      policies:
      - type: Percent
        value: 100                       # Can double pods each period
        periodSeconds: 15
      - type: Pods
        value: 2                         # Or add 2 pods per period
        periodSeconds: 15
      selectPolicy: Max                  # Use whichever gives more pods
```

### How HPA works
1. `metrics-server` collects CPU/MEM from kubelet every 60s
2. HPA controller queries `metrics.k8s.io` API
3. Calculates desired replicas: `desiredReplicas = ceil(currentReplicas * currentMetric / targetMetric)`
4. Updates Deployment's `spec.replicas`
5. Deployment controller creates/deletes pods

### loadgenerator triggers HPA
The `loadgenerator` deployment (busybox, 3 replicas) hits frontend every 0.1s → drives CPU up → HPA scales frontend 2→5 pods.

### Prerequisites
```bash
# metrics-server must be running
kubectl top nodes
kubectl top pods -n hipster
```

---

## Chapter 14 — Observability (Prometheus, Grafana, Jaeger)

### Prometheus (metrics)
- **Pull-based**: Prometheus scrapes `/metrics` endpoint from each pod
- **kube-prometheus-stack**: installs Prometheus + Grafana + Alertmanager + rules
- **ServiceMonitors**: tells Prometheus where to scrape

```bash
# Port-forward Grafana
kubectl port-forward svc/monitoring-grafana 3000:80 -n monitoring
# Default credentials: admin / prom-operator
```

### Grafana (dashboards)
- Connects to Prometheus datasource
- Pre-built dashboards: node CPU, pod CPU/memory, kube-apiserver latency
- Custom dashboards for application metrics

### Jaeger (distributed tracing)
- **OpenTelemetry (OTEL)**: standard for tracing, metrics, logs
- Services configured with: `ENABLE_TRACING=1`, `COLLECTOR_SERVICE_ADDR=jaeger:4317`
- OTEL SDK in each service creates **spans** and sends to Jaeger collector at `:4317` (gRPC)
- Jaeger traces show: which service called which, how long each took, where errors occurred

```bash
# Port-forward Jaeger UI
kubectl port-forward svc/jaeger 16686:16686 -n observability
```

### Trace Flow Example (checkout)
```
Browser → frontend [span1]
  └── checkoutservice [span2]
        ├── cartservice [span3]
        ├── paymentservice [span4]
        └── emailservice [span5]
```

### OTEL in the manifests
```yaml
# hipster-config ConfigMap
ENABLE_TRACING: "1"
COLLECTOR_SERVICE_ADDR: "jaeger:4317"
```
> Note: `COLLECTOR_SERVICE_ADDR: jaeger:4317` resolves to the Jaeger service in the `hipster` namespace (cross-namespace required if Jaeger is in `observability` — this is a known improvement point).

---

## Chapter 15 — Authentication (JWT & OAuth)

### JWT (JSON Web Token) in This Project
The `authservice` issues JWTs after successful login.

**JWT Structure**: `header.payload.signature` (base64 URL encoded)
```json
// Header
{"alg": "HS256", "typ": "JWT"}

// Payload
{"sub": "user123", "email": "user@example.com", "exp": 1735689600}

// Signature = HMAC-SHA256(header + "." + payload, JWT_SECRET)
```

**JWT_SECRET**: from `app-secrets` Secret:
```yaml
secrets:
  JWT_SECRET: "team4hipstershopsecret"
```

**Flow**:
1. User POSTs credentials to `/api/auth/login`
2. kgateway routes to `authservice` (URL rewritten to `/login`)
3. authservice validates against `auth_db`
4. Issues JWT signed with `JWT_SECRET`
5. `frontend` also uses `JWT_SECRET` to **verify tokens** (on every request)
6. Both services share the same secret — symmetric signing

### OAuth 2.0 (concept — not implemented)
OAuth is an **authorization framework** (not just auth):
- Resource Owner: user
- Client: your app
- Authorization Server: Google/GitHub/Keycloak
- Resource Server: your API

**Improvement**: Replace JWT_SECRET with OAuth/OIDC:
1. Deploy Keycloak or use Google OAuth
2. kgateway's OIDC plugin can **validate tokens at the gateway** before forwarding to services
3. Services receive pre-validated user identity in headers

---

## Chapter 16 — Image Security

### Image Tags in This Project
```
cazzzzz/trf-cartservice-hipster:v1       ← versioned (good)
cazzzzz/trf-frontend-hipster:v2          ← versioned (good)
cazzzzz/trf-checkoutservice-hipster:latest  ← mutable (risky)
```

### imagePullPolicy Values
| Policy | When to Pull | Default When |
|--------|-------------|-------------|
| `Always` | Every pod start | tag is `latest` |
| `IfNotPresent` | Only if not on node | tag is pinned version |
| `Never` | Never pull | (manual image load) |

**Best Practice**: Use pinned digests for production:
```yaml
image: cazzzzz/trf-frontend-hipster@sha256:abc123...
```

### Security Improvements
```yaml
# Run as non-root
securityContext:
  runAsNonRoot: true
  runAsUser: 1000
  readOnlyRootFilesystem: true

# Drop all capabilities
securityContext:
  capabilities:
    drop: ["ALL"]
```

### Private Registry
If images are in a private registry, create a Secret:
```bash
kubectl create secret docker-registry regcred \
  --docker-server=registry.example.com \
  --docker-username=user \
  --docker-password=pass \
  --namespace hipster
```
Then reference in pod spec: `imagePullSecrets: [{name: regcred}]`

---

## Chapter 17 — Helm

### Why Helm?
- **Templating**: `{{ .Values.replicas }}` instead of hardcoded values
- **Lifecycle**: install, upgrade, rollback, uninstall as atomic operations
- **Reusability**: share charts, override `values.yaml` per environment
- **Hooks**: run Jobs before/after install (used for MongoDB init jobs)

### Chart Structure (this project)
```
hipstershop/
├── Chart.yaml              # Metadata: name, version, description
├── values.yaml             # Default values (override at install time)
└── templates/
    ├── _helpers.tpl        # Reusable template functions ({{ define }})
    ├── namespace.yaml
    ├── configmaps.yaml
    ├── secrets.yaml
    ├── database/
    │   ├── mongodb-services.yaml
    │   ├── mongodb-statefulset.yaml
    │   ├── mongo-init-job.yaml      # post-install hook weight 1
    │   ├── mongo-seed-job.yaml      # post-install hook weight 2
    │   └── mongo-migrate-job.yaml   # post-install hook weight 3
    ├── services/           # 12 service templates
    ├── gateway/            # GatewayClass, Gateway, 12 HTTPRoutes
    └── hpa/               # HPA + loadgenerator
```

### Template Syntax
```yaml
# Values reference
replicas: {{ .Values.replicas.frontend }}

# Built-in objects
namespace: {{ .Release.Namespace }}
chart: {{ .Chart.Name }}-{{ .Chart.Version }}

# Pipe functions
image: {{ .Values.images.mongodb | quote }}
port: {{ .Values.ports.cartservice | toString }}

# Conditional
{{- if .Values.hpa.enabled }}
...
{{- end }}

# Include helper
{{- include "hipstershop.labels" . | nindent 4 }}
```

### Helm Hooks (MongoDB Jobs)
```yaml
annotations:
  "helm.sh/hook": post-install           # Run after all resources are created
  "helm.sh/hook-weight": "1"             # Lower weight runs first
  "helm.sh/hook-delete-policy": hook-succeeded  # Delete job when successful
```

### Helm Commands
```bash
# Validate templates
helm lint ./hipstershop
helm template hipstershop ./hipstershop --namespace hipster

# Install
helm install hipstershop ./hipstershop --namespace hipster --create-namespace

# Upgrade with a values override
helm upgrade hipstershop ./hipstershop \
  --namespace hipster \
  --set replicas.frontend=4 \
  --set mongodb.rootPassword=newpass

# Rollback to previous revision
helm rollback hipstershop 1 --namespace hipster

# History
helm history hipstershop --namespace hipster

# Uninstall
helm uninstall hipstershop --namespace hipster
```

---

## Chapter 18 — Cart & Checkout Service Deep Dive

### Cart Service (your service)

**Language**: ASP.NET Core (.NET 8)  
**Port**: 7070 (set via `ASPNETCORE_HTTP_PORTS=7070`)  
**Image**: `cazzzzz/trf-cartservice-hipster:v1`

**What it does**:
- Manages shopping cart items per user
- Stores carts in MongoDB `cart_db.carts` collection
- Connects to MongoDB replica set via SCRAM-SHA-256 authentication

**Key Implementation Decisions**:

1. **initContainer** — waits for DB auth before main container starts
   - Uses `mongosh` to test connection to `cart_db` with `cart_user`
   - Retries every 3s until successful
   - This prevents ASP.NET from starting and crashing because DB is unavailable

2. **tcpSocket probes (not httpGet)** — ASP.NET Core doesn't expose a lightweight `/_healthz` HTTP endpoint by default in this implementation, so TCP connection check is used
   - readiness: `initialDelaySeconds: 30` — ASP.NET takes time to JIT compile
   - liveness: `initialDelaySeconds: 60` — more tolerant for first start

3. **MongoDB URI with env var substitution**:
```yaml
- name: MONGO_URI
  value: "mongodb://$(MONGO_USERNAME):$(MONGO_PASSWORD)@mongodb-0.mongo-headless.hipster.svc.cluster.local:27017,mongodb-1...,mongodb-2.../cart_db?replicaSet=rs0&authSource=cart_db&authMechanism=SCRAM-SHA-256"
```
> `$(MONGO_USERNAME)` is a Kubernetes env var reference — K8s resolves it from the `MONGO_USERNAME` env var before passing to the container.

4. **Resources**: `cpu: 200m/300m, memory: 256Mi/512Mi` — heavier than most services because ASP.NET Core has a larger memory footprint than Go/Node.js.

5. **RollingUpdate**: `maxUnavailable: 1, maxSurge: 1` with `terminationGracePeriodSeconds: 5`

**Deployment flow for Cart**:
```
Scheduler assigns pod → 
initContainer starts (mongosh waits for cart_db auth) → 
initContainer exits 0 → 
Main container starts (ASP.NET Core binds port 7070) →
readinessProbe starts after 30s delay →
tcpSocket connects to 7070 → 
Pod added to Service endpoints → 
Traffic flows
```

---

### Checkout Service (your service)

**Language**: Go  
**Port**: 5050  
**Image**: `cazzzzz/trf-checkoutservice-hipster:latest`

**What it does**:
- Orchestrates the entire checkout flow
- Calls 6 downstream services
- Persists orders in MongoDB `order_db`

**The 6-service fan-out** (sequential in code):
```
POST /checkout received
  ↓
1. GET cartservice:7070           → retrieve cart items
2. GET productcatalogservice:3550 → get product details (prices etc.)
3. GET currencyservice:7000       → currency conversion
4. POST paymentservice:50051      → charge the card
5. GET shippingservice:50051      → calculate shipping
6. POST emailservice:8080         → send confirmation email
  ↓
7. Save order to MongoDB order_db.orders
8. Save order event to order_db.order_events (event sourcing pattern)
  ↓
Return 200 OK with order ID
```

**Key env vars from ConfigMap** (service addresses injected via `service-addresses`):
```yaml
PRODUCT_CATALOG_SERVICE_ADDR: "productcatalogservice:3550"
SHIPPING_SERVICE_ADDR: "shippingservice:50051"
PAYMENT_SERVICE_ADDR: "paymentservice:50051"
EMAIL_SERVICE_ADDR: "emailservice:8080"
CURRENCY_SERVICE_ADDR: "currencyservice:7000"
CART_SERVICE_ADDR: "cartservice:7070"
```

**httpGet probes** (Go apps easily expose HTTP healthz):
```yaml
readinessProbe:
  httpGet:
    path: "/_healthz"
    port: 5050
livenessProbe:
  httpGet:
    path: "/_healthz"
    port: 5050
```

**MongoDB**: Uses `order_db` for orders and `order_events` collection (event sourcing — each state change is an immutable event).

---

## Chapter 19 — Viva Q&A Bank

### Cluster & Architecture

**Q1: What is the role of HAProxy in this architecture?**
A: HAProxy is an external load balancer running outside the Kubernetes cluster. It listens on port 80/443 and forwards traffic to the kgateway Service's NodePort on all cluster nodes. It also performs health checks on nodes and distributes load. Without it, users would have to know specific node IPs and NodePort numbers.

**Q2: What is kubeadm and what does it set up?**
A: kubeadm is the official bootstrapping tool for Kubernetes. It automates setup of: kube-apiserver, etcd, kube-scheduler, kube-controller-manager on the control plane, and configures kubelets + joins worker nodes. It also generates TLS certificates for all control plane components.

**Q3: What happens when you run `kubectl apply`?**
A: kubectl → kube-apiserver (admission control + validation) → stored in etcd → controller watches etcd → controller creates resources (e.g., ReplicaSet controller creates pods) → scheduler assigns pods to nodes → kubelet on that node pulls images and starts containers.

**Q4: What is etcd and why does it matter?**
A: etcd is the distributed key-value store that is the single source of truth for the entire cluster state. If etcd data is lost, the cluster config is lost. This is why etcd backups are critical in production.

---

### Services & Networking

**Q5: What is the difference between ClusterIP and Headless service?**
A: ClusterIP gets a virtual IP (VIP) from Kubernetes; kube-proxy routes traffic to a random healthy pod. Headless (`clusterIP: None`) has no VIP; CoreDNS returns all individual pod IPs. MongoDB uses headless so the replica set driver can connect to specific pods (PRIMARY vs SECONDARY) using stable DNS names.

**Q6: How does CoreDNS resolve service names?**
A: CoreDNS watches the Kubernetes API for Service and Endpoint changes. It creates DNS records: `<service>.<namespace>.svc.cluster.local` → ClusterIP (for regular services) or all Pod IPs (for headless). Short names like `cartservice` also work from same namespace because the pod's resolv.conf has `search hipster.svc.cluster.local` as a search domain.

**Q7: What is kube-proxy doing?**
A: kube-proxy runs on every node and programs iptables (or IPVS) rules. When a Pod sends traffic to a Service's ClusterIP:Port, iptables DNAT rules redirect it to one of the healthy pod endpoints chosen randomly (or weighted with IPVS).

**Q8: Why do we need a Headless Service for StatefulSets?**
A: StatefulSet pods need stable DNS names for ordered startup and direct addressing. The Headless Service gives each pod a predictable DNS: `pod-name.service-name.namespace.svc.cluster.local`. This is how MongoDB pods discover each other for replica set formation.

---

### Workloads

**Q9: What is the difference between Deployment and StatefulSet?**
A: Deployment: pods are interchangeable, get random names (frontend-abc123), no stable storage, can be scaled up/down in any order. StatefulSet: pods have stable ordered names (mongodb-0, 1, 2), each gets its own PVC that persists across restarts, pods start/stop in ordered sequence.

**Q10: Why does cartservice use an initContainer?**
A: The ASP.NET Core application would crash on startup if MongoDB auth isn't ready. The initContainer (using mongosh) tests the DB connection first and blocks until it succeeds. This ensures the main container only starts when its dependency is available, which is a more reliable approach than retry logic in the app itself.

**Q11: What is a Job vs CronJob?**
A: Job runs a task once and exits. CronJob schedules Jobs on a cron schedule. Our MongoDB init/seed/migrate are Jobs — they run once after install and terminate. `backoffLimit: 10` means K8s retries the pod up to 10 times if it fails.

**Q12: What is `terminationGracePeriodSeconds`?**
A: When a pod is deleted, Kubernetes sends `SIGTERM` to the container. `terminationGracePeriodSeconds: 5` means K8s waits up to 5 seconds for the app to clean up (finish in-flight requests) before sending `SIGKILL`. This enables graceful shutdown.

---

### ConfigMaps & Secrets

**Q13: What is the difference between `data` and `stringData` in a Secret?**
A: `data` requires values to be base64-encoded. `stringData` accepts plain text and Kubernetes encodes it automatically. Both result in base64-encoded values in the cluster. `stringData` is more convenient for humans writing manifests; use `data` when you have binary content.

**Q14: How are ConfigMaps consumed in this project?**
A: Two ways: (1) `envFrom.configMapRef` — ALL keys from the ConfigMap become environment variables. (2) `env.valueFrom.configMapKeyRef` — a specific key mapped to a specific env var name. Example: `hipster-config` is injected via `envFrom` to all services. `service-ports` is accessed via `valueFrom` for the specific PORT value.

**Q15: What happens if a Secret referenced by a pod doesn't exist?**
A: The pod will fail to start with `CreateContainerConfigError`. The pod stays in a pending/error state until the Secret is created. This is why order of operations matters — Secrets must exist before pods that reference them.

---

### Probes

**Q16: What is the difference between readinessProbe and livenessProbe?**
A: readinessProbe controls **traffic routing** — a failing readiness probe removes the pod from Service endpoints (pod still runs, just gets no traffic). livenessProbe controls **container restart** — a failing liveness probe causes kubelet to restart the container. Both are maintained independently.

**Q17: Why does cartservice use tcpSocket instead of httpGet?**
A: The ASP.NET Core cartservice doesn't expose an HTTP health endpoint. A tcpSocket probe just checks if the port is open and accepting connections, which is sufficient to confirm the service is running. This is a simpler probe mechanism for services that don't have HTTP.

**Q18: What is `failureThreshold`?**
A: The number of consecutive probe failures before the action is taken. For cartservice: `failureThreshold: 6` means the probe must fail 6 times (6 × 10s = 60s of failures) before K8s takes action. This prevents flapping (one transient failure killing/unrouting the pod).

---

### HPA & Scaling

**Q19: What happens when HPA scales up?**
A: HPA controller detects metric above threshold → updates Deployment's `spec.replicas` → Deployment controller creates new pods → scheduler assigns pods to nodes → kubelet starts containers → readinessProbe must pass → pods added to Service endpoints.

**Q20: Why does HPA need metrics-server?**
A: HPA queries the Kubernetes Metrics API (`metrics.k8s.io`). This API is implemented by metrics-server, which collects CPU/MEM from kubelets. Without metrics-server, HPA gets `unable to get metrics` error and cannot scale.

**Q21: What is the stabilizationWindowSeconds in HPA behavior?**
A: It's a cool-down window that prevents thrashing. `scaleDown.stabilizationWindowSeconds: 20` means HPA waits 20 seconds of sustained low load before scaling down. `scaleUp.stabilizationWindowSeconds: 5` means it reacts fast to load spikes (only waits 5s).

**Q22: What is the difference between `selectPolicy: Max` in scaleUp?**
A: HPA has two scaleUp policies: (1) add 100% of current pods (double), (2) add 2 pods. `selectPolicy: Max` says "pick whichever gives more pods." With 2 pods: doubling gives 2 new pods = 4 total; adding 2 gives 2 new = 4 total (same in this case, but Max kicks in when they differ).

---

### Data Persistence

**Q23: What is a StorageClass and why do we need one?**
A: StorageClass is a recipe for creating PersistentVolumes. It specifies the provisioner (NFS CSI driver), parameters, and reclaim policy. Without a StorageClass, you'd have to manually create PVs for each PVC. With `nfs` StorageClass, PVCs are satisfied automatically.

**Q24: What happens to MongoDB data if a pod crashes?**
A: Nothing is lost. The PVC is separate from the pod lifecycle. When the pod restarts (new pod gets same name because StatefulSet), it re-attaches to the same PVC. The data in `/data/db` is preserved on the NFS server.

**Q25: Why use `ReadWriteOnce` and not `ReadWriteMany` for MongoDB?**
A: MongoDB's data directory (`/data/db`) should only be written by one process at a time. `ReadWriteOnce` enforces this. Each pod has its own PVC, and each PVC is only mounted by one pod at a time. `ReadWriteMany` would allow multiple pods to mount the same PVC simultaneously, which would corrupt MongoDB data.

---

### Gateway & Routing

**Q26: What is the Gateway API and how is it different from Ingress?**
A: Ingress is the old standard — it's a single resource with limited functionality and relies on annotations for advanced features (rewrites, CORS). Gateway API is the new standard with dedicated resources (GatewayClass, Gateway, HTTPRoute) providing first-class support for URL rewriting, traffic splitting, header manipulation etc.

**Q27: How does URL rewriting work in our HTTPRoutes?**
A: Envoy applies the rewrite filter before forwarding. For `/api/auth/login → /login`: Envoy receives the request with path `/api/auth/login`, applies `ReplaceFullPath: /login`, then forwards request with path `/login` to authservice. The service never sees `/api/auth/login`.

**Q28: What is `allowedRoutes.namespaces.from: Same`?**
A: Restricts which namespaces can attach HTTPRoutes to this Gateway. `Same` means only HTTPRoutes in the `hipster` namespace can use this Gateway. This prevents other namespaces from hijacking the gateway.

---

### Helm

**Q29: What is `helm.sh/hook` and how does it work here?**
A: Helm hooks allow resources to run at specific lifecycle points. `post-install` hooks run after all regular templates are applied. The MongoDB jobs use `hook-weight` to control order: `mongo-init-replicaset` (weight 1) runs first, then `mongo-seed-products` (weight 2), then `mongo-migrate-shopdb-data` (weight 3).

**Q30: What is `helm.sh/hook-delete-policy: hook-succeeded`?**
A: After a hook resource (Job) completes successfully, Helm automatically deletes it. This prevents completed Jobs from cluttering the namespace. If the Job fails, it's kept for debugging.

**Q31: How do you override values in Helm without editing values.yaml?**
A: Using `--set` flag: `helm install hipstershop ./hipstershop --set replicas.frontend=4`. Or create a custom override file: `helm install hipstershop ./hipstershop -f production-values.yaml`. The override values merge with defaults in values.yaml.

---

### Rolling Update

**Q32: How does RollingUpdate avoid downtime?**
A: With `replicas: 2, maxUnavailable: 1, maxSurge: 1`: at all times at least 1 pod (replicas - maxUnavailable = 1) is serving traffic. The new pod must pass readinessProbe before traffic is routed to it and an old pod is terminated. So traffic flows continuously through the update.

**Q33: How do you roll back a bad deployment?**
A: `kubectl rollout undo deployment/frontend -n hipster`. This reverts to the previous ReplicaSet. Kubernetes keeps the last 10 ReplicaSets by default (configurable via `revisionHistoryLimit`). You can also rollback to a specific revision: `kubectl rollout undo deployment/frontend --to-revision=2`.

---

### Security & RBAC

**Q34: What is a ServiceAccount?**
A: A ServiceAccount is a bot identity for pods. Every pod runs as a ServiceAccount (default: `default`). The SA has a token mounted in the pod at `/var/run/secrets/kubernetes.io/serviceaccount/token`. This token can be used to authenticate API calls to kube-apiserver.

**Q35: What is the principle of least privilege in RBAC?**
A: Each ServiceAccount should only have the minimum permissions needed. If a pod only needs to read ConfigMaps, give it a Role with only `get/list ConfigMaps`. This limits blast radius if a pod is compromised — the attacker can't do more than the SA is permitted.

---

### Observability Deep Dive

**Q36: What is distributed tracing and why is it important for microservices?**
A: Distributed tracing tracks a request across multiple services. Each service adds a span to a trace. In an HTTP request that touches 6 services (like checkout), you can see exactly which service was slow or errored. Without tracing, debugging microservices is like debugging a black box.

**Q37: What is OTEL (OpenTelemetry)?**
A: OpenTelemetry is a vendor-neutral standard for tracing, metrics, and logs. Services use the OTEL SDK to create spans and export them to a collector. Our services send traces to `jaeger:4317` (OTLP gRPC endpoint). Jaeger implements the OTEL collector protocol.

---

### Network Policies

**Q38: What is the default network behavior in Kubernetes without NetworkPolicies?**
A: All pods can communicate with all other pods cluster-wide, regardless of namespace. No egress restrictions either. NetworkPolicies are additive — you start with allow-all and add restrictions.

**Q39: If you apply a NetworkPolicy with an empty `ingress: []`, what happens?**
A: All ingress is denied to the matching pods. An empty array means "no allowed sources." This is the deny-all pattern: first apply a deny-all policy, then add specific allow rules.

---

### Extra Deep Questions

**Q40: What would happen if the metrics-server pod crashes?**
A: HPA stops working — it can no longer get CPU/MEM metrics. Existing pods continue running. Deployments still work. But autoscaling stops. You must restore metrics-server for HPA to resume.

**Q41: How does MongoDB replica set election work?**
A: When the PRIMARY goes down, SECONDARY nodes hold an election. A SECONDARY wins if it gets a majority (quorum) of votes. With 3 nodes: quorum is 2. Priority matters: mongodb-0 has priority 2 (configured in our init job), so it will be preferred as PRIMARY after re-election.

**Q42: What is the difference between `ReplacePrefixMatch` and `ReplaceFullPath` in URLRewrite?**
A: `ReplaceFullPath` replaces the entire path. `/api/checkout → /checkout`. `ReplacePrefixMatch` replaces only the prefix. `/api/cart/items → /cart/items` (only `/api/cart` prefix becomes `/cart`, rest of path is preserved). Use `ReplaceFullPath` for exact routes, `ReplacePrefixMatch` for prefix routes.

**Q43: What is `ASPNETCORE_HTTP_PORTS` used for in cartservice?**
A: ASP.NET Core 8 uses `ASPNETCORE_HTTP_PORTS` (not `ASPNETCORE_URLS`) to configure which HTTP port to listen on. Setting it to `7070` makes the ASP.NET Core app bind to port 7070 on all interfaces.

**Q44: Why does the MongoDB init job use `bash -c` with a here-doc style script?**
A: The init logic is complex: wait for 3 pods, initiate replica set, wait for PRIMARY election, create admin user, create 7 app users. Putting all this in a single bash script in the Job's command allows sequential, error-checked execution (`set -e` aborts on any error).

**Q45: What does `terminationGracePeriodSeconds: 5` mean for the cart service?**
A: When K8s decides to terminate cartservice (during rolling update or scale-down), it sends SIGTERM. The app has 5 seconds to finish in-flight requests and exit cleanly. After 5 seconds, K8s sends SIGKILL (forceful kill). ASP.NET Core handles this gracefully by stopping accepting new connections and draining active ones.

**Q46: How does the loadgenerator help demonstrate HPA?**
A: It generates continuous HTTP load against frontend (every 100ms). This drives CPU utilization above the 70% threshold. HPA detects this via metrics-server and scales frontend from 2 to up to 5 pods. This demonstrates autoscaling in action during the presentation.

**Q47: What is the significance of `prioritize 2` in MongoDB replica set members?**
A: Higher priority means preferred for PRIMARY election. `mongodb-0` has priority 2, others have priority 1. This means after any re-election, kubernetes will prefer mongodb-0 as PRIMARY, providing predictable behavior.

**Q48: Why are there three MongoDB Jobs (init, seed, migrate)?**
A: Separation of concerns + ordered execution: (1) init creates the replica set and all users — must happen first. (2) seed populates product catalog — can only happen after users exist. (3) migrate moves legacy `shopdb` data (users, carts) — can happen independently after DB is up. Helm hook weights (1, 2, 3) enforce this order.

**Q49: What would you add to make this production-ready?**
A: (1) NetworkPolicies for micro-segmentation. (2) Sealed Secrets or Vault for credential management. (3) Non-root containers with readOnlyRootFilesystem. (4) Resource quotas per namespace. (5) PodDisruptionBudgets to maintain availability during node maintenance. (6) CI/CD pipeline with helm upgrade. (7) RBAC with least-privilege ServiceAccounts. (8) Image scanning in CI. (9) OAuth/OIDC at the gateway. (10) Multiple HPA targets (not just frontend).

**Q50: What is a PodDisruptionBudget (PDB)?**
A: A PDB prevents too many pods from being unavailable simultaneously during voluntary disruptions (node drain, rolling updates). Example: `minAvailable: 1` for cartservice ensures at least 1 pod is always serving even during maintenance. K8s won't drain a node if doing so would violate the PDB.

---

## Quick Reference — All Services

| Service | Language | Port | Database | Probes | replicas |
|---------|----------|------|----------|--------|---------|
| frontend | Go | 8080 (svc:80) | none | httpGet /_healthz | 2 (HPA:2-5) |
| authservice | Node.js | 8081 | auth_db | httpGet /_healthz | 2 |
| cartservice | ASP.NET Core | 7070 | cart_db | **tcpSocket** | 2 |
| checkoutservice | Go | 5050 | order_db | httpGet /_healthz | 2 |
| paymentservice | Node.js | 50051 | payment_db | httpGet /_healthz | 2 |
| productcatalogservice | Go | 3550 | catalog_db | httpGet /_healthz | 2 |
| shippingservice | Go | 50051 | none | httpGet /_healthz | 2 |
| currencyservice | Node.js | 7000 | none | httpGet /_healthz | 2 |
| emailservice | Python | 8080 | notification_db | httpGet /_healthz | 2 |
| recommendationservice | Python | 8080 | analytics_db | httpGet /_healthz | 2 |
| adservice | Java | 9555 | none | httpGet /_healthz | 2 |
| assistantservice | Python | 8080 | none | httpGet /_healthz | 2 |
| mongodb | - | 27017 | - | **exec mongosh** | 3 (StatefulSet) |
