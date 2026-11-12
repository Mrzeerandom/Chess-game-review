# Working methods that worked

The habits from the solver project that caught real bugs and kept the work trustworthy.
*Template. Copy to docs/WORKING_METHODS.md. Reusable for any project.*

---

## 1. Fixing bugs
**The rule: find the cause first, then fix. Never change code just to make a symptom go away.**

1. **Reproduce it.** Make the bug happen on purpose, ideally with the smallest possible example
   (a tiny game, 4 hands, 3 iterations).
2. **Measure, don't guess.** Print or compare the actual numbers. Several times in this project
   the first theory was wrong (the slow part, the cause of a mismatch).
3. **Find the first place it goes wrong.** Compare step by step against something you trust
   (an older version, a slow simple version, another tool) and find the *first* step where they
   differ. Example: Rust vs Python matched for 3 iterations, then split at one node, one hand,
   one river card. That led straight to a floating-point rounding speck.
4. **Check whether the test is wrong.** About half the "failures" here were the test's mistake
   (a wrong expected number), not the code's. Work out the right answer by hand first.
5. **Explain the cause in one sentence** before fixing, e.g. *"a ')' inside an echo closed the
   bracketed block early"*. If you can't, you haven't found it yet.
6. **Fix it properly**, not around it. If the clean fix is bigger, say so.
7. **Add a test that would have caught it** (a "regression test"), so it can't come back.
8. **Check the fix didn't break anything else**: run the whole test suite.

## 2. Checking results are right
- **Check with something independent.** The code that produced a number must not be the code
  that checks it. Use: a slow, simple, brute-force version written differently; a known answer
  from theory; another tool; a simulation.
- **Test with random inputs too.** Typical or "nice" inputs hide bugs in rare cases. Random
  strategies exercised every betting line; dense card decks forced rare hands to collide.
- **Prove the tests can fail ("mutation testing").** After writing tests, break the code on
  purpose (wrong payout, skipped step) and confirm a test fails. Twice this exposed weak tests.
- **Never trust a green tick on its own.** Read the log. A Windows test run "passed" while the
  fast engine hadn't built: 31 tests had been quietly skipped. Suspicious timings gave it away
  (37 seconds on Windows vs 4 minutes on Linux). Make skipping count as a failure where it matters.
- **When two tools disagree, find out who's right** (with a third method), instead of assuming.
  That's how TexasSolver's 1/46 card weighting was found.

## 3. Estimates and speed
- **Estimate from measurements, then say how sure you are.** "~10 minutes" was a guess; the real
  run took 6. Say "estimate" until it's measured, and correct it when it is.
- **Profile before optimising.** The first speed-up attempt sped up a part that took 1% of the time.
  A profiler showed where the time actually went.
- **Measure what a shortcut costs.** Lower-precision storage was tested against the exact
  checker before being adopted (32-bit: no loss; plain 16-bit: broken).
- **Flag bottlenecks before building.** Do a size and time estimate first (e.g. a flop solve would
  need 22-220 GB) and discuss options before writing the code.

## 4. Working in stages
- Small stages, each with a clear "done" test. **Stop, show it working, wait** for the go-ahead.
- Build the simple, slow, obviously-correct version first; keep it as the reference for the
  fast version.
- Keep the slow parts separate, so they can be replaced (Python -> Rust) without touching the rest.
- Commit after each working step with a message saying *what and why*.
- **End of every stage, in order:** (1) all tests pass, none skipped; (2) break the code on
  purpose on a copy and check the tests catch it; (3) tidy up (below); (4) new version number
  if a shipped file changed; (5) update CLAUDE.md, HANDOVER and GAMEPLAN; commit and push;
  (6) summary for the user: done, how checked, what's next, what they must test on their own device; wait for "continue".
- **Tidy up at the end of every stage.** After the tests pass, before the
  stage summary:
  1. **Remove** code nothing uses any more, and its tests. Two ways to find it: a deliberate
     breakage that changes nothing usually means dead code; and a scan for functions no other
     file calls.
  2. **Combine** code written out more than twice (the same check, the same few lines) into
     one helper.
  3. **Shorten** comments that no longer match the code; delete ones that only repeat it.
  Limits: no change to what the app does or shows; all tests pass before and after; a change
  to a shipped file still needs a new version number. Don't rewrite code the user has already checked
  just to make it look nicer. If a tidy-up is big (many files, more than about half
  an hour), list it as a job for the next chat instead of doing it on the end of a stage.
  Say in the stage summary what was removed, combined or shortened.

## 5. Honesty and communication
- Say plainly what is verified, what's an estimate, and what failed, including your own mistakes.
- Lead with the answer, then the detail. Use simple words and an example.
- When a request has a flaw or a better option, say so *before* building.
- Ask before anything that costs money, deletes things, or is hard to undo.
- Note how many sources an answer came from and how well they agree; say when it's from memory.

## 6. Practical safeguards
- **Test on the computer that matters.** The AI works on Linux; you're on Windows. Real Windows
  test runs (GitHub Actions) caught two install-breaking bugs before you hit them.
- **Watch costs and limits.** Free CI minutes, memory, disk. Skip test runs for docs-only changes.
- **Licences.** When comparing against someone else's code (TexasSolver, AGPL), use it only as a
  separate program. Never copy or read its code to write yours ("clean room"), and audit for it.
- **Write it down as you go.** CLAUDE.md + docs/HANDOVER.md (the handover skill), so a new
  chat can carry on without starting over.
