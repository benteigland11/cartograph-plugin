# Cartograph plugin

Agent plugin for [Cartograph](https://github.com/benteigland11/Cartograph) - workstation Departments and reusable, validated widgets for AI coding agents.

**Version:** 0.2.2  
**Hosts:** Claude Code · Grok · Codex · Gemini CLI · OpenClaw · Antigravity

---

## What you get

| Piece | Purpose |
| --- | --- |
| **MCP server** | Link `.cartograph/`, manage Departments (`cg_dept`), batch-install, create, validate, and check in widgets (`cartograph-mcp >= 0.5.0`) |
| **Skills** | Two focused workflows (`cg-dept`, `cg-widget`) that stay on every turn |
| **Hooks** | **Claude / Codex only** - per-prompt skills reminder (where inject works) |

### Skills (every host - primary "Cartograph mode" surface)

Skill **descriptions** are listed every turn. That is how Grok (and all hosts) stay in Department-and-widget-first mode without freehanding everything from scratch.

| Skill | When to use it |
| --- | --- |
| **cg-dept** | Primary workflow: link `.cartograph/`, funnel domain work through workstation Departments (`.cartograph/departments/`), discover widgets directly on disk (`.cartograph/library/`), batch-install into `cg/`, and promote domain fixes back via `dept fork` / `diff` / `checkin` |
| **cg-widget** | Author, extract, validate, and check in an atomic, portable widget (`create` -> `validate` -> `checkin`) when no matching primitive exists in `.cartograph/library/` |

### Hooks (host-dependent)

| Host | UserPromptSubmit inject |
| --- | --- |
| **Claude Code** | Yes - `additionalContext` / structured JSON via `skills-nudge.sh` |
| **Codex** | Yes if the host applies hook stdout (ships same Claude-shaped nudge) |
| **Grok Build** | **No** - harness runs the hook but **ignores stdout** on passive events (official docs). Grok package ships **no hooks** so we don't fake success. |

**Claude SessionStart** may `pip install` `cartograph-mcp` into plugin data if missing.

---

## Grok: how "always Cartograph" works without inject

Grok's public hooks contract: only `PreToolUse` uses stdout for decisions; for passive events (including `UserPromptSubmit`), **stdout is ignored**. Probes confirmed `systemMessage`, plain text, and `hookSpecificOutput.additionalContext` all fire successfully and **do not** reach the model.

So the Grok package is **MCP + skills only**:

1. **Strong skill descriptions** (always in the skills menu) - mode gate (`cg-dept`, `cg-widget`).
2. **Filesystem-first discovery + MCP tools** - browse `.cartograph/departments/` and `.cartograph/library/` directly on disk (`ls`, `rg -L`), then use MCP (`cg_dept`, `cg_registry`, `cg_create`, `cg_validate`, `cg_checkin`) for mutations.
3. **Optional project rules** (not in the plugin) - for local max, add `.grok/rules/cartograph-mode.md` or a short block in `AGENTS.md` so instructions co-exist with every session in that repo.

Do **not** rely on UserPromptSubmit for Grok mode pressure.

---

## Prerequisites

1. **Python 3.10+** with `pip` on your `PATH`
2. **Cartograph MCP** (once, any host except Claude auto-bootstrap):

```bash
pip install -U cartograph-mcp
```

Confirm:

```bash
cartograph-mcp --help   # or: python -m cartograph_mcp.server
cartograph doctor       # optional: language engines
```

---

## Install

### Claude Code

```text
/plugin marketplace add benteigland11/cartograph-plugin
/plugin install cartograph@cartograph-marketplace
```

Local dev:

```bash
git clone https://github.com/benteigland11/cartograph-plugin
claude --plugin-dir ./cartograph-plugin
```

After edits: `/reload-plugins`. Trust hooks when asked (inject works here).

### Grok

```bash
pip install -U cartograph-mcp

# Preferred: Grok package only (skills + MCP, no hooks)
grok plugin install benteigland11/cartograph-plugin#providers/grok --trust
```

Marketplace:

```bash
grok plugin marketplace add benteigland11/cartograph-plugin
grok plugin marketplace update
# install cartograph from marketplace UI / CLI
```

Confirm:

```text
/plugins  -> cartograph enabled, skills listed, hooks count 0
/skills   -> cg-dept, cg-widget
/mcps     -> cartograph
```

If an older install still shows a UserPromptSubmit cartograph hook: uninstall, reinstall **0.2.1+**, `/hooks` -> `r` or new session.

### Codex

```bash
pip install -U cartograph-mcp

codex plugin marketplace add https://github.com/benteigland11/cartograph-plugin
# Then install/enable "cartograph" from the plugin picker

codex plugin marketplace upgrade cartograph-marketplace
```

Trust hooks after install if the host prompts (nudge may inject depending on Codex version).

### Gemini CLI

```bash
pip install -U cartograph-mcp
gemini extensions install https://github.com/benteigland11/cartograph-plugin
```

### Antigravity

```bash
pip install -U cartograph-mcp
agy plugin install https://github.com/benteigland11/cartograph-plugin
```

### OpenClaw

```bash
pip install -U cartograph-mcp
openclaw plugins install ./cartograph-plugin
openclaw plugins list
openclaw gateway restart
```

---

## Quick start (after install)

> Link `.cartograph/` and check what Departments and widgets we have for this project.

-> **cg-dept** (`cartograph link` -> `.cartograph/departments/` + `.cartograph/library/` -> batch `cartograph install`)

> Extract this reusable helper into a validated Cartograph widget.

-> **cg-widget** (`create` -> implement -> `validate` -> `checkin`)

> Promote our improved renderer preset back into the Department.

-> **cg-dept** (`dept fork` -> edit/test -> `dept diff` -> `dept checkin`)

---

## What Cartograph is

Cartograph compounds engineering work through two layers:
- **Departments (`.cartograph/departments/<domain>/`)**: cohesive, workstation-wired domain workshops (binaries, assets, presets, validators, review benches, playbooks).
- **Widgets (`.cartograph/library/<domain>/<widget_id>/`)**: atomic, portable, validated modules (`src/`, `tests/`, `examples/`, `widget.json`) installed into `cg/`.

Agents link `.cartograph/`, funnel domain work through Departments, browse `.cartograph/library/` directly on disk, batch-install matches into `cg/`, and check improvements back in.  
CLI reference: [Cartograph](https://github.com/benteigland11/Cartograph).

---

## Repo layout

```text
skills/                 Shared skill bodies (canonical: cg-dept, cg-widget)
hooks/                  Claude/Codex UserPromptSubmit: skills-nudge.sh
.claude-plugin/         Claude marketplace + SessionStart + nudge
.grok-plugin/           Grok root manifest (skills + MCP only)
providers/grok/         Grok package (no hooks/)
providers/codex/        Codex package (skills, hooks, .mcp.json)
.mcp.json               MCP: cartograph-mcp
scripts/                sync-grok, sync-codex, versions, validators
```

```bash
python3 scripts/sync-grok.py
python3 scripts/sync-codex.py
python3 scripts/versions.py --check
```

---

## License

MIT
