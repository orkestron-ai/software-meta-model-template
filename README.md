# [Your Product Name] — AISMM Model (v3)

> Replace this file with a description of your product.

**product_id:** `REPLACE-WITH-PRODUCT-UUID-0000-0000-000000000000`
**model_instance_id:** `REPLACE-WITH-MODEL-INSTANCE-UUID-0000-000000000000`
**AISMM version:** 3.0.0
**Conformance level:** L1 (target: L3 → L5)

Built to the [AISMM v3 specification](https://github.com/orkestron-ai/software-meta-model).

---

## What is this?

A ready-to-fill **AISMM product model**. Download it, fill each layer per its guide, then point AI agents at it as full product context.

A product AISMM repository has **three top-level surfaces**:

```text
00-meta/      → how the MODEL works (the AISMM canon + template mirror; add from the spec repo)
00-policies/  → how your PRODUCT/TEAM works (normative: rules, methods, policies, recipes)
aismm/        → your product DATA (bundles → layer directories → record files)
```

See [`QUICKSTART.md`](./QUICKSTART.md) to get going.

---

## How to fill it

1. Open `aismm/<bundle>/<layer>/README.md` — it lists the **questions that layer must answer**.
2. For each item, add a record file named `{record_kind}-{YYMMDDNNNNN}-{memo}.md` in that layer directory.
3. Delete the `*-26052300001-example.md` files (they are only examples) once you have real records.
4. Set `kind_class` on every record: `normative` / `descriptive` / `projection`.
5. Keep `product_id` / `model_instance_id` consistent across all records.

---

## Bundle Status

| Bundle | Description | Status |
|---|---|---|
| b0 | Product Core | 🔴 not started |
| b1 | Business Dynamics | 🔴 not started |
| b2 | System Design | 🔴 not started |
| b3 | Implementation | 🔴 not started |
| b4 | Product Behavior | 🔴 not started |
| b5 | User Interaction | 🔴 not started |
| b6 | Runtime Operations | 🔴 not started |
| b7 | Quality, Risk & Compliance | 🔴 not started |
| b8 | Change Execution | 🔴 not started |
| b9 | Knowledge Traceability | 🔴 not started |
| b10 | Data and AI Lifecycle | 🔴 not started |
| b11 | Organization, Ownership & Governance | 🔴 not started |
| b12 | FinOps & Technical Economics | 🔴 not started |

Legend: 🔴 not started · 🟡 partial · 🟢 complete · ⚪ optional / N/A

---

## Contacts

| Role | Person | Contact |
|---|---|---|
| Product Owner |  |  |
| Tech Lead |  |  |
| AISMM Model Owner |  |  |
