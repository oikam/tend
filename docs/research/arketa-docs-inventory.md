# Arketa documentation inventory (read 2 Dec 2026)

**Sources.** All rows come from Arketa's official help center, `https://help.arketa.com` (paths below are relative to it; 41 pages opened). The page index is at `/llms.txt`. A legacy Intercom help center also exists at `help.sutrapro.com` (home page opened only). No third-party page was used. No public changelog was found. "Not found" means not in the pages I opened, not proof of absence. Arketa says it has "60+" transactional templates; the docs list about 40, so section A is incomplete by construction.

**Earlier notes in the repo.** `/home/user/orvys/docs/admin-ux-analysis.md` treats Arketa as the "closest modern boutique-studio IA" and marks it "hired" for: find + profile drawer, day/week calendar + roster, in-product sub requests, freeze / add credit from the drawer, recurring templates (edit one or series), Manager / Front desk / custom roles, studio dashboard, payments / payroll / bookkeeping. It says not to copy "Arketa's marketing/challenges chrome" and not to pull Arketa marketing forward. `product-spec.md` only links to that file. Nothing earlier covers notifications, segments or reports in detail.

## A. Automatic notifications to clients

General rules: every template has its own trigger, an on/off Status switch, separate Email and Text channels with separate recipients (client, instructor, staff, owner; no text to owner), editable subject/body with handlebars variables, test send, reset to default. Template editing may need enabling by support. Sent log exists. Push is **not** used for booking or reminder messages ("can only be sent by email or SMS").

| Feature | What the doc says | Source |
| --- | --- | --- |
| Booking confirmation | Separate templates for class, appointment, event, each in-person / online | `/marketing/email/transactional-setup` |
| Waitlist joined | "Class confirmation waitlist" | same |
| Waitlist promoted | "Class confirmation from the waitlist" (in-person / online) | same |
| Spot open | "Class spot open" to everyone waiting (manual mode); one-tap claim link, no login, never charges a card | `/schedule/waitlist/overview` |
| Reminders | Class, appointment, event: one send time each, 15 min to 7 days before; extra reminders need Marketing Suite automations | `/settings/communications/booking-reminders` |
| Class cancelled | Sent to clients still booked; optional note; staff choose "Refund clients" | `/schedule/classes/cancel-a-class` |
| Class changed | "Class updated" (in-person / online) | transactional-setup |
| Instructor substitution | "Substitute instructor notification"; only fires when the sub feature is used, not on a manual swap | `/marketing/automations/triggers` |
| Client cancels | Confirmation "with credit reimbursement" (class / appointment / event) | transactional-setup |
| Late cancel | "Customer late canceled their booking" confirmation | same |
| No-show | "Client no show reminder" about 1 h after class ends; timing fixed | same |
| Late-cancel / no-show fee | Policies applied daily at 12:00 ET; card charged about 2 days later, up to 3 tries in 7 days; client "receives a notification" | `/settings/booking/no-show-late-cancel` |
| Purchase confirmations | Pack, subscription, bundle, community, retail | transactional-setup |
| Receipt | Confirmation email has no amount; separate receipt email "depending on studio settings"; per-client "Email receipts" toggle | `/for-clients/account/receipts`, `/clients/account/email-preferences` |
| Payment failed | "Invoice payment failed", recurring subscriptions only; owner copied; 8 retries in 30 days, then Past Due, never auto-cancelled | `/marketing/email/failed-payment-notification` |
| Waiver | Liability waiver request (on booking / before / off); guest waiver request and reminder | booking-reminders |
| Gift cards | Purchaser and recipient emails; buyer picks delivery date; "Pack gift card received" | `/pricing/promos/gift-cards` |
| Review request | Email 15–20 min after class to checked-in clients; editable | `/marketing/reviews` |
| Birthday, first visit | "Auto Emails" (First Visit, Happy Birthday) under Settings; detail page not found | `/settings/communications/marketing-emails` |
| SMS | Global switch; covers reminders, confirmations, cancellations, waitlist; client opt-in | `/settings/communications/text-reminders` |
| Subscription edited | Explicitly **no** client notification when staff edit dates, price or credits | `/pricing/subscriptions/pause-modify-cancel` |
| Membership renewal / pause / cancel confirmation, pre-renewal notice | Not found in docs. Docs state there is no "X days before renewal" trigger | triggers page |
| Pack expiring / credits low | Not transactional; automation triggers only (section B) | triggers page |
| Welcome email | Not transactional; pre-made automation | `/marketing/automations/premade` |

## B. Marketing: campaigns and automations

| Feature | What the doc says | Source |
| --- | --- | --- |
| Acquisition triggers | New client, new lead, tag added, lifecycle stage change, upcoming birthday (day of or 1–7 days before), newsletter signup, chatbot message, form submitted | `/marketing/automations/triggers` |
| Purchase triggers | Purchased pricing option, used all credits, first subscription payment, credits running low (threshold), package expiring in X days, subscription cancels in X days, cancelled / expired subscription | same |
| Booking triggers | First class booked, first appointment, checked into first class, checked into class, class booked, 1 h before class, before booking starts, checked out of appointment | same |
| Milestones | Class count milestone, per location or all locations | same |
| Win-back | No purchases / no bookings / neither in X days; re-enrol only after return plus 15 days | same |
| Trigger filters | Home location, class location, tags, lifecycle stage, source, has membership or pack; is / is not; all must match | same |
| Actions | Email, SMS, task for staff, add / remove tag, time delay (max 30 days each), conditional (same rules as segments) | `/marketing/automations/actions` |
| Push or promo code as automation action | Not found in docs | — |
| Abandoned cart | Not found in docs | — |
| Templates | Playbooks: welcome series, new member welcome, intro offer to membership, Google review ask, first-class follow-up, 10/25/50/100 milestones, cancellation flow; quick templates incl. pack renewal reminder, "We miss you", speed to lead | `/marketing/automations/premade` |
| Goals | Purchases or Books; client exits on goal; per-step delivered / opened / clicks | `/marketing/automations/goals` |
| Broadcasts | One-off email, SMS, push; audience = all, tag, predefined or custom segment; schedule; draft, duplicate | `/marketing/broadcasts/email-broadcast`, `/marketing/broadcasts/push-notification` |
| Editor | Visual builder with brand, starters, schedule blocks; classic drag-and-drop, plain text, HTML | email-broadcast |
| AI | Beta: describe a broadcast, AI drafts audience, subject, email and goal; edits by chat; can create a segment; checks 11 best practices; never sends alone. "Arketa Agent", AI chatbot, Front Desk AI pages exist (not opened) | `/marketing/broadcasts/ai-broadcast` |
| Statistics | Email: sent, opened, clicked, converted, conversion value, per-recipient status. SMS: delivered, failed, replied, opted out, converted | `/marketing/broadcasts/broadcast-results` |
| Consent | Unsubscribe link added automatically; marketing opt-in at signup; suppression list; per-client toggles for marketing email / text / push and transactional email / text; marketing SMS opt-in separate from transactional | `/clients/account/email-preferences`, actions page |

## C. Segmentation, audiences, tags

| Feature | What the doc says | Source |
| --- | --- | --- |
| Segments | Dynamic, saved, refresh about hourly; audience locked at send time | `/marketing/segments/segments` |
| Criteria | Client attribute (created date, last visit, opt-in), custom fields, tags, pricing option (active / expired / never; type; intro offer), booked / cancelled / attended / watched counts with relative or absolute dates, email delivered / opened / clicked / bounced | same |
| Event attributes | Service name, location, instructor, pricing option, class date | same |
| Logic | AND / OR per nested group | same |
| Built-in segments | No purchases or reservations, Intro Offer, First class booked, Bought membership last 7 days, Active Member, Member, Retention (expiring in 7 days) | same |
| Client Views | Saved filtered lists with chosen columns, inline edit, enrol whole view into an automation | same |
| Use as audience | Broadcasts: yes. Automations: via conditionals and Client View enrolment | same |
| Tags | Staff-only; bulk add / remove; gate class booking; trigger and filter automations; added by automation; optional on check-in roster | `/clients/profiles/tags` |
| Lifecycle stages | Used as trigger and filter (page not opened) | triggers page |
| Client list export | Not found in pages opened | — |

## D. Reporting and analytics

| Feature | What the doc says | Source |
| --- | --- | --- |
| Dashboards | Business, Sales, Subscriptions, Bookings & Visits; filters for date range, interval, location | `/reporting/dashboard` |
| Revenue | Total vs net sales; by category, pricing option, revenue category, location, payment type; deferred revenue | dashboard, `/reporting/available-reports` |
| Sales reports | All / successful / failed / refunded / disputed payments, by seller, by class, class category, service type, tips, expired packages, credit balances | available-reports |
| Attendance | Client Attendance, Visit Averages, Classes Offered, Attendance Analysis grouped by instructor, service type, day, time, location, pricing option | `/reporting/bookings/attendance` |
| Fill rate | Not found as a named metric | — |
| Per instructor | Attendance Analysis by instructor with First Timer Retention; Retention report filter; an instructor dashboard is referenced in FAQ titles only | `/reporting/clients/retention` |
| Retention | Retention report (period 7–365 days, new vs repeat clients, rate) | same |
| New vs returning | Client's First Visit, First Time Members, new / repeat split | available-reports |
| Intro offers | Sales, Conversion, Expired, Active | same |
| Late cancel / no-show | Report with charge and waive actions | `/reporting/bookings/late-cancel-no-show` |
| Memberships | All, Active, Paused, Cancelled, Trials, Past Due, Renewals, To Cancel | available-reports |
| Payouts, accounting | Balance Summary, payout reports, reconciliation guidance; Arketa Accounting add-on (bank feeds, P&L) | `/payments/payouts/accounting` |
| Accounting-software export | Not found; advice is to export reports for the accountant | same |
| Instructor payroll | Export XLSX / PDF by date, location, instructor; base rate, per-head bonus, revenue share, min / max, commissions | `/team/payroll/export-report` |
| Period comparison | Not found as a feature; month-over-month done by eye | retention page |
| Exports | CSV, XLSX, PDF | available-reports |

## E. Client requests

| Request | In docs? | Client self-serve? | Source |
| --- | --- | --- | --- |
| Pause membership | Yes: indefinite, N cycles, or until date; hold fee; block or allow access; credits during pause optional | Not found; client page says "ask your studio" | `/pricing/subscriptions/pause-modify-cancel`, `/for-clients/account/cancel-subscription` |
| Cancel membership | Yes: immediately, end of period, custom date, after 1–12 cycles; commitment periods | Yes if "Allows cancellation online" is on, per membership, with notice period in days | `/pricing/subscriptions/self-cancel` |
| Extend pack expiry | Yes: "Edit purchase" changes credits remaining or expiration | No | `/clients/account/edit-package` |
| Return a credit | Yes: "Return credit to client" on cancel; Edit purchase; courtesy credit via private pack | Automatic only when cancelling in time | `/schedule/checkin/late-cancel-no-show`, `/clients/account/credits` |
| Waive late-cancel fee | Yes, from the report | No | late-cancel report |
| Transfer pack or membership | Memberships "can't be transferred"; cancel and resell. Pack transfer not found | No | pause-modify-cancel |
| Guest / bring a friend | Guest passes per billing cycle, guest use of own credits, guest visit limit, guest waiver | Yes, if "book for a guest" is enabled | `/pricing/subscriptions/guest-passes` |
| Gift cards | Amount cards, pack gift cards, gift a pack at checkout, physical codes; default 5-year expiry | Yes, buy and redeem at checkout | `/pricing/promos/gift-cards` |
| Account credit | Monetary balance, staff adjust with note, negative balance, "Pay with account" | Client can apply at checkout | `/clients/account/credits` |
| Family accounts | Linked members, shared pricing options, placeholder accounts for children, parent signs waiver | Yes on site and app (not on "new client site") | `/clients/profiles/family-sharing` |
| Company invoices | Custom invoices for "corporate packages", emailed pay link or card on file, due date, statuses. Company billing details or VAT fields not found | No | `/pricing/types/invoice` |

## What Arketa has that a simple replacement often lacks

- A per-message library where each trigger has its own template, switch, channel and recipient list, plus a sent log.
- Distinct messages for waitlist joined, spot open and promoted, with a no-login claim link.
- Fee automation for late cancel and no-show, with charge retries and a charge / waive work queue.
- Dunning: 8 payment retries, Past Due state, optional booking block, never auto-cancel.
- Automation triggers for credits low, pack expiring, inactivity, milestones and birthday, with staff tasks as an action.
- Goals with conversion attribution on broadcasts and automations.
- Segment builder with counted events, time windows and nested AND / OR; saved Client Views.
- Granular consent: six per-client channel toggles, separating marketing from transactional.
- Pause options: hold fee, access blocking, automatic compensation of unused paid days.
- Self-cancel with a notice period per membership.
- Guest passes with a per-guest visit limit; family sharing with child placeholder accounts.
- Intro-offer conversion, retention and deferred-revenue reports; payroll export with bonus and revenue-share rules.
