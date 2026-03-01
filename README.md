# Kubernetes Observability Stack

This repository contains the declarative configuration for a custom monitoring and observability stack deployed on Kubernetes. It leverages the `kube-prometheus-stack` Helm chart extended with custom application monitoring, automated dashboard provisioning, and alerting integrations.

## Architecture & Components

The implementation integrates the following core components:

*   **Prometheus**: Time-series database configured for metric scraping and storage, retaining data for 24 hours.
*   **Grafana**: Visualization platform pre-loaded with cluster metrics and custom application dashboards.
*   **Prometheus Operator**: Manages Prometheus and Alertmanager clusters, enabling declarative configuration via Custom Resource Definitions (CRDs).
*   **Target Application**: A sample deployment (`brancz/prometheus-example-app`) emitting native Prometheus metrics, accompanied by a `ServiceMonitor`.

## Implementation Details

The environment overrides the default charts to extend its capability specifically around visualizations (Option A), native alerting (Option B), and automated target discovery (Option C/D).

### 1. Automated Dashboard Provisioning (`Option A`)
Instead of manually exporting and importing JSON dashboards into the Grafana UI, this repository embraces a GitOps approach. 
*   **Implementation:** The dashboard (`demo-dashboard-configmap.yaml`) is packaged as a Kubernetes `ConfigMap` labeled with `grafana_dashboard: "1"`. It tracks CPU usage, Memory Usage, and Pod Restarts.
*   **Impact:** The Grafana sidecar automatically detects this ConfigMap and dynamically loads the dashboard into the UI. If the cluster is destroyed and recreated, the dashboard survives in code and is instantly available upon re-deployment.

### 2. Custom Helm Alerting Integration (`Option B`)
The default `kube-prometheus-stack` values (`monitoring-values.yaml`) have been overridden to enable and configure Grafana's internal SMTP server.
*   **Implementation:** Configured the `grafana.ini` block to inject an SMTP host, user, and sender address. 
*   **Impact in a Real Environment:** By default, if a critical metric spikes, it only shows red in the Grafana UI or Prometheus alerts page—requiring a human to actively look at the screen. By configuring SMTP, Grafana is authorized to send real-time email alerts directly to an on-call engineer's inbox or a ticketing system (like Jira or Zendesk) the second a threshold is breached. This ensures proactive incident response.

### 3. Declarative Metric Scraping (`Option C & D`)
Metrics cannot exist without an application emitting them. `demo-app.yaml` dictates the deployment of a natively instrumented application.
*   **Implementation:** Deploys a target workload exposing `/metrics` alongside a `ServiceMonitor` custom resource. 
*   **Impact:** The Prometheus Operator dynamically detects the `ServiceMonitor` and updates Prometheus' configuration behind the scenes to scrape the target. This completely eliminates manual edits to massive `prometheus.yml` configuration files, shifting metric discovery entirely to the developers deploying the code.

## Deployment Instructions

1.  **Install the Monitoring Stack**
    Apply the necessary Helm chart using the custom values configuration:
    ```bash
    helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
    helm repo update

    helm install monitoring prometheus-community/kube-prometheus-stack \
      --namespace monitoring \
      --create-namespace \
      -f monitoring-values.yaml \
      --wait
    ```

2.  **Deploy the Application and ServiceMonitor**
    Deploy the workload that Prometheus will scrape:
    ```bash
    kubectl apply -f demo-app.yaml
    ```

3.  **Provision the Custom Dashboard**
    Apply the dashboard ConfigMap to the cluster:
    ```bash
    kubectl apply -f demo-dashboard-configmap.yaml
    ```
    Once applied, open Grafana (default port forward `http://localhost:3000`) and the "Demo App Insights" custom dashboard will already be populated with live CPU, Memory, and Restart data emanating from the demo-app.
