# Gameplan: [project name]

*Template for projects with several stages. Copy to docs/GAMEPLAN.md and fill in.*

## The finished product
What it does when it's done, in plain words. **Deliberately out of scope:** [list].

## How every stage is built (the loop)
See docs/WORKING_METHODS.md section 4.

## Version numbers
Like normal apps. Before the full product: each new feature or stage is a new middle number
(0.1.0 → 0.2.0); bug fixes and small bits add to the last number (0.2.0 → 0.2.1). **1.0.0** = every
stage in the plan built and tested by the user. After that: new features 1.1.0, fixes 1.0.1.

## Stages
| # | Stage | Version | What it adds | "Done" means | Status | Tested by user |
|---|---|---|---|---|---|---|

## Waiting list (new bugs and ideas)
Once a build's plan is agreed it is frozen; new things go to later work, so the build is never held up.

**When a bug or idea comes up, Claude places it straight away:**
- Breaks it (a screen, Save or the main feature stops working), gives wrong results, or could lose data → fixed now, before anything else, whatever its size.
- Small bug (same part, ~15 min) or tiny idea on a part the current build already changes (~15 min, no new data) → joins the current build.
- Idea that fits a stage not built yet → added to that stage.
- Everything else → the waiting list below: one list for bugs and ideas.

Every time, Claude tells the user: where it went, which area it's under, and whether a new area was needed.

**Areas:** each project keeps its own fixed list here, so names stay the same. It has two parts:
- Main parts: one area per part the user would point at and name. For an app, its screens; for a game, things like the player, levels and menus; for a tool, its main pieces (e.g. engine, input, output).
- Four shared areas, in every project:
  - Look & feel: layout, words, colours or sounds across several parts
  - Logic: rules or sums used in more than one place
  - Speed: slowness, memory, battery
  - Setup: installing, updating, tests, build, hosting

Each line gets one main area, with a second in brackets if it touches another, e.g. "Balances (Logic)". On day one, or the first time something goes on the waiting list, Claude proposes the area list from what the project contains, and the user agrees it. If a new item doesn't fit any area, Claude puts it under the closest one, says so, and suggests a new area at the next review.

Areas for this project: [agreed list]

**After each version is checked by the user, Claude reviews the list with them, grouped by main area (bracketed lines are mentioned with that group too):**
- Things in the same area go into the same update.
- If an area has enough waiting (about 3+ items, or one medium/big item), Claude proposes it as its own update stage, with a name, what's in it, and a size estimate.
- A non-breaking bug rides with the next update that touches its area. A bug that has waited through two updates goes into the next one anyway, so nothing waits forever.
- Bug fixes ship as a patch version (e.g. 0.10.1 → 0.10.2), checked on its own before the next feature version, with small ideas for the same area alongside. Bugs found in a patch's check wait for a later update the same way.
- Ideas the user doesn't want are deleted.

| Date | Bug or idea | Area | What | Size | Updates waited |
|---|---|---|---|---|---|

## Known risks and how they're handled
| Risk | Handling |
|---|---|

## How the plan changed (and why)
- [date or stage]: [change], because [reason]
