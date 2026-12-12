---
name: cg-widget
description: Author, extract, validate, and check in an atomic Cartograph widget across any of the 19 supported engines (Python, TypeScript/JS, Angular, Flutter, PHP, Rust, Go, Nim, C#, Java, GDScript, Lean, Terraform, OpenSCAD, Blender, KiCad, SPICE, SystemVerilog). Use when building a non-trivial reusable primitive not yet in .cartograph/library/, or when extracting reusable logic out of a project or Department into Widget_Library/.
---

# Cartograph: Atomic Widgets

A widget is a single-responsibility, portable, self-contained module (`src/`, `tests/`, `examples/`, `widget.json`) with zero hardcoded machine paths, credentials, or project-specific names.

Supported languages (19): `python`, `typescript`, `javascript`, `angular`, `flutter`, `php`, `rust`, `go`, `nim`, `csharp`, `java`, `gdscript`, `lean`, `terraform`, `openscad`, `blender`, `kicad`, `spice`, `systemverilog`. Run `cartograph doctor` for the live list on the current machine.

## 1. Confirm It Does Not Already Exist
Before creating a new widget, check `.cartograph/library/<domain>/`:
```bash
rg -L -i "<keyword>" .cartograph/library --glob "widget.json"
```
If an existing widget is close, install it into `cg/`, improve it, validate, and check it in rather than creating a duplicate.

## 2. Scaffold
Pass only the slug as the name; Cartograph composes `<domain>-<slug>-<language>`:
```bash
cartograph create <slug> --domain <domain> --language <language>
```
`create` returns the canonical general, language, and domain authoring rules in its output. (`widget.json` on disk stays clean with no `library_notes` boilerplate; run `cartograph notes <language> [domain]` anytime you need the rules again.)

## 3. Implement Cleanly
- Keep `src/` pure and parameterized (expose thresholds, colors, paths, and endpoints as arguments).
- Write thorough `tests/` covering happy paths and edge cases.
- Provide a runnable, offline `examples/` script with fake/hardcoded demo data.
- Declare all third-party packages in `widget.json` `tech_stack.dependencies`. Widgets must not import other widgets.

## 4. Validate and Check In
```bash
cartograph validate cg/<widget_dir>
cartograph checkin cg/<widget_dir> --reason "<short summary>"
```
- Fix any contamination blocks or test failures surfaced by `validate` before checking in.
- Checked-in widgets land automatically under `Widget_Library/<domain>/<widget_id>/` with a fresh validation stamp.
- Use `cartograph rules` to view or add custom project/global validation rules on top of the base checks.
