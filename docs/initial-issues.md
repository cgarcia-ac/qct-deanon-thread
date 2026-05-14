# Initial GitHub issues

Copy-paste these into GitHub Issues to seed the project. Each one is structured so Claude Code can pick them up with a `@claude` mention.

Suggested labels to create first: `sprint-1`, `analysis`, `script`, `documentation`, `priority-high`, `priority-medium`.

---

## Issue 1 — Bounce diagnosis analysis

**Title:** Investigate the 60% bounce rate on Vector-identified contacts

**Labels:** `sprint-1`, `analysis`, `priority-high`

**Body:**

### Context
500 contacts identified by Vector → 302 bounces (60%) after going through the Zapier → UniFi pipeline. We need to understand why before adding new functionality.

### Hypotheses to validate
1. **Malformed emails (Vector data quality)** — example: `emma_dowactivecampaign.com` (missing `@`)
2. **Inactive emails** — catch-all addresses, ex-employees
3. **Domain-level patterns** — certain domains consistently bounce
4. **Hard vs soft bounce breakdown**

### Data sources
- Google Sheet: Vector pricing-page visits (Nicolo shared via Slack)
- UniFi bounce logs (export from UniFi dashboard once access is set up)

### Expected output
A markdown report at `analyses/2026-05-XX-bounce-diagnosis.md` containing:
- Total contacts and bounce count broken down by hypothesis
- Specific examples of malformed emails (anonymized)
- Top 10 bouncing domains
- Recommendation: should we add a pre-UniFi validator? What rules?

### Definition of done
- Report committed to `analyses/`
- Anonymized supporting data committed to `data/processed/` if generated
- PR description summarizes findings

### How to ask Claude Code for help
```
@claude read PROJECT_CONTEXT.md and SCHEMA_DISCOVERY.md, then propose
an approach to investigate the bounce rate. Don't write code yet —
just outline the analysis plan and the data we'd need.
```

---

## Issue 2 — Email validator script

**Title:** Build a pre-UniFi email validator (regex + MX record check)

**Labels:** `sprint-1`, `script`, `priority-high`

**Body:**

### Context
Vector occasionally returns malformed emails (e.g. `emma_dowactivecampaign.com`). These cause UniFi bounces and damage sender reputation. We need a validator to run before contacts hit UniFi.

### Dependency
Issue #1 (bounce diagnosis) should run first to inform what rules to apply.

### Requirements
- Validate email format (regex via `email-validator` library)
- Validate domain has MX record (via `dnspython`)
- Return structured result: `{is_valid: bool, reason: str, normalized: str}`
- Handle edge cases: catch-all domains, disposable email providers
- CLI usage: read CSV in, write CSV out with new `is_valid` column

### Expected output
- `scripts/email_validator.py`
- `tests/test_email_validator.py` (cover regex, MX, edge cases, CLI)
- README section updated with usage example

### Definition of done
- Tests pass (`pytest`)
- Linter clean (`ruff check`)
- Formatter clean (`black --check`)
- PR description includes example input/output

### How to ask Claude Code for help
```
@claude implement scripts/email_validator.py per the spec in this issue.
Use the email-validator and dnspython libraries from requirements.txt.
Default to safe behavior: when uncertain, mark email as invalid with
reason. Write tests alongside the implementation.
```

---

## Issue 3 — Vector payload schema documentation

**Title:** Document Vector payload schema with real data from pricing-visits sheet

**Labels:** `sprint-1`, `documentation`, `priority-medium`

**Body:**

### Context
`SCHEMA_DISCOVERY.md` section 1 has placeholders. Nicolo shared a Google Sheet with real pricing-page visits. We need to inspect it and document the actual schema.

### Steps
1. Export the Google Sheet to CSV, place in `data/raw/`
2. Inspect columns, types, null patterns
3. Pick 3 representative rows, anonymize, paste into `SCHEMA_DISCOVERY.md` § 1.2
4. Fill out the field inventory table (§ 1.3) with real observations
5. Note any surprises or quality issues for the bounce diagnosis

### Definition of done
- `SCHEMA_DISCOVERY.md` § 1 fully populated with real data
- Anonymized sample CSV in `data/processed/`
- PR explains what was found

### How to ask Claude Code for help
```
@claude I've placed the Vector export at data/raw/vector-pricing.csv.
Inspect it (don't print PII), produce an anonymized sample, and update
SCHEMA_DISCOVERY.md section 1 with the actual schema. Flag any data
quality issues.
```

---

## Issue 4 — Device detector module

**Title:** User-agent parser for device-aware CTA routing

**Labels:** `sprint-1`, `script`, `priority-medium`

**Body:**

### Context
The original brief calls for device-aware CTA routing: mobile users get awareness/education CTAs instead of trial CTAs. Vector includes `user_agent` in its payload (confirmed by Nicolo). We need a parser.

### Requirements
- Function: `classify_device(user_agent: str) -> Literal["mobile", "tablet", "desktop", "unknown"]`
- Use `user-agents` library
- Policy:
  - Tablet → reported as "tablet" but treated as "desktop" by routing logic (configurable)
  - Empty / malformed → "unknown" (treated as desktop downstream)
- CLI: read CSV with `user_agent` column, write CSV with new `device` column

### Expected output
- `scripts/device_detector.py`
- `tests/test_device_detector.py` (cover iPhone, iPad, Android, Windows desktop, macOS, bots, empty)

### Definition of done
- Tests pass
- Linter / formatter clean

### How to ask Claude Code for help
```
@claude implement scripts/device_detector.py per this issue. Pure
function, no I/O in the core logic. CLI wrapper around it. Tests
should cover at least 8 real user-agent strings.
```

---

## Issue 5 — Intent classifier prototype

**Title:** Initial rules engine for page-combination → intent bucket

**Labels:** `sprint-1`, `script`, `priority-low`

**Body:**

### Context
The intent model needs prototyping. Current scope is pricing-only, but the structure should support more page types as the filter expands.

### Requirements
- Function: `classify_intent(pages: list[str]) -> Literal["high", "medium", "low"]`
- Rules (initial, to refine with data):
  - `pricing` + `demo` → high
  - `pricing` (alone) → high (current production assumption)
  - `features` + `help` → medium
  - `blog` only → low
  - default → low
- Rules defined as data (a YAML or JSON file) so non-devs can iterate without touching code
- CLI: read CSV with `pages` column (semicolon-separated), write CSV with new `intent` column

### Expected output
- `scripts/intent_classifier.py`
- `scripts/intent_rules.yaml` (rule definitions)
- `tests/test_intent_classifier.py`

### Definition of done
- Tests pass
- Rule file is loadable and editable independently

### How to ask Claude Code for help
```
@claude implement the intent classifier. Rules in a separate YAML
so they're editable without code changes. Include a test for each
rule plus edge cases (empty list, unknown pages, duplicates).
```
