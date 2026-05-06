<!-- AISMM:BEGIN -->
type: layer_document
model_instance_id: YOUR-MODEL-INSTANCE-UUID-REPLACE-0000000
product_id: YOUR-PRODUCT-UUID-REPLACE-THIS-00000000
product_key: your_product
layer_id: "601"
layer_key: runtime_environment_and_topology
document_id: b6.601.layer.runtime_environment_and_topology
document_type: layer_document
module_scope: root
status: draft
spec_version: 2.0.0
completion_status: not_started
<!-- AISMM:META_END -->
# 601 — Runtime Environment and Topology

> **What to fill in:** How the system runs in production — instances, regions, infrastructure.

---

## Runtime Instances

| ID | Name | Type | Environment | Region | Owner |
|----|------|------|------------|--------|-------|
| `b6.601.runtime_instance.` | _[e.g. api-prod]_ | service / worker / db |  production |  |  |

---

## Infrastructure Overview

- Cloud provider: _[AWS / GCP / Azure / on-prem]_
- Orchestration: _[Kubernetes / ECS / bare metal]_
- Load balancing:
- CDN:

---

## Network Topology

<!-- How are services connected? Public internet / private VPC / service mesh? -->

```
[Internet]
  → [Load Balancer]
    → [API Service]
      → [Database (private subnet)]
      → [Cache]
```

---

## Secrets and Config Management

- Secrets manager: _[AWS Secrets Manager / Vault / etc.]_
- Config store:
- Environment variables policy:

<!-- AISMM:END -->
