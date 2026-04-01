# HipsterShop — Demo Deployment Guide

> **Setup**: kubeadm cluster | HAProxy external LB | kgateway (Envoy) | NFS storage
> Run each phase in order. All commands are for the **control-plane node** unless noted.

---

## Phase 0 — Prerequisites Checklist

```bash
# Verify kubectl is pointing to your kubeadm cluster
kubectl cluster-info
kubectl get nodes -o wide          # All nodes must be Ready

# Verify Helm is installed (v3+)
helm version

# Verify cluster has at least
kubectl top nodes                  # Needs metrics-server
```

Expected output for `kubectl get nodes`:
```
NAME         STATUS   ROLES           AGE   VERSION
master       Ready    control-plane   ...   v1.XX.X
worker-1     Ready    <none>          ...   v1.XX.X
worker-2     Ready    <none>          ...   v1.XX.X
```

---

## Phase 1 — Install Infrastructure (One-Time Setup)

### 1.1 — Install metrics-server (Required for HPA)

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# If TLS fails in kubeadm (self-signed certs), patch with --kubelet-insecure-tls
kubectl patch deployment metrics-server -n kube-system \
  --type='json' \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'

# Verify (wait ~30s)
kubectl get deployment metrics-server -n kube-system
kubectl top nodes
```

### 1.2 — Install NFS StorageClass (Required for MongoDB PVCs)

```bash
# Add NFS subdir external provisioner
helm repo add nfs-subdir-external-provisioner \
  https://kubernetes-sigs.github.io/nfs-subdir-external-provisioner

helm repo update

# Install — replace NFS_SERVER_IP and NFS_PATH with your values
helm install nfs-provisioner nfs-subdir-external-provisioner/nfs-subdir-external-provisioner \
  --set nfs.server=<NFS_SERVER_IP> \
  --set nfs.path=<NFS_EXPORT_PATH> \
  --set storageClass.name=nfs \
  --set storageClass.defaultClass=true \
  --namespace nfs-provisioner \
  --create-namespace

# Verify StorageClass
kubectl get storageclass
# NAME   PROVISIONER   ...
# nfs    cluster.local/nfs-subdir-...   (default)
```

### 1.3 — Install kgateway (Required for API Gateway routing)

```bash
# Install kgateway CRDs first
helm upgrade --install kgateway-crds \
  oci://ghcr.io/kgateway-dev/charts/kgateway-crds \
  --namespace kgateway-system \
  --create-namespace \
  --version v2.0.3

# Install kgateway controller
helm upgrade --install kgateway \
  oci://ghcr.io/kgateway-dev/charts/kgateway \
  --namespace kgateway-system \
  --create-namespace \
  --version v2.0.3

# Verify kgateway pods are running
kubectl get pods -n kgateway-system
kubectl get gatewayclass
# NAME       CONTROLLER                  ACCEPTED
# kgateway   kgateway.dev/kgateway       True
```

### 1.4 — Verify HAProxy is configured

HAProxy must be pointing to your worker node IPs and the kgateway NodePort. After kgateway is deployed:

```bash
# Get the kgateway service NodePort
kubectl get svc -n hipster
# OR check kgateway-system namespace for the gateway proxy service
kubectl get svc -n kgateway-system

# Note the NodePort (30000-32767 range)
# Ensure HAProxy backend points to: <NODE_IP>:<NODEPORT>
```

---

## Phase 2 — Deploy Application

### Option A: Using Helm (Recommended — new Helm chart)

```bash
# Go to project directory
cd /path/to/HipsterShop

# Lint the chart first
helm lint ./hipstershop

# Dry-run to preview all generated manifests
helm template hipstershop ./hipstershop --namespace hipster

# Install (creates namespace automatically)
helm install hipstershop ./hipstershop \
  --namespace hipster \
  --create-namespace

# Watch the install progress
kubectl get pods -n hipster -w
```

### Option B: Using Kustomize (Original method)

```bash
# Apply all manifests using kustomize
cd /path/to/HipsterShop
kubectl apply -k kubernetes-manifests/

# Watch pods coming up
kubectl get pods -n hipster -w
```

---

## Phase 3 — Monitor Deployment Progress

```bash
# Watch all pods in the hipster namespace
kubectl get pods -n hipster -w

# Check pod status summary
kubectl get pods -n hipster

# Expected final state (all Running):
# NAME                                   READY   STATUS    RESTARTS   AGE
# adservice-xxx                          1/1     Running   0          5m
# assistantservice-xxx                   1/1     Running   0          5m
# authservice-xxx                        1/1     Running   0          5m
# cartservice-xxx                        1/1     Running   0          5m   ← your service
# checkoutservice-xxx                    1/1     Running   0          5m   ← your service
# currencyservice-xxx                    1/1     Running   0          5m
# emailservice-xxx                       1/1     Running   0          5m
# frontend-xxx                           1/1     Running   0          5m
# loadgenerator-xxx                      1/1     Running   0          5m
# mongodb-0                              1/1     Running   0          8m
# mongodb-1                              1/1     Running   0          7m
# mongodb-2                              1/1     Running   0          6m
# paymentservice-xxx                     1/1     Running   0          5m
# productcatalogservice-xxx              1/1     Running   0          5m
# recommendationservice-xxx              1/1     Running   0          5m
# shippingservice-xxx                    1/1     Running   0          5m

# Check MongoDB init jobs (Helm: post-install hooks)
kubectl get jobs -n hipster
# NAME                        COMPLETIONS   DURATION   AGE
# mongo-init-replicaset       1/1           2m         8m  ✅
# mongo-seed-products         1/1           30s        7m  ✅
# mongo-migrate-shopdb-data   1/1           15s        6m  ✅
```

---

## Phase 4 — Install Observability Stack

```bash
cd /path/to/HipsterShop

# Run the observability install script
bash install_observability.sh

# This installs:
# - Jaeger All-in-One  (observability namespace)
# - Prometheus + Grafana (monitoring namespace)

# Verify pods
kubectl get pods -n observability
kubectl get pods -n monitoring

# Wait for all pods to be Running (can take 2-3 minutes)
kubectl wait --for=condition=ready pod --all -n monitoring --timeout=300s
kubectl wait --for=condition=ready pod --all -n observability --timeout=300s
```

---

## Phase 5 — Verify Everything is Working

### 5.1 — Services and Endpoints

```bash
# Verify all services are created
kubectl get svc -n hipster

# Verify MongoDB replica set headless service
kubectl get svc mongo-headless -n hipster
# ClusterIP should show: None

# Check service endpoints (should have pod IPs)
kubectl get endpoints -n hipster

# Verify gateway and routes
kubectl get gateway -n hipster
kubectl get httproute -n hipster
```

### 5.2 — MongoDB Replica Set Verification

```bash
# Check MongoDB pods are running
kubectl get pods -n hipster -l app=mongodb

# Verify replica set status (exec into mongodb-0)
kubectl exec -it mongodb-0 -n hipster -- mongosh \
  -u admin -p mongopassword \
  --authenticationDatabase admin \
  --eval "rs.status().members.map(m => ({name: m.name, state: m.stateStr}))"

# Expected output:
# [ { name: 'mongodb-0:27017', state: 'PRIMARY' },
#   { name: 'mongodb-1:27017', state: 'SECONDARY' },
#   { name: 'mongodb-2:27017', state: 'SECONDARY' } ]
```

### 5.3 — Check ConfigMaps and Secrets

```bash
kubectl get configmaps -n hipster
# hipster-config, service-addresses, service-ports, mongodb-config, app-features

kubectl get secrets -n hipster
# app-secrets, mongodb-root, mongodb-users

# Check product catalog was seeded
kubectl exec -it mongodb-0 -n hipster -- mongosh \
  -u admin -p mongopassword \
  --authenticationDatabase admin \
  --eval "db.getSiblingDB('catalog_db').products.countDocuments()"
# Expected: 9
```

### 5.4 — HPA Verification

```bash
kubectl get hpa -n hipster
# NAME           REFERENCE             TARGETS           MINPODS   MAXPODS   REPLICAS
# frontend-hpa   Deployment/frontend   cpu: 45%/70%      2         5         2

# Watch HPA in real-time (loadgenerator will drive this up)
kubectl get hpa -n hipster -w
```

### 5.5 — Gateway Routing Verification

```bash
kubectl get gateway -n hipster
# NAME                  CLASS      ADDRESS   PROGRAMMED   AGE
# hipstershop-gateway   kgateway   ...       True         5m

kubectl get httproute -n hipster
# Should list all 14 routes as Accepted
```

---

## Phase 6 — Access the Application

### Option A: Via HAProxy (Production path)

```bash
# Access the app through HAProxy external IP
curl http://<HAPROXY_IP>/
# Should return HTML

# Login
curl -X POST http://<HAPROXY_IP>/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@test.com","password":"password123"}'

# Get products
curl http://<HAPROXY_IP>/api/products
```

### Option B: Via kubectl port-forward (Quick demo)

```bash
# Port-forward frontend directly
kubectl port-forward svc/frontend 8080:80 -n hipster

# Open browser: http://localhost:8080
```

### Option C: Via NodePort (Direct cluster access)

```bash
# Get the kgateway NodePort
NODEPORT=$(kubectl get svc -n hipster -l app=hipstershop -o jsonpath='{.items[0].spec.ports[0].nodePort}' 2>/dev/null || \
  kubectl get svc -n kgateway-system -o jsonpath='{.items[0].spec.ports[?(@.port==80)].nodePort}')

NODE_IP=$(kubectl get nodes -o jsonpath='{.items[1].status.addresses[0].address}')
echo "Access at: http://$NODE_IP:$NODEPORT"
```

---

## Phase 7 — Demo Commands (Show During Presentation)

### Demo 1: Show All Running Pods

```bash
kubectl get pods -n hipster -o wide
```

### Demo 2: Show HPA Autoscaling in Action

```bash
# Terminal 1 — Watch HPA
kubectl get hpa -n hipster -w

# Terminal 2 — Watch pod count change
kubectl get pods -n hipster -l app=frontend -w

# The loadgenerator is already hitting frontend every 0.1s
# Within 1-2 minutes you should see replicas: 2 → 3 → 4 → 5

# Manual load increase (open another terminal)
kubectl run extra-load --image=busybox --restart=Never -n hipster -- \
  /bin/sh -c "while true; do wget -q -O- http://frontend.hipster.svc.cluster.local/; done"

# Show CPU usage
kubectl top pods -n hipster
```

### Demo 3: Show Rolling Update (Live Zero-Downtime Deployment)

```bash
# Trigger a rolling update on frontend
kubectl set image deployment/frontend \
  server=cazzzzz/trf-frontend-hipster:v2 \
  -n hipster

# Watch the rolling update happen live
kubectl rollout status deployment/frontend -n hipster

# Watch pods being replaced
kubectl get pods -n hipster -l app=frontend -w

# Rollback (optional demo)
kubectl rollout undo deployment/frontend -n hipster
```

### Demo 4: Show Cart Service (initContainer pattern)

```bash
# See the events for a cartservice pod
kubectl describe pod -n hipster -l app=cartservice | grep -A 20 "Events:"

# Show initContainer completed successfully
kubectl get pod -n hipster -l app=cartservice -o yaml | grep -A 5 "initContainerStatuses"

# Show tcpSocket probe working
kubectl describe pod -n hipster -l app=cartservice | grep -A 5 "Liveness\|Readiness"
```

### Demo 5: Show Checkout Service Fan-Out

```bash
# Show checkout's env vars (6 service addresses)
kubectl exec -it deployment/checkoutservice -n hipster -- env | grep -E "SERVICE_ADDR|MONGO"

# Show checkout's configmap references
kubectl get configmap service-addresses -n hipster -o yaml
```

### Demo 6: MongoDB Replica Set Health

```bash
# Real-time replica set status
kubectl exec -it mongodb-0 -n hipster -- mongosh \
  -u admin -p mongopassword \
  --authenticationDatabase admin \
  --quiet \
  --eval "JSON.stringify(rs.status().members.map(m=>({name:m.name,state:m.stateStr,health:m.health})),null,2)"

# Show per-service databases
kubectl exec -it mongodb-0 -n hipster -- mongosh \
  -u admin -p mongopassword \
  --authenticationDatabase admin \
  --eval "db.adminCommand({listDatabases:1}).databases.map(d=>d.name)"
```

### Demo 7: Observability

```bash
# Open Grafana
kubectl port-forward svc/monitoring-grafana 3000:80 -n monitoring &
echo "Grafana: http://localhost:3000  (admin / prom-operator)"

# Open Jaeger
kubectl port-forward svc/jaeger 16686:16686 -n observability &
echo "Jaeger: http://localhost:16686"

# Check Prometheus targets
kubectl port-forward svc/monitoring-kube-prometheus-prometheus 9090:9090 -n monitoring &
echo "Prometheus: http://localhost:9090"
```

### Demo 8: Show Gateway Routes

```bash
# All HTTP routes
kubectl get httproute -n hipster

# Show specific auth route (URL rewriting)
kubectl get httproute auth-route -n hipster -o yaml

# Show frontend route (multiple path matching)
kubectl get httproute frontend-route -n hipster -o yaml
```

### Demo 9: Secrets and ConfigMaps

```bash
# Show ConfigMaps
kubectl get configmaps -n hipster
kubectl describe configmap service-addresses -n hipster

# Show secrets (keys only, not values)
kubectl get secret mongodb-users -n hipster -o jsonpath='{.data}' | \
  python3 -c "import sys,json; [print(k) for k in json.load(sys.stdin).keys()]"

# Show how JWT_SECRET is injected
kubectl get secret app-secrets -n hipster -o jsonpath='{.data.JWT_SECRET}' | base64 -d
```

### Demo 10: Helm (if deployed via Helm)

```bash
# Show Helm release
helm list -n hipster

# Show what Helm deployed
helm get manifest hipstershop -n hipster | head -50

# Show Helm values
helm get values hipstershop -n hipster
```

---

## Phase 8 — Cleanup (After Demo)

### Remove Application Only

```bash
# Helm method
helm uninstall hipstershop -n hipster
kubectl delete namespace hipster    # Deletes all resources including PVCs

# Kustomize method
kubectl delete -k kubernetes-manifests/
```

### Remove Observability

```bash
helm uninstall jaeger -n observability
helm uninstall monitoring -n monitoring
kubectl delete namespace observability monitoring
```

### Remove Infrastructure

```bash
helm uninstall kgateway -n kgateway-system
helm uninstall kgateway-crds -n kgateway-system
helm uninstall nfs-provisioner -n nfs-provisioner
```

---

## Troubleshooting Quick Reference

### Pods stuck in Pending

```bash
kubectl describe pod <pod-name> -n hipster
# Look for: Events section — usually "Insufficient CPU/memory" or "no PVC"

# Check node resources
kubectl describe nodes | grep -A 5 "Allocated resources"
```

### Pods stuck in Init

```bash
# Check initContainer logs
kubectl logs <pod-name> -n hipster -c wait-for-cart-mongo-auth

# MongoDB not ready yet — check MongoDB pods first
kubectl get pods -n hipster -l app=mongodb
kubectl logs mongodb-0 -n hipster
```

### Pods CrashLoopBackOff

```bash
kubectl logs <pod-name> -n hipster --previous
kubectl describe pod <pod-name> -n hipster
```

### MongoDB replica set not forming

```bash
# Check init job logs
kubectl logs job/mongo-init-replicaset -n hipster

# Re-run manually if job failed
kubectl delete job mongo-init-replicaset -n hipster
kubectl apply -f kubernetes-manifests/database/mongodb.yaml
```

### PVC Pending (NFS not working)

```bash
kubectl get pvc -n hipster
kubectl describe pvc mongo-data-mongodb-0 -n hipster
# Check provisioner pods
kubectl get pods -n nfs-provisioner
kubectl logs -n nfs-provisioner deployment/nfs-provisioner
```

### Gateway routes not working (404)

```bash
# Check gateway is programmed
kubectl get gateway -n hipster
kubectl describe gateway hipstershop-gateway -n hipster

# Check routes are accepted
kubectl get httproute -n hipster
kubectl describe httproute cart-route -n hipster

# Verify kgateway controller
kubectl get pods -n kgateway-system
kubectl logs -n kgateway-system deployment/kgateway
```

### HPA not scaling

```bash
# Check metrics-server
kubectl top pods -n hipster
kubectl get apiservice v1beta1.metrics.k8s.io

# Check HPA events
kubectl describe hpa frontend-hpa -n hipster
```

---

## Quick Status Check (Run any time)

```bash
echo "=== NODES ===" && kubectl get nodes
echo "=== HIPSTER PODS ===" && kubectl get pods -n hipster
echo "=== SERVICES ===" && kubectl get svc -n hipster
echo "=== HPA ===" && kubectl get hpa -n hipster
echo "=== GATEWAY ===" && kubectl get gateway,httproute -n hipster
echo "=== JOBS ===" && kubectl get jobs -n hipster
echo "=== PVCs ===" && kubectl get pvc -n hipster
echo "=== HELM ===" && helm list -n hipster
echo "=== OBSERVABILITY ===" && kubectl get pods -n monitoring && kubectl get pods -n observability
```

---

## Deployment Timing Reference

| Phase | Expected Time |
|-------|--------------|
| MongoDB StatefulSet (all 3 pods) | 3-5 minutes |
| mongo-init-replicaset Job | 2-3 minutes |
| mongo-seed-products Job | 30 seconds |
| All application services | 2-4 minutes |
| HPA first autoscale trigger | 1-2 minutes (loadgenerator active) |
| Grafana/Prometheus ready | 2-3 minutes |
| **Total** | **~10-15 minutes** |
