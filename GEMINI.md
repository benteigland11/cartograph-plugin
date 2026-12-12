# Cartograph

Cartograph compounds engineering work through **Departments**, **Widgets**, and **Rules** (`cartograph rules`):

- **Departments (`.cartograph/departments/<domain>/`):** Cohesive, workstation-wired domain workshops (binaries, assets, presets, validators, review harnesses, playbooks). Funnel all domain work through the matching Department first.
- **Widgets (`.cartograph/library/<domain>/<widget_id>/`):** Atomic, portable, validated building blocks installed into `cg/`.
- **Supported engines (19):** `python`, `typescript`, `javascript`, `angular`, `flutter`, `php`, `rust`, `go`, `nim`, `csharp`, `java`, `gdscript`, `lean`, `terraform`, `openscad`, `blender`, `kicad`, `spice`, `systemverilog` across 13 domains (`analog`, `backend`, `data`, `devops`, `formal`, `frontend`, `gamedev`, `infra`, `ml`, `modeling`, `rtl`, `security`, `universal`). Run `cartograph doctor` for the live list.

## Daily Workflow
1. Run `cartograph link` if `.cartograph/` is missing from the project root.
2. Check `.cartograph/departments/` for a matching Department and follow its `DEPARTMENT.md` and `doctor.py`.
3. Discover widgets directly on disk (`ls .cartograph/library/<domain>/` or `rg -L -i "<keyword>" .cartograph/library --glob "widget.json"`) and install matches with `cartograph install <id1> <id2> ...`.
4. Build non-trivial reusable primitives directly through widgets (`cartograph create` -> `validate` -> `checkin`) so you get isolated tests, contamination checks, and `cartograph rules` while implementing.
5. Promote cohesive domain/studio improvements back into Departments (`cartograph dept fork` -> edit -> `dept diff` -> `dept checkin`), and lock recurring coding lessons into `cartograph rules`.
