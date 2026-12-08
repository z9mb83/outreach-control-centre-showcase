# Automation Control Centre — Multi-Brand Outreach

> Cold email and WhatsApp outreach for five brands, run by staff from one dashboard.
> **This is a project showcase. The source code lives in a private repository.**

**Live dashboard (login required):** https://automation-dashboard-pi-ten.vercel.app

---

## The problem

A group of five small businesses (matrimony, marketing, staffing, real estate and business brokerage) did all of its outreach by hand: copying leads between spreadsheets, writing every email, and sending WhatsApp messages one at a time. Nobody could see what had been sent, who replied, or what it cost.

The owner wanted one simple internal tool that runs on free tiers only, which staff who aren't technical can use.

## What it does

| Area | What staff can do |
|---|---|
| **Email** | Upload a lead list and press **Send next 25**. OpenAI drafts each email, an approval step checks it, and it goes out from rotating Gmail senders, each with its own daily limit. |
| **WhatsApp** | Upload numbers and press **Send next 30**. The brand's Meta-approved template is sent through the WhatsApp Cloud API, capped at 2,000 per brand per day, with optional automatic batches during office hours. |
| **SMS** | **Send next 100** for the two brands whose leads come from newspaper ads (see the [Ad OCR → SMS showcase](https://github.com/z9mb83/ad-ocr-sms-showcase)). |
| **Inbox** | WhatsApp replies and email threads in one WhatsApp-style inbox, filtered by brand. |
| **Reports & costs** | Today's numbers, what needs attention, per-brand analytics and a downloadable report. |
| **Roles** | Owner (results and costs, read-only), admin (operator: uploads and sending) and viewer logins. |

## How it works

```text
 staff ──► Next.js dashboard (Vercel, owner / admin / viewer logins)
             │  upload CSV/XLSX · Send next 30 · inbox · reports & costs
             ▼
        Apps Script web app (JSON API, access key) ◄──► lead store
             │                                         Google Sheets → Supabase (Postgres)
   ┌─────────┴─────────────────┬─────────────────────────┐
   ▼                           ▼                         ▼
 EMAIL                       WHATSAPP                  SMS
 Cloud Run job, every 5 min  Meta Cloud API templates  Telinfy, fed by the
 OpenAI drafts → approval    sent from Apps Script     ad OCR pipeline
 → rotating Gmail senders    replies via webhook
```

- **One small tool per channel.** Email, WhatsApp, SMS and the dashboard feed live in separate folders with their own repair notes, so one can be fixed without touching the others.
- **The dashboard only reads.** It calls the sheet's web app through a server route that holds the key, so a dashboard problem can never stop sending.
- **Uploads find the right column.** Real lead files have many columns. The upload reader (CSV and XLSX, no dependencies) picks the phone or email column by its heading and its content, not by a fixed position.

## Safety and compliance

- A **Do Not Contact** list; a STOP reply blocks the number on every channel.
- **Duplicates** are matched on the last 10 digits of a phone number and on a lower-cased email.
- **Per-brand, per-channel daily limits** live in one Limits tab.
- Keys live only in Script Properties, Vercel environment variables or Secret Manager, never in code or sheet cells.
- Tests and previews never send to real customers.

## Engineering notes

- **Scale on Apps Script.** One brand has about 74,000 WhatsApp leads. Writes are buffered and done once per run, with no flush inside loops, so runs stay inside Apps Script's time limits (270 s for triggers, 45 s for dashboard calls).
- **Fast reports.** The report is cached gzip + base64 in chunks and refreshed every 10 minutes, so a download takes about 2 seconds instead of timing out.
- **Moving off Sheets, in stages.** The lead data is moving to Supabase (Postgres) behind switches, with a fallback to the sheet on any error:
  1. copy the sheet into the database
  2. keep the copy in sync every 10 minutes
  3. the dashboard reads from the database
  4. the database becomes the master for leads
- **History.** It started as a bigger FastAPI + Next.js + Postgres monorepo design. It was rebuilt on free tiers (Apps Script, Vercel Hobby, Cloud Run) because the business wanted no running cost.

## Stack

`Next.js` · `JavaScript` · `Python` · `Google Apps Script` · `Google Cloud Run` · `OpenAI` · `WhatsApp Cloud API` · `Telinfy` · `Supabase / PostgreSQL` · `Vercel`

## Related

- [Ad OCR → SMS pipeline](https://github.com/z9mb83/ad-ocr-sms-showcase)
- [Portfolio](https://z9mb83.github.io/portfolio/) · [GitHub profile](https://github.com/z9mb83)

Happy to give a walkthrough. Reach out through the portfolio.
