# Trail Exit Modes & Portability

## Exit Modes (`trail end`)
Mutually exclusive options on `cartograph trail end` / `cg_trail(action="end", ...)`:

- **Default (commit):** Applies staged `link`/`unlink` and auto-linked edits to the trail, increments `walk_count`, and records this project. Empty brand-new trails (0 widgets) are dropped instead of polluting search.
- **`--fork "<new intent>"`:** Leaves the original trail completely untouched and saves a brand-new trail (`forked_from: <old_id>`) with the resulting widget set. Use when work diverged mid-flight from the trail you opened.
- **`--pause`:** Parks the active walk with all staged edits intact, freeing the repo to `begin` or `open` another trail. Resume later with `trail open <id>`. Paused brand-new trails stay hidden from `trail search` until committed.
- **`--abandon`:** Drops the active walk with zero changes to committed trails.

## Seeding vs. Evolving
- `trail open <id>`: evolves `<id>` in place on commit (good when repeating the same capability in a new project).
- `trail begin "<intent>" --from <id>`: starts a separate sibling trail seeded with `<id>`'s widgets upfront.

## Project Manifest (`.cartograph/trails.json`)
- Updated automatically on every trail mutation for the current repo (`active`, `paused`, `closed`).
- On a fresh machine or clone, `trail search`, `open`, `begin`, and `status` automatically hydrate missing `closed` trails from `.cartograph/trails.json` into the local store without inheriting stale `active` locks.
