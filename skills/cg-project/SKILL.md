---
name: cg-project
description: Handles forward-looking project orientation, Cartograph onboarding, and multi-trail architecture planning. Use when setting up Cartograph in a repo, onboarding an existing codebase, orienting in a Cartograph project, or breaking a large milestone into trails.
---

# cg-project: Orient, Onboard, and Map a Project into Trails

Use `cg-project` **before** running a series of trails: when entering an unfamiliar Cartograph repo, bringing an existing codebase into Cartograph, or decomposing a large multi-feature initiative. (For a single immediate feature request in a new repo, orient briefly and hand off directly to **`cg-trail`**; for backward-looking cleanup after building, use **`cg-reflect`**.)

## Workflow

1. **Orient on current state.**
   - Inspect `.cartograph/trails.json`, `.cartograph/rules/`, and `cg/` (`cartograph status`, `cartograph trail status`, and `cartograph doctor` to verify language validation engines are ready).
   - If onboarding a repo that does not yet have Cartograph configured, check if `cartograph setup` is needed and confirm with the user before writing project instruction files.

2. **Map domains and capabilities.**
   - List the major reusable capabilities the project (or milestone) needs vs. what is genuinely thin product glue.
   - Search existing local trails (`trail search`), blueprints, and the widget registry (`search`) for each capability. Reuse beats rebuilding.

3. **Partition into ordered trails.**
   - Break large initiatives into focused, sequential trails: shared primitives first, feature trails second.
   - For each planned trail, list: **intent**, **existing trail/widgets to reuse**, **new widgets to author** (`cg-widget`), and **thin app glue**.

4. **Identify upfront project rules.**
   - If the project has hard architectural bars (banned libraries, required HTTP/TLS clients, encoding rules), flag them to encode via **`cg-rules`** before the first trail starts.

5. **Stop at the project map.** Present the concise trail roadmap and wait for user approval before opening the first trail (unless the user explicitly asked to start implementing immediately).
