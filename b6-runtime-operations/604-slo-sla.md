<!-- AISMM:BEGIN -->
type: layer_document
model_instance_id: YOUR-MODEL-INSTANCE-UUID-REPLACE-0000000
product_id: YOUR-PRODUCT-UUID-REPLACE-THIS-00000000
product_key: your_product
layer_id: "604"
layer_key: sla_slo_and_operational_governance
document_id: b6.604.layer.sla_slo_and_operational_governance
document_type: layer_document
module_scope: root
status: draft
spec_version: 2.0.0
completion_status: not_started
<!-- AISMM:META_END -->
# 604 — SLA, SLO and Operational Governance

> **What to fill in:** Service level commitments and how they are measured.

---

## SLOs (Service Level Objectives — internal targets)

| Metric | SLO Target | Measurement Window |
|--------|-----------|-------------------|
| Availability | 99.9% | Rolling 30 days |
| API success rate | > 99.5% | Rolling 7 days |
| p95 latency | < 300ms | Rolling 7 days |

---

## SLAs (External Commitments — in contracts)

| Tier | Availability | Support Response | Penalty |
|------|------------|----------------|--------|
| Standard | 99.5% |  |  |
| Premium | 99.9% |  |  |

---

## Error Budget

- Monthly error budget (99.9% SLO): 43.2 minutes downtime
- Current consumption: _[track here or link to dashboard]_
- Budget policy: _[freeze deployments when budget < X%?]_

<!-- AISMM:END -->
