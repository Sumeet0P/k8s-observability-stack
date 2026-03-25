# 🔥 Kubernetes Observability Stack

## 🚀 Project Overview

Built a production-style observability platform for Kubernetes to monitor applications, collect logs, and trigger alerts.

## 🧠 Architecture

```
Applications → Prometheus → Grafana → Alertmanager
                                ↓
            Promtail → Loki → Grafana
```

## 🛠 Tech Stack

- Kubernetes (Minikube)
- Helm
- Prometheus
- Grafana
- Alertmanager
- Loki
- Promtail
- Node Exporter
- kube-state-metrics

## 📊 Features

- Cluster monitoring using Prometheus
- Real-time dashboards in Grafana
- Centralized logging with Loki
- Alerting for pod failures
- Self-healing Kubernetes workloads
- Custom dashboards for CPU, memory, and pod health

## ⚙️ Setup Instructions

1. Start Minikube:
   ```bash
   minikube start
   ```

2. Add Helm repositories:
   ```bash
   helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
   helm repo add grafana https://grafana.github.io/helm-charts
   ```

3. Create monitoring namespace:
   ```bash
   kubectl create namespace monitoring
   ```

4. Install helm charts:
   ```bash
   helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring
   helm install loki grafana/loki-stack -n monitoring
   ```

## 🧪 Testing

- Simulated pod failure (CrashLoopBackOff)
- Observed alerts in Grafana
- Generated load and monitored CPU/memory spikes
- Verified logs using Loki

## 📸 Screenshots (add later)

- Grafana dashboards
- Loki logs
- Alert rules

## 🎯 Learning Outcomes

- Kubernetes observability architecture
- Prometheus metrics scraping
- Grafana dashboard creation
- Alert configuration
- Debugging real cluster issues
