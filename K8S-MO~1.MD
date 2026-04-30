# Production-Grade Kubernetes Monitoring Stack on Minikube

**Stack:** Prometheus + Grafana + Alertmanager + kube-state-metrics + node-exporter
**Deployment Method:** Helm (`kube-prometheus-stack`)
**Target Environment:** Local Minikube cluster, modeled after real-world production patterns

---

## 1. Architecture Design

### 1.1 High-Level Architecture (Textual Diagram)

```
                           ┌──────────────────────────────────────┐
                           │             Kubernetes Cluster        │
                           │        (namespace: monitoring)        │
                           │                                       │
   ┌─────────┐ scrape  ┌───┴────────┐  ┌─────────────┐  ┌────────┐ │
   │ Targets │◄────────│ Prometheus │─►│ Alertmanager│─►│ Slack/ │ │
   │ (Pods,  │  pull   │  Operator  │  └─────────────┘  │ Email  │ │
   │  Nodes, │         │  + TSDB    │          ▲        └────────┘ │
   │  CP)    │         └────┬───────┘          │                   │
   └─────────┘              │ remote_read      │ alerts            │
                            ▼                  │                   │
                       ┌──────────┐     ┌──────┴──────┐            │
                       │ Grafana  │────►│  PromQL /   │            │
                       │  (UI)    │     │  Rules      │            │
                       └────┬─────┘     └─────────────┘            │
                            │                                       │
   ┌────────────────────────┴────────────────────────────────┐     │
   │  Exporters / Discovery Sources                          │     │
   │  ────────────────────────────────                        │     │
   │  • node-exporter (DaemonSet)   → host CPU/mem/disk       │     │
   │  • kube-state-metrics (Deploy) → object state metrics    │     │
   │  • cAdvisor (kubelet built-in) → container metrics       │     │
   │  • kube-apiserver / etcd / scheduler / controller-mgr    │     │
   │  • App pods with /metrics + ServiceMonitor               │     │
   └─────────────────────────────────────────────────────────┘     │
                                                                    │
   ┌─────────────────────────────────────────────────────────┐     │
   │  Service Discovery (Prometheus Operator CRDs)           │     │
   │  ────────────────────────────────────────────            │     │
   │  • ServiceMonitor   → scrape via Service selector        │     │
   │  • PodMonitor       → scrape pods directly               │     │
   │  • PrometheusRule   → alert + recording rules            │     │
   │  • Probe            → blackbox-style probes              │     │
   └─────────────────────────────────────────────────────────┘     │
                                                                    │
                           └──────────────────────────────────────┘
                                            │
                                            ▼
                                     Ingress (nginx)
                                  prometheus.local
                                  grafana.local
                                  alertmanager.local
```

### 1.2 Component Responsibilities

| Component | Type | Purpose |
|---|---|---|
| **Prometheus** | StatefulSet | Pulls metrics, stores TSDB, evaluates rules |
| **Prometheus Operator** | Deployment | Reconciles CRDs (ServiceMonitor, PrometheusRule, etc.) into Prometheus configs |
| **Alertmanager** | StatefulSet | Deduplicates, groups, routes alerts to receivers |
| **Grafana** | Deployment | Visualization, dashboards, alert UI |
| **node-exporter** | DaemonSet | Exposes host-level metrics (one per node) |
| **kube-state-metrics** | Deployment | Translates K8s object state into Prometheus metrics |
| **cAdvisor** | Built into kubelet | Container resource usage metrics |

### 1.3 Data Flow

1. **Discovery:** Operator watches ServiceMonitor / PodMonitor CRDs → renders Prometheus scrape configs.
2. **Scrape:** Prometheus pulls `/metrics` endpoints over HTTP(S) at configured intervals.
3. **Store:** Samples are written to local TSDB (chunked, 2h blocks, compacted).
4. **Evaluate:** Recording + alerting rules are executed continuously.
5. **Route:** Firing alerts go to Alertmanager → grouped/silenced/routed → receivers (Slack, email, PagerDuty).
6. **Visualize:** Grafana queries Prometheus via PromQL over its HTTP API.

---

## 2. Environment Setup

### 2.1 Minikube Configuration

The default Minikube profile is undersized for `kube-prometheus-stack`. Recommended baseline:

```bash
# Start a properly sized cluster
minikube start \
  --profile=monitoring \
  --cpus=4 \
  --memory=8192 \
  --disk-size=40g \
  --kubernetes-version=v1.29.0 \
  --driver=docker \
  --container-runtime=containerd \
  --addons=ingress,metrics-server,storage-provisioner,default-storageclass
```

> ⚠️ **Important:** Below 6 GB RAM, Prometheus OOMs within minutes once retention fills. 8 GB is the practical floor.

> 💡 **Tip:** Use `--profile=monitoring` so this cluster is isolated. Switch with `minikube profile monitoring`.

### 2.2 Verify Addons & Storage

```bash
minikube addons list -p monitoring
kubectl get sc                       # confirm 'standard' is default StorageClass
kubectl get pods -n ingress-nginx    # ingress controller running
kubectl top nodes                    # metrics-server is responsive
```

### 2.3 Namespace + RBAC Boundary

Keep the observability stack in its own namespace, with restricted ServiceAccounts auto-created by the chart:

```bash
kubectl create namespace monitoring
kubectl label namespace monitoring purpose=observability
```

> 💡 **Tip:** In production, give Prometheus a dedicated node pool with taints. Locally, you can simulate this with `kubectl taint nodes minikube-m02 dedicated=monitoring:NoSchedule` if you start a multi-node cluster (`minikube start --nodes=2`).

---

## 3. Deployment Strategy — Helm + kube-prometheus-stack

### 3.1 Add the Helm Repo

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm search repo kube-prometheus-stack --versions | head
```

### 3.2 Customized `values.yaml`

Save as `values-monitoring.yaml`:

```yaml
fullnameOverride: kps

# ---------- Prometheus ----------
prometheus:
  prometheusSpec:
    retention: 15d
    retentionSize: "10GB"
    scrapeInterval: 30s
    evaluationInterval: 30s
    resources:
      requests: { cpu: 250m, memory: 1Gi }
      limits:   { cpu: 1,    memory: 2Gi }
    storageSpec:
      volumeClaimTemplate:
        spec:
          storageClassName: standard
          accessModes: ["ReadWriteOnce"]
          resources:
            requests:
              storage: 15Gi
    # Discover ServiceMonitors/PodMonitors in ALL namespaces
    serviceMonitorSelectorNilUsesHelmValues: false
    podMonitorSelectorNilUsesHelmValues: false
    ruleSelectorNilUsesHelmValues: false
    # Useful external labels for federation/long-term storage
    externalLabels:
      cluster: minikube-local
      env: dev

# ---------- Alertmanager ----------
alertmanager:
  alertmanagerSpec:
    retention: 120h
    storage:
      volumeClaimTemplate:
        spec:
          storageClassName: standard
          accessModes: ["ReadWriteOnce"]
          resources:
            requests:
              storage: 2Gi
    resources:
      requests: { cpu: 50m,  memory: 128Mi }
      limits:   { cpu: 200m, memory: 256Mi }

# ---------- Grafana ----------
grafana:
  adminPassword: ""           # set via existingSecret below
  admin:
    existingSecret: grafana-admin
    userKey: admin-user
    passwordKey: admin-password
  persistence:
    enabled: true
    storageClassName: standard
    size: 5Gi
  resources:
    requests: { cpu: 100m, memory: 256Mi }
    limits:   { cpu: 500m, memory: 512Mi }
  defaultDashboardsEnabled: true
  sidecar:
    dashboards:
      enabled: true
      label: grafana_dashboard
      searchNamespace: ALL
    datasources:
      enabled: true

# ---------- Exporters ----------
nodeExporter:
  enabled: true
kube-state-metrics:
  enabled: true

# ---------- Operator ----------
prometheusOperator:
  resources:
    requests: { cpu: 100m, memory: 128Mi }
    limits:   { cpu: 200m, memory: 256Mi }
```

### 3.3 Create Grafana Admin Secret First

```bash
kubectl -n monitoring create secret generic grafana-admin \
  --from-literal=admin-user=admin \
  --from-literal=admin-password="$(openssl rand -base64 24)"
```

> ⚠️ **Important:** Never bake passwords into `values.yaml`. Always use a Kubernetes Secret + `existingSecret` reference.

### 3.4 Install

```bash
helm install kps prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --version 58.5.0 \
  -f values-monitoring.yaml
```

Verify:

```bash
kubectl -n monitoring get pods
kubectl -n monitoring get pvc
kubectl -n monitoring get servicemonitor
kubectl -n monitoring get prometheusrule
```

> 💡 **Tip:** Pin the chart version (`--version`). Operator CRDs change between minor versions and silent upgrades cause grief.

---

## 4. Security & Access Control

### 4.1 RBAC

The chart auto-creates ServiceAccounts: `kps-prometheus`, `kps-grafana`, `kps-kube-state-metrics`, etc. Each gets a minimum-privilege ClusterRole. Verify:

```bash
kubectl get clusterrolebinding | grep kps
kubectl get sa -n monitoring
```

### 4.2 Securing Grafana

- Admin creds in Secret (done above).
- Disable anonymous access (chart default) and SignUp:

```yaml
grafana:
  grafana.ini:
    auth.anonymous: { enabled: false }
    users: { allow_sign_up: false }
    security:
      cookie_secure: true
      strict_transport_security: true
```

- For real prod: integrate OIDC/Google/Okta via `auth.generic_oauth`.

### 4.3 NetworkPolicy (recommended)

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: prometheus-allow-scrape
  namespace: monitoring
spec:
  podSelector:
    matchLabels: { app.kubernetes.io/name: prometheus }
  policyTypes: [Ingress, Egress]
  ingress:
    - from:
        - namespaceSelector: { matchLabels: { purpose: observability } }
      ports: [{ port: 9090 }]
  egress:
    - {}   # Prometheus needs broad egress to scrape — restrict in prod
```

> ⚠️ **Important:** NetworkPolicies require a CNI that enforces them. Minikube's default `kindnet` does **not** — install Calico (`minikube start --cni=calico ...`) for realistic testing.

---

## 5. Service Exposure

### 5.1 Comparison

| Method | Use For | Pros | Cons |
|---|---|---|---|
| `kubectl port-forward` | Quick poke | Zero setup | Ephemeral, single user |
| NodePort | Demos | Survives restarts | Random high port, no DNS |
| Ingress | Realistic | Hostnames, TLS, path routing | Needs controller |

### 5.2 Ingress with TLS (self-signed)

Generate cert:

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt \
  -subj "/CN=monitoring.local" \
  -addext "subjectAltName=DNS:grafana.local,DNS:prometheus.local,DNS:alertmanager.local"

kubectl -n monitoring create secret tls monitoring-tls \
  --cert=tls.crt --key=tls.key
```

Ingress manifest (`ingress-monitoring.yaml`):

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: monitoring
  namespace: monitoring
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
spec:
  ingressClassName: nginx
  tls:
    - hosts: [grafana.local, prometheus.local, alertmanager.local]
      secretName: monitoring-tls
  rules:
    - host: grafana.local
      http: { paths: [{ path: /, pathType: Prefix, backend: { service: { name: kps-grafana, port: { number: 80 } } } }] }
    - host: prometheus.local
      http: { paths: [{ path: /, pathType: Prefix, backend: { service: { name: kps-kube-prometheus-stack-prometheus, port: { number: 9090 } } } }] }
    - host: alertmanager.local
      http: { paths: [{ path: /, pathType: Prefix, backend: { service: { name: kps-kube-prometheus-stack-alertmanager, port: { number: 9093 } } } }] }
```

```bash
kubectl apply -f ingress-monitoring.yaml
echo "$(minikube ip -p monitoring) grafana.local prometheus.local alertmanager.local" | sudo tee -a /etc/hosts
```

> 💡 **Tip:** On macOS/Windows with the docker driver, run `minikube tunnel -p monitoring` in a separate terminal — Ingress IP isn't directly routable otherwise.

---

## 6. Advanced Prometheus Configuration

### 6.1 ServiceMonitor (the canonical way)

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: my-app
  namespace: monitoring
  labels:
    release: kps          # MUST match Prometheus selector if you didn't set ...NilUsesHelmValues
spec:
  namespaceSelector:
    matchNames: [default]
  selector:
    matchLabels: { app: my-app }
  endpoints:
    - port: http-metrics
      interval: 15s
      path: /metrics
      relabelings:
        - sourceLabels: [__meta_kubernetes_pod_node_name]
          targetLabel: node
        - sourceLabels: [__meta_kubernetes_namespace]
          targetLabel: k8s_namespace
      metricRelabelings:
        - sourceLabels: [__name__]
          regex: 'go_gc_.*'
          action: drop      # drop noisy Go runtime metrics
```

### 6.2 PodMonitor (for pods without a Service)

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PodMonitor
metadata:
  name: batch-jobs
  namespace: monitoring
spec:
  selector:
    matchLabels: { type: batch }
  podMetricsEndpoints:
    - port: metrics
      interval: 30s
```

### 6.3 Labeling Strategy

- **Cardinality is the silent killer.** Avoid labels with unbounded values (request_id, user_id, full URLs).
- Standardize: `cluster`, `env`, `team`, `app`, `component`, `version`.
- Use `metricRelabelings` to drop high-cardinality series at ingest time — cheaper than dropping at query time.

### 6.4 Retention & Storage

| Setting | Recommendation |
|---|---|
| `retention` | 15d local; ship to Thanos/Mimir for long-term |
| `retentionSize` | Slightly under PVC size (e.g. 10Gi on 15Gi PVC) |
| `scrapeInterval` | 30s default; 15s for hot infra; 60s for cold |
| `wal-compression` | Enabled by default — leave on |

> ⚠️ **Important:** `retention` and `retentionSize` are both enforced — whichever trips first wins. Set both to avoid runaway disk growth.

---

## 7. Grafana Advanced Setup

### 7.1 Provisioning via Sidecar

The chart's sidecar watches ConfigMaps with label `grafana_dashboard=1` and auto-imports them:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: dashboard-cluster-overview
  namespace: monitoring
  labels:
    grafana_dashboard: "1"
data:
  cluster-overview.json: |
    { "title": "Cluster Overview", "panels": [ ... ] }
```

### 7.2 Datasource Provisioning

Already wired by the chart, but to add a second one (e.g. Loki later):

```yaml
grafana:
  additionalDataSources:
    - name: Loki
      type: loki
      url: http://loki-gateway.logging.svc:80
      access: proxy
```

### 7.3 Recommended Dashboards (import by ID)

| Dashboard | Grafana ID |
|---|---|
| Kubernetes / Compute Resources / Cluster | 7249 |
| Node Exporter Full | 1860 |
| kube-state-metrics-v2 | 13332 |
| Kubernetes API server | 12006 |
| Alertmanager Overview | 9578 |

### 7.4 Folder Organization

- **Platform** → cluster, nodes, control plane
- **Workloads** → namespaces, deployments, pods
- **Apps** → per-app dashboards (owned by app teams)
- **SLO** → burn-rate, error budget views

---

## 8. Alerting System

### 8.1 Alertmanager Config (`alertmanagerConfig`)

```yaml
apiVersion: monitoring.coreos.com/v1alpha1
kind: AlertmanagerConfig
metadata:
  name: default-routing
  namespace: monitoring
  labels:
    alertmanagerConfig: kps
spec:
  route:
    receiver: slack-default
    groupBy: [alertname, namespace, severity]
    groupWait: 30s
    groupInterval: 5m
    repeatInterval: 3h
    routes:
      - matchers: [{ name: severity, value: critical }]
        receiver: slack-critical
        continue: true
      - matchers: [{ name: alertname, value: Watchdog }]
        receiver: 'null'
  receivers:
    - name: 'null'
    - name: slack-default
      slackConfigs:
        - channel: '#alerts-noise'
          apiURL:
            name: slack-webhook
            key: url
          sendResolved: true
          title: '{{ template "slack.default.title" . }}'
          text:  '{{ template "slack.default.text"  . }}'
    - name: slack-critical
      slackConfigs:
        - channel: '#alerts-critical'
          apiURL: { name: slack-webhook, key: url }
```

Create the webhook secret:

```bash
kubectl -n monitoring create secret generic slack-webhook \
  --from-literal=url='https://hooks.slack.com/services/XXX/YYY/ZZZ'
```

### 8.2 Example PrometheusRule

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: platform-core
  namespace: monitoring
  labels: { release: kps }
spec:
  groups:
    - name: nodes
      rules:
        - alert: NodeHighCPU
          expr: 1 - avg by(instance)(rate(node_cpu_seconds_total{mode="idle"}[5m])) > 0.85
          for: 10m
          labels: { severity: warning }
          annotations:
            summary: "High CPU on {{ $labels.instance }}"
            description: "CPU > 85% for 10m (current: {{ $value | humanizePercentage }})"
        - alert: NodeDown
          expr: up{job="node-exporter"} == 0
          for: 2m
          labels: { severity: critical }
    - name: pods
      rules:
        - alert: PodCrashLooping
          expr: rate(kube_pod_container_status_restarts_total[15m]) > 0
          for: 10m
          labels: { severity: warning }
        - alert: PodMemoryNearLimit
          expr: |
            max by(pod, namespace) (
              container_memory_working_set_bytes
              / on(container,pod,namespace) kube_pod_container_resource_limits{resource="memory"}
            ) > 0.9
          for: 10m
          labels: { severity: warning }
```

### 8.3 Email (local simulation with MailHog)

```bash
helm install mailhog codecentric/mailhog -n monitoring
# add an emailConfigs receiver pointing to mailhog.monitoring.svc:1025
```

---

## 9. Observability Coverage

### 9.1 What You Get Out of the Box

- Nodes (CPU, mem, disk, network) → node-exporter
- Containers (CPU, mem, throttling, restarts) → cAdvisor
- K8s objects (Deployments, ReplicaSets, PVCs, HPAs) → kube-state-metrics
- Control plane: kube-apiserver, kube-scheduler, kube-controller-manager, kube-proxy, etcd

> ⚠️ **Important:** On Minikube, etcd / scheduler / controller-manager bind to `127.0.0.1`. ServiceMonitors will show **DOWN** targets. Patch with:
> ```bash
> kubectl -n kube-system patch ds kube-proxy --type=merge -p '{"spec":{"template":{"metadata":{"annotations":{"prometheus.io/scrape":"true"}}}}}'
> ```
> Or accept the gap — this is a Minikube limitation, not a config issue.

### 9.2 Application Instrumentation Example

App deployment exposing Prometheus metrics:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-app
  labels: { app: demo-app }
spec:
  replicas: 2
  selector: { matchLabels: { app: demo-app } }
  template:
    metadata:
      labels: { app: demo-app }
    spec:
      containers:
        - name: app
          image: prom/prometheus-example-app:latest
          ports:
            - { name: http-metrics, containerPort: 8080 }
---
apiVersion: v1
kind: Service
metadata:
  name: demo-app
  labels: { app: demo-app }
spec:
  selector: { app: demo-app }
  ports:
    - { name: http-metrics, port: 8080, targetPort: http-metrics }
---
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: demo-app
  labels: { release: kps }
spec:
  selector: { matchLabels: { app: demo-app } }
  endpoints:
    - { port: http-metrics, interval: 15s }
```

---

## 10. Testing & Validation

### 10.1 Sanity Checks

```bash
# All targets up?
kubectl -n monitoring port-forward svc/kps-kube-prometheus-stack-prometheus 9090
# Visit http://localhost:9090/targets

# Rules loaded?
# http://localhost:9090/rules

# Sample query
# up{job="node-exporter"}
# rate(node_cpu_seconds_total[5m])
```

### 10.2 Generate Synthetic Load

```bash
# CPU pressure
kubectl run stress --image=progrium/stress --restart=Never -- \
  --cpu 2 --timeout 600s

# HTTP traffic against demo-app
kubectl run hey --image=ghcr.io/rakyll/hey:latest --restart=Never -- \
  -z 5m -c 50 http://demo-app:8080/
```

Watch in Grafana → "Kubernetes / Compute Resources / Pod" dashboard.

### 10.3 Trigger a Test Alert

```yaml
# A rule that fires immediately
- alert: AlertmanagerSmokeTest
  expr: vector(1)
  for: 0m
  labels: { severity: warning }
  annotations: { summary: "Test alert — please ignore" }
```

Or kill a node-exporter pod:

```bash
kubectl -n monitoring delete pod -l app.kubernetes.io/name=node-exporter
# Wait 2m → NodeDown should fire → check Slack/MailHog
```

---

## 11. Troubleshooting & Optimization

### 11.1 Symptom → Cause Map

| Symptom | Likely Cause | Fix |
|---|---|---|
| Target shows `DOWN` | NetworkPolicy / wrong port | `kubectl exec` into Prometheus pod, `wget` the target |
| ServiceMonitor ignored | Label mismatch with `serviceMonitorSelector` | Add `release: kps` label OR set `...NilUsesHelmValues: false` |
| Prometheus pod OOMKilled | Cardinality blow-up | `topk(20, count by (__name__)({__name__=~".+"}))` |
| Grafana "No Data" | Datasource URL wrong | Should be `http://kps-kube-prometheus-stack-prometheus:9090` |
| PVC pending | StorageClass missing | `kubectl get sc`; install storage-provisioner addon |
| Alerts never fire | Rule selector mismatch | Check `kubectl get prometheusrule -A --show-labels` |

### 11.2 Performance Tuning Knobs

- **Scrape interval** — longest acceptable for the metric. SLO metrics: 15s. Capacity metrics: 60s.
- **`max_samples_per_send`** for remote_write — start at 2000.
- **`--query.max-concurrency`** — lower if Prometheus thrashes during dashboard loads.
- **TSDB blocks** — if `prometheus_tsdb_compactions_failed_total > 0`, you're hitting disk IOPS limits.

### 11.3 Useful Debug Commands

```bash
# Live config Prometheus is using
kubectl -n monitoring exec -it sts/prometheus-kps-kube-prometheus-stack-prometheus-0 -- \
  cat /etc/prometheus/config_out/prometheus.env.yaml | head -100

# Reload config without restart
kubectl -n monitoring exec sts/prometheus-... -- \
  curl -X POST http://localhost:9090/-/reload

# Operator logs (most useful for "why isn't my CRD applied")
kubectl -n monitoring logs deploy/kps-kube-prometheus-stack-operator -f
```

---

## 12. Production Best Practices

### 12.1 Minikube vs Real Clusters

| Concern | Minikube | EKS / GKE / AKS |
|---|---|---|
| HA Prometheus | Single replica | Run 2 replicas + Thanos sidecar |
| Storage | hostPath via standard SC | gp3 / pd-ssd / Premium SSD |
| Ingress | nginx addon | ALB / GCE LB / App Gateway |
| Control plane scrape | Often unreachable | Cloud-managed; some metrics exposed only via cloud APIs |
| DNS / Hostnames | `/etc/hosts` hack | Route53 / Cloud DNS + cert-manager |
| Auth | Basic | OIDC via IAM/Workload Identity |

### 12.2 Scaling

- **Vertical first:** Bump Prometheus CPU/mem before sharding. A single pod handles ~1M active series comfortably with 8 GB.
- **Horizontal via sharding:** Use Prometheus Operator's `shards` field to split scrape targets across N replicas.
- **Long-term storage:** Add Thanos sidecar → ship blocks to S3/GCS → query historical data via Thanos Query.
- **High-cardinality offload:** Push to Mimir / VictoriaMetrics / Cortex when local Prometheus can't keep up.

### 12.3 HA Limits in Minikube

- Single node = no real anti-affinity, no zone failure simulation.
- One PVC = no replica deduplication scenario.
- Use `minikube start --nodes=3` to at least exercise scheduler placement.

### 12.4 Migration Tips to Cloud-Managed K8s

1. **Externalize secrets** (Slack webhook, Grafana admin) to Secrets Manager / Parameter Store / Key Vault before lift-and-shift.
2. **Replace `standard` StorageClass** with cloud SSD class in `values.yaml`.
3. **Swap Ingress hostnames** to real DNS + `cert-manager` for ACME TLS.
4. **Enable remote_write** to a managed TSDB (AMP, Grafana Cloud, Mimir) — keep local retention low (6h–24h).
5. **Pin chart + image versions** in your GitOps repo (Argo CD / Flux). Drift between dev and prod is the #1 cause of "works on Minikube" failures.
6. **Add PodDisruptionBudgets** on Prometheus and Alertmanager so node upgrades don't blackout monitoring.
7. **Enable Alertmanager clustering** (`replicas: 3`, `--cluster.peer` flags handled by the chart).

> ⚠️ **Important:** Never run a single Alertmanager in production. Two Alertmanagers will deduplicate; one will silently miss alerts during restarts.

> 💡 **Tip:** Treat your `values.yaml` as the source of truth. If you've `kubectl edit`-ed anything, capture it back into Helm values before the next upgrade — operator reconciliation will overwrite manual changes.

---

## Appendix A — One-Shot Reproduction Script

```bash
#!/usr/bin/env bash
set -euo pipefail

PROFILE=monitoring
NS=monitoring

minikube start -p $PROFILE --cpus=4 --memory=8192 --disk-size=40g \
  --addons=ingress,metrics-server,storage-provisioner,default-storageclass

kubectl create ns $NS
kubectl -n $NS create secret generic grafana-admin \
  --from-literal=admin-user=admin \
  --from-literal=admin-password="$(openssl rand -base64 24)"

helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install kps prometheus-community/kube-prometheus-stack \
  -n $NS --version 58.5.0 -f values-monitoring.yaml

kubectl -n $NS rollout status sts/prometheus-kps-kube-prometheus-stack-prometheus-0 --timeout=5m
kubectl -n $NS get pods
echo "Grafana password:"
kubectl -n $NS get secret grafana-admin -o jsonpath='{.data.admin-password}' | base64 -d; echo
```

## Appendix B — Useful PromQL Snippets

```promql
# Top 10 pods by memory
topk(10, sum by(pod, namespace)(container_memory_working_set_bytes{container!=""}))

# Pods restarting in last hour
sum by(namespace, pod)(increase(kube_pod_container_status_restarts_total[1h])) > 0

# CPU throttling ratio
sum by(pod)(rate(container_cpu_cfs_throttled_periods_total[5m]))
  / sum by(pod)(rate(container_cpu_cfs_periods_total[5m]))

# Series cardinality per metric (run sparingly)
topk(20, count by(__name__)({__name__=~".+"}))
```

---

**End of guide.** Reproducible end-to-end on a single laptop; mappable concept-for-concept to EKS/GKE/AKS with the substitutions called out in §12.
