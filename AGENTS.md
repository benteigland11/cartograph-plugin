# cartograph-plugin

The Cartograph agent plugin (github.com/benteigland11/cartograph-plugin):
the `cartograph` MCP server plus the cg-* skills, packaged for Claude Code,
Grok, Codex, Gemini, OpenClaw, and Antigravity. Current version 0.2.2.

## Layout

    skills/<cg-*>/SKILL.md          canonical skills (edit these only)
    providers/grok/skills/          mirrored copies for Grok
    providers/codex/skills/         mirrored copies for Codex
    .claude-plugin/ .grok-plugin/ .agents/   host manifests + marketplaces
    GEMINI.md                       context file shipped to Gemini users
    scripts/versions.py             bumps and checks every host version

## Skills (shipped product, not agent instructions for this repo)

cg-dept (primary workflow: link .cartograph/, funnel domain work through
workstation Departments, browse widgets directly on disk, batch-install into
cg/, and fork/diff/checkin Department improvements), cg-widget (author,
extract, validate, and check in atomic, portable widgets).
Each skill's frontmatter description defines when it fires and which
sibling skill owns the neighboring case.

## Rules

- **Skills track the CLI.** When a CLI command, flag, default, or supported
  language engine changes, update the affected `SKILL.md` (and `GEMINI.md`
  language/domain list) in the same change. Stale skills mislead every agent
  that loads them.
- **Edit the canonical `skills/` copy**, then copy that one file into
  `providers/grok/skills/<name>/` and `providers/codex/skills/<name>/`. Prefer
  the single-file copy when other skills have WIP; the full sync scripts
  rebuild every skill and would mix WIP in.
- **Bump every host together:** `python3 scripts/versions.py --bump patch`, then
  `python3 scripts/versions.py --check`. Set README **Version:** to the same
  number (it has drifted before).
- Don't bump cartograph-mcp for a skill-only change.
- Stage only release files (canonical skill, provider copies, manifests,
  README). Leave unrelated modified skills unstaged.
- Feature branch, PR, squash-merge to `main`. Only Ben merges.
- No em dashes in skills or docs. No `git reset --hard` over others' work.
