# Handover: [project name]

*Template. Copy to docs/HANDOVER.md. Each section exists because leaving it out causes a specific problem in the next chat (noted in italics). Delete the italic notes in the real file.*

Read this first in a new chat, together with CLAUDE.md and docs/GAMEPLAN.md, then docs/NEW-SESSION.md (the last handover's suggested cuts and ideas, not yet approved).

## 0. RIGHT NOW: [what's happening this moment]
- What the user is doing and the exact steps they were asked to do
- What a good result looks like (real example output if possible)
- Likely problems: | they see | likely cause | next step |
- What comes after this step (show the plan before building)

*Without it the new chat knows the history but not the current task.*

## 1. Who you're working with
How the user likes to work, in their words: explanation level, decision style, what they care
about, what to flag before building, their computer, rules they've set (licences, costs, privacy).

*Without it the new chat starts at the wrong level and has to be corrected again.*

## 2. Working agreement
Stages and check-ins, branch and push rules, commit habits, what needs permission first.

*Without it the new chat may build too much at once or push to the wrong place.*

## 3. What exists
| Stage / feature | What it does | Key files | How well it works (numbers) |
|---|---|---|---|

*Lets the new chat find things in minutes.*

## 4. How things are checked
The verification method: independent reference code, known answers, random inputs, breaking the
code on purpose, comparisons with other tools, tests on the user's system.

*Without it the new chat tests weakly and misses bugs.*

## 5. Bugs and surprises found
What went wrong, how it was spotted, the cause in one sentence, the fix, the test that now guards it.

*Stops repeats and passes on the detective work, not just the fixes.*

## 6. Questions asked and answers given
The user's questions with the short answer, especially settled arguments.

*Stops the new chat contradicting earlier answers.*

## 7. Gotchas
Easy-to-get-wrong things, and what doesn't survive between chats (temporary tools, scratch files,
logins, settings).

## 8. Next steps
Ranked. Each marked not started / in progress / agreed plan, with plan details if agreed.
