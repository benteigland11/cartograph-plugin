---
name: cg-rules
description: Authors and diagnoses custom Cartograph validation rules across project, machine-global, and enterprise-org layers. Use when a durable convention should become a hard check on validate/checkin, or when diagnosing a custom rule failure.
---

# cg-rules: Hard Memory Across 3 Enforcement Layers

Prefer executable validation rules over chat notes or `AGENTS.md` reminders for any convention that must not slip into widgets or blueprints again. Rules strictly **tighten** the bar (`blocks` hard-fail validate/checkin; `warnings` are soft); no layer can loosen the base engine or another layer.

## The 3 Rule Layers (All Run and Merge)

Always identify **which layer owns the convention** before writing or debugging a rule:

1. **Project (`.cartograph/rules/<file>`)** - Checked into the repo; applies to all contributors on this project. Default for repo-specific architecture bars, banned libraries, or project contracts.
2. **Machine / Global (`<data_dir>/rules/<file>`, via `--global`)** - Per-user, machine-local; applies across every repo on this machine. Use for personal engineering standards that follow you everywhere.
3. **Enterprise / Org (remote / `$CARTOGRAPH_ORG_RULES`)** - Organization-pushed compliance and security rules. **Read-only locally:** never try to edit, disable, or bypass an enterprise/org rule. When validation blocks on an org rule, fix the widget to satisfy it (or escalate to the org policy owner if genuinely wrong).

## Rule Script Contract

One script per language (e.g., `rules.py`, `rules.js`, `rules.typescript.js`, `rules.go.py`, `rules.rust.py`). It receives the widget path as `argv[1]` and prints JSON to stdout:

```json
{"blocks": ["hard failure message"], "warnings": ["soft warning message"]}
```

Empty output or empty arrays pass. Non-zero exit or invalid JSON is treated as a block.

## Workflow

1. Choose the layer (`project` vs `global`) and target language(s).
2. Inspect existing rules via `cg_rules` / `cartograph rules list`, and scaffold a new rule file with `cartograph rules init --language <lang>` (add `--global` for machine-global rules) so you extend rather than overwrite.
3. Implement a fast, deterministic check (AST, file layout, config, or cross-file contract). Read `references/rule-patterns.md` for language filenames and templates.
4. Test the rule against a real widget with `cartograph validate <widget_dir>` (verify both a passing case and a failing case; in greenfield repos with no widgets yet, test against a temporary widget copy and delete it afterward). Note: base contamination and dependency-pinning checks run *before* custom rules during `validate`, so a failing test fixture must pass base checks (e.g., pin any banned dependency in `widget.json`) to confirm your custom rule fires.
