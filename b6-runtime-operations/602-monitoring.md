<!-- AISMM:BEGIN -->
type: layer_document
model_instance_id: YOUR-MODEL-INSTANCE-UUID-REPLACE-0000000
product_id: YOUR-PRODUCT-UUID-REPLACE-THIS-00000000
product_key: your_product
layer_id: "602"
layer_key: observability_and_monitoring
document_id: b6.602.layer.observability_and_monitoring
document_type: layer_document
module_scope: root
status: draft
spec_version: 2.0.0
completion_status: not_started
<!-- AISMM:META_END -->
# 602 — Observability and Monitoring

> **What to fill in:** How you know the system is healthy — metrics, logs, traces, alerts.

---

## Monitoring Stack

| Tool | Purpose |
|------|---------|
| _[e.g. Datadog]_ | Metrics, APM |
| _[e.g. PagerDuty]_ | Alerting, on-call |
| _[e.g. Sentry]_ | Error tracking |
| _[e.g. Grafana]_ | Dashboards |

---

## Key Metrics to Monitor

| Metric | Source | Alert Threshold | Severity |
|--------|--------|----------------|---------|
| API error rate | APM | > 1% for 5min | P1 |
| p95 latency | APM | > 500ms |  |
| Database CPU | Cloud metrics |  |  |
| Queue depth | Message queue |  |  |

---

## Dashboards

| Dashboard | Purpose | Link |
|----------|---------|------|
| Production Health |  |  |
| Business Metrics |  |  |

---

## Logging Standard

- Log format: _[JSON / structured text]_
- Log retention: _[days]_
- Sensitive data masking: _[fields to mask]_

<!-- AISMM:END -->
