# Korai Collector

Install Korai Collector to collect Kubernetes logs, metrics and traces. Use the same chart version across clusters and supply each environment’s settings in its own values file.

## Install Korai Collector 0.1.1

Check that the OpenTelemetry Operator watches the target namespace and that its webhook is ready. The default installation requires the OpenTelemetryCollector v1beta1 and Instrumentation v1alpha1 APIs.

Create the `korai-telemetry` namespace and provision the `korai-collector-auth` Secret there. Its `authorization` key holds the full Authorization header supplied by Korai. Keep the credential in your secret manager.

Set `korai.endpoint` to your assigned OTLP/HTTP ingestion base URL and `k8sCluster` to your cluster name in `values.yaml`. Then run:

```bash
helm repo add korai https://koraitech.github.io/korai-collector
helm repo update korai
helm upgrade --install korai-collector korai/korai-collector \
  --version 0.1.1 --namespace korai-telemetry -f values.yaml
```

With Argo CD, use `https://koraitech.github.io/korai-collector` as the Helm repository, `korai-collector` as the chart, and `0.1.1` as the target revision. Keep environment values in your GitOps repository.

Run `helm show readme korai/korai-collector --version 0.1.1` for topology and migration instructions. The chart package includes documentation for the optional scraper and its Secret references, along with third-party licenses and notices.

## Standalone infrastructure collector

Use `topology: standalone` to run a standalone central collector. Set the
OpenTelemetry pipelines, ServiceAccount, RBAC and CSI mounts in the environment
values. See the chart README for an example and upgrade behavior.

Version 0.1.1 adds an optional Cloud SQL inventory for PostgreSQL receivers, resource identity and managed metric filters. The existing 0.1.0 package remains available in the active index. Earlier packages remain available through the [archived Helm index](archive/index.yaml).

## Prepare the Operator with Argo CD

Pull the matching installer package and run its read-only discovery helper against the target cluster.

```bash
helm pull korai/korai-installation --version 0.1.0 --untar
python3 korai-installation/inspect-operator.py --context CONTEXT --installation APPLICATION
```

Set the printed Helm values on a dedicated Application for `korai-installation` version `0.1.0`. Use a full sync. A fresh installation uses the bundled official Operator chart and requires cert-manager. An existing compatible controller can be reused. Set the watched namespaces for your collectors and verify the readiness check succeeds before deploying them. See the installer's packaged README for RBAC, scope and ownership.
