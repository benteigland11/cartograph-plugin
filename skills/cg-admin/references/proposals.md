# Reviewing Incoming Widget Proposals

Walk the owner through pending proposals one at a time so each decision is deliberate.

## Workflow
1. **List pending proposals:** `cartograph cloud proposals [widget_id]`
2. **Inspect one proposal at a time:** `cartograph cloud proposals <widget_id> <proposal_id>`
   - Summarize what changed, why the contributor proposed it, and any API/breaking impact.
3. **Act on the owner's decision:**
   - Accept: `cartograph cloud proposals <widget_id> <proposal_id> --accept [--reason "..."]`
   - Reject: `cartograph cloud proposals <widget_id> <proposal_id> --reject --reason "..."`
4. **Sync locally if accepted:** Remind or run `cartograph cloud sync` so the local library gets the new version.
