# 00-policies — Product Operating Model (v3)

Your product's own **normative content** (`kind_class: normative`): ways of working, gating/branching policy,
hypothesis-validation and retrospective methods, owner-validation policy, and the extraction recipes your agents use.

Sibling of `00-meta/` (how the model works) and `aismm/` (the data).

Suggested layout:

```text
00-policies/
  README.md
  ways-of-working/   policy-YYMMDDNNNNN-definition-of-done.md
  delivery/          policy-YYMMDDNNNNN-branching-and-release-gating.md
  methods/           method-YYMMDDNNNNN-hypothesis-validation.md
  ingestion/         recipe-YYMMDDNNNNN-requirements-from-source.md
```

Records use normative kinds: `policy`, `rule`, `proc`, `standard`, `method`, `recipe`.
See the spec: https://github.com/orkestron-ai/software-meta-model/blob/main/aismm-content-classification.md
