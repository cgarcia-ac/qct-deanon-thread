# qct-deanon-thread

Thread 4 of the 1:1 Personalization AI Agency at ActiveCampaign. Converts anonymous website visitors into matched contacts and routes them through personalized outreach.

> **Heads up:** the production system (Vector → Zapier → UniFi) already runs. This repo holds the analysis scripts, validation logic, and documentation that surround it. It does **not** replace the production stack.

---

## What lives here

| Folder | Purpose |
|---|---|
| `analyses/` | One-off investigations (bounce diagnosis, intent score validation, etc.) |
| `scripts/` | Reusable Python tools (email validator, intent classifier) |
| `tests/` | Pytest suite |
| `docs/` | Architecture decisions, deep-dives |
| `zapier-configs/` | Markdown snapshots of the live Zap (reference only, not source of truth) |
| `unify-configs/` | Markdown snapshots of UniFi snippets and sequences |
| `data/raw/` | Real exports — gitignored, contains PII |
| `data/processed/` | Anonymized, safe-to-commit data |

For project background, architecture, and decisions, read **[PROJECT_CONTEXT.md](./PROJECT_CONTEXT.md)**.

For the working agreement with Claude Code, read **[CLAUDE.md](./CLAUDE.md)**.

For the data schemas coming out of Vector and UniFi, read **[SCHEMA_DISCOVERY.md](./SCHEMA_DISCOVERY.md)**.

---

## Local setup

```bash
# Clone
git clone https://github.com/cgarcia-ac/qct-deanon-thread.git
cd qct-deanon-thread

# Virtual environment
python3.11 -m venv .venv
source .venv/bin/activate   # macOS/Linux
# .venv\Scripts\activate    # Windows

# Dependencies
pip install -r requirements.txt

# Secrets
cp .env.example .env
# then fill in real values in .env
```

---

## Running things

```bash
# Run tests
pytest

# Format
black .

# Lint
ruff check --fix .

# Run a specific script (example)
python scripts/email_validator.py --input data/raw/vector-export.csv
```

---

## Contributing

1. Pick or open an issue
2. Create a branch: `git checkout -b feat/short-description`
3. Make changes, run tests
4. Open a PR referencing the issue

Claude Code can help. To trigger it from an issue, mention `@claude` with a clear description of what's needed.
