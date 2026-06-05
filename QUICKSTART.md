# QUICKSTART — AISMM v3 template

## 1. Make it yours
- Replace `product_id` and `model_instance_id` (UUIDs) in `README.md`, `aismm.registry.json`, and in each record's AISMM block. Generate UUIDs once and reuse them everywhere.
- Rename the product in `README.md`.

## 2. Add the meta-model canon
- Put the AISMM canon and template mirror under `00-meta/` (see `00-meta/README.md`):
  - `00-meta/software-meta-model-main/` — the canon (source of truth)
  - `00-meta/software-meta-model-template-main/` — the structural mirror
- You can copy them from the spec repo: https://github.com/orkestron-ai/software-meta-model
- Once vendored, read the canon's bootstrap and workflow surfaces before active modeling work:
  - `00-meta/software-meta-model-main/Bootstraps/`
  - `00-meta/software-meta-model-main/aismm-repository-workflow.md`
  - `00-meta/software-meta-model-main/operational-guides/`

## 3. Fill the bundles (the work)
- Go bundle by bundle under `aismm/`. In each layer directory open `README.md` and answer its questions by adding record files.
- Naming: `{record_kind}-{YYMMDDNNNNN}-{memo}.md` (e.g. `req-26052300001-user-login.md`).
- One independently-routable item per file.
- Replace each `*-example.md` with real records (or delete it).

## 4. Record your operating model
- Put your product's rules/methods/policies and any agent extraction recipes under `00-policies/`.

## 5. Keep it trustworthy (v3)
- For records produced by agents from a source system, add a `derivation` block and `validation_status`, and have the **source owner** validate them before they are treated as authoritative.

## 6. Use it with agents
- Once bundles are populated and `aismm.registry.json` is accurate, point your agents at the model as full product context (Full Context Development).

## Conformance
- Start at **L1** (valid blocks) and grow toward **L3** (traceability graph), **L4** (RAG-ready), **L5** (agent-grade governance with owner validation).
