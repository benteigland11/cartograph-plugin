# Cartograph Config Reference

Use `cg_config` / `cartograph config [key] [value]` to read or update stable defaults.

## Key Settings
- `trails` (`true`|`false`, default `true`): Enable local cross-project trails and `.cartograph/trails.json`.
- `auto-publish` (`true`|`false`, default `false`): Auto-publish to cloud on every `checkin`.
- `visibility` (`public`|`private`, default `public`): Default visibility for published widgets.
- `governance` (`protected`|`open`, default `protected`): Default contribution model (`protected` requires owner approval via proposals; `open` allows direct updates).
- `cloud` (`true`|`false`, default `true`): Enable cloud registry integration.
- `publish-registry` (prefix string): Default registry prefix for `--publish` on local widgets (defaults to public `cg`).
- `show-unavailable` (`true`|`false`, default `true`): Show widgets for languages not installed on this machine.

## Common Setups
- **Solo / private-by-default:** `visibility=private`, `governance=protected`, `auto-publish=false`.
- **Team / org registry:** `publish-registry=<org>`, `visibility=private`, `governance=protected`.
- **Offline / local-only:** `cloud=false`, `trails=true`.
