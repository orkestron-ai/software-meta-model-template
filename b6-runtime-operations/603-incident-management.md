<!-- AISMM:BEGIN -->
type: layer_document
model_instance_id: YOUR-MODEL-INSTANCE-UUID-REPLACE-0000000
product_id: YOUR-PRODUCT-UUID-REPLACE-THIS-00000000
product_key: your_product
layer_id: "603"
layer_key: incident_management_and_response
document_id: b6.603.layer.incident_management_and_response
document_type: layer_document
module_scope: root
status: draft
spec_version: 2.0.0
completion_status: not_started
<!-- AISMM:META_END -->
# 603 — Incident Management and Response

> **What to fill in:** How incidents are detected, handled, and learned from.

---

## Severity Levels

| Level | Name | Criteria | Response Time | Examples |
|-------|------|---------|--------------|---------|
| P1 | Critical | Full outage / data loss | < 15 min |  |
| P2 | High | Partial outage / degraded | < 1 hour |  |
| P3 | Medium | Non-critical feature down | < 4 hours |  |
| P4 | Low | Minor issue | Next business day |  |

---

## On-Call Rotation

- Primary on-call: _[team / role]_
- Escalation: _[person / team]_
- On-call schedule tool: _[PagerDuty / OpsGenie / etc.]_

---

## Runbooks

| Scenario | Runbook Location |
|---------|----------------|
| _[e.g. DB connection failure]_ | _[link]_ |
| _[e.g. High error rate]_ | _[link]_ |

---

## Post-Mortem Process

- Trigger: All P1 and P2 incidents
- Template: _[link]_
- Review meeting: within _[X]_ days of incident
- Output: action items in b8.801 (work items)

<!-- AISMM:END -->
