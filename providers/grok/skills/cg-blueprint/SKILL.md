---
name: cg-blueprint
description: Composes multiple Cartograph widgets into a reusable, sealed multi-widget feature API (bp-<name>-<language>). Use when graduating a blueprint_candidate from a trail, composing a higher-order widget, or building an installable multi-widget feature.
---

# cg-blueprint: Compose a Sealed Multi-Widget Feature

Layers in Cartograph: **blueprint** (sealed, pinned multi-widget API) > **widget** (standalone primitive) > **glue** (thin app wiring).

Do **not** create a blueprint for ordinary one-off app wiring or loose widget constellations (that is what **trails** and glue are for). Create a blueprint only when the *composition itself* is a reusable feature API other projects would install as one unit.

## Workflow

1. **Search existing blueprints first.** Check `cg/` and the registry before creating a new one.

2. **Ensure leaf widgets exist.** Every reusable primitive the blueprint composes must already be a validated, checked-in widget (install existing ones, or build them first with **`cg-widget`**). Never bury leaf domain logic inside blueprint `src/`.

3. **Scaffold the blueprint.** Use `cg_blueprint(action="create", ...)` or `cg_create(..., is_blueprint=True)` (creates `bp-<name>-<language>` with `blueprint.json`). Read `library_notes` before writing code.

4. **Pin leaf dependencies.** Add every leaf widget with `cg_blueprint(action="add-dep", ...)` / `cartograph blueprint add-dep <widget_id>`. Never copy leaf code into the blueprint.

5. **Implement composition only.**
   - `src/` exposes the sealed feature facade and wires the pinned leaves together.
   - `tests/` and `examples/` call the blueprint's public API only (never reach around it into leaf internals).
   - For boundary guidelines, read `references/blueprint-boundaries.md`.

6. **Validate and check in.** Run `cg_validate` then `cg_checkin` on the blueprint directory. Note that blueprints are org/private by default and are not published to the public registry.
