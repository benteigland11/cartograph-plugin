---
name: cg-admin
description: Manages Cartograph setup defaults, cloud publishing, governance, registries, authentication, and incoming widget proposals. Use when the user asks about config settings, login/whoami, registries, cloud sync/adopt/unpublish, or reviewing proposals.
---

# cg-admin: Setup, Cloud, and Proposals

Use this skill for Cartograph configuration, cloud registry operations, and reviewing incoming proposals on widgets you own. Load only the reference file matching the user's request:

- **Config defaults & setup recommendations** (*"what's my config"*, *"make widgets private by default"*, *"how should I configure Cartograph"*):
  Read `references/config.md`.
- **Cloud layer, auth, registries, publishing, adopt/sync** (*"how do I log in"*, *"add a registry"*, *"open vs protected governance"*, *"adopt/sync/unpublish"*):
  Read `references/cloud.md`.
- **Incoming proposal review** (*"review my proposals"*, *"accept/reject proposal X"*, *"show diff for proposal"*):
  Read `references/proposals.md`.

## Core Guardrails
- Never publish private security-detection widgets (e.g., `security-content-filter-python`) to a public registry.
- Blueprints are not published to the public registry (org registries opt in).
- Never hand-edit files inside `Widget_Library/` or user global agent configs (`~/.claude`, `~/.codex`, `~/.gemini`).
