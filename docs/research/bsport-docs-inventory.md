# bsport documented features: notifications, marketing, segments, reporting

Source: bsport help center (official), read 2 Dec 2026. No third-party pages used. `HC/` = `https://intercom.help/bsport-helpcenter/en/articles/`. "Title only" = the article exists in a collection index I opened, but I did not open the article. bsport.io product pages were not opened.

## 0. What the local inventory already says (`/home/user/orvys/docs/bsport-inventory.md`)

- **A.** 63 transactional messages in 11 groups: Client sign-up 6, Bookings 11, Classes 4, Appointments 8, Recurring appointments 2, Penalties 4, Gift cards 2, Waitlists 6, Subscriptions 13, Billing 5, Referral 2. No-show is marked a set time after attendance, "with a warning email first". Notifications can be attached to a subscription. Message names are not listed.
- **B.** Marketing menu: Promotions (codes, % or amount), Auto-messages, Segments, Templates (by category), Smartfill (beta), Audience (workflows with priority order). Studio uses two Audience workflows; auto-messages and Smartfill unused; Inbox locked by plan.
- **C.** "Prebuilt and custom segments"; tags as the eligibility tool. No filter list.
- **D.** 8 Insights (acquisition and conversion, client retention, memberships, bookings and demand, scheduling, financial cockpit, passes, aggregators); 30+ classic reports by family; a self-built Dashboard; Home metrics against previous period; payroll run with export.

## A. Automatic notifications

| Feature | What the doc says | Source |
|---|---|---|
| Transactional messages | Settings > Transactional Messages, by category (example: Bookings). Per message: choose your own email template, tick "Receive a copy of the email", preview. Classic: "Configure" shows which emails are active (checked) or inactive (unchecked), so they can be switched off individually. Classic categories shown: Booking, Waiting List, Appointments, Subscriptions, Member Signup, Session. | HC/3815117, HC/4410404 |
| Full list of the 63 messages and triggers | **Not found in docs.** Only screenshots; no text list. Named in text: "Client double opt-in confirmation" (Client sign-up). | HC/15136870 |
| Sender / reply-to | Sender address is separate from the studio address that receives copies. Reply-to behaviour: **not found in docs.** Own-domain sending needs SendGrid DNS records (3 CNAME + DMARC TXT), verified by bsport. | HC/4410404, HC/14688503 |
| Transactional vs consent | Booking confirmations, invoices, cancellations are sent through a dedicated channel and still delivered to members who unsubscribed from marketing. | HC/14685857 |
| Auto-messages (configurable) | Marketing > Auto-Messages. Trigger types: Group class, Workshop, Venue, Location, Appointment, Class pass, Appointment pass, Subscription, Birthday. Channels: email (template) and/or push. No SMS here. On/off toggle, edit, delete. Include or exclude a segment. | HC/5220157 |
| Booking / class auto-message | Sent when client makes a booking or a cancellation; when marked present or absent; for any booking or when reaching a specific number of bookings; before or after the class with a chosen interval. Classic adds: cancellation refunded vs cancellation after deadline; every time or on the Xth. This is how a class reminder, a post-first-class or post-trial email is built. | HC/4410404, HC/5220157 |
| Pass auto-message | Triggers: N credits left, N days before expiry, expired. For chosen passes or all passes. Option not to send when the pass comes from a subscription. Classic shows per-notification statistics. | HC/9557795, HC/6492337 |
| Subscription auto-message | Triggers: first subscription created, first subscription billed, end of subscription; before or after, with interval. | HC/6492337 |
| Card expiry reminders | Two emails before the card used for a membership or instalment plan expires; defaults 30 and 5 days, configurable. Second is skipped if the card was updated. One per subscription. Needs the transactional message active. | HC/9188712 |
| No-show warning | After roll call is validated, an email tells the member they were marked absent, sent after a set delay and before the status becomes final. Final-status delay is a second setting. | HC/7262426 |
| Penalties | Unlimited passes only. Late cancellation and frequent no-show: N incidents within N days, then block the pass N days or charge a fee. Fee charged on a daily cycle to the saved method, retried automatically unless the method is invalid; VAT inherited from the pass. Penalty email wording: **not found** (local file counts 4 penalty messages). | HC/4668093, HC/7262426 |
| Waitlist | First in line (one notified at a time) or First to respond (all notified). Auto-book with credit deduction; stop auto-booking N minutes before class, then the client gets a notification to confirm. Reminders with fixed or adaptive response window (15 min minimum); removal after N missed offers; position shown. Channel and text of the notices: **not found.** | HC/16096632 |
| Failed payment | Smart Retries, 0 to 5 attempts; option to deactivate the subscription or cancel bookings. Member-facing failed-payment email: **not found** in opened pages. | HC/5271062 |
| Double opt-in email | Sent once, link never expires, must stay neutral. Logs email, IP, timestamp for request and confirmation. On by default for German studios, on request elsewhere. | HC/15136870 |
| Staff manual sends | SMS from Inbox (160 characters, 70 with emoji); classic: SMS to a class's attendees. SMS is a paid add-on tied to push and Inbox. | HC/4539387 |
| Substitution, class changed, welcome, password reset, gift card, renewal, pause/resume, review request | **Not found** as text in opened pages. Category counts exist locally only. | n/a |

## B. Marketing: campaigns and automations

| Feature | What the doc says | Source |
|---|---|---|
| Campaigns | Sent to a segment. Channels: email, SMS, push, pop-up (pop-up not for prebuilt segments). Send now or schedule. Email editor opens in the flow; start from a template or scratch; save as campaign-only, new template, or update template. | HC/16098061 |
| Two email types | "Marketing communications" (opted-in only, default) and "Essential updates" (every client with a valid email, including opted-out). Essential needs a confirmation tick at review; campaigns only, not automations; bsport may withdraw access if misused. | HC/17639914 |
| Campaign statistics | Recipients, opens, clicks. No business-outcome metrics (rebooking, reactivation) and no retargeting of non-openers. Classic: xlsx export with per-recipient opens, clicked links, emails per member, pop-up, push and SMS sheets. | HC/16098061, HC/3719233 |
| Segment automations | Run every 24 hours, custom segments only. Automated message on enter or leave a segment: email, SMS or push; cap of 1, 2 or 3 sends per entry; two per channel per segment. Trigger count shown. | HC/16098105 |
| Tag rules | Add a tag on enter, match (kept in sync, removed when no longer matching) or leave. Maximum 10 rules in total. No conflict warning. | HC/16098105 |
| Journeys / Audience (paid add-on) | Multi-step branching workflows, updated hourly. Entry: up to 5 triggers (event, segment, or event plus segment). Events: purchase (pass, appointment pass, shop item, gift card); booking (group class, attendance update, appointment, appointment cancellation); basket (add to basket, paid basket); invoice created; subscription (creation, pause, stop, renewal). Delay steps in days. Actions per step: email, template email, SMS, push, tag (and remove tag). Successful and unsuccessful exits, with a day limit. Re-entry optional. A client is in one journey at a time, by priority order. | HC/8650458, HC/16818471 |
| Documented recipes | Registered never purchased; intro offer used, no second purchase; abandoned basket (1 to 2 hour delay); pass expired and inactive 30 days; frequent attendee to subscription; outstanding balance; new-subscriber onboarding. | HC/16818471 |
| Promo codes in automation | No "send offer" action. Pattern: create tag and tag-restricted promo code first, add tag in the journey, remove it at the end. | HC/16818471 |
| Consent | Unsubscribed members are excluded automatically from campaigns and marketing notifications; must re-enable themselves. Bounced addresses go on a suppression list. Separate email and SMS consent on the profile. Recipient count is an estimate. | HC/14685857, HC/16098039 |
| Templates, HTML import/export, variables, Smartfill, discount codes, vouchers | Title only. | collections 3868518, 3868534 |

## C. Segmentation

| Feature | What the doc says | Source |
|---|---|---|
| Custom segments | Named, saved, duplicable. Filters combine with AND only; **no OR**. Reliable with 2 to 3 filters; 4 or more can be slow or fail. No folders. | HC/16098114, HC/16098130 |
| Member filters | Profile status, account balance, registration date, gender, tags (has / has not), password set, waiver accepted, age, form completed, marketing consent (SMS, email), internal notes, shared packages, phone provided, terms accepted, referrals made, referred by. | HC/16098130 |
| Package filters | Class package and appointment package (has / has not; purchase date, expiry date, remaining credits); number of valid packages. No dedicated subscription filter (workaround through valid packages). | HC/16098130 |
| Booking filters | Booking milestone (Nth session); total class bookings (refinable by activity, period, attendance, pass); last booking date with no future booking; total appointment bookings. | HC/16098130, HC/16818471 |
| Purchase filters | Total amount spent, abandoned cart value, payment method saved, first purchase made. | HC/16098130 |
| Teacher, venue, birthday month | **Not found** in the new filter list (classic "List of filters" and the "level" filter: title only). | n/a |
| Prebuilt segments | Read-only, refreshed daily: Customers, Active clients, Trials to convert (shows Purchased / Booked / Attended), Clients to motivate, Clients to keep. Last two are AI-based on each client's own rhythm and need the Engage plan. | HC/16098039 |
| Uses | Campaign audience, automation trigger, journey entry or exit, include/exclude on auto-messages. | HC/16098114, HC/5220157 |
| Export of a segment | **Not found** in opened pages ("Export the list of members subscribed to your Newsletter": title only). | n/a |

## D. Reporting

| Feature | What the doc says | Source |
|---|---|---|
| Report mechanics | Every report: reporting period, 4 KPI boxes with % against previous period, sortable rows, Filters, Columns, Group By (several dimensions; date by day/week/month/quarter/year), Download as Excel, CSV or PDF of the current view. Hourly refresh. Whole company, no per-venue restriction. | HC/17053423 |
| Report list | Access Control, Bookings, Carts, Services, Clients, Client Referrals, Expenses, Invoices, Memberships, Passes, Payments, Purchases (each title only). Saved views exist (title only). | collection 19685254 |
| Financial Cockpit | Tabs: Overview, Products, Tax, Payments, Payouts, Debt, Billing Locations. Gross sales, revenue, amount collected, number of sales, tax billed/collected; sales funnel; exportable sales report by product or product type; sales forecast (needs 12 months) with secured revenue; sales-to-payment reconciliation; payment method breakdown; payout status, fees, next payout estimate; client debt = unpaid invoices minus balance. Invoice-based, with a cash view. | HC/15948528 |
| Scheduling | Sessions, bookings, fill rate, occupancy rate, earned revenue, missed revenue opportunity; first vs returning visits; no-shows; free vs charged cancellations; weekday by start-time grid; top and bottom classes or categories; filter by teacher; at-risk views (low-fill upcoming, high no-show, cancelled sessions). | HC/14110017 |
| Bookings and Demand | By source, pass, type, charged vs free; upcoming first visits; cancellation reasons; booking and cancellation lead time; clients with most cancellations and no-shows; waitlist conversion by category, session, teacher. | HC/14345913 |
| Acquisition and Conversion | Cohort by first purchase: first-time clients, converted (second purchase), conversion rate, days to convert; funnel Purchased > Booked > Attended > Converted; by offer; expiring and expired trial lists. | HC/13438076 |
| Client Retention | Active, new, inactive, churned (2 months 15 days after last pass expiry), reactivated, growth, revenue per client, lifetime, churn and retention rate; cohort table (bookings or passes); top clients with favourite teacher and class; ML churn-risk score, daily. | HC/14472190 |
| Subscriptions | Active, new, churned, paused in period; MRR, new/churned/paused MRR, forecast; waterfall; billed revenue by invoice status; point-in-time lists of active, paused, ending in 30 days. | HC/12606250 |
| Teacher payroll, accounting-software export, Passes insight, Aggregators | Title only (payroll: local inventory). | collections 3868535, 3868534 |

## Things a replacement most often forgets

1. Two classes of bulk email: an operational one that ignores marketing opt-out, with a guard against misuse.
2. Transactional mail on a separate channel that survives unsubscribe, plus per-message on/off and "send studio a copy".
3. A no-show warning email with a correction window before the status and the penalty become final.
4. Card-expiry reminders (two, configurable days) for recurring billing.
5. Pass reminders that skip passes delivered by a subscription.
6. Waitlist offer windows, strikes, and the cut-off after which auto-booking becomes a confirm request.
7. Separate SMS and email consent, a suppression list, and recipient counts that differ from segment size.
8. Send caps per segment entry, and one-journey-at-a-time priority.
9. Tag-restricted promo codes, with tag removal at the end.
10. Fill rate (bookings) versus occupancy rate (attendance), and charged versus free cancellations.
11. Explicit churn and inactive definitions, and cohort-based trial conversion.
12. Sales versus payments reconciliation (gift cards, account balance, unpaid), and payout tracking.
13. Every report downloadable as the filtered, grouped view, with comparison to the previous period.
