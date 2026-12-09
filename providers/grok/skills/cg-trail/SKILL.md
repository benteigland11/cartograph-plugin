---
name: cg-trail
description: Runs the request-level Cartograph trail workflow for feature work and code changes. Use when the user or project instructions ask to work with Cartograph or trails, or when resuming an active trail in the current repo.
---

# cg-trail: Carry a Request Inside a Trail

Trails group reusable widget constellations by intent across local projects. Outside a trail, search trails; inside a trail, search and compose widgets.

## Workflow

1. **Orient first.** Check `.cartograph/trails.json` (if present) or call `cg_trail(action="status")` / `cartograph trail status`.
   - If a trail is already `active`, continue inside it.
   - If a relevant trail is `paused`, resume it with `open`.
   - Never start a second trail without ending (`commit`, `--fork`, `--pause`, or `--abandon`) the active one.

2. **Outside a trail -> search, then open or begin.**
   - Run `trail search "<intent>"` to find prior trails from this or other projects.
   - **Match found:** run `trail open <id>`. Inspect each widget's status (`installed`, `outdated`, `missing`) and run `trail install` for the missing widgets you need.
   - **Partial/multi-trail match or no match:** run `trail begin "<intent>"` (or `--from <closest_id>` to seed from the closest prior trail, then `trail install` + `install` for remaining widgets).

3. **Inside a trail -> reuse before writing.**
   - Search `cg/` and the registry (`search`) before writing domain logic.
   - `install`, `upgrade`, `create`, and `checkin` auto-link to the active trail.
   - If you reuse an already-installed widget from `cg/`, run `trail link <widget_id> --note "..."`.
   - Use `trail unlink <widget_id>` to prune widgets that no longer belong.
   - If you need a new widget or need to extract existing glue, load **`cg-widget`**. If you need a sealed multi-widget feature API, load **`cg-blueprint`**.

4. **Exit gate -> always close the trail.**
   - Run `trail end --summary "..."` (or `--fork "<new intent>"` if the work diverged, `--pause` if unfinished, `--abandon` to drop).
   - **Never ignore `trail end` output:**
     - If `unlinked_widgets_in_use` is returned, link the reused widgets or explain why they are unrelated.
     - If zero edits were recorded, verify you did not freehand reusable domain logic in app glue.
     - If `blueprint_candidate` is surfaced, mention it to the user and offer to graduate via **`cg-blueprint`**.

For detailed exit modes and cross-machine `.cartograph/trails.json` behavior, read `references/trail-modes.md`.
