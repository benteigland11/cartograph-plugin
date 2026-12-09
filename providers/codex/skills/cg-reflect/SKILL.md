---
name: cg-reflect
description: Performs a backward-looking implementation critique and consolidation pass across multiple completed trails in a project. Use after building several features when asked to reflect, consolidate glue, audit widgets, or clean up Cartograph architecture.
---

# cg-reflect: Critique and Consolidate Across Trails

`cg-trail` carries a single request fast. `cg-reflect` steps back after several trails and asks: *"Now that the working surface exists, is our implementation actually clean and reusable?"*

## 5-Point Reflection Pass

1. **Inspect project trail history.** Read `.cartograph/trails.json` and run `cartograph trail status`. Note which trails built this repo, which ones are still `paused` or stale (clean up stale paused trails via `trail open <id>` + `trail end --abandon`, or `trail erase <id>`), and which widgets appear across multiple trails.

2. **Audit `cg/` hygiene.** Run `cartograph status` to check every installed widget:
   - Locally modified widgets -> validate and `checkin` improvements, or revert accidental edits.
   - Outdated widgets -> flag for `upgrade`.
   - Unused/orphaned widgets (installed in `cg/` but never imported in app code) -> flag to `uninstall`.

3. **Critique app glue across trails.** Scan recent app code outside `cg/` (check `git log`, grep `from cg.` / `import cg.`, and run `cartograph rules list`) for:
   - Helpers or patterns repeated across 2+ files or trails -> propose extracting via **`cg-widget`**.
   - Widgets whose boundaries ended up awkward (too coupled, too broad, or split strangely) -> propose refining and checking back in.

4. **Check blueprint graduation.** Run `cartograph blueprint candidates` (checks both glue co-usage and trails with 3+ walks across 2+ projects). If a cluster is genuinely a reusable feature API, propose graduating it via **`cg-blueprint`**.

5. **Harden recurring lessons.** If the same bug, banned library, or review correction showed up across trails, propose encoding it as a hard check via **`cg-rules`**.

## Output Contract

Present a short, prioritized **Consolidation Plan** grouped into:
- **Extract / Refine** (widgets)
- **Graduate** (blueprints)
- **Clean up** (`cg/` hygiene and stale trails)
- **Harden** (new validation rules)

Wait for user approval before making broad refactors unless the user explicitly asked to execute immediately. When executing extractions or cleanups, wrap the work in a **`cg-trail`** (`trail begin` ... `trail end`) so the changes are recorded.
