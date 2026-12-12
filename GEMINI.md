# Cartograph

Cartograph compounds engineering work through **Departments** and **Widgets**:

- **Departments (`.cartograph/departments/<domain>/`):** Cohesive, workstation-wired domain workshops (binaries, assets, presets, validators, review harnesses, playbooks). Funnel all domain work through the matching Department first.
- **Widgets (`.cartograph/library/<domain>/<widget_id>/`):** Atomic, portable, validated building blocks installed into `cg/`.

## Daily Workflow
1. Run `cartograph link` if `.cartograph/` is missing from the project root.
2. Check `.cartograph/departments/` for a matching Department and follow its `DEPARTMENT.md` and `doctor.py`.
3. Discover widgets directly on disk (`ls .cartograph/library/<domain>/` or `rg -L -i "<keyword>" .cartograph/library --glob "widget.json"`) and install matches with `cartograph install <id1> <id2> ...`.
4. Extract atomic, portable primitives into widgets (`cartograph create` -> `validate` -> `checkin`).
5. Promote cohesive domain/studio improvements back into Departments (`cartograph dept fork` -> edit -> `dept diff` -> `dept checkin`).
