<!-- AISMM:BEGIN -->
type: layer_document
model_instance_id: YOUR-MODEL-INSTANCE-UUID-REPLACE-0000000
product_id: YOUR-PRODUCT-UUID-REPLACE-THIS-00000000
product_key: your_product
layer_id: "403"
layer_key: access_rights
document_id: b4.403.layer.access_rights
document_type: layer_document
module_scope: root
status: draft
spec_version: 2.0.0
completion_status: not_started
<!-- AISMM:META_END -->
# 403 — Access Rights

> **What to fill in:** Who can do what — roles, permissions, authentication model.

---

## Authentication Method

- Primary auth: _[e.g. JWT / OAuth 2.0 / SSO / API Key]_
- Provider: _[e.g. Auth0 / Cognito / custom]_
- Session duration:

---

## Roles

| Role | Description | Assigned To |
|------|------------|------------|
| `b4.403.role.admin` | Full access |  |
| `b4.403.role.user` | Standard user access |  |
| `b4.403.role.` |  |  |

---

## Permission Matrix

| Action | Admin | User | Guest |
|--------|-------|------|-------|
| Create [resource] |  ✅ |  |  |
| View [resource] |  ✅ |  ✅ |  |
| Delete [resource] |  ✅ |  ❌ |  ❌ |

---

## Special Access Policies

<!-- Delegation, impersonation, time-limited access, consent requirements -->

- 

<!-- AISMM:END -->
