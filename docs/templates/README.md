# Templates for project docs

These are the starting drafts for every project's docs, refined on Money-Tracker (2026-11-12).

| Template | Copy to | What it's for |
|---|---|---|
| CLAUDE.md | repo root, `CLAUDE.md` | short project memory, read in every message |
| HANDOVER.md | `docs/HANDOVER.md` | the full story; section 0 = right now |
| GAMEPLAN.md | `docs/GAMEPLAN.md` | stages, version numbers (1.0 = all planned stages), waiting list for new bugs and ideas |
| WORKING_METHODS.md | `docs/WORKING_METHODS.md` | how bugs are fixed, results checked, stages run (incl. the end-of-stage tidy-up) |

**New project:** copy all four and fill them in (the handover skill does this on day one).

**Existing project (switching over):** ask Claude in that project's chat:
> Read CLAUDE.md, docs/HANDOVER.md, docs/GAMEPLAN.md and docs/templates/. Switch this project's docs to
> the templates' structure: keep everything true and project-specific, add what's missing (waiting
> list with this project's areas, version numbers, end-of-stage tidy-up), move finished detail to
> docs/HISTORY.md. Show me the plan first.

Keep the templates the same in every project: when one is improved, copy it to the others.
