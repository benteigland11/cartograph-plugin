# Cartograph Cloud & Registry Reference

## Authentication & Registries
- `cartograph login [--token TOKEN] [--registry PREFIX]` - Authenticate with a registry.
- `cartograph whoami` - Show current authenticated identity.
- `cartograph logout` - Clear stored credentials.
- `cartograph registry list | add <url> --prefix <prefix> | remove <prefix>` - Manage registries (public `cg` vs. self-hosted/org registries).

## Publishing & Governance
- `cartograph cloud publish [widget_id] [path] [--visibility public|private] [--governance open|protected]`
  - **protected:** Others can submit proposals; owner reviews and accepts/rejects.
  - **open:** Collaborators can publish new versions directly.
- `cartograph cloud settings <widget_id> [--visibility ...] [--governance ...]` - Update settings on a published widget.
- `cartograph cloud adopt <local_id> <cloud_id>` - Link a local widget to an existing cloud widget.
- `cartograph cloud sync [--dry-run]` - Sync local library with cloud (higher version wins, both directions).
- `cartograph cloud unpublish <widget_id> --confirm` - Remove from cloud while keeping local copy.

## Guardrails
- Never publish security-detection widgets to a public registry.
- Blueprints are rejected by the public registry (org registries opt in).
