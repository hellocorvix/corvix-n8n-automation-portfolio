![Corvix — n8n workflows that don't lose things](assets/banner.png)

![2 workflows · 30 nodes · 6/6 live webhook tests · 0 leads silently dropped](assets/stats.png)

## Working proof, not a client list

Corvix is a small web and automation studio in Pakistan, working remotely. We're young, so this page shows **workflows you can import, inspect and run** instead of a dressed-up client list.

Both workflows were imported and executed in **real n8n 2.50.9**. The screenshots below are the actual n8n canvas — click any image to open it full-size. Raw runtime output: [`tests/n8n-runtime-test-output.txt`](tests/n8n-runtime-test-output.txt)

| Test | What was sent | What happened |
|---|---|---|
| A1 | Urgent client incident | Score **140**, 5 reasons, 15-min respond-by. Alert endpoint returned `500` → retried ~2s later, same idempotency key, delivered |
| A2 | Newsletter | Score **−30**, no alert, logged |
| A3 | Invalid email | `400` with both validation errors |
| B1 | Hot lead | Score **95**, stored in CRM, instant notification |
| B2 | Lead while CRM down (`503`) | 3 attempts, then full lead sent to a human: **“CRM FAILED — manual entry”** |
| B3 | Spam honeypot | Rejected `400` |

---

## 1 · Urgent Client Email Triage + Alert

**Never miss the email that says “your site is down” because it was buried under newsletters.**

[![Email triage — intake, validation, urgency scoring](screenshots/01-urgent-email-triage-left.png)](screenshots/01-urgent-email-triage-full.png)

[![Email triage — alert, dead letter, logging](screenshots/01-urgent-email-triage-right.png)](screenshots/01-urgent-email-triage-full.png)

- Webhook intake — swap in Gmail/IMAP with the same fields
- Validation first: bad input gets exact errors, not a crash
- **Explained urgency scoring** — every alert says why it paged you, no per-email AI cost
- Category + SLA respond-by time · only urgent/high alerts · everything logged
- Retries ×3 with idempotency key; a failed alert is flagged for replay, never dropped

**Import it:** [`workflows/01-urgent-email-triage.json`](workflows/01-urgent-email-triage.json) · [full canvas](screenshots/01-urgent-email-triage-full.png)

---

## 2 · Lead Capture → CRM + Instant Notification

**A lead form is only worth having if the lead survives a bad day.**

[![Lead capture — form, validation, scoring, CRM](screenshots/02-lead-capture-crm-notification-left.png)](screenshots/02-lead-capture-crm-notification-full.png)

[![Lead capture — dead letter, notification, response](screenshots/02-lead-capture-crm-notification-right.png)](screenshots/02-lead-capture-crm-notification-full.png)

- Honeypot spam check and validation before the CRM sees anything
- **Hot / warm / cold scoring with reasons** that travel with the lead
- CRM/sheet upsert, retries ×3, idempotency key — no duplicates
- Instant notification with budget, timeline and respond-by
- **CRM down? The full lead still reaches a person** for manual entry

**Import it:** [`workflows/02-lead-capture-crm-notification.json`](workflows/02-lead-capture-crm-notification.json) · [full canvas](screenshots/02-lead-capture-crm-notification-full.png)

---

## How I work

- **Your accounts, your credentials.** No API keys in workflows or code.
- **Failure is designed, not discovered.** Retries, idempotency, dead-letter paths and logging are in version one.
- **Plain language handover** — what it does, what happens when an API is down, how to replay a run.
- **Small paid test first** is welcome: one workflow, clear scope, then decide.

**I can build:** lead capture & CRM sync · email triage & alerts · form, sheet and API integrations · scrapers with error logging · PDF/Excel data flows · websites and landing pages

## Setup

See [`SETUP.md`](SETUP.md): import the JSON, replace the `REPLACE_ME_` URLs, add your credentials in n8n, tune thresholds, test with the sample payloads.

> **Honest notes:** test endpoints were local mocks, not a live Gmail/CRM account. Scoring is transparent rules, not AI, and should be tuned per business. All sample people and companies are fictitious. No client names are claimed on this page.
