# 00-meta — AISMM canon (add this)

A product repository must carry the meta-model canon here:

```text
00-meta/
  software-meta-model-main/            # the canon (source of truth for layers + their questions)
  software-meta-model-template-main/   # structural mirror (formatting examples)
```

Copy them from the spec repository: https://github.com/orkestron-ai/software-meta-model
(or add as a git submodule). This template ships without vendoring the canon to stay lightweight.

After vendoring the canon, treat these files as the primary operator-facing entry points:

- `00-meta/software-meta-model-main/Bootstraps/`
- `00-meta/software-meta-model-main/aismm-repository-workflow.md`
- `00-meta/software-meta-model-main/operational-guides/`

They define the bootstrap passes, repository discipline, and human-readable execution regulations that product repositories are expected to follow.
