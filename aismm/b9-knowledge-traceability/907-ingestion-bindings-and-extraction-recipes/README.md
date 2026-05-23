<!-- AISMM:BEGIN -->
type: layer_document
layer_id: "907"
layer_key: ingestion_bindings_and_extraction_recipes
document_id: template.layer.907
document_type: layer_guide
module_scope: root
status: template
spec_version: 3.0.0
completion_status: empty
kind_class: descriptive
product_id: REPLACE-WITH-PRODUCT-UUID-0000-0000-000000000000
model_instance_id: REPLACE-WITH-MODEL-INSTANCE-UUID-0000-000000000000
<!-- AISMM:META_END -->
# 907 — Ingestion Bindings and Extraction Recipes

> **This is a layer guide (template).** Replace it as you fill the layer.
> In a product model this layer is a **directory**; each fact/record is its own file
> named `{record_kind}-{YYMMDDNNNNN}-{memo}.md` (see the example record in this folder).
> Canonical specification: [b9-knowledge-traceability/907-ingestion-bindings-and-extraction-recipes.md](https://github.com/orkestron-ai/software-meta-model/blob/main/b9-knowledge-traceability/907-ingestion-bindings-and-extraction-recipes.md)

## 1. Questions this layer must answer

Fill the layer until each question below is answered by one or more record files:

- [ ] Which owning system is the source of truth for a given layer's records?
- [ ] Through which connector (MCP server / tool / API) is it reached?
- [ ] Which extraction recipe (prompt + mapping) transforms source data into records?
- [ ] On what trigger or schedule does ingestion run?
- [ ] Who owns the source, and what validation must the result pass before it is trusted?

## 2. How to fill this layer

1. For every distinct item, create a new record file in this directory.
2. Use one of the preferred record kinds for this layer: `binding`, `ingest`, `recipe`.
3. Name files `{record_kind}-{YYMMDDNNNNN}-{memo}.md` (date + per-day sequence + short memo).
4. Keep **one independently-routable item per file**.
5. Set `kind_class` correctly: `normative` (rules/methods/policies), `descriptive` (facts), or `projection` (derived views). This layer's default is `descriptive`.
6. If a record is produced by an agent from a source system, add a `derivation` block and `validation_status` (see the owner-validation rules in the spec).

## 3. Structure expected inside each record

Each record file should contain:

- an `AISMM:BEGIN ... META_END ... AISMM:END` block with the metadata header
- a short human-readable title and summary
- a structured (YAML) block with the entity's fields
- a `## Related Objects` section (links to related records)
- an `## Evidence` / `## Product Sources` section (links to source files)
- a `## Known Gaps` section

See `<kind>-26052300001-example.md` in this folder for a minimal example.

## 4. Status

- `completion_status: empty` — this layer is not started yet. Change to `partial` / `complete` as you fill it.
