---
name: cg-widget
description: Builds a new Cartograph widget after scaffolding or extracts existing app code into a clean, validated widget. Use right after cg_create succeeds, or when asked to create, shape, extract, or widgetize reusable logic.
---

# cg-widget: Forge or Extract a Validated Widget

Widgets are standalone, reusable primitives under `cg/<widget_id>/`. Whether building greenfield or extracting existing app code, the bar is identical: clean domain API, zero app coupling, green validation before checkin.

## Workflow

1. **Search first.** Before scaffolding, search `cg/` and the registry (`search`). If an existing widget almost fits, prefer improving and checking it in over creating a duplicate.

2. **Scaffold.** Run `cg_create` / `cartograph create <slug> --domain <domain> --language <language>` (domains: `backend|data|frontend|infra|ml|modeling|rtl|security|universal`). Pass only the slug; Cartograph builds `<domain>-<name>-<language>`.

3. **Read `library_notes` before writing code.** Open the scaffolded `widget.json` and read its `library_notes` (general, language, and domain). These are the exact rules the validation engine enforces.

4. **Implement the widget (two paths):**
   - **Greenfield (after `create`):** Design a small, cohesive public API in `src/`, remove all template TODOs, and write thorough `tests/` and a runnable `examples/` entry.
   - **Extracting existing code:** Strip all app-specific imports, globals, config paths, and product naming (coupling is contamination, not a reason to keep logic in the app). Move the clean primitive into `src/`, write standalone `tests/` and `examples/`. For a full checklist, read `references/extraction-checklist.md`.

5. **Validate before wiring.** Run `cg_validate` / `cartograph validate <widget_dir>`. Fix every block (and resolve warnings unless explicitly overridden). Never hand-edit files inside the platform `Widget_Library/`.

6. **Check in and wire.**
   - Run `cg_checkin` / `cartograph checkin <widget_dir> --reason "..."` so the widget lands in the library (and auto-links to any active trail).
   - Wire thin glue in the app to import from `cg/<widget_pkg>/src/...` (in Python, `<widget_pkg>` uses underscores, e.g., `from cg.security_webhook_signature_python.src import ...`). If extracting, delete the old duplicated app code and run project tests.
