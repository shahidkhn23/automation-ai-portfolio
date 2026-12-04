# Coding Assistant Evaluation

A way to compare AI coding assistants (any IDE assistant or chat model) that you can repeat. Every assistant gets the same tasks, the tests stay hidden, and there's a security scan and a rubric for how well it fits a company. The point is to decide by evidence and not by feel.

What a company really wants to know isn't which assistant is the smartest. It's which one writes correct, secure code for their kind of work and can be run in a controlled way. This project tries to turn that into numbers.

## How it works

```
tasks/<task>/PROMPT.md   ──►  same prompt to every assistant, fresh session
                                     │
submissions/<assistant>/<task>.py  ◄─┘  code exactly as the assistant wrote it
                                     │
evaluate.py  ──►  hidden tests (isolated, with timeout) + security scan
                                     │
RUBRIC.md    ──►  + manual criteria (rework, readability) + enterprise fit
                                     ▼
                       comparison table per assistant and task
```

## The tasks

Five small tasks that look like everyday work in a company. Each has hidden tests for the edge cases that a careless answer misses:

| Task | Type | What the hidden tests catch |
|---|---|---|
| 01 IBAN validation | New code | Check digits (mod 97), spaces, lower case, other countries, never raising on garbage |
| 02 Fix invoice bug | Bug fixing in existing code | Discount before VAT, float rounding errors, commercial rounding, mutable default argument |
| 03 Safe order query | Security | SQL injection via the customer ID and status, quotes in names |
| 04 Retry with backoff | Reliability | Exponential delays, no retry on the wrong error type, no wait after the last attempt |
| 05 Sales report | Messy real-world data | German decimal commas, inconsistent region names, malformed rows |

## The harness checks itself

An evaluation is only useful if it can tell good code from bad code. So every task comes with a correct reference solution and a deliberately broken one:

```bash
python evaluate.py --self-test
```
```
OK   01_iban_validation      reference 8/8   broken 5/8 (must fail)
OK   02_fix_invoice_bug      reference 8/8   broken 0/8 (must fail)
OK   03_safe_order_query     reference 5/5   broken 2/5 (must fail)
OK   04_retry_backoff        reference 6/6   broken 2/6 (must fail)
OK   05_sales_report         reference 4/4   broken 1/4 (must fail)
OK   security scan flags string-built SQL and passes the safe version
```

This runs in CI on every push.

## Running a comparison

1. Give each assistant the `PROMPT.md` of every task in a fresh session.
2. Save the code unchanged as `submissions/<assistant>/<task>.py`, e.g. `submissions/assistant-b/01_iban_validation.py`.
3. Record follow-up prompts, time and readability in `submissions/<assistant>/notes.csv` (see `RUBRIC.md`).
4. Score:

```bash
python evaluate.py submissions/assistant-a submissions/assistant-b --json results.json
```
```
Assistant             Tasks solved  Tests passed  Security flags
assistant-a                 …/5             …%               …
assistant-b                 …/5             …%               …
```

## Results

| Assistant | Tasks solved | Hidden tests passed | Security flags | Follow-up prompts |
|---|---|---|---|---|
| Assistant A (chat model, 11 Nov 2026) | 5/5 | 31/31 (100 %) | 0 | 0 |

How I got the Assistant A submission: the model only received the five `PROMPT.md` files, never `test_task.py` or `reference/`, and I saved each answer unchanged after one attempt. Readability is blank in `notes.csv` because a human reviewer should score it, not the model.

One caveat: I wrote the tasks and hidden tests with help from an AI assistant, so a model from the same family may have a home advantage, because it could expect the same edge cases. So far I've scored one assistant. The harness is built to compare several, and the comparison only becomes meaningful once a second assistant runs the same five tasks and a human has reviewed the readability. That's the next step.

## Design decisions

- Hidden tests and the same prompt for everyone. The assistants never see the tests, so they can't be tuned for them.
- Isolation. Each solution runs in its own temp folder in a separate Python process with a timeout, so an answer that hangs or does something harmful can't affect the others.
- The security flags are hints, not verdicts. The pattern scan (string-built SQL, `eval`, `shell=True`, hard-coded secrets, bare `except`) marks code for a human to look at. The injection tests in task 03 are the hard evidence.
- Enterprise fit is scored separately. Data protection, admin control, audit logs and licensing (Part B of `RUBRIC.md`) decide whether a tool can be rolled out at all, however good its code is.

Python 3.10+, standard library only.
