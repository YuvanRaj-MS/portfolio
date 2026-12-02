# Outbound Calling App — Design

Date: 2026-12-02
Status: Draft, waiting for approval

## 1. Intent

The business wants its own web app for **outgoing calls only**. Staff use it to call
**new people (sales)** and **existing customers (service: follow-ups, support,
reminders)** in **India**. Phone numbers come from **Excel files**. Customers
always see a **business number**, never a staff member's personal number, and
nobody can call staff through the app.

Why build it instead of buying a ready-made dialer CRM: the business wants a
product it owns and can shape to its own workflow, with no per-staff software fee.

Success looks like this: a staff member logs in, sees their list, clicks "Call", talks
through a laptop headset, writes a note and sets an outcome, then moves to the next
person. A manager can see every call made, by whom, how long it lasted and what came of it.

## 2. Goals

1. Staff call customers from a laptop browser with a headset. If browser calling
   is unavailable, the app falls back to ringing the staff member's mobile
   (click-to-call bridge).
2. Customers see the business number: a 140-series number for sales calls and
   the normal business number for service calls.
3. Lead and customer lists are imported from Excel (.xlsx / .csv) and exported
   back to Excel.
4. Every call is logged automatically: who, whom, when, duration, connection
   result, and optionally a recording.
5. Staff record an outcome and notes for each call.
6. Sales calls are blocked for numbers on the business's own Do-Not-Call list and,
   where the provider supports it, numbers registered on DND (NCPR).
7. Two roles: **Admin**, who manages staff, imports lists, assigns leads, sees
   everything and changes settings, and **Staff**, who see only their assigned
   leads and their own calls.

## 3. Non-goals (not in the first version)

- Incoming calls. Customers who call back the business number hear a fixed
  message and the call ends. This is set up in the Exotel dashboard, not in the app.
- Native Android or iOS apps. The web app works in a phone browser, which is enough.
- Automatic or predictive dialing (the system dialing many numbers at once).
- SMS, WhatsApp and email campaigns.
- Payments, invoicing, or a full CRM (deals, pipelines, quotes).
- Selling the app to other businesses (multi-company setup).

## 4. Anti-goals (would make it a failure even if it "works")

- A staff member's personal number is ever shown to a customer.
- A sales call goes out to a number the business has marked Do-Not-Call.
- Staff can see or export other staff members' leads, or the full list (only Admin can).
- Provider keys or passwords end up in the code repository or in the browser.
- Calls happen but are not logged. The log must be reliable.

## 5. Constraints

- **Indian telecom rules.** Internet calls from a browser to Indian phone numbers are only
  legal through a licensed provider. The app never places calls itself. It asks
  the provider (Exotel) to place them.
- **TRAI rules for sales calls.** The business registers on DLT (through Jio, Airtel, Vi
  or BSNL) and gets a 140-series number. This is done outside the app, by the
  business. If the business is a bank, insurer or other finance company, service calls must
  use a 1600-series number.
- **Calling hours.** The app has a calling-hours setting (default 09:00–21:00 IST)
  and blocks calls outside it. Admin can change it.
- **Recording.** If turned on, customers hear a "this call may be recorded"
  message, configured in the provider's call flow.
- **Team size.** About 2–10 staff calling at once. The design should not need
  changes up to roughly 50.
- **Cost.** Hosting should cost close to nothing at this size. The main running cost is the provider's
  per-minute charges.

## 6. Approaches considered

| | Approach | Trade-off |
|---|---|---|
| **A (chosen)** | Our own web app + Exotel | Built for this workflow, safe for many staff at once, no per-user fee. Takes about 2–3 weeks, and we maintain it. |
| B | Excel / Google Sheet stays the master list, with a small calling page on top | Quickest, but breaks with several editors, gives weak access control, and makes DND checks and logs clumsy. |
| C | Buy a ready-made dialer CRM (Exotel dashboard, Ozonetel, MyOperator…) | Ready immediately, but has a per-staff monthly fee, follows their workflow, and isn't the business's own product. |

The business chose **A**.

## 7. Decisions made

- **Provider: Exotel** (builder's call, approved with approach A). It supports both
  click-to-call bridging and browser (WebRTC) agent calling in India. The app keeps
  all provider calls behind one small interface (`CallProvider`) so another
  provider (Ozonetel, Knowlarity) can be added later without touching the rest.
- **Hosting: Cloudflare** (builder's call; the business already hosts its
  portfolio there): a Cloudflare Worker for the API, Cloudflare D1 (SQLite) for
  data, and the web pages served from the same Worker.
- **The app gets its own private Git repository**, separate from the portfolio
  (see Open questions).

## 8. How it works

### 8.1 Parts

```
Browser (staff/admin)
  ├─ Web app (React)            — lists, call button, notes, imports, reports
  └─ Exotel WebRTC softphone    — audio for laptop calling (when enabled)
        │ HTTPS (JSON API, session cookie)
        ▼
Cloudflare Worker (API)
  ├─ Auth & roles
  ├─ Leads / imports / exports
  ├─ Calls: start call, receive provider status callbacks
  └─ CallProvider interface ──► Exotel REST API   (or Mock provider in dev)
        │
        ▼
Cloudflare D1 database
```

### 8.2 Placing a call

1. Staff click **Call** on a lead and pick or confirm the call type (Sales/Service).
   The default comes from the lead: prospect → Sales, customer → Service.
2. The API checks: the lead is assigned to this staff member (or the user is Admin),
   the time is within calling hours, and for Sales the number is not on the Do-Not-Call
   list. A blocked call shows the reason and is not placed.
3. The API creates a `calls` row (status `queued`) and asks the provider to connect:
   - **Browser mode:** connects the staff member's Exotel softphone to the customer.
   - **Mobile mode:** Exotel rings the staff member's mobile, then the customer.
   - The caller ID is the 140-series number for Sales and the service number for Service.
4. The provider sends status callbacks to `/webhooks/exotel/status`. The API
   updates the call: ringing, answered or no-answer/busy/failed, then completed with
   duration and recording URL. Callbacks are checked to come from Exotel (a secret
   token in the callback URL and a lookup of the call ID against our records).
5. While the call is on, and after it ends, the staff member writes notes and picks an outcome.
   The lead's status updates from the outcome.

### 8.3 Excel import

- Admin uploads .xlsx or .csv. The file is read in the browser (SheetJS), and the
  admin maps columns (Name, Phone, plus optional extra columns kept as-is).
- Each row is marked **Prospect** or **Customer** (per file, or from a column).
- Phone numbers are cleaned to `+91XXXXXXXXXX`. Invalid numbers are listed and
  skipped. Duplicates of existing leads are merged by phone number, not duplicated.
- An import summary shows how many were added, merged and skipped (with reasons).
- Admin can assign the imported leads to staff: to one person, or split evenly.

### 8.4 Export

Admin can download leads (with status and last outcome) and the call log as .xlsx,
filtered by date, staff member, status and call type.

### 8.5 Data

- **users**: id, name, email, password_hash, role (admin/staff), mobile (for
  mobile mode), calling_mode (browser/mobile), exotel_agent_id, active.
- **leads**: id, name, phone, kind (prospect/customer), status, assigned_to,
  do_not_call (bool + reason + date), extra (JSON from Excel), created_at,
  last_called_at.
- **calls**: id, lead_id, user_id, type (sales/service), caller_id, mode,
  provider_call_id, status, outcome, notes, duration_sec, recording_url,
  started_at, ended_at.
- **imports**: id, file_name, by_user, counts, created_at.
- **settings**: calling hours, sales and service caller IDs, recording on/off.

Lead statuses: New, Called (no answer), Interested, Not interested, Call back
later (with date and time), Customer, Do not call.

### 8.6 Screens

```
┌ Login ┐   ┌ My leads ────────────────────────────────┐
            │ [Search]  [Status ▾]  [Call back today]  │
            │ Ramesh K   +91 98…  New        [📞 Call] │
            │ Priya S    +91 90…  Call back  [📞 Call] │
            └──────────────────────────────────────────┘
┌ Lead detail / on-call panel ─────────────────────────┐
│ Ramesh K · +91 98… · Prospect · Sales                │
│ ● On call 02:13   [Mute] [Keypad] [Hang up]          │
│ Notes: ____________________                          │
│ Outcome: (Interested) (Not interested) (Call back ▾) │
│ History: 28 Nov · 3m · "asked for price list"        │
└──────────────────────────────────────────────────────┘
Admin only: Import · Staff · All calls (report) · Do-Not-Call list · Settings
```

Simple reports for Admin: calls per staff member per day, answered %, total talk time,
and outcomes.

### 8.7 Security

- Passwords hashed (PBKDF2 via Web Crypto). Sessions in HTTP-only, secure cookies.
- Admin creates staff accounts. There is no public sign-up.
- Exotel keys are stored as Cloudflare Worker secrets and never sent to the browser.
- Every API endpoint checks role and lead ownership.
- Login rate limiting.

### 8.8 Development without an Exotel account

A **Mock provider** pretends to place calls and sends fake status callbacks
(answered after a few seconds, then completed). This lets the whole app be built and
tested before the business signs up with Exotel. It is switched by a setting and
cannot be turned on in production by accident (production requires Exotel keys).

## 9. Left to the builder

- Exact UI styling (clean, simple, fast to use on a laptop. Not the portfolio's look.)
- Libraries within the stack (e.g. Hono for the Worker, Vite + React for the UI).
- Test setup and structure.
- Exact column-mapping UI.

## 10. To confirm with Exotel before going live (business's task)

- Browser (WebRTC) calling is included in the plan, and how agents are set up for it.
- Their NDNC/DND filtering option for sales calls. If they offer it, the app turns it on
  for Sales calls. The app's own Do-Not-Call list works either way.
- The 140-series and service ExoPhone numbers, and the "outgoing only" message for
  callbacks.
- Recording and the recording message.

## 11. Open questions for the business

1. Where should the app's code live? Recommended: a new private GitHub repository
   (e.g. `calling-app`) instead of inside the portfolio repo.
2. Is the business a bank, insurer or other finance company? (If so, service calls need a
   1600-series number.)
3. Should calls be recorded by default?
