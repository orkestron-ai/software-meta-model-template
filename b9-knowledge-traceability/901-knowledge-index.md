<!-- AISMM:BEGIN -->
type: layer_document
model_instance_id: YOUR-MODEL-INSTANCE-UUID-REPLACE-0000000
product_id: YOUR-PRODUCT-UUID-REPLACE-THIS-00000000
product_key: your_product
layer_id: "901"
layer_key: knowledge_index
document_id: b9.901.layer.knowledge_index
document_type: layer_document
module_scope: root
status: draft
spec_version: 2.0.0
completion_status: not_started
<!-- AISMM:META_END -->
# 901 — Knowledge Index and Navigation

> **What to fill in:** Index of key knowledge blocks and how to navigate the model.

---

## Model Overview

This is the AISMM model for **[Your Product Name]**.

**product_id:** `YOUR-PRODUCT-UUID-REPLACE-THIS-00000000`
**model_instance_id:** `YOUR-MODEL-INSTANCE-UUID-REPLACE-0000000`
**AISMM version:** 2.0.0
**Conformance level:** L1 → target: L3

---

## Navigation Guide

| Bundle | Key Question | Status |
|--------|-------------|--------|
| b0 Product Core | What are we building and why? | not_started |
| b1 Business Dynamics | What do we believe and what is the strategy? | not_started |
| b2 System Design | How is the system structured? | not_started |
| b3 Implementation | How is it built and deployed? | not_started |
| b4 Product Behavior | What must it do? | not_started |
| b5 User Interaction | How do users interact with it? | not_started |
| b6 Runtime Operations | How does it run in production? | not_started |
| b7 Quality / Risk | How do we ensure quality and safety? | not_started |
| b8 Change Execution | How do we change it? | not_started |
| b9 Knowledge | How is knowledge connected? | not_started |

---

## Key Cross-Layer Connections

<!-- Document important connections between layers as you discover them -->

| From | Relationship | To |
|------|-------------|-----|
| `b4.401.requirement.` | implements | `b2.201.component.` |
| `b4.401.requirement.` | validated_by | `b7.701.test_case.` |

<!-- AISMM:END -->
