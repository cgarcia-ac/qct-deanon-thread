# Setup guide — Get from zero to "Claude Code working in your repo"

> Step-by-step instructions for Carlos to bootstrap the repository, push to GitHub, install Claude Code, and start the first task.

This guide assumes you have:
- A GitHub account with access to `cgarcia-ac/qct-deanon-thread`
- Python 3.11+ installed
- Git installed
- A paid Claude plan (Pro or Max) — required for Claude Code

If anything is missing, fix that first.

---

## Part 1 — Push the starter repo to GitHub

You're going to receive a zip with the starter repo. Unzip it and push:

```bash
# 1. Unzip wherever you keep code
unzip qct-deanon-thread.zip
cd qct-deanon-thread

# 2. Initialize git
git init
git branch -M main

# 3. Connect to your GitHub repo
git remote add origin https://github.com/cgarcia-ac/qct-deanon-thread.git

# 4. Initial commit
git add .
git commit -m "[chore] initial scaffold: docs, context, schema, scripts skeleton"

# 5. Push
git push -u origin main
```

If GitHub asks for credentials and you don't have a personal access token set up, follow the prompts or generate one at https://github.com/settings/tokens (scope: `repo`).

---

## Part 2 — Local Python environment

```bash
# Create virtual environment
python3.11 -m venv .venv

# Activate it
source .venv/bin/activate     # macOS/Linux
# or on Windows:
# .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Sanity check
pytest    # should run with zero tests and pass

# Set up your local .env
cp .env.example .env
# (no need to fill in real keys yet for the first analysis tasks)
```

---

## Part 3 — Install Claude Code

You have two options. Both work; pick what's comfortable.

### Option A — Desktop app (recommended for beginners)

1. Go to https://claude.com/download and grab the Claude desktop app for your OS
2. Install and sign in with your Anthropic account
3. Once installed, look for "Claude Code" or "Coding" mode in the app
4. Point it at your local clone of `qct-deanon-thread`

### Option B — CLI (more flexibility)

```bash
# Install
npm install -g @anthropic-ai/claude-code

# Authenticate
claude login

# Start a session in your repo
cd qct-deanon-thread
claude
```

In the CLI, you can now type natural-language tasks and Claude will read files, propose changes, and execute them.

---

## Part 4 — Install the GitHub Action (for `@claude` in issues/PRs)

This is the part you asked about. It lets you tag `@claude` inside a GitHub issue or PR comment, and Claude will create a branch, implement the change, and open a PR.

### Setup steps

1. Open Claude Code (CLI or desktop) inside the repo
2. Run the command:
   ```
   /install-github-app
   ```
3. Follow the prompts. It will:
   - Open a browser to authorize the Claude GitHub App on your `cgarcia-ac/qct-deanon-thread` repo
   - Add the required secret (`ANTHROPIC_API_KEY`) to your repo's GitHub Secrets
   - Create a `.github/workflows/claude.yml` file in your repo
4. Commit the workflow file:
   ```bash
   git add .github/
   git commit -m "[chore] add Claude Code GitHub Action workflow"
   git push
   ```

### How to use it

Open an issue or PR comment on GitHub and write:

```
@claude please read CLAUDE.md, PROJECT_CONTEXT.md, and SCHEMA_DISCOVERY.md,
then start on Issue #1 (bounce diagnosis). Propose the analysis approach
before writing any code.
```

Claude will respond in the same thread with a plan, then open a PR with the work.

---

## Part 5 — Create the seed issues

Open `docs/initial-issues.md` in this repo. It contains five pre-written issues. Copy each one into GitHub Issues:

1. Go to https://github.com/cgarcia-ac/qct-deanon-thread/issues/new
2. Copy the **Title** as the issue title
3. Copy the **Body** as the issue body
4. Add the **Labels** (you may need to create them: `sprint-1`, `analysis`, `script`, etc.)
5. Submit

Do this for all 5 issues. They're in priority order:
1. Bounce diagnosis
2. Email validator
3. Vector schema documentation
4. Device detector
5. Intent classifier

---

## Part 6 — Your first Claude Code session

Open Claude Code in the repo and try this first prompt:

```
Hi Claude. This is the QCT De-Anon Thread repo. Before we do anything,
please read these files in order:

1. CLAUDE.md
2. PROJECT_CONTEXT.md
3. SCHEMA_DISCOVERY.md
4. docs/initial-issues.md

Then summarize back to me:
- Your understanding of the project
- The first issue you'd tackle and why
- Three clarifying questions about the work before you start

Don't write any code yet. I want to verify we're aligned first.
```

What you should expect:
- Claude reads the files (you'll see file-access calls)
- Claude responds with a structured summary
- Claude asks a few clarifying questions

This is the "plan mode" pattern. Always use it before letting Claude write code on non-trivial tasks.

---

## Part 7 — Daily workflow

Once everything's set up, a typical day looks like:

1. **Pick an issue** from GitHub
2. **Branch:** `git checkout -b feat/short-name` (or let Claude do it)
3. **Open Claude Code**, point at the issue:
   ```
   I'm working on issue #2 (email validator). Read it, read CLAUDE.md
   if you haven't already this session, and propose the implementation
   plan. Then we'll go file by file.
   ```
4. **Review each diff** Claude proposes — don't just accept blindly
5. **Run tests** before committing:
   ```bash
   pytest && black . && ruff check
   ```
6. **Commit and push:**
   ```bash
   git add .
   git commit -m "[feat] add email validator with MX record check"
   git push -u origin feat/short-name
   ```
7. **Open the PR** on GitHub, reference the issue with `Closes #2` in the description
8. **Get review** — from a human teammate, or comment `@claude review this PR`

---

## Troubleshooting

**Q: `pytest` fails with "No module named X"**
A: You forgot to activate the virtual environment. Run `source .venv/bin/activate`.

**Q: Claude Code says it doesn't see my files**
A: Make sure you opened Claude Code with the repo as the working directory. CLI: `cd` into the repo first, then `claude`. Desktop: select the folder when starting a session.

**Q: `@claude` in GitHub doesn't respond**
A: Check the Actions tab in GitHub. The workflow may have failed (missing API key, syntax error). Open the failed run for logs.

**Q: I committed PII by accident**
A: Stop. Don't push. Run `git reset HEAD~1` to undo the commit. Remove the file (or move to `data/raw/`), update `.gitignore` if needed, recommit.

---

## What to do this week (post-setup)

In order:

1. **Today:** push the scaffold, install Claude Code, install the GitHub Action, create the 5 issues
2. **Tomorrow:** export the Google Sheet from Nicolo to `data/raw/vector-pricing.csv` and start Issue #3 (schema documentation) with Claude — it's the smallest and unblocks the others
3. **Before Wednesday's UniFi rep meeting:** start Issue #1 (bounce diagnosis) so you have real numbers in hand
4. **Wednesday meeting:** ask the UniFi rep the questions in `SCHEMA_DISCOVERY.md § 2.4–2.5`
5. **Friday standup:** present bounce diagnosis findings to the thread team

Good luck.
