# Operations Automation Platform — Case Study

> A production automation system that runs the back office of a freight-forwarding
> (courier-import) SMB: it ingests operational reality from email, WhatsApp, web
> portals and spreadsheets, normalizes it into a single source of truth, and drives
> alerts, status updates and drafted replies — with no human in the loop for the
> routine path.

**This is a sanitized case study of a real, in-production system.** Company name,
people, customers, credentials and internal identifiers have been removed or
genericized. The source code is private; this document describes the architecture
and the engineering decisions behind it.

**Role:** sole designer and engineer.
**Status:** running continuously in production since early 2026 (~4 months at time of writing).

---

## The problem

A freight-forwarding business lives or dies on *knowing where every shipment is*.
The catch: the truth about a shipment is scattered across channels that don't talk
to each other —

- **Email** — pre-alerts from origin agents, invoices as PDF attachments, customs docs.
- **WhatsApp** — operational chatter, customs holds, delivery confirmations.
- **A carrier web portal** — arrival / in-customs / out-for-delivery status, behind an OAuth login.
- **A shared spreadsheet** — what physically got received and loaded.
- **Cloud storage** — official customs PDFs and real re-weighed cargo data.

Before automation, keeping these in sync was manual: someone re-reading inboxes,
copying status into a tracker, chasing weights, and drafting the same status
replies to customers over and over. Estimated **2–3 hours of manual work per flight**,
and it still drifted out of date.

## The solution

A single Python daemon orchestrates **~20 scheduled jobs** across **~70 specialized
modules** (~45,000 lines). Each job owns one slice of the pipeline; together they
turn scattered signals into one consistent operational database and a stream of
timely, human-reviewed actions.

```
  SOURCES OF OPERATIONAL TRUTH                 ORCHESTRATION                 OUTPUTS
 ┌───────────────────────────┐
 │ Email (IMAP, 3 mailboxes) │──┐
 │  pre-alerts · invoices    │  │
 ├───────────────────────────┤  │            ┌──────────────────┐      ┌────────────────────┐
 │ WhatsApp (bridge)         │──┤            │   Scheduler      │      │ Notion             │
 │  customs holds · status   │  │            │   (APScheduler)  │─────▶│  single source of  │
 ├───────────────────────────┤  ├──ingest──▶ │                  │      │  truth: shipments, │
 │ Carrier portal (OAuth API)│──┤  normalize │  ~20 jobs, each  │      │  house waybills,   │
 │  arrival / customs / OFD  │  │  classify  │  one slice of    │      │  invoices          │
 ├───────────────────────────┤  │            │  the pipeline    │      └─────────┬──────────┘
 │ Shared spreadsheet        │──┤            │                  │                │
 │  received & loaded cargo  │  │            └────────┬─────────┘      ┌─────────▼──────────┐
 ├───────────────────────────┤  │                     │                │ Telegram           │
 │ Cloud storage (PDFs)      │──┘            ┌─────────▼─────────┐      │  alerts · morning  │
 │  customs docs · weights   │               │ SQLite (state,    │      │  digest · drafts   │
 └───────────────────────────┘               │ dedup, indexes)   │      │  to confirm        │
                                             └───────────────────┘      └────────────────────┘
```

### Example data flow — a shipment pre-alert

1. An origin agent emails a pre-alert (`carrier`, `flight`, manifest CSV) to the ops inbox.
2. The **mail ingest** job reads it over IMAP and lands a normalized record in SQLite.
3. The **pre-alert parser** extracts the manifest and creates the house-waybill records in Notion.
4. The **status tracker** polls the carrier portal and advances each shipment through a
   6-state machine (e.g. *In transit → Arrived → In customs → Out for delivery → Delivered*),
   and drafts a status update for each customer.
5. The **anomaly watcher** flags exceptions — customs holds, stale ETAs, waybills that
   stopped moving — and alerts the operator on Telegram.
6. The **morning digest** summarizes everything in flight at 7am.

The operator confirms anything that leaves the building; the machine does the reading,
correlating and drafting.

---

## Engineering decisions worth highlighting

**A monotonic state machine for shipment status.**
Shipment state is derived from noisy, sometimes-contradictory sources (a portal says
"arrived" while an email implies it's still in transit). State transitions are
constrained to move forward only, with the canonical state recomputed from all signals
— so a late or out-of-order source can't regress a shipment to an earlier stage.

**Email as the source of truth, not the web portal.**
The carrier's portal is often *behind* reality. The system is designed to read
operational email first and treat the portal as corroboration, which is the opposite
of the naive "scrape the portal" approach and matches how the business actually works.

**Idempotent, dedup-safe ingestion.**
Jobs run on overlapping schedules against append-only sources, so every writer is
idempotent: records are keyed and de-duplicated, and re-running a job never creates a
duplicate shipment or double-counts a manifest. A stale-record garbage collector closes
out "zombie" shipments that stop receiving signals.

**Hybrid LLM usage.**
Where rules don't generalize, the system uses Claude — for cargo classification
(with a confidence threshold that routes low-confidence cases to a human), for drafting
customer/agent replies that learn from real past responses, and for weekly synthesis
of operational logs. It calls models two ways: the API directly for structured
classification, and the CLI (`claude -p`) as a subprocess for free-form analysis tasks.

**Safe-by-default automation.**
Nothing customer-facing is ever sent autonomously. Drafts are proposed to the operator
on Telegram with confirm/edit buttons; only on confirmation does anything go out. The
system is high-leverage *and* low-blast-radius by design.

**Resilience for an always-on daemon.**
Anti-thundering-herd jitter on job startup, retries with backoff on flaky network
sources (IMAP, scraping, OAuth), persistent logging, and per-job isolation so one
failing integration never takes down the scheduler.

---

## Scale (verified from production logs)

| | |
| --- | --- |
| Lines of Python | ~45,000 |
| Specialized modules | ~70 |
| Scheduled jobs in production | ~20 (highest frequency: every 1 min) |
| External integrations | ~10 |
| Active shipments tracked | ~290 |
| Uptime | continuous since early 2026 |
| Manual work removed | ~2–3 hours per flight (pre-alert + status + drafting) |

## Tech stack

`Python 3.12` · `APScheduler` · `Notion API` · `IMAP/SMTP` · `WhatsApp bridge` ·
`Telegram Bot API` · `Google APIs (Drive/Sheets/Calendar)` · `Dropbox` ·
`OAuth (SAP XSUAA) web API` · `BeautifulSoup` · `pdfplumber` · `SQLite` ·
`Anthropic Claude (API + CLI)`

---

## What this demonstrates

- Designing and **operating** a real, multi-integration automation system end to end —
  not a demo, a back office that a business depends on every day.
- Turning messy, multi-channel human communication into structured, queryable state.
- Pragmatic, **safe** use of LLMs inside an operational pipeline (human-in-the-loop,
  confidence routing, draft-then-confirm).
- The reliability engineering an always-on daemon needs: idempotency, retries,
  dedup, graceful degradation, observability.
