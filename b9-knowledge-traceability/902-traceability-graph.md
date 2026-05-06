<!-- AISMM:BEGIN -->
type: layer_document
model_instance_id: YOUR-MODEL-INSTANCE-UUID-REPLACE-0000000
product_id: YOUR-PRODUCT-UUID-REPLACE-THIS-00000000
product_key: your_product
layer_id: "902"
layer_key: traceability_graph
document_id: b9.902.layer.traceability_graph
document_type: layer_document
module_scope: root
status: draft
spec_version: 2.0.0
completion_status: not_started
<!-- AISMM:META_END -->
# 902 — Traceability Graph

> **What to fill in:** Typed links between entities across bundles — the product knowledge graph.

---

## Trace Links

<!-- Add trace links as you model entities. Use canonical relationship types. -->

### Format
```yaml
trace_link:
  id: b9.902.trace_link.<name>
  source: <entity_id>
  target: <entity_id>
  relationship_type: implements | validates | depends_on | derives_from | motivates | mitigates | ...
  criticality: high | medium | low
  confidence: 0.0–1.0
```

---

## Example Links (fill in with real entities)

```yaml
trace_link:
  id: b9.902.trace_link.req_001_to_component
  source: b4.401.requirement.req_001
  target: b2.201.component.your_service
  relationship_type: implements
  criticality: high
  confidence: 0.9

trace_link:
  id: b9.902.trace_link.req_001_to_test
  source: b7.701.test_case.test_req_001
  target: b4.401.requirement.req_001
  relationship_type: validates
  criticality: high
  confidence: 1.0
```

---

## Trace Links (Your Entries)

```yaml
# Add your trace links here
```

<!-- AISMM:END -->
