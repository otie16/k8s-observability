Perfect 🚀 — here’s a **complete README.md** for **Project 3: Cloud-Native Observability on GKE with Prometheus Operator**.

I’ll structure it like the first two projects:

---

# 📊 Project 3 – Cloud-Native Observability on GKE with Prometheus Operator

## 📌 Overview

In this project, we move beyond Docker Compose and adopt **cloud-native observability** on **Google Kubernetes Engine (GKE)**.
We deploy **kube-prometheus-stack** (via Helm) which includes:

* Prometheus Operator
* Prometheus
* Alertmanager
* Grafana
* Custom Resource Definitions (ServiceMonitor, PodMonitor, PrometheusRule)

This project teaches you how to:

* Deploy a Node.js app to Kubernetes
* Automatically scrape metrics with a **ServiceMonitor**
* Create **custom Grafana dashboards** for latency & error rates
* Define **PrometheusRule alerts** for errors, latency, and pod restarts
* Send notifications via **Gmail + Slack**

---

## 🛠 Tech Stack

* **GKE** (Google Kubernetes Engine)
* **Helm** – for installing kube-prometheus-stack
* **Prometheus Operator** – cloud-native monitoring
* **Grafana** – dashboards & visualization
* **Alertmanager** – alert routing
* **Node.js (Express)** – sample app with `/metrics` endpoint
* **ServiceMonitor + PrometheusRule CRDs**

---

## 🚀 Setup Guide

### 1️⃣ Install kube-prometheus-stack

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
kubectl create namespace monitoring

helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  -n monitoring
```

✅ This deploys Prometheus, Grafana, and Alertmanager to the `monitoring` namespace.

---

### 2️⃣ Deploy Node.js App to GKE

Create a Kubernetes deployment + service:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nodejs-app
  labels:
    app: nodejs-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nodejs-app
  template:
    metadata:
      labels:
        app: nodejs-app
    spec:
      containers:
      - name: nodejs-app
        image: your-dockerhub-username/nodejs-app:latest
        ports:
        - containerPort: 3000
---
apiVersion: v1
kind: Service
metadata:
  name: nodejs-app
  labels:
    app: nodejs-app
spec:
  ports:
  - port: 3000
    targetPort: 3000
  selector:
    app: nodejs-app
```

Apply:

```bash
kubectl apply -f nodejs-app.yaml
```

---

### 3️⃣ Create ServiceMonitor for Auto-Scraping

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: nodejs-app-monitor
  labels:
    release: kube-prometheus-stack
spec:
  selector:
    matchLabels:
      app: nodejs-app
  endpoints:
  - port: 3000
    path: /metrics
    interval: 5s
```

Apply:

```bash
kubectl apply -f servicemonitor.yaml -n monitoring
```

---

### 4️⃣ Grafana Dashboards

Port-forward Grafana:

```bash
kubectl port-forward svc/kube-prometheus-stack-grafana 3000:80 -n monitoring
```

Login at `http://localhost:3000` (default: `admin/prom-operator`).

Import dashboards:

* Node.js Dashboard (ID: `11159`)
* Express.js Dashboard (ID: `12613`)

Custom Panels:

* **95th percentile latency**
* **Error rate (5xx responses)**
* **Pod restarts**

---

### 5️⃣ PrometheusRule Alerts

Example alert for high latency:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: nodejs-alerts
  labels:
    release: kube-prometheus-stack
spec:
  groups:
  - name: nodejs-rules
    rules:
    - alert: HighRequestLatency
      expr: histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, route)) > 1
      for: 2m
      labels:
        severity: warning
      annotations:
        summary: "High request latency on {{ $labels.route }}"
        description: "95th percentile latency > 1s for route {{ $labels.route }}"
```

Apply:

```bash
kubectl apply -f prometheusrule.yaml -n monitoring
```

---

### 6️⃣ Alertmanager Notifications

* **Gmail Config (Secret)**

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: alertmanager-secrets
  namespace: monitoring
type: Opaque
stringData:
  gmail-auth-password: "<APP_PASSWORD>"
```

* **Alertmanager Config (values.yaml override)**

```yaml
alertmanager:
  alertmanagerSpec:
    configSecret: alertmanager-config

config:
  global:
    smtp_smarthost: 'smtp.gmail.com:587'
    smtp_from: 'your-email@gmail.com'
    smtp_auth_username: 'your-email@gmail.com'
    smtp_auth_password: '${GMAIL_AUTH_PASSWORD}'
  route:
    receiver: 'gmail-notifications'
  receivers:
  - name: 'gmail-notifications'
    email_configs:
    - to: 'your-email@gmail.com'
```

* **Slack Integration**
  Add webhook URL as a secret and configure receiver in the same file.

---

## 📈 Results

* Automatic scraping of Node.js app with **ServiceMonitor**
* Prebuilt + custom **Grafana dashboards**
* **PrometheusRule alerts** on latency, errors, restarts
* Notifications via **Gmail + Slack**

---

## 📚 Learning Outcomes

* Moving from static configs → Kubernetes-native monitoring
* Using Prometheus Operator CRDs (ServiceMonitor, PrometheusRule)
* Automating dashboard + alert management
* Notifications (Gmail)

