# Korai Collector

Install Korai Collector to collect Kubernetes logs, metrics and traces. Use the same chart version across clusters and supply each environment’s settings in its own values file.

## Install Korai Collector 0.1.0

Check that the OpenTelemetry Operator watches the target namespace and that its webhook is ready. The default installation requires the OpenTelemetryCollector v1beta1 and Instrumentation v1alpha1 APIs.

Create the `korai-telemetry` namespace and provision the `korai-collector-auth` Secret there. Its `authorization` key holds the full Authorization header supplied by Korai. Keep the credential in your secret manager.

Set `korai.endpoint` to your assigned OTLP/HTTP ingestion base URL and `k8sCluster` to your cluster name in `values.yaml`. Then run:

```bash
helm repo add korai https://koraitech.github.io/korai-collector
helm repo update korai
helm upgrade --install korai-collector korai/korai-collector \
  --version 0.1.0 --namespace korai-telemetry -f values.yaml
```

With Argo CD, use `https://koraitech.github.io/korai-collector` as the Helm repository, `korai-collector` as the chart, and `0.1.0` as the target revision. Keep environment values in your GitOps repository.

Run `helm show readme korai/korai-collector --version 0.1.0` for topology and migration instructions. The chart package includes documentation for the optional scraper and its Secret references, along with third-party licenses and notices.
