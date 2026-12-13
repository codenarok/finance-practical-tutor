# Finance Practical Tutor: rules for any assistant

The one rules file for this repo, for any model (Claude, Codex, Cursor, Gemini, a local model).
The work system it follows is in `../company-os/company/protocols/session-files.md` (a private
repo; if it is not there, the steps under "Every session" are enough).
Open work: `COMPANY_BACKLOG.md` (read the top, or the one item).

## What this is
A portfolio piece: a FastAPI app that tutors UK personal finance through a locally hosted Ollama model. Public repo `codenarok/finance-practical-tutor`. Not deployed anywhere.

## Real tech stack
- Python 3.12, FastAPI, Uvicorn, SQLAlchemy 2.0 (held below 2.1), PostgreSQL (SQLite for local runs and tests)
- PyJWT + bcrypt (no passlib, no python-jose)
- httpx to Ollama's `/api/chat`, streamed
- Plain HTML/CSS/JS in `app/static`, no framework and no build step
- pytest; GitHub Actions runs it on push

## How to run and test
- Tests: `.venv/bin/python -m pytest`
- Quick run without Postgres: `DATABASE_URL=sqlite:///./preview.db .venv/bin/uvicorn app.main:app --port 8745` (`*.db` is ignored by git).
- Full steps (venv, Ollama, Postgres, Docker): `README.md` and `LOCAL_SETUP.txt`.
- Environments: one, the developer's own machine. No server, no deploy, no tags.

## Map

| Path | Holds |
| --- | --- |
| `NEXT_SESSION_PROMPT.md` | The state now and what is next |
| `LESSONS.md` | Mistakes not to repeat, one line each |
| `CHANGELOG.md` | What shipped, newest first |
| `COMPANY_BACKLOG.md` | Open items (CB-n). Its red lines bind every session |
| `README.md`, `LOCAL_SETUP.txt` | What the app does, settings names, how to run it |
| `PORTFOLIO_ARTICLE.txt` | The write-up of the project |
| `app/controllers/` | Routes: auth, chat, calculators, lessons |
| `app/services/` | Database, model call and system prompt (`llama_model.py`), rate limiter, UK figures (`uk_figures.py`), sums (`calculators.py`), lesson engine (`lessons.py`) and content (`lesson_library.py`), `intents.py`, `advice_boundary.py`, `amount_check.py`, `signing.py` |
| `app/config.py` | Caps and limits (with the constants at the top of `chat_controller.py`) |
| `app/static/` | The UI. Served to the public as `/static/` |
| `tests/` | The suite; `conftest.py` has the stand-in Ollama server |
| `docs/history/` | Older history, word for word. Search it, never load it at the start |

No area rules files. Never put a rules file under `app/`: `app/static/` is served to anyone, and
`app/` is copied whole into the image.

## Code preferences
- Keep the layout: `controllers/` (routes), `managers/` (user logic), `services/` (database, model, rate limiter, UK figures, calculators, lesson engine and library, intents, advice boundary, amount check, signing), `models/`.
- Facts and arithmetic belong in code; the model only explains. Never let the model be the source of a tax figure.
- The tutor teaches; it never recommends a product or tells a learner what to do with their money. Keep that enforced in code, not only in the prompt. Questions about a learner's own debts get the fixed answer and never reach the model.
- Never describe the project publicly as safe, compliant, guaranteed or personal.
- Every model call path keeps its hard caps: bounded input, bounded output, bounded time, no retries loop.
- The learner's free text goes to the model only as a user message. Anything placed in the system prompt must come from a fixed list.
- Conversations are never stored or logged server-side.
- No new external services or accounts without a cost reason.
- Every change ships with tests; `python -m pytest` must pass before a commit.

## Public repo rules
- This repo is public. No real names, emails, home paths or machine details in code, docs or commits.
- Commits use the GitHub no-reply address. Check `git config user.email` before the first commit.
- No secrets, tokens or passwords in code, commits, logs or notes. Settings come from the
  environment; `.env.example` holds names only. Never open, print or commit the local settings file.
- Publishing, posting or recording anything about this project is the owner's step.
- Commit only the files you changed, by name. Never `git add -A`.

## Gotchas
- App-written text (lessons, calculator results) is signed with source `app` and reaches the model inside the system message. Do not send it as assistant turns: a run of assistant turns made the small model redo sums or recite the lesson.
- After a `calculation` event the tutor's explanation is held and checked, not streamed. In ordinary conversation the unchecked-amounts note is still only a warning.
- Three reply modes in `chat_controller.py`: after a calculation or an advice request the reply is held, checked and possibly replaced; otherwise it streams and can only be annotated afterwards.
- New calculator phrasings go in `app/services/intents.py` with a test on both sides: messages that must fire and messages that must not.
- The figures table is for the 2026 to 2027 tax year. After 5 April 2027 re-read every source page on gov.uk and update `uk_figures.py`; never fill a figure from memory.
- Chat tests must not assert the "Official UK figures" heading without passing a date, or they will fail when the tax year ends.
- Settings are read at import time; tests set the environment in `conftest.py` before importing the app.
- `.env` points at Postgres on localhost, which only exists while `docker compose up db` is running. Override `DATABASE_URL` with SQLite for a quick run.
- The email validator rejects reserved domains such as `.test`; use `example.com` in tests.
- Rate limits are in memory, per process.
- pytest prints one Starlette deprecation warning about httpx in the test client; it is upstream and harmless.

## Every session

- Work on `main`.

Start: read this file, `NEXT_SESSION_PROMPT.md` and `LESSONS.md`. Read
`../company-os/company/lessons.md` once if it is there. Search history only when the task needs it.

End (also when tokens run low or another model takes over): rewrite `NEXT_SESSION_PROMPT.md` so it
is true now; add one entry at the top of `CHANGELOG.md` (intent, action, validation, context for
the next session) signed `(<tool>, <model>)`; add any lesson to `LESSONS.md`; run
`python3 ../company-os/scripts/session_files.py check .` if that repo is there.

One model writes at a time. Another model reviews and returns findings only.
