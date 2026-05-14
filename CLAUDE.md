# CLAUDE.md — Working agreement for Claude Code

> This file is the permanent instruction manual for Claude Code working on this repo.
> Read this first in every session before touching code.

---

## Project at a glance

**QCT De-Anon Thread (Thread 4 of 5)** — part of Wave 1 of the 1:1 Personalization AI Agency at ActiveCampaign. Converts anonymous website visitors into matched company/contact records via Vector and routes them through personalized outreach via UniFi.

**Key context:** the system already runs in production. Your job is to **improve it**, not rebuild it. Read `PROJECT_CONTEXT.md` for full background, including meeting notes and current architecture.

---

## Stack

- **Language:** Python 3.11
- **Package manager:** pip with `requirements.txt`
- **Formatter:** `black` (line length 100)
- **Linter:** `ruff`
- **Tests:** `pytest`
- **Data analysis:** `pandas`, `matplotlib`
- **Storage of secrets:** `.env` file (never committed) loaded via `python-dotenv`

---

## Repository layout

```
qct-deanon-thread/
├── CLAUDE.md                  ← this file
├── README.md                  ← human-facing overview
├── PROJECT_CONTEXT.md         ← full project background, meetings, decisions
├── SCHEMA_DISCOVERY.md        ← data shapes from Vector, UniFi (Freckle dropped)
├── requirements.txt
├── .env.example               ← template, never commit real .env
├── .gitignore
├── docs/                      ← architecture decisions, deep-dives
├── scripts/                   ← runnable Python scripts (email_validator, etc.)
├── analyses/                  ← one-off analysis notebooks and markdown reports
├── tests/                     ← pytest suite mirroring scripts/
├── zapier-configs/            ← markdown documentation of Zapier flows (read-only mirror)
├── unify-configs/             ← markdown snapshots of UniFi snippets and sequences
└── data/
    ├── raw/                   ← exports from Vector, UniFi (gitignored if PII)
    └── processed/             ← cleaned/anonymized data safe to commit
```

---

## Working rules

### Before writing code

1. **Read `PROJECT_CONTEXT.md`** to understand the system you're improving.
2. **Check `SCHEMA_DISCOVERY.md`** for the actual shape of data coming from Vector and UniFi. If a field isn't documented there, ask before assuming.
3. **Plan first, code second.** When given a non-trivial task, propose an approach (file changes, function signatures, test cases) and wait for approval before writing implementation.

### When writing code

1. **Every new function gets a test.** No exceptions. Tests live in `tests/` mirroring the path of the file they test.
2. **No hardcoded secrets, API keys, or PII.** Use `.env` and `os.environ`. The repo has a `.env.example` showing required variables.
3. **No PII in committed data.** If you need real data for tests, anonymize it first (replace emails with `user{n}@example.com`, etc.). Put real exports in `data/raw/` which is gitignored.
4. **Type hints on all function signatures.** Use `from __future__ import annotations` and modern syntax.
5. **Docstrings on all public functions.** Format: one-line summary, then optional details, then args/returns if non-obvious.
6. **Keep functions small and pure when possible.** Side effects (HTTP calls, DB writes, file I/O) at the edges; logic in the middle.

### Before committing

Run, in order:
```bash
black .
ruff check --fix .
pytest
```

If any of these fail, fix before committing. Don't commit broken code "to fix later".

### Commit messages

Format: `[type] short description`

Types:
- `[feat]` — new feature
- `[fix]` — bug fix
- `[refactor]` — code change that neither fixes a bug nor adds a feature
- `[test]` — adding or fixing tests
- `[docs]` — documentation only
- `[data]` — adding sample data or analysis outputs
- `[chore]` — tooling, dependencies, config

Body should explain the *why*, not the *what*. The diff shows the *what*.

### Pull requests

- One concern per PR. If a PR touches the email validator and the bounce analyzer, it should probably be two PRs.
- PR description should answer: what problem does this solve, how does this solution work, how do I verify it works.
- Reference the GitHub issue it closes: `Closes #N`.

---

## Things that are off-limits

- **Don't push to `main` directly.** All changes via PR.
- **Don't run anything that sends real emails.** This project handles outreach to real prospects. Any `send` operation must default to `dry_run=True` and require explicit opt-in to fire for real.
- **Don't modify the live Zapier flow** based on what's documented in `zapier-configs/`. Those are read-only mirrors for reference. The actual Zap lives in Zapier's UI and is owned by Nicolo Capitanini.
- **Don't write to UniFi via API without explicit approval.** UniFi is running active A/B tests; uncoordinated writes pollute results.
- **Don't commit anything from `data/raw/` that contains real emails or names.** Anonymize first, or leave it gitignored.

---

## Tooling expectations

When Claude Code is asked to perform a task:

- **Investigation tasks** ("analyze X", "find why Y"): use `pandas` for tabular data, produce a markdown report in `analyses/` with findings and supporting numbers. No code commit needed unless reusable.
- **Script tasks** ("build a validator", "build a classifier"): create the script in `scripts/`, write tests in `tests/`, update `README.md` if it introduces a new command.
- **Documentation tasks** ("document Z"): markdown only, no code. Place in `docs/` unless it's project-wide (then root).

---

## Current priorities (Sprint 1)

Listed in `PROJECT_CONTEXT.md` under "Next steps". The first two issues to tackle:

1. **Bounce diagnosis analysis** — investigate why 302 of 500 Vector-identified contacts bounced. Output: markdown report in `analyses/`.
2. **Email validator script** — pre-UniFi validation step to filter malformed emails. Output: `scripts/email_validator.py` + tests.

Both are tagged as `sprint-1` issues in GitHub.

---

## When in doubt

- **If a task seems to require touching production systems (Vector, UniFi, Zapier), stop and confirm scope.**
- **If a task seems to require PII or real customer data, stop and confirm anonymization strategy.**
- **If you're unsure about a design decision, propose 2-3 alternatives with trade-offs instead of picking one silently.**

---

*Maintainer: Carlos Pedrosa Garcia. Last updated: 2026-05-14.*
