---
name: sync-job-tracker
description: "Sync the Notion \"Job Tracker — SWE Internships\" database from Gmail: add new applications, update stages from outcome emails, and flag deadlines. Use when asked to update, sync, or rerun the job/application tracker."
---

# Sync the Notion job tracker from Gmail

## Target

- Database: **Job Tracker — SWE Internships**
- Data source: `collection://<your-data-source-id>`. Set this in the installed local copy or supply it when invoking the skill. Confirm the target before syncing.
- Dedupe key: `Gmail Thread ID`. Never edit it by hand.

## Schema

| Property | Type | Notes |
|---|---|---|
| Company | title | |
| Role | text | Include the req/job ID when the email gives one |
| Term | select | Summer 2027, Winter 2027, Fall 2026, Spring 2027, Spring 2026, Summer 2026, Unspecified |
| Stage | select | Outreach, Applied, OA, Interview, Final Round, Offer, Accepted, Rejected, Role Closed |
| Source | select | Greenhouse, Lever, Workday, Ashby, iCIMS, SmartRecruiters, Rippling, Direct, HackerRank, CodeSignal, Criteria, ModernLoop, Other |
| Applied | date | `date:Applied:start` |
| Last Update | date | `date:Last Update:start` — always set to the newest email in the thread |
| Gmail Thread ID | text | dedupe key |
| Gmail Link | url | `https://mail.google.com/mail/u/0/#all/<threadId>` |
| Next Action | text | Only when something is owed by the user |
| Notes | text | Ambiguities, duplicates, withdrawn apps |

`Active`, `Cycle`, `Days Since Update` are formulas — do not write them.

## Steps

1. **Find the watermark.** Query the data source sorted by `Last Update` descending. The newest date is where the last sync stopped.
2. **Search Gmail** from a couple of days before that watermark:
   `after:YYYY/MM/DD -in:sent -in:draft (application OR applying OR applicant OR interview OR assessment OR internship OR "next steps" OR candidacy OR recruiting OR OA)`
   Page through until the results reach past the watermark. Search previews only show the oldest ~5 messages of a thread, so `get_thread` (PLAIN_TEXT) any thread whose outcome is unclear.
3. **Classify each thread.** Skip newsletters, LinkedIn/Reddit/Lensa digests, talent-community blasts, job-alert emails, recruiting-event invites, and anything unrelated to the user's own applications.
4. **One row per role, not per email.** A single thread carrying two req IDs gets two rows sharing the thread ID; note that in Notes. A rejection for a role that was never tracked still gets its own row with Stage = Rejected and no Applied date.
5. **Match against existing rows** by company + role, not company alone — the same company often has several open applications.
6. **Write:** new rows via `create-pages` with `data_source_id` parent (batch them into one call); existing rows via `update-page` / `update_properties`.

## Classification rules

- "Thank you for applying" / "We received your application" → Stage **Applied**, set both Applied and Last Update.
- Google's "Thanks for applying… we're not able to reach out to every applicant" is an **acknowledgement**, not a rejection.
- Tesla's "Thank you for your interest… we received a high volume of applications" **is** a rejection.
- Assessment invite (HackerRank, CodeSignal, Criteria) → **OA**, Next Action = complete it by the deadline.
- Submission confirmation → stay at OA, Next Action = awaiting result.
- Expiry reminder → OA with an urgent Next Action naming the exact deadline.
- Interview scheduling or confirmation → **Interview** (or Final Round for a superday), Next Action = date, time, timezone, and interviewer.
- "Moving forward with other candidates" / "unable to offer a seat" → **Rejected**.
- Role withdrawn by the user, cancelled, or closed → **Role Closed**, with the reason in Notes.

## Finish

Re-query rows with `Last Update` at or after the watermark to confirm the writes landed, then report: count added, count updated, and any deadline or interview in the next 7 days called out first.
