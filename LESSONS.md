# Finance Practical Tutor: lessons

Mistakes not to repeat. Read every session. One line each, newest first, ids never reused.
Shared lessons for every project are in `../company-os/company/lessons.md` (a private repo).
Every lesson here comes from `CHANGELOG.md`.

Format: `- L-001 (yyyy-mm-dd) [area] Rule. Why: what went wrong. Check: the test that enforces it, or "none".`

- L-010 (2026-10-01) [advice] The advice boundary covers a learner's own debts too, and such a message never reaches the model. Why: "Which debt do I pay first?" was not treated as an advice request, and the reply "You should pay off your credit card first." passed the check; advising a person on their own debts is a regulated activity. Check: tests/test_advice_boundary.py, tests/test_chat.py.
- L-009 (2026-10-01) [wording] In anything public say "Education only", not "guidance", and never describe the project as safe, compliant, guaranteed or personal. Why: "guidance" has a specific meaning in UK finance and the page used it. Check: none.
- L-008 (2026-10-01) [advice] Every advice pattern gets tests on both sides: phrasings that must be caught and how-it-works questions that must not. Why: the first draft treated "How do I open an ISA?" as an advice request. Check: tests/test_advice_boundary.py.
- L-007 (2026-10-01) [prompt] Exercises are learning tasks, never steps that open an account, buy anything or move money. Why: a real reply set "open an account with a platform" as its exercise. Check: the reply checks in `advice_boundary.py`; tests/test_advice_boundary.py.
- L-006 (2026-10-01) [llm] Put a calculation result beside the question, not only in the system message. Why: in the system message alone the model still redid the tax sum. Check: tests/test_chat.py.
- L-005 (2026-10-01) [amounts] The amount check accepts a trusted amount rounded to the nearest pound. Why: whole-pound rounding by the model was the first cause of good replies being replaced. Check: tests/test_amount_check.py.
- L-004 (2026-10-01) [amounts] After a calculation, hold the model's explanation and check it before the learner sees it; never stream it. Why: the same tax question produced "£15,080 at 40%" next to the correct card. Check: tests/test_chat.py.
- L-003 (2026-10-01) [lessons] Test every lesson question: the stored answer marks correct, no "common mistake" is the right answer, no hint holds the answer, nothing leaks to the browser. Why: one "mistake" value was equal to the correct answer. Check: tests/test_lesson_library.py.
- L-002 (2026-10-01) [llm] Do not add a reminder as a trailing system message. Why: it made the small model recite the whole lesson back. Check: none.
- L-001 (2026-10-01) [llm] App-written text (lessons, marked answers, calculator results) goes into the system message as material shown to the learner, never as earlier tutor turns. Why: with it as tutor turns the model redid the sum itself and reached £10,746 where the lesson's working says £8,232. Check: tests/test_chat.py.
