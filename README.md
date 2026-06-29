# OnTime — Field Operations Platform for Siding & Construction Crews

![OnTime — an operations app for the field](docs/banner.png)

> A multi-tenant SaaS that replaces Kojo + ClickUp + Excel for siding installation companies. Built for a Calgary-based contractor (TSA), now being productized. Live in production at [ontime.management](https://ontime.management).

**Stack:** FastAPI · SQLite/Postgres · React 19 + Vite · Tailwind v4 · Leaflet · Telegram Bot API · PWA + Capacitor

> This is a **showcase repository** describing the architecture and engineering decisions of a private production codebase. Source code is not included.

---

## What it does

Crews on a job site need to know: where to be, when to clock in, what materials are on the truck, and whether the foreman approved the extra work. Office staff need to know: who actually showed up, how many hours hit which budget line, what we paid the supplier vs. what we billed the customer, and which projects are bleeding margin.

OnTime closes that loop in one app:

- **Time tracking** with geofenced check-in/out, automatic mid-shift unpaid lunch (12:00–12:30), and 4 closure triggers (manual checkout, geofence exit, force-close, EOD sweep at 17:30).
- **Daily reports** dual-sourced from app sessions and foreman-submitted hours; budget analytics use whichever is higher per worker per day.
- **Timesheet tab** — 3 views (worker × day matrix, by allocation, anomalies). Finance-role gated.
- **Project budgets** with wage→cost burden separation (employees see hourly_wage, owners see fully-loaded cost).
- **Procurement workflow** — vendors, POs, tiered approval (T1 < $1k → foreman, T2 $1k–10k → PM, T3 > $10k → director). Replaces Kojo entirely.
- **Invoice ingestion pipeline** — IMAP polling → DB → UI Inbox. Per-vendor regex parsers (no LLM API calls — cost discipline).
- **Deliveries** — driver app with checklist, photos, 07:30 Telegram briefing, short-ship tracking with 7-day reorder nudges to foremen.
- **Extra Work approval** — linear workflow (foreman submits → PM reviews → director signs → invoice), photos required, daily-report linkage.
- **Lifts & refuels** — 11-asset catalog, per-refuel log, monthly consumption report.
- **Service tasks** — kanban board for QA, warranty, callbacks; categorized photo evidence. Billable close requires invoice number (accounting-gated).
- **Estimating** — upload PDF blueprint → render → PNG; manual annotation (Phase 1).
- **Worker transfer flow** — moving an installer between active projects requires transfer-request + daily-report on the from-building (replaced naive cascading auto-detach that caused data loss).
- **Tier-based scoring** — foreman gamification (TIER_BASE 250/500/1000/2000) with loss-gate: a project that lost money awards 0 points.

> **Foreman rankings** — weekly/monthly/yearly leaderboard with tier mix and Δ-hours. *(Names blurred — real production data.)*
>
> ![Foreman rankings leaderboard](docs/foreman-rankings.png)
- **Roles** — admin, director, VP, PM, purchasing, foreman, installer, delivery, service. Permission matrix gates destructive ops to admin only. Management role expansion via `require_management` helper.
- **Notifications** — in-app bell + Telegram nudges. Daily 18:00 cron pings anyone who didn't submit a report (admin + the foreman's own foremen). Silenced on company-wide day-off (no activity in 24h).
- **Bilingual** EN/RU (most crews are Ukrainian/Russian-speaking).

## Why it's interesting (engineering-wise)

- **Real production load.** Used daily by a working crew. Bug = someone doesn't get paid correctly. No room for handwaving.
- **Legacy migration.** Imported 7,862 reports from a Django+Telegram-bot legacy system; email registration upgrades stub-users from the import rather than creating duplicates. Nightly cron at 02:30 Calgary time syncs the legacy DB until the old system is decommissioned.
- **Heartbeat & time policy.** Background sweep every 60s reconciles open sessions across geofence breaches, force-close events, and EOD. Designed to be idempotent — workers losing signal mid-shift was the dominant failure mode.
- **Schema discipline under iteration.** Materials have two lives (vendor `purchase` price vs. crew `install` rate); a `canonical_id` alias system maps old SKUs to new ones so historical install counts survive catalog refactors.
- **Procurement automation.** Roofmart catalog sync extracts 92 SKUs from ~70 invoice PDFs on a weekly cron; surfaces price drift between PO commitments and actual delivery prices.
- **PWA + native shell.** Capacitor wrapper for installers without app-store distribution friction.
- **FastAPI route discipline.** Three-segment paths for sub-resources after `/api/reports/{rid}` collided with sibling words — documented in the codebase as a guard against route shadowing.

## Architecture

```
React 19 PWA ──► FastAPI ──► SQLite (dev) / Postgres (prod)
     │              │
     │              ├──► Telegram Bot API (notifications, daily nudge)
     │              ├──► Nominatim (address autocomplete)
     │              ├──► IMAP (invoice ingestion)
     │              └──► Background workers (heartbeat 60s, EOD sweep, legacy sync 02:30, daily nudge 18:00)
     │
     └──► Leaflet (maps + geofence rendering)
```

- **Auth:** JWT, role + company-scoped queries.
- **Tenancy:** company_id on every row; first registrant of a company auto-promotes to admin.
- **Background jobs:** uvicorn-internal scheduler (no Celery — kept it boring).
- **Crew invariants:** `project_installers` is source of truth for crew membership; report submission requires crew evidence (5 documented bypass conditions for edge cases).

## Scale & status

- ~1,900 lines of Python in `backend/main.py` plus 30+ feature modules.
- 48+ React components, served as PWA at production URL.
- Production deployment: `ontime.management` on a single VPS with nginx + Let's Encrypt, port 8002.
- Active users: live foreman+installer crew, 1 paying customer (TSA Construction, Calgary).

## What I'd build next

- Move SQLite → Postgres for multi-tenant scaling (currently one DB file per company is feasible for 5–10 customers, not 100+).
- Stripe billing on top of the role/seat system.
- Mobile-native version of the delivery driver flow (Capacitor → SwiftUI/Kotlin on the hot path).
- AI-powered estimating: blueprint → BOM with vendor pricing (Phase 2; Phase 1 PDF→PNG already shipped).

---

## About this repo

This is a **portfolio showcase**. The production code, customer data, and credentials are private. If you're a hiring manager or recruiter and want a deeper technical walkthrough — happy to do a live call.

**Author:** Artem Borysiuk — solo founder building three production SaaS apps with AI as a force multiplier.

Built solo. Not a tutorial project.
