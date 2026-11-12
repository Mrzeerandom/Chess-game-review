# CLAUDE.md: project memory

*Template. Copy to the repo root as CLAUDE.md and fill in. Read automatically in every message of
every chat, so keep it short (aim for under ~120 lines); detail belongs in docs/HANDOVER.md.*

## What this is
[One or two sentences: what it is, who it's for, what it deliberately isn't.]

## Resume here (new chat)
- **Read `docs/HANDOVER.md` first** (section 0 = what's happening right now), then `docs/GAMEPLAN.md`.
- How we fix bugs, test and estimate: `docs/WORKING_METHODS.md`.
- **Handovers: use the handover skill** (the user says "handover").
- **State RIGHT NOW ([date]):** [3-5 lines: current version, what the user is checking, what's next].
- **End of every stage:** the routine + tidy-up in WORKING_METHODS section 4.
- **New bugs and ideas:** place each one at once using the waiting-list rule in GAMEPLAN; never hold
  up a build whose plan is agreed.
- **Branch:** [where to work and push, e.g. `main`].

## How the user likes to work (short version)
- [Explanation level, e.g. beginner: plain English, short sentences, examples, lead with the answer.]
- Act as a senior engineer: flag flaws and better options **before** building.
- Correctness beats features. Check results with something independent; say what's verified.
- Stages: plan first, stop after each, show it working, wait for "continue".
- Say "estimate" until measured. Ask before anything that costs money, deletes things or can't be undone.
- Tell the user when the chat is getting long.

## Hard rules
- [e.g. no real personal data in the repo; only free tools whose licences allow this use.]
- Tests must fail if any test is skipped.

## Setup
- [Computer(s) and device(s) the user tests on.]

## Layout
- [Main folders and files, one line each; the rules that are easy to break (e.g. bump the version).]

## Commands
- [Run all tests: exact command, how long it takes (measured).]
- [Run the project locally.]
