# HipsterShop — Kubernetes Architecture Reference

> **Setup**: kubeadm | HAProxy External LB | kgateway (Envoy) API Gateway | Namespace: `hipster`

---

## Cluster Component Overview

| Layer | Component | Details |
|-------|-----------|---------|
| External | HAProxy | Load balancer, forwards port 80/443 to kgateway NodePort |
| Gateway | kgateway (Envoy) | GatewayClass `kgateway.dev/kgateway`, handles all HTTP routing |
| Application | 12 Microservices | All ClusterIP, 2 replicas each, RollingUpdate |
| Database | MongoDB StatefulSet | 3 replicas (rs0), Headless + ClusterIP services |
| Autoscaling | HPA | frontend-hpa, autoscaling/v2, CPU 70% + MEM 80% |
| Observability | Prometheus + Grafana + Jaeger | monitoring + observability namespaces |
| Storage | NFS StorageClass | PVCs for MongoDB pods (5Gi each) |

---

## Diagram 1 — Full Cluster Architecture

```mermaid
graph TB
    User["External User Browser"]
    HAP["HAProxy External Load Balancer Port 80 443"]
    GWS["kgateway NodePort Service"]

    subgraph hipster["hipster namespace"]
        GW["Gateway: hipstershop-gateway Port 80 HTTP"]
        FE["frontend ClusterIP 80to8080 2 Pods"]
        AUTH["authservice ClusterIP 8081 2 Pods"]
        CART["cartservice ClusterIP 7070 2 Pods ASP.NET"]
        CHK["checkoutservice ClusterIP 5050 2 Pods Go"]
        PAY["paymentservice ClusterIP 50051 2 Pods"]
        CAT["productcatalogservice ClusterIP 3550 2 Pods"]
        SHIP["shippingservice ClusterIP 50051 2 Pods"]
        CUR["currencyservice ClusterIP 7000 2 Pods"]
        EML["emailservice ClusterIP 8080 2 Pods"]
        REC["recommendationservice ClusterIP 8080 2 Pods"]
        AD["adservice ClusterIP 9555 2 Pods"]
        AST["assistantservice ClusterIP 8080 2 Pods"]
        MHEAD["Service: mongo-headless clusterIP None Port 27017"]
        MDB0["mongodb-0 PRIMARY StatefulSet PVC 5Gi NFS"]
        MDB1["mongodb-1 SECONDARY StatefulSet PVC 5Gi NFS"]
        MDB2["mongodb-2 SECONDARY StatefulSet PVC 5Gi NFS"]
        HPA["frontend-hpa autoscaling/v2 min2 max5 CPU70 MEM80"]
    end

    subgraph mon["monitoring namespace"]
        PROM["Prometheus kube-prometheus-stack"]
        GRAF["Grafana Dashboards"]
    end

    subgraph obs["observability namespace"]
        JAEGER["Jaeger All-in-One OTEL Port 4317"]
    end

    User --> HAP
    HAP --> GWS
    GWS --> GW
    GW --> FE
    GW --> AUTH
    GW --> CART
    GW --> CHK
    GW --> PAY
    GW --> CAT
    GW --> SHIP
    GW --> CUR
    GW --> EML
    GW --> REC
    GW --> AD
    GW --> AST
    FE --> CART
    FE --> CAT
    FE --> CUR
    FE --> REC
    FE --> AD
    FE --> AST
    CHK --> PAY
    CHK --> SHIP
    CHK --> EML
    CHK --> CUR
    CHK --> CAT
    CHK --> CART
    CART --> MHEAD
    AUTH --> MHEAD
    CHK --> MHEAD
    CAT --> MHEAD
    PAY --> MHEAD
    EML --> MHEAD
    REC --> MHEAD
    MHEAD --> MDB0
    MHEAD --> MDB1
    MHEAD --> MDB2
    HPA -.-> FE
    PROM -.-> FE
    GRAF -.-> PROM
    JAEGER -.-> FE
```

---

## Diagram 2 — Request Flow (User Buying a Product)

```mermaid
sequenceDiagram
    actor U as User Browser
    participant HAP as HAProxy
    participant GW as kgateway Envoy
    participant FE as frontend 8080
    participant AUTH as authservice 8081
    participant CAT as productcatalogservice 3550
    participant CART as cartservice 7070
    participant CHK as checkoutservice 5050
    participant PAY as paymentservice 50051
    participant SHIP as shippingservice 50051
    participant EML as emailservice 8080
    participant MONGO as MongoDB rs0

    U->>HAP: GET /
    HAP->>GW: Forward NodePort
    GW->>FE: HTTPRoute frontend-route
    FE-->>U: Homepage HTML

    U->>HAP: POST /api/auth/login
    HAP->>GW: Forward
    GW->>AUTH: URLRewrite to /login
    AUTH->>MONGO: Validate in auth_db
    AUTH-->>U: JWT token in cookie

    U->>HAP: GET /product/OLJCESPC7Z
    GW->>FE: HTTPRoute /product/*
    FE->>CAT: GET productcatalogservice:3550/products/id
    CAT->>MONGO: Query catalog_db.products
    CAT-->>FE: Product data
    FE-->>U: Product page

    U->>HAP: POST /api/cart
    GW->>CART: URLRewrite /api/cart to /cart
    CART->>MONGO: Upsert in cart_db
    CART-->>U: Cart updated

    U->>HAP: POST /api/checkout
    GW->>CHK: URLRewrite to /checkout
    CHK->>CART: Get cart via cartservice:7070
    CHK->>CAT: Get products via productcatalogservice:3550
    CHK->>CUR: Convert via currencyservice:7000
    CHK->>PAY: Charge via paymentservice:50051
    PAY->>MONGO: Save charge in payment_db
    CHK->>SHIP: Quote via shippingservice:50051
    CHK->>EML: Notify via emailservice:8080
    EML->>MONGO: Log in notification_db
    CHK->>MONGO: Save order in order_db
    CHK-->>U: Order confirmed
```

---

## Diagram 3 — Cart Service Deep Dive

```mermaid
graph TB
    subgraph CartPod["cartservice Pod ASP.NET Core port 7070"]
        subgraph IC["initContainer wait-for-cart-mongo-auth"]
            IC1["Image: mongo:7.0"]
            IC2["Reads CART_MONGO_USERNAME from Secret mongodb-users"]
            IC3["Runs mongosh connection test to cart_db"]
            IC4["Retries every 3s until auth confirms"]
        end
        subgraph MC["Main Container server"]
            MC1["ASPNETCORE_HTTP_PORTS=7070"]
            MC2["MONGO_URI=mongodb://MONGO_USERNAME:MONGO_PASSWORD@mongodb-0...,mongodb-1...,mongodb-2.../cart_db?replicaSet=rs0"]
            MC3["readinessProbe tcpSocket port 7070 delay30 period10 failThresh6"]
            MC4["livenessProbe tcpSocket port 7070 delay60 period10 failThresh6"]
            MC5["cpu requests 200m limits 300m mem requests 256Mi limits 512Mi"]
        end
    end

    SEC["Secret mongodb-users CART_MONGO_USERNAME CART_MONGO_PASSWORD"]
    CM1["ConfigMap hipster-config envFrom all keys"]
    CM2["ConfigMap mongodb-config CART_DB_NAME=cart_db"]

    IC --> MC
    SEC --> CartPod
    CM1 --> CartPod
    CM2 --> CartPod

    MHEAD["mongo-headless Service clusterIP None stable Pod DNS"]
    MDB0["mongodb-0 PRIMARY priority 2 PVC 5Gi NFS"]
    MC --> MHEAD
    MHEAD --> MDB0
```

---

## Diagram 4 — Checkout Service Fan-Out

```mermaid
graph LR
    GW["kgateway POST /api/checkout rewrite to /checkout"]
    CHK["checkoutservice Go port 5050\nWrites order_db via MongoDB RS URI\nRollingUpdate 2 Pods"]

    GW --> CHK
    CHK -->|"1 GET cartservice:7070"| CART["cartservice reads cart_db"]
    CHK -->|"2 GET productcatalogservice:3550"| CAT["productcatalog reads catalog_db"]
    CHK -->|"3 GET currencyservice:7000"| CUR["currencyservice no DB"]
    CHK -->|"4 POST paymentservice:50051"| PAY["paymentservice writes payment_db"]
    CHK -->|"5 GET shippingservice:50051"| SHIP["shippingservice no DB"]
    CHK -->|"6 POST emailservice:8080"| EML["emailservice writes notification_db"]
    CHK -->|"7 direct MongoDB URI"| MONGO["order_db.orders and order_events"]
```

---

## Diagram 5 — MongoDB Replica Set

```mermaid
graph TB
    subgraph SS["StatefulSet mongodb serviceName=mongo-headless replicas=3"]
        subgraph P0["mongodb-0 PRIMARY priority 2"]
            CMD0["mongod --replSet rs0 --bind_ip_all"]
            RD0["readinessProbe exec mongosh ping delay20 period10"]
            PVC0["PVC mongo-data-0 5Gi ReadWriteOnce NFS /data/db"]
        end
        subgraph P1["mongodb-1 SECONDARY priority 1"]
            CMD1["mongod --replSet rs0 --bind_ip_all"]
            PVC1["PVC mongo-data-1 5Gi ReadWriteOnce NFS"]
        end
        subgraph P2["mongodb-2 SECONDARY priority 1"]
            CMD2["mongod --replSet rs0 --bind_ip_all"]
            PVC2["PVC mongo-data-2 5Gi ReadWriteOnce NFS"]
        end
    end

    HS["Service mongo-headless clusterIP None port 27017\nmongodb-0.mongo-headless.hipster.svc.cluster.local\nmongodb-1.mongo-headless.hipster.svc.cluster.local\nmongodb-2.mongo-headless.hipster.svc.cluster.local"]

    subgraph Jobs["Post-Install Jobs Helm Hooks"]
        J1["Job mongo-init-replicaset hook-weight 1\nWaits for all pods, rs.initiate rs0\nCreates admin user + 7 app users"]
        J2["Job mongo-seed-products hook-weight 2\nSeeds 9 products into catalog_db"]
        J3["Job mongo-migrate-shopdb-data hook-weight 3\nMigrates users and carts from shopdb"]
    end

    HS --> P0
    HS --> P1
    HS --> P2
    P0 <--> P1
    P0 <--> P2
    J1 --> HS
    J2 --> HS
    J3 --> HS
```

---

## Diagram 6 — HPA + Observability

```mermaid
graph TB
    LG["loadgenerator busybox 3 replicas\nhits frontend every 0.1s"]
    FE["frontend Deployment\n2 to 5 Pods RollingUpdate"]
    HPA["frontend-hpa autoscaling/v2\nscaleUp CPU over 70 or MEM over 80\nscaleDown stabilize 20s"]
    MS["metrics-server kube-system\nCollects kubelet CPU MEM stats"]
    PROM["Prometheus monitoring ns\nScrapes /metrics from pods"]
    GRAF["Grafana monitoring ns\nDashboards port 80"]
    JAEGER["Jaeger observability ns\nOTEL gRPC port 4317\nUI port 16686"]
    APP["All Services\nENABLE_TRACING=1\nCOLLECTOR_SERVICE_ADDR=jaeger:4317"]

    LG --> FE
    MS --> HPA
    HPA --> FE
    PROM --> FE
    GRAF --> PROM
    APP --> JAEGER
```

---

## Diagram 7 — NFS Data Persistence

```mermaid
graph TB
    NFS["NFS Server\nExternal shared storage"]
    SC["StorageClass: nfs\nDynamic Provisioner"]
    PVC0["PVC mongo-data-mongodb-0\n5Gi ReadWriteOnce Bound"]
    PVC1["PVC mongo-data-mongodb-1\n5Gi ReadWriteOnce Bound"]
    PVC2["PVC mongo-data-mongodb-2\n5Gi ReadWriteOnce Bound"]
    PV0["PV auto-provisioned by NFS"]
    PV1["PV auto-provisioned by NFS"]
    PV2["PV auto-provisioned by NFS"]
    VCT["volumeClaimTemplates in StatefulSet\nname: mongo-data\nstorageClassName: nfs\nstorage: 5Gi\naccessModes: ReadWriteOnce"]
    MDB0["mongodb-0 Pod\n/data/db"]
    MDB1["mongodb-1 Pod\n/data/db"]
    MDB2["mongodb-2 Pod\n/data/db"]

    NFS --> PV0
    NFS --> PV1
    NFS --> PV2
    SC --> PVC0
    SC --> PVC1
    SC --> PVC2
    PVC0 --> PV0
    PVC1 --> PV1
    PVC2 --> PV2
    VCT --> PVC0
    VCT --> PVC1
    VCT --> PVC2
    MDB0 --> PVC0
    MDB1 --> PVC1
    MDB2 --> PVC2
```

---

## Gateway Routing Table

| External Path | Match Type | Rewrites To | Backend | Port |
|---|---|---|---|---|
| `/` | Exact | none | frontend | 80 |
| `/product*` | PathPrefix | none | frontend | 80 |
| `/cart*` | PathPrefix | none | frontend | 80 |
| `/static/*` | PathPrefix | none | frontend | 80 |
| `/login /signup /logout /setCurrency /_healthz` | Exact | none | frontend | 80 |
| `/api/auth/login` | Exact | `/login` | authservice | 8081 |
| `/api/auth/signup` | Exact | `/signup` | authservice | 8081 |
| `/api/auth/logout` | Exact | `/logout` | authservice | 8081 |
| `/api/auth/me` | Exact | `/me` | authservice | 8081 |
| `/api/cart*` | PathPrefix | `/cart*` | cartservice | 7070 |
| `/api/checkout` | Exact | `/checkout` | checkoutservice | 5050 |
| `/api/currency/currencies` | Exact | `/currencies` | currencyservice | 7000 |
| `/api/currency/convert` | Exact | `/convert` | currencyservice | 7000 |
| `/api/email/send-confirmation` | Exact | `/send-confirmation` | emailservice | 8080 |
| `/api/payment/charge` | Exact | `/charge` | paymentservice | 50051 |
| `/api/products` | Exact | `/products` | productcatalogservice | 3550 |
| `/api/products/*` | PathPrefix | `/products/*` | productcatalogservice | 3550 |
| `/api/recommendations` | Exact | `/recommendations` | recommendationservice | 8080 |
| `/api/shipping*` | PathPrefix | `/*` | shippingservice | 50051 |
| `/api/ads` | Exact | `/ads` | adservice | 9555 |
| `/api/assistant/chat` | Exact | none | assistantservice | 8080 |

---

## Helm Install Commands

```bash
# Lint the chart first
helm lint ./hipstershop

# Dry-run (template-only)
helm template hipstershop ./hipstershop --namespace hipster

# Install
helm install hipstershop ./hipstershop --namespace hipster --create-namespace

# Upgrade after changes
helm upgrade hipstershop ./hipstershop --namespace hipster

# Uninstall
helm uninstall hipstershop --namespace hipster
```
