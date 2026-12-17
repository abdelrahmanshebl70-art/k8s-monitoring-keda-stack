# Kubernetes Multi-Tier Stack with Monitoring, Alerting & KEDA Autoscaling

A hands-on, end-to-end Kubernetes lab deployed on **Minikube** that brings together a web application, stateful database storage, network policies, full observability, SMTP alerting, and event-driven autoscaling.

---

## Architecture Overview

The stack is separated across two namespaces (`default` and `monitoring`):

* **`default` namespace**
  * **Web App (`myapp`):** Custom Nginx deployment (`abdelrahmanshipl333/alaa`) with `RollingUpdate` strategy, `startupProbe`, `livenessProbe`, `readinessProbe`, `preStop` hook, and `ConfigMap` (`myconfig`).
  * **Database (`mystate`):** `MySQL 8.4` running as a `StatefulSet` backed by a `Headless Service` (`myhead`) and a `3Gi` `volumeClaimTemplate` (`storagesql`).
  * **Network Security:** `NetworkPolicy` (`mysql-allow-app-and-exporter`) restricting ingress traffic on TCP port `3306` exclusively to `myapp` (`env: pro`) and `mysql-exporter` (`app: mysql-exporter`).
  * **Metrics Exporter:** `mysqld-exporter` exposing database metrics on port `9104`.
  * **Autoscaling:** `KEDA` `ScaledObject` (`myapp-scaler`) scaling `myapp` between 2 and 5 replicas based on CPU, memory, and Prometheus MySQL connection metrics (`mysql_global_status_threads_connected`).

* **`monitoring` namespace**
  * **Prometheus:** Deployed with dedicated `ServiceAccount`, `ClusterRole`, `ClusterRoleBinding`, `5Gi` persistent storage (`prometheus-pvc`), alert rules (`prometheus-alerts`), and service discovery for `kube-state-metrics`, `mysql-exporter`, `kubernetes-cadvisor`, and `kubernetes-pods`.
  * **kube-state-metrics:** Exposes Kubernetes object state metrics on port `8080`.
  * **Grafana:** Runs with `1Gi` persistent storage (`mypc`), SMTP alerting configuration, and dashboard visualization.

* **Ingress Routing (`nginx`)**
  * `myapp.local` → `svc-app:80` (`default`)
  * `grafana.local` → `grafana:3000` (`monitoring`)

---

## Repository Structure

| File | Description |
| :--- | :--- |
| `config.yml` | Nginx `ConfigMap` (`myconfig`) for `myapp` |
| `deployment_app.yml` | `myapp` Deployment with probes and `preStop` lifecycle hook |
| `svc_myapp.yaml` | `ClusterIP` Service (`svc-app`) for `myapp` |
| `headless_MYSQL.yml` | Headless Service (`myhead`) for MySQL `StatefulSet` |
| `deployment_MYSQLDB.yml` | `MySQL 8.4` `StatefulSet` (`mystate`) |
| `networkpolicy_mysql.yaml` | `NetworkPolicy` allowing only `myapp` and `mysql-exporter` on port `3306` |
| `mysql-exporter.yaml` | `mysqld-exporter` Deployment and Service |
| `prometheus-rbac.yaml` | `ServiceAccount`, `ClusterRole`, and `ClusterRoleBinding` for Prometheus |
| `prometheus.yml` | `ConfigMap` (`prometheus-config`) with scrape jobs |
| `alerts.yml` | `ConfigMap` (`prometheus-alerts`) containing alert rules |
| `prometheus-deployment.yaml` | Prometheus Deployment and Service |
| `kube-state-metrics.yaml` | RBAC, Deployment, and Service for `kube-state-metrics` |
| `grafana.yaml` | Grafana Deployment (with SMTP env vars) and Service |
| `keda.yaml` | `KEDA` `ScaledObject` targeting `myapp` |
| `ingress.yaml` | Ingress rules for `myapp.local` and `grafana.local` |
| `storage_*.yaml` / `storagemysql-exporter.yaml` | PersistentVolumes and PersistentVolumeClaims |
| `.gitignore` | Excludes local secrets (`secret.yml`, `secret_GRAFANA.yml`) and temporary files |

---

## Prerequisites

* [Minikube](https://minikube.sigs.k8s.io/) (with `ingress` addon enabled)
* `kubectl` configured for your Minikube cluster
* [KEDA](https://keda.sh/) installed in the cluster (required for `keda.yaml`)

```bash
minikube start
minikube addons enable ingress
