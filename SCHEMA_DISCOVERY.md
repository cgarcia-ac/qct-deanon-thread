# Schema discovery — QCT De-Anon Thread

> Captures the actual shape of data coming out of Vector and UniFi. Intent scoring logic depends on this being accurate. Update as real payloads are inspected.

**Status:** 🟡 In progress
**Owner:** Carlos Pedrosa Garcia
**Last updated:** 2026-05-14

---

## How to use

1. As real payloads arrive (CSV exports, JSON from webhooks, screenshots from dashboards), paste them into the **Sample payload** sections verbatim. Anonymize PII (replace emails with `user{n}@example.com`).
2. Fill the **Field inventory** tables by inspecting payloads.
3. Answer **Open questions** as info becomes available.
4. Once Vector and UniFi are documented, use the **Cross-tool analysis** section to design the unified event schema.

---

## 1. Vector

### 1.1 Tool summary

- **Identifies:** person-level (name, email, title, company)
- **Trial:** active, expiration TBD (Nicolo to confirm)
- **Delivery:** webhook fires **daily, not real-time** → Zapier
- **Pixel:** installed sitewide on ActiveCampaign website
- **Current filter:** pricing pages only, known emails only (no blanks)
- **Known quality issue:** invalid/malformed emails appear (e.g. `emma_dowactivecampaign.com` — missing `@`, concatenated domain). Vector acknowledges contact-level de-anon is "work in progress".
- **Docs URL:** TBD — request from Nicolo

### 1.2 Sample payload — pricing page visit

> Paste a real anonymized row/payload here from the Google Sheet Nicolo shared.

```json
// PLACEHOLDER — paste real anonymized example here
{
  "email": "user1@example.com",
  "first_name": "...",
  "last_name": "...",
  "company_name": "...",
  "company_domain": "...",
  "page_visited": "/pricing",
  "user_agent": "...",
  "timestamp": "2026-05-..."
}
```

### 1.3 Field inventory

> Update once the real Google Sheet is inspected.

| Field | Type | Always present? | Notes |
|---|---|---|---|
| `email` | string | filtered to non-null | Quality varies; ~60% bounce rate downstream |
| `first_name` | string | ? | |
| `last_name` | string | ? | |
| `company_name` | string | ? | |
| `company_domain` | string | ? | Cross-validated with ZoomInfo in Zapier |
| `page_visited` | string | yes (filtered to pricing) | **Critical for intent scoring** |
| `user_agent` | string | yes (per Nicolo) | **Critical for device detection** ✅ |
| `ip_address` | string | ? | |
| `referrer` | string | ? | |
| `timestamp` | datetime | ? | |
| `country` / `region` | string | ? | Compliance relevance |

### 1.4 Delivery details

- Webhook frequency: **daily batch**
- Destination: Zapier → API call → UniFi
- Zapier logic split: if ZoomInfo returns `company_name` + `company_domain`, follow path A; else path B (prevents API failure)

### 1.5 Open questions

- [ ] Vector trial expiration date
- [ ] Vector API/webhook documentation URL
- [ ] What does the full payload include beyond what's in the Google Sheet?
- [ ] Off-site intent signals (competitor/partner platforms) — does Vector provide these?
- [ ] What % of identified contacts have valid emails vs malformed?
- [ ] GDPR / EU traffic handling — are EU visitors filtered out?
- [ ] How does Vector handle returning visitors — new event or update?

### 1.6 Data quality observations

- 500 identified contacts → 302 bounces (60% bounce rate)
- At least some bounces traced to malformed emails (Vector data quality)
- Workaround in production: UniFi has internal bounce prevention
- **Proposed:** pre-UniFi email validator script in Zapier path

---

## 2. UniFi

### 2.1 Tool summary

- **Identifies:** company-level (firmographic, IP-based)
- **Role in stack:** outreach orchestration; not the primary identification source
- **Contact ingestion paths (3):**
  1. Webhook from CRM
  2. Python script from Cursor
  3. Manual import
- **Sequences:** "website intent" + "Vector intent" (latter has active A/B: April 2026 vs May 2026)
- **Performance baseline:** ~79% open rate, ~0.1% positive reply rate (3,000 sends)
- **Capabilities:**
  - AI snippets — rotate greetings, sign-offs
  - Dynamic variables — company, industry, value props
  - Play structure — trigger → ICP qualification → enrichment → sequence assignment
- **Infrastructure:** 86 mailboxes, 5 use cases, 17 aliases each, ~3 weeks warming time, auto bounce prevention
- **Reply handling:** Zendesk
- **Docs URL:** TBD — meeting with UniFi rep scheduled

### 2.2 Sample payload — company identified + sequence triggered

```json
// PLACEHOLDER — capture from UniFi UI / webhook
{
  "company_name": "...",
  "company_domain": "...",
  "trigger_event": "website_intent",
  "sequence_id": "...",
  "icp_qualified": true,
  "timestamp": "..."
}
```

### 2.3 Field inventory

| Field | Type | Notes |
|---|---|---|
| `company_name` | string | |
| `company_domain` | string | |
| `company_industry` | string | Used for video personalization snippet |
| `company_size` | string/number | ICP qualification input |
| `pages_visited` | — | **Not exposed** per Nicolo |
| `trigger_event` | string | What kicked off the sequence |
| `sequence_id` | string | Identifies which A/B variant |
| `icp_qualified` | boolean | Output of play structure step 2 |
| `device` | ? | Need to confirm with UniFi rep |

### 2.4 Variables and snippets

UniFi supports:
- AI agents that scan prospect website and extract info (e.g. header info) for emails
- Snippets with dynamic insertion based on contact variables
- Proposed: industry-conditional video links per snippet

To investigate with UniFi rep:
- [ ] Can custom variables be pushed in via API?
- [ ] Can intent score from our system route to different sequences?
- [ ] What's the variable schema for snippets?

### 2.5 Open questions

- [ ] Why is positive reply rate 0.1%? Copy issue, targeting issue, measurement issue?
- [ ] Can UniFi be fed page-level data from Vector for finer intent routing?
- [ ] Snippet management — UI only or also API/file-based?
- [ ] Bounce prevention — what mechanism? Validation? Quarantine?

---

## 3. Freckle

**Out of scope.** Not currently paid for (confirmed 2026-05-13). May revisit later. Past trial stats retained for reference:

- Email match rate: 37%
- ICP leads (100+ employees): 8.3%

---

## 4. Cross-tool analysis

> To be completed once sections 1 and 2 have real data populated.

### 4.1 Field overlap map

| Concept | Vector | UniFi | Decision |
|---|---|---|---|
| Identity (person) | ✓ | — | Vector |
| Identity (company) | ✓ | ✓ | Vector primary, UniFi fallback via ZoomInfo |
| Pages visited | ✓ | ✗ | Vector only |
| Device / user-agent | ✓ | ? | Vector |
| Company size (ICP) | ? | ✓ | UniFi via ZoomInfo |
| Industry | ? | ✓ | UniFi |
| Real-time delivery | ✗ (daily) | ✗ | Batch-oriented architecture |

### 4.2 Page-to-intent mapping (initial hypothesis)

Current production scope is **pricing pages only**, so this mapping is limited. To expand once filter is broadened.

| Page combination | Intent bucket | Validated? |
|---|---|---|
| Pricing | High (current default) | ⏳ pending bounce analysis |
| Pricing + Demo | High | ⏳ not yet in scope (Demo not tracked) |
| Features + Help | Medium | ⏳ not yet in scope |
| Blog only | Low | ⏳ filtered out today |

### 4.3 Device routing

Vector confirmed to include `user_agent`. Implementation path:
- Parse user-agent server-side in a Python script (use `user-agents` library)
- Classify: mobile / tablet / desktop
- Policy proposals:
  - Tablet → treated as desktop
  - Unknown → treated as desktop (don't penalize for missing data)
- Pass device tag to UniFi for snippet-based CTA routing

### 4.4 Dedup against Threads 2 and 3

- Status: not yet implemented
- Matching key: email (primary), `company_domain` (secondary)
- Source of truth for Threads 2 and 3 contacts: TBD

---

## 5. Risks and blockers

| # | Item | Severity | Owner | Status |
|---|---|---|---|---|
| 1 | Vector trial expiration | High | Nicolo | Pending |
| 2 | Vector data quality (malformed emails) | High | Carlos (validator script) | In analysis |
| 3 | UniFi page-level data unavailable | Medium | Confirm with UniFi rep | Workaround: Vector only |
| 4 | UniFi rep call (Wednesday 1pm CT) | High | Nicolo to introduce | Scheduled |

---

*End of schema discovery doc.*
