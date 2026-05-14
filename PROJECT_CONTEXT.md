# Project context — QCT De-Anon Thread

> Consolidated brief, meeting notes, and current architecture for the QCT De-Anon Thread. This is the document anyone (human or AI) reads first to understand what this project is about.

---

## 1. What the project is

**QCT De-Anon Thread (Thread 4 of 5)** is part of Wave 1 of the **1:1 Personalization AI Agency** spine at ActiveCampaign.

The flow:

```
Anonymous visitor → de-anonymization → enrichment → intent scoring
   → personalization → outreach (email / InMail / retargeting)
```

The goal: convert anonymous website traffic into matched company/contact records and reach them with messages tailored to the pages they viewed and the intent those page combinations signal.

---

## 2. Original brief (project spec)

The flow runs:

- **Lead source:** visitor lands on the site
- **Enrichment:** pageview and site activity data — pricing, demo, help, feature pages — plus competitor and partner platform signals for tech stack and intent context
- **Personalization bridge:**
  - Intent score by page combination (pricing + demo = high, blog only = low)
  - Messages tailored to pages visited and inferred intent
  - Device check that swaps trial CTA for awareness/education CTA on mobile
- **Outreach:**
  - Cold email personalized to pages visited
  - InMail for high-intent visitors
  - Retargeting with creative matching pages viewed

**Sprint plan:**
- Sprint 1 = Stage 1 background logging + Stage 2 internal sends
- Sprint 2 = Stages 3, 4, 5 (live sends, retargeting, scale)

**Original known blockers:**
- ~~Freckle vs Vector tool decision~~ → resolved: Freckle dropped, Vector + UniFi confirmed
- Device detection logic
- Intent score model validation
- Retargeting creative library mapping
- Dedup against Threads 2 and 3
- CRM write-back formalization

---

## 3. Current production architecture (as of May 13, 2026)

The system already runs. Discovered via meeting with Nicolo Capitanini on 2026-05-13.

```
┌──────────────────────────────────────────────────────────────────┐
│  ActiveCampaign website                                          │
│  Pixel: Vector (sitewide)                                        │
│  Filter active: only pricing pages, only known emails            │
└──────────────────────────┬───────────────────────────────────────┘
                           │ (daily batch, not real-time)
                           ▼
┌──────────────────────────────────────────────────────────────────┐
│  Vector                                                          │
│  - Person-level identification (work in progress, quality low)   │
│  - Webhook fires daily → Zapier                                  │
│  - Quality issue: invalid emails like "name_companycompany.com"  │
└──────────────────────────┬───────────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────────┐
│  Zapier                                                          │
│  - Parses Vector payload                                         │
│  - Logic split: if ZoomInfo has company_name + domain → path A   │
│                else → path B (prevents API failure)              │
│  - Creates or updates contact in UniFi                           │
└──────────────────────────┬───────────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────────┐
│  UniFi play structure                                            │
│  1. Trigger (contact added)                                      │
│  2. ICP qualification                                            │
│  3. Enrichment                                                   │
│  4. Sequence assignment                                          │
│                                                                  │
│  Two parallel sequences:                                         │
│  - "Website intent" sequence                                     │
│  - "Vector intent" sequence (A/B test April vs May 2026)         │
│                                                                  │
│  Personalization layer:                                          │
│  - AI snippets (rotating greetings/sign-offs)                    │
│  - Dynamic variables (company, industry, value props)            │
│  - [proposed] Personalized video links per industry              │
│                                                                  │
│  Sending infrastructure:                                         │
│  - 86 mailboxes across 5 use cases                               │
│  - 17 aliases per mailbox                                        │
│  - Auto warming, spam protection                                 │
│  - Bounce prevention internal                                    │
│                                                                  │
│  Stats: 500 contacts → 302 bounces (60% bounce rate)             │
└──────────────────────────┬───────────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────────┐
│  Reply handling                                                  │
│  Replies → Zendesk → human team picks up conversation            │
└──────────────────────────────────────────────────────────────────┘
```

### Tools currently in stack

- **Vector:** person-level visitor identification. Currently in trial. Quality of contact-level data is "work in progress" per their team.
- **UniFi:** company-level identification + outreach orchestration. Handles 86 mailboxes, sequences, AI snippets, warming, bounce prevention.
- **Zapier:** glue between Vector and UniFi. Contains logic split based on ZoomInfo enrichment availability.
- **ZoomInfo:** enrichment for company name + domain validation.
- **Zendesk:** reply queue for human handoff.

### Tools evaluated and dropped

- **Freckle:** not currently paid, not in use. Past trial showed 37% email match rate, 8.3% ICP leads. May revisit later but not in scope for now.
- **Postmark:** used by Brandon Lowe in a separate effort (image-based emails, 70% deliverability, 35% click rate on artifacts). Not part of this thread but a comparison point.

---

## 4. Meeting log

### Meeting 1 — Scoping session — 2026-05-11

**Attendees:** Gina Pryor, Nicolo Capitanini, Brandon Lowe, Phil Lynch, Carlos Pedrosa Garcia, Jyothi Pranavi Devineni, Philipp Zimmermann, Rachel Garcia, Shay Howe

**Key alignments:**
- Email outreach requires primary CTA + secondary backup CTA to avoid dead-ends. Secondary CTA typically routes to blog (enables retargeting via pixel tagging).
- Standups Wednesdays and Fridays 10–11am ET, 15 minutes, organized by Phil Lynch and Laura.

**Key context surfaced:**
- Vector trial active for 2–3 months; expiration TBC.
- UniFi sequences achieve ~79% open rate but only ~0.1% positive reply rate over 3,000 sends — investigation needed.
- Postmark alternative: 70% deliverability, 35% click rate on image-based artifacts.
- For non-CRM contacts identified by Vector: manual weekly CSV export needed for retargeting audiences.

**Action items:**
- Nicolo: contact Vector to confirm trial expiration
- Nicolo: share Freckle data (match rates, ICP leads, premium domains)
- Gina, Nico, Brandon: meet to compare UniFi vs Postmark stats
- Phil + Laura: organize centralized standups

### Meeting 2 — Carlos / Nicolo 1:1 — 2026-05-13

**Attendees:** Nicolo Capitanini, Carlos Pedrosa Garcia

**Key learnings:**
- **Freckle is not currently paid for** — out of scope.
- **Vector data quality issue:** invalid/malformed emails appearing (e.g. `emma_dowactivecampaign.com`). Vector's contact-level de-anon is acknowledged as work in progress.
- **Vector webhook fires daily, not real-time.** Architecture can be batch-oriented.
- **Vector includes device/user-agent** in payload. ✅
- **UniFi does not expose pages visited** (per Nicolo's memory). Page-level intent scoring depends on Vector alone.
- **UniFi contacts come from 3 sources:** webhook from CRM, Python script from Cursor, manual import.
- **Zapier logic split:** API request path branches based on whether ZoomInfo enrichment provided company name + domain. Prevents API failures downstream.
- **Stats:** ~500 contacts → 302 bounces = 60% bounce rate.
- **A/B test active:** April 2026 sequence vs May 2026 sequence. May version (hyper-personalized with company name and value props) performing better on replies.
- **UniFi capabilities:**
  - AI snippets rotate greetings/sign-offs to avoid spam filters
  - Dynamic variables for industry stats, value propositions
  - Play structure: trigger → ICP qualification → enrichment → sequence assignment
- **Infrastructure scale:** 86 mailboxes, 5 use cases, 17 aliases each. Warming takes ~3 weeks per mailbox. Replies → Zendesk.

**New proposal surfaced (needs further discussion):**
- Personalized video outreach by industry. 5 industries × 1 video as initial test. Videos hosted, linked dynamically via UniFi snippets based on `industry` variable. Pending approval from marketing thread.

**Action items:**
- Nicolo: confirm contract duration
- Nicolo: introduce Carlos to UniFi rep
- Group: pitch video strategy at upcoming marketing meeting
- Group: produce 5 industry-specific test videos

---

## 5. Open questions and risks

| # | Item | Severity | Owner | Status |
|---|---|---|---|---|
| 1 | Vector trial expiration date | High | Nicolo | Pending |
| 2 | Vector data quality (invalid emails) | High | Vector (vendor) + us | Workaround needed our side |
| 3 | 60% bounce rate — why and how to reduce | High | Carlos | First analysis to run |
| 4 | UniFi 0.1% reply rate — copy or targeting? | High | Gina + Nico + Brandon | A/B test in progress |
| 5 | "Data matrix layer" with Matt — Thread 4 or separate? | Medium | Gina / Rachel | Open |
| 6 | Most Vector contacts not opt-in → manual weekly export | Medium | Process | Documented workaround |
| 7 | Personalized video strategy approval | Medium | Marketing thread | Pending |

---

## 6. Decisions log

| Date | Decision | Made by | Rationale |
|---|---|---|---|
| 2026-05-11 | Email outreach uses primary + secondary CTA | Team alignment | Avoid dead-ends; secondary CTA enables retargeting via blog pixel |
| 2026-05-11 | Standups Wed + Fri 10–11am ET, 15 min | Phil + Laura | Project velocity needs tight cadence |
| 2026-05-13 | Freckle dropped from scope | Nicolo | Not currently paid; not strategic priority |
| 2026-05-13 | Vector is the canonical intent signal source | Inferred | UniFi doesn't expose pages visited |
| 2026-05-14 | Repo language = Python 3.11 | Carlos | Aligns with existing team Python scripts (Cursor flow) |

---

## 7. Next steps (Sprint 1)

In priority order:

1. **Bounce diagnosis analysis** — investigate the 302/500 bounces. Hypotheses: malformed emails (Vector quality), inactive emails (catch-all/ex-employees), domain-level patterns. Output: markdown report in `analyses/`.
2. **Email validator script** — pre-UniFi filter that rejects malformed emails (regex + MX record check). Output: `scripts/email_validator.py` + tests.
3. **Vector payload schema documentation** — fill `SCHEMA_DISCOVERY.md` with real data from the Google Sheet Nicolo shared.
4. **Intent classifier prototype** — initial rules engine mapping page combinations to high/medium/low intent. Output: `scripts/intent_classifier.py` + tests.
5. **Device detection module** — parse user-agent from Vector payload to classify mobile/tablet/desktop. Output: `scripts/device_detector.py` + tests.

Items 1 and 2 are linked: the analysis should inform what the validator filters for.

---

## 8. People

| Name | Role | Owner of |
|---|---|---|
| Carlos Pedrosa Garcia | This thread (technical) | This repo, analyses, scripts |
| Nicolo Capitanini | Marketing operations | Vector, UniFi, Zapier configs |
| Gina Pryor | Project lead | Coordination across threads |
| Rachel Garcia | PM | Kickoffs, requirements |
| Brandon Lowe | Marketing | Postmark (separate effort) |
| Phil Lynch | Standup coordinator | Standup organization |
| Laura | Standup coordinator | Standup organization |
| Shay Howe | Marketing lead | Approval on video strategy |
| Matt (TBD last name) | Data | Possible "data matrix layer" |

---

*Last updated: 2026-05-14. Maintainer: Carlos Pedrosa Garcia.*
