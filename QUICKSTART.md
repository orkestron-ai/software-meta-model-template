# AISMM Product Template — Quick Start Guide

This template is the starting point for modeling a product according to the AISMM v2 specification.

Specification: https://github.com/orkestron-ai/software-meta-model

---

## Step 1. Copy the Template

Copy the folder into your repository or initialize a new one with this structure.

```bash
cp -r product-aismm-template/ my-product-aismm/
cd my-product-aismm/
git init && git add . && git commit -m "init: AISMM template"
```

---

## Step 2. Generate UUIDs for Your Product

Every product must have a stable `product_id` and `model_instance_id`.

```bash
python3 -c "import uuid; print('product_id:  ', uuid.uuid4()); print('model_id:    ', uuid.uuid4())"
```

Save both UUIDs — you will need them in the next steps.

---

## Step 3. Update `aismm.registry.json`

Open `aismm.registry.json` and replace:

```json
"model_instance_id": "YOUR-MODEL-INSTANCE-UUID-REPLACE-0000000",
"product_id":        "YOUR-PRODUCT-UUID-REPLACE-THIS-00000000",
"product_key":       "your_product",
"product_name":      "Your Product Name",
"primary_repository":"https://github.com/your-org/..."
```

---

## Step 4. Replace Placeholders in All Files

Each `.md` file has a metadata block at the top with placeholder UUIDs. Replace them:

```bash
# macOS
find . -name "*.md" -exec sed -i '' \
  -e 's/YOUR-PRODUCT-UUID-REPLACE-THIS-00000000/YOUR-ACTUAL-PRODUCT-UUID/g' \
  -e 's/YOUR-MODEL-INSTANCE-UUID-REPLACE-0000000/YOUR-ACTUAL-MODEL-UUID/g' \
  -e 's/your_product/your_actual_key/g' {} \;

# Linux
find . -name "*.md" -exec sed -i \
  -e 's/YOUR-PRODUCT-UUID-REPLACE-THIS-00000000/YOUR-ACTUAL-PRODUCT-UUID/g' \
  -e 's/YOUR-MODEL-INSTANCE-UUID-REPLACE-0000000/YOUR-ACTUAL-MODEL-UUID/g' \
  -e 's/your_product/your_actual_key/g' {} \;
```

---

## Step 5. Fill in the Files — Recommended Order

### Day 1 — Product and Value (b0 + b1)

| File | What to fill in | Est. time |
|------|----------------|-----------|
| `b0-product-core/001-product-definition.md` | What you are building, boundaries, external systems | 30 min |
| `b0-product-core/002-value-streams.md` | How value flows from action to outcome | 20 min |
| `b0-product-core/003-stakeholders.md` | Who cares, what they need, how success looks | 20 min |
| `b1-business-dynamics/101-business-hypotheses.md` | Assumptions and how to test them | 30 min |
| `b1-business-dynamics/102-strategy-and-product-management.md` | Vision, strategic bets, roadmap themes | 20 min |

### Day 2 — Behavior and Requirements (b4)

| File | What to fill in | Est. time |
|------|----------------|-----------|
| `b4-product-behavior/401-requirements.md` | Functional requirements with acceptance criteria | 1-2 h |
| `b4-product-behavior/402-domain-model.md` | Core domain concepts and business rules | 45 min |
| `b4-product-behavior/404-nfr.md` | Performance, reliability, security targets | 30 min |

### Day 3 — System Design (b2 + b3)

| File | What to fill in | Est. time |
|------|----------------|-----------|
| `b2-system-design/201-system-architecture.md` | Components, relationships, architecture decisions | 1 h |
| `b2-system-design/202-data-model.md` | Core data entities and relationships | 45 min |
| `b3-implementation/301-technology.md` | Technology stack and constraints | 20 min |

### Week 2 — Operations, Quality, Change

- `b6` — monitoring, incidents, SLO/SLA
- `b7` — test strategy, risk register, security controls
- `b8` — work items, releases, decision log

---

## File Structure

```
my-product-aismm/
├── aismm.registry.json          <- model registry (fill in first)
├── QUICKSTART.md                <- this file
├── README.md                    <- product description and bundle status
│
├── b0-product-core/             <- WHAT we are building
│   ├── 001-product-definition.md
│   ├── 002-value-streams.md
│   ├── 003-stakeholders.md
│   ├── 004-business-architecture.md
│   ├── 005-critical-path.md
│   └── 006-economics-model.md
│
├── b1-business-dynamics/        <- WHY it matters
│   ├── 101-business-hypotheses.md
│   ├── 102-strategy-and-product-management.md
│   └── 103-processes.md
│
├── b2-system-design/            <- HOW the system is structured
│   ├── 201-system-architecture.md
│   ├── 202-data-model.md
│   ├── 203-api-and-interfaces.md
│   └── 204-integrations.md
│
├── b3-implementation/           <- HOW it is built
│   ├── 301-technology.md
│   ├── 302-code-structure.md
│   └── 303-build-and-deployment.md
│
├── b4-product-behavior/         <- WHAT it must do
│   ├── 401-requirements.md
│   ├── 402-domain-model.md
│   ├── 403-access-rights.md
│   └── 404-nfr.md
│
├── b5-user-interaction/         <- HOW users interact with it
│   ├── 501-user-scenarios.md
│   ├── 502-navigation.md
│   └── 503-screens-and-forms.md
│
├── b6-runtime-operations/       <- HOW it runs in production
│   ├── 601-runtime-topology.md
│   ├── 602-monitoring.md
│   ├── 603-incident-management.md
│   └── 604-slo-sla.md
│
├── b7-quality-risk-compliance/  <- HOW quality is assured
│   ├── 701-testing.md
│   ├── 702-risk-management.md
│   ├── 703-security-and-privacy.md
│   └── 704-compliance-and-audit.md
│
├── b8-change-execution/         <- HOW it changes over time
│   ├── 801-work-items.md
│   ├── 804-releases.md
│   └── 805-decision-log.md
│
├── b9-knowledge-traceability/   <- HOW knowledge is connected
│   ├── 901-knowledge-index.md
│   └── 902-traceability-graph.md
│
├── b10-data-and-ai-lifecycle/   <- (fill if you have ML/data products)
├── b11-organization-.../        <- (teams and ownership)
└── b12-finops-.../              <- (infrastructure economics)
```

---

## Tracking Progress

Update the `completion_status` field in each file's metadata block as you go:

```yaml
completion_status: not_started   <- template default
completion_status: partial       <- some sections filled
completion_status: complete      <- all key sections filled
```

---

## AISMM Conformance Levels

| Level | What to do |
|-------|-----------|
| **L1** | Fill in `product_id` and `model_instance_id` in all metadata blocks |
| **L2** | Assign stable entity IDs (e.g. `b4.401.requirement.req_001`) |
| **L3** | Add typed trace links in `b9/902-traceability-graph.md` |
| **L4** | Add `summary` fields to blocks for RAG retrieval |
| **L5** | Full audit trail, agent scoping, source provenance |

L1-L2 is a good starting target for a new product.

---

## Useful Links

- AISMM specification: https://github.com/orkestron-ai/software-meta-model
- Block structure: `aismm-structure.md` in the spec repo
- ID strategy: `aismm-unified-id-strategy.md`
- Relationship types: `b9-knowledge-traceability/906-ontology-vocabulary-and-relationship-taxonomy.md`
