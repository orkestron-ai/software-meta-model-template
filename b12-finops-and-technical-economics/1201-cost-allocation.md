<!-- AISMM:BEGIN -->
type: layer_document
model_instance_id: YOUR-MODEL-INSTANCE-UUID-REPLACE-0000000
product_id: YOUR-PRODUCT-UUID-REPLACE-THIS-00000000
product_key: your_product
layer_id: "1201"
layer_key: cost_allocation_and_showback
document_id: b12.1201.layer.cost_allocation_and_showback
document_type: layer_document
module_scope: root
status: draft
spec_version: 2.0.0
completion_status: not_started
<!-- AISMM:META_END -->
# 1201 — Cost Allocation and Showback

> **What to fill in:** How infrastructure and service costs are allocated and reported.
> Fill this if your team needs to track where cloud spending goes.

---

## Cost Centers

| ID | Name | Responsible Team | Budget (monthly) |
|----|------|----------------|-----------------|
| `b12.1201.cost_center.` | _[e.g. Production Infrastructure]_ |  | $___  |

---

## Cost Allocation Rules

<!-- How are shared costs split? By traffic? By team? By feature? -->

- Shared infrastructure split method: _[proportional / equal / by usage]_
- Tagging strategy: _[AWS tags / GCP labels]_

---

## Showback Dashboard

- Dashboard link: _[link]_
- Reporting frequency: _[weekly / monthly]_
- Alert threshold: spend > $___ triggers review

<!-- AISMM:END -->
