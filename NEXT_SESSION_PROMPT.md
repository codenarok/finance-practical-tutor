# Finance Practical Tutor: the state now

Rewritten every session. Only what is true today. History: `CHANGELOG.md` and `docs/history/` (search, do not load).

## State

- Last code commit: `39e28e9` on 2026-10-01 (debt advice closed off, plainer wording). 311 tests
  passed then (not re-run on 2026-12-13). The three commits after it (2026-10-05) only add backlog items.
- Done on `main`: hygiene pass, conversation rewrite, UK figures from code, calculators, nine checked
  lessons (one or two per topic), the unchecked-amounts note, the advice boundary in code, and the
  fixed answer for a learner's own debts. See `CHANGELOG.md`.
- The original five-step plan is complete. Verified by hand in the browser against local Ollama.
- No tags. Not deployed anywhere.
- Not pushed: `origin/main` is still at `39e28e9` (2026-10-01). The three backlog commits and this
  session's commits are local only. So `COMPANY_BACKLOG.md` is not on GitHub yet: read it against
  the public repo rules in `AGENTS.md` before the first push.
- 2026-12-13: session files moved to the work system. Rules: `AGENTS.md`. Lessons: `LESSONS.md`.
  Old files whole in `docs/history/`. Docs only, no code changed. This commit is not pushed yet.

## Where the old notes and the repo disagree

- The old state file (2026-10-01) named "Lessons, next level" as the next work and asked "is this a
  portfolio piece or a product?". `COMPANY_BACKLOG.md` (2026-10-05) lists close-out items for the
  portfolio route: CB-1, CB-2, CB-3. The repo does not record the owner's final answer. Until it
  does, treat it as a portfolio piece and do not build new lessons.

## Next, in order

1. Ask the owner to confirm: portfolio piece, no further build.
2. CB-3: once confirmed, state "feature-complete, portfolio piece, no further build" here and in
   `AGENTS.md`, with the date and the test count.
3. CB-2: draft a short script for the tech channel (draft only).
4. CB-1: prepare the demo steps and seed data for the recording.
5. Only if the owner picks "product" instead: lessons, next level. A second lesson for the topics that
   have one, and intermediate lessons. Add builders to `app/services/lesson_library.py`; add
   hand-worked answers to `tests/test_lesson_library.py`.

## Waiting on the owner

- The answer above: portfolio piece or product.
- CB-1: the owner records the short demo (2 to 3 minutes). Nothing is published from a session.
- Posting anything about the project.

## Where things live

- Code map, run and test commands, gotchas: `AGENTS.md`.
- Settings: names in `.env.example` and `README.md`. Values only in the local settings file, never in git.
- Local databases (`*.db`) and logs (`*.log`) are ignored by git.

## Known problems

- The figures table is for the 2026 to 2027 tax year. After 5 April 2027 every figure must be re-read
  from gov.uk (`app/services/uk_figures.py`).
- The advice and debt checks are pattern matching. They are not a legal review.
- Rate limits are in memory, per process.
- One 503 from the model server appeared in testing on 2026-10-01 and could not be reproduced; the
  log line added then will show the cause if it comes back.

## Blockers
None.
