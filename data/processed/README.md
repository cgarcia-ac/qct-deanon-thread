# Processed data — safe to commit (after anonymization)

This directory holds data that has been anonymized or aggregated and is safe to share/commit.

Examples:
- `vector-pricing-visits-anonymized.csv` — emails replaced with `user{n}@example.com`
- `bounce-summary.csv` — aggregated counts only, no individual records
- `intent-distribution.csv` — page combination → count, no PII

Always anonymize before placing files here.
