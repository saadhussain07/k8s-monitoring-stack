# 📊 Kubernetes Monitoring Stack

> Complete observability stack for Kubernetes clusters — Prometheus, Grafana, Loki, and AlertManager with Slack notifications.

**Author:** Muhammad Saad Hussain  
**GitHub:** [@saadhussain07](https://github.com/saadhussain07)  
**LinkedIn:** [muhammad-saad-hussain](https://www.linkedin.com/in/muhammad-saad-hussain-28435b3a2/)  
**Research:** IEEE TNSM — Multi-Agent LLM AIOps Framework

---

## 🏗️ Stack Overview

| Tool | Purpose | Port |
|------|---------|------|
| **Prometheus** | Metrics collection & alerting | 9090 |
| **Grafana** | Dashboards & visualization | 3000 |
| **Loki** | Log aggregation | 3100 |
| **AlertManager** | Alert routing (Slack/Email) | 9093 |

---

## 📁 Repository Structure

```
k8s-monitoring-stack/
├── prometheus/
│   ├── prometheus-config.yaml     # Scrape configs + K8s service discovery
│   └── alert-rules.yaml          # CPU, memory, disk, pod alerts
├── grafana/
│   └── grafana-datasources.yaml  # Prometheus + Loki datasource config
├── loki/
│   └── loki-config.yaml          # Loki storage + retention config
├── alertmanager/
│   └── alertmanager-config.yaml  # Slack alert routing config
└── manifests/
    └── monitoring-stack.yaml     # All K8s deployments & services
```

---

## 🚀 Quick Deploy

### Prerequisites
- Kubernetes cluster running (Kind / Minikube / EKS)
- kubectl configured
- Helm installed

### Deploy with kubectl
```bash
# Clone the repo
git clone https://github.com/saadhussain07/k8s-monitoring-stack
cd k8s-monitoring-stack

# Create monitoring namespace & deploy all components
kubectl apply -f manifests/monitoring-stack.yaml

# Verify pods are running
kubectl get pods -n monitoring

# Access Grafana
kubectl port-forward svc/grafana 3000:3000 -n monitoring
# Open http://localhost:3000 | admin / admin123

# Access Prometheus
kubectl port-forward svc/prometheus 9090:9090 -n monitoring
# Open http://localhost:9090

# Access Loki
kubectl port-forward svc/loki 3100:3100 -n monitoring
```

### Deploy with Helm (Recommended)
```bash
# Add Helm repos
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

# Install kube-prometheus-stack (Prometheus + Grafana + AlertManager)
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace \
  -f prometheus/prometheus-config.yaml

# Install Loki stack
helm install loki grafana/loki-stack \
  --namespace monitoring \
  -f loki/loki-config.yaml
```

---

## ⚙️ Configuration

### Prometheus — Adding Custom Scrape Targets
Edit `prometheus/prometheus-config.yaml` and add your service:
```yaml
scrape_configs:
  - job_name: 'my-service'
    static_configs:
      - targets: ['my-service:8080']
```

### AlertManager — Slack Notifications
Edit `alertmanager/alertmanager-config.yaml`:
```yaml
global:
  slack_api_url: 'YOUR_SLACK_WEBHOOK_URL'  # Replace this
```

### Grafana — Default Dashboards
After deploying, import these community dashboards:
- **Node Exporter Full** — Dashboard ID: `1860`
- **Kubernetes Cluster** — Dashboard ID: `7249`
- **Loki Logs** — Dashboard ID: `12611`

---

## 🔔 Alert Rules Included

| Alert | Condition | Severity |
|-------|-----------|----------|
| HighCPUUsage | CPU > 80% for 5min | Warning |
| HighMemoryUsage | Memory > 85% for 5min | Critical |
| DiskSpaceLow | Disk < 15% remaining | Critical |
| PodCrashLooping | Pod restarts > 0 in 15min | Critical |
| PodNotReady | Pod not ready for 5min | Warning |
| HighErrorRate | HTTP 5xx > 10% for 2min | Critical |

---

## 🔗 Related Projects

- [🤖 AIOps K8s Framework](https://github.com/saadhussain07) — This monitoring stack is the foundation of my IEEE TNSM research paper on autonomous fault detection
- [⚙️ Flask GitOps ArgoCD](https://github.com/saadhussain07/flask-gitops-argocd-kubernetes-Project)
- [🐧 DevOps Linux Scripts](https://github.com/saadhussain07/devops-linux)

---

## 📄 License
MIT License
