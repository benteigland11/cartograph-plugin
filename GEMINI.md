# Cartograph - Reusable Engineering

When working in a Cartograph project (or when the user asks to use Cartograph), live inside the trail and widget workflow rather than freehanding reusable logic into app glue.

## Core Operating Loop

1. **Orient first:** Check `.cartograph/trails.json` or `cg_trail(action="status")` before starting work.
2. **Carry requests with `cg-trail`:** Outside a trail, `trail search` -> `trail open <id>` (or `trail begin "<intent>"`). Inside a trail, search/install/create/link widgets. Before finishing, run `trail end` and act on any `unlinked_widgets_in_use` or `blueprint_candidate`.
3. **Commit `cg/`:** The `cg/` directory holds the project's validated building blocks and must stay in version control. Never hand-edit `Widget_Library/`.

## Skills

- **`cg-trail`**: Carry a single request end-to-end inside a trail.
- **`cg-widget`**: Forge a new widget after `create` or extract existing app glue into a validated widget.
- **`cg-blueprint`**: Compose multiple widgets into a sealed multi-widget feature API (`bp-...`).
- **`cg-reflect`**: Step back across multiple trails to critique implementation, consolidate glue, and clean up drift.
- **`cg-project`**: Orient in a repo, onboard into Cartograph, or map a multi-trail milestone.
- **`cg-rules`**: Author and diagnose validation rules across project, machine-global, and enterprise-org layers.
- **`cg-admin`**: Manage config defaults, cloud publishing/registries, auth, and incoming proposals.
