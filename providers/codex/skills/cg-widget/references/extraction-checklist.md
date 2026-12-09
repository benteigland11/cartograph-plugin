# Widget Extraction & De-Contamination Checklist

When extracting existing app code into a Cartograph widget (`cg-widget`):

1. **Identify the pure primitive vs. thin glue.**
   - *Widget:* algorithms, protocol/API clients, parsers, state stores, validation/retry/caching logic, reusable UI components.
   - *Glue:* route registration, env var loading, product-specific copy, wiring widgets together for one app.

2. **Strip contamination before moving into `src/`.**
   - Remove imports of app-specific modules, ORM models, global singletons, or hardcoded paths.
   - Replace hardcoded config/secrets with explicit function parameters or config dataclasses.
   - Remove `time.sleep` / poll loops from widget `src/` (keep polling in glue; the validator blocks `sleep()`).
   - Ensure UTF-8 `encoding="utf-8"` on all text file I/O (Windows CI breaks otherwise).

3. **Verify standalone quality.**
   - Read `widget.json` `library_notes` (general, language, domain) and satisfy every rule.
   - Write self-contained unit tests in `tests/` (no reliance on app fixtures or live external services).
   - Write a minimal runnable example in `examples/`.

4. **Validate, check in, rewire, delete.**
   - `cartograph validate <widget_dir>` -> must pass cleanly.
   - `cartograph checkin <widget_dir> --reason "extract <capability> from app"` -> registers in library and auto-links to active trail.
   - Update app call sites to import from `cg.<widget_pkg>.src.<mod>`.
   - Delete the old app implementation and run the project's test suite to confirm zero regressions.
