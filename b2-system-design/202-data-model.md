<!-- AISMM:BEGIN -->
type: layer_document
model_instance_id: YOUR-MODEL-INSTANCE-UUID-REPLACE-0000000
product_id: YOUR-PRODUCT-UUID-REPLACE-THIS-00000000
product_key: your_product
layer_id: "202"
layer_key: data_architecture
document_id: b2.202.layer.data_architecture
document_type: layer_document
module_scope: root
status: draft
spec_version: 2.0.0
completion_status: not_started
<!-- AISMM:META_END -->
# 202 — Data and Information Architecture

> **What to fill in:** Core data entities, their structure, and relationships.

---

## Core Data Entities

<!-- The main "things" the system stores and works with -->

| ID | Entity | Description | Key Fields |
|----|--------|------------|-----------|
| `b2.202.data_entity.` | User |  | id, email, created_at |
| `b2.202.data_entity.` |  |  |  |
| `b2.202.data_entity.` |  |  |  |

---

## Entity Relationships

<!-- How entities relate to each other -->

| Entity A | Relationship | Entity B | Cardinality |
|---------|-------------|---------|------------|
|  |  |  | 1:N / N:N |

---

## Data Storage

<!-- What databases / storage systems are used? -->

| Store | Type | Entities Stored | Rationale |
|-------|------|----------------|----------|
|  | PostgreSQL / Redis / S3… |  |  |

---

## Data Sensitivity Classification

| Entity | Classification | Regulation |
|--------|---------------|-----------|
|  | Public / Internal / Confidential / PII |  |

<!-- AISMM:END -->
