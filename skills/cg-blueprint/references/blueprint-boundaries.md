# Blueprint vs. Trail vs. Glue Boundaries

| Unit | What it is | When to use |
|---|---|---|
| **Widget** | Single reusable primitive (`<domain>-<name>-<lang>`) | One cohesive capability with no sibling widget dependencies. |
| **Trail** | Local intent + loose widget constellation | Repeating a workflow across projects where wiring stays in app glue. |
| **Blueprint** | Sealed, pinned multi-widget feature (`bp-<name>-<lang>`) | The composition itself has a stable public API other projects install as one unit. |
| **Glue** | Thin app wiring | Product-specific routes, config, UI copy, one-off call sites. |

## Blueprint Implementation Rules
- **Composition only in `src/`:** Do not re-implement leaf logic inside the blueprint. If a missing primitive is needed, author and check it in as a leaf widget first, then pin it with `blueprint add-dep`.
- **Sealed public API:** `tests/` and `examples/` must import and exercise only the blueprint's public API, never reaching into leaf internals directly.
- **Registry policy:** Blueprints are org/private by default; the public registry rejects blueprint publishes.
