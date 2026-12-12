---
name: cg-dept
description: Primary Cartograph workflow across all 19 supported languages (software, CAD/3D, hardware/EDA, formal, game). Funnel domain work through workstation Departments (.cartograph/departments/) and discover reusable Widgets directly on disk (.cartograph/library/). Use whenever starting work in a Cartograph project, installing widgets, or promoting domain/studio improvements back to a Department.
---

# Cartograph: Departments and Widgets

Cartograph compounds engineering work through two layers:

- **Departments (`.cartograph/departments/<domain>/`)** - Cohesive, workstation-wired domain workshops (installed binaries, assets, acoustic/render presets, domain validators, review harnesses, and playbooks). Funnel all domain work through the matching Department.
- **Widgets (`.cartograph/library/<domain>/<widget_id>/`)** - Atomic, portable, validated code primitives (`src/`, `tests/`, `examples/`) installed into `cg/`.

Cartograph ships validation engines across **19 languages/toolchains** (App/Web: `python`, `typescript`, `javascript`, `angular`, `flutter`, `php`; Systems/Game/Formal/Infra: `rust`, `go`, `nim`, `csharp`, `java`, `gdscript`, `lean`, `terraform`; CAD/3D/Hardware/EDA: `openscad`, `blender`, `kicad`, `spice`, `systemverilog`) and **13 domains** (`analog`, `backend`, `data`, `devops`, `formal`, `frontend`, `gamedev`, `infra`, `ml`, `modeling`, `rtl`, `security`, `universal`). Run `cartograph doctor` for the live list.

## 1. Orient First (Before Writing Code)
1. Ensure `.cartograph/` is linked in the project root. If `.cartograph/departments` or `.cartograph/library` is missing, run `cartograph link` (or `cg_dept(action="link")`).
2. **Check `.cartograph/departments/` first.** If a Department matches the domain (e.g. `music`, `cad`, `power-systems`), read its `DEPARTMENT.md` (and any playbooks), run its `doctor.py` to verify workstation tools/assets, and use its renderers, validators, and review harnesses instead of reinventing them.
3. **Discover widgets directly on disk** (at planning time AND whenever a sub-problem pops up mid-build):
   - Small domains: `ls .cartograph/library/<domain>/`
   - Large domains: `rg -L -i "<keyword>" .cartograph/library/<domain> --glob "widget.json"`
   - Read `src/`, `tests/`, and `examples/` directly to verify signatures before installing.

## 2. Install Widgets Into `cg/`
- Install one or more matches in a single call:
  `cartograph install <widget_id_1> <widget_id_2> ...` (or `cg_registry(action="install", widget_ids=[...])`).
- Import from `cg/` in project code. Never edit files inside `.cartograph/library/`.

## 3. Compound Improvements Back
Decide cleanly where reusable work belongs:
- **Atomic, portable building block** (useful across domains, zero hardcoded machine paths) -> use the `cg-widget` skill (`create` -> `validate` -> `checkin`).
- **Cohesive domain/workstation improvement** (better renderer preset, stricter domain validator, tuned review UI, updated playbook) -> promote back into the Department:
  1. `cartograph dept fork <name>` (copies into `./departments/<name>/` for safe local editing)
  2. Edit and test inside `./departments/<name>/`
  3. `cartograph dept diff ./departments/<name>` (review unified diff)
  4. `cartograph dept checkin ./departments/<name> --reason "<what improved>"` (runs `doctor.py`, archives a `.history/` snapshot, and updates the canonical Department)
