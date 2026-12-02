# Coverage audit of the baseline (non-AI) design

**Date:** 2026-12-02 · **Scope:** canvas rows 1 to 8 (version 134), read board by board.
**Compared with:** TUBA's 2026 customer mail (152 threads, analysis of 28 November), BSport's help center and Arketa's help center (both read 2 December; inventories in `docs/research/`).

## 1. Member requests (17 types from TUBA's mail)

12 are fully handled, 5 partly, none is unhandled.

| # | Request | Verdict | What is missing |
|---|---|---|---|
| U1 | Cancel a subscription | Partly | The staff window offers "end of paid period" or "today"; it does not apply the 30-day notice that the member app applies. No cancel on a chosen future date. |
| U2 | More time on a pack | Covered | To confirm: works on a pack that has already ended; the window does not show earlier extensions. |
| U3 | Credit back or fee waived | Covered | — |
| U4 | Pause | Partly | The staff window does not show the allowance used; no explicit path for a medical pause beyond the allowance. |
| U5 | Booking by mistake | Covered | — |
| U6 | Move or cancel a booking | Covered | Staff and member app. |
| U7 | Gifts | Partly | Gift cards as balance are there. Moving a pass to another member is not. |
| U8 | Bring a guest | Covered | — |
| U9 | Goodwill | Covered | Balance gesture. |
| U10 | Questions before joining | Covered | — |
| U11 | Bought twice | Covered | Warning plus refund. |
| U12 | Change plan | Partly | One member: yes. Moving a group of subscribers from an old plan to a new one: no. |
| U13 | Billing questions | Partly | No invoice made out to a company. |
| U14 | Proof for the reduced plan | Covered | — |
| U15 | Attendance marked wrong | Covered | — |
| U16 | Account and app | Covered | Merge. A second email address on one member is not drawn. |
| U17 | Waitlist | Covered | The rule for when a waitlisted booking takes its credit is still unwritten. |

Inbox: saving an attachment a member sent (certificate, ID) to her documents is not drawn.

Inconsistent example values between boards, to align: free-cancel deadline (12 h on the staff window, 6 h in the app; TUBA uses 6 h), pause allowance (2 months in the app; TUBA uses 4 weeks), penalty count (third incident on the board; TUBA charges the second).

## 2. Emails members receive

Settings › Messages lists 12. BSport has 63 in 11 groups; Arketa documents about 40.

Missing, by evidence:

| Missing email | Evidence |
|---|---|
| "You were marked absent" with the delay to object | Decided on 28 November, drawn in settings, not in the Messages list. BSport sends it. |
| Late cancel recorded; fee charged; subscription blocked | 19 TUBA threads; 11 were replies to such notices. BSport has 4 penalty messages. |
| Confirmation of pause, resume, cancel, plan change, more time, credit back, refund | Each window has "Email her", but no wording to edit in Messages. |
| Waitlist: joined; spot offered and waiting for her answer | BSport 6 waitlist messages; Arketa 3. |
| Gift card: to the buyer and to the receiver | BSport 2; Arketa 2. |
| Friend invited to a class, with the waiver | Arketa guest waiver request and reminder. |
| Proof approved or refused | Our own "needs approval" flow. |
| Card about to expire | BSport: two reminders, 30 and 5 days. |
| Teacher changed on a class | Arketa "Substitute instructor notification". To confirm whether "Class cancelled or moved" covers it. |
| Messages to teachers and staff | None drawn. |

Also missing around the emails: a log of what was sent to whom; a copy to the studio; an on/off switch shown per message; wording per language (English and French); push notifications, although a native app is decided; an operational email to all members that ignores the marketing opt-out (TUBA wrote about 70 one-to-one notes in March when plans changed; BSport calls this "Essential updates").

## 3. Marketing automations

Eight are drawn (welcome, after first class, intro offer ending, pass almost used, we miss you, come back, milestones, birthday), each with a start condition, filters, steps, waits, a stop condition and results in bookings or purchases. TUBA uses two workflows in BSport today, so this already exceeds current use.

Missing against BSport and Arketa: abandoned purchase, registered but never bought, subscription cancelled, a promotion code as a step, a task for staff as a step. The builder for a new automation from scratch is not drawn.

## 4. Audiences

This is the weakest area. An email can go to five fixed groups or hand-picked members. The Members list has six fixed filters. There are no filters to combine, no saved groups and no member tags.

BSport: saved segments with combinable filters (profile, pass, bookings, purchases), five ready-made ones, used for campaigns and automations. Arketa: the same with and / or, plus saved client views.

## 5. Reports

Covered: overview with comparison to last month and last year; revenue by product; fill by class type, teacher, day and time; classes to review; subscribers new, cancelled, paused; first visit to regular; who stays by joining month; members to contact; unused credits and balances; payments, invoices, failed payments, payouts, gift cards; teacher pay.

Missing against BSport and Arketa: tax by rate for the accountant; a free date range (only a month picker); late cancels and no-shows per member; reasons for leaving (collected in the app, shown nowhere); demand on the waitlist; promotion code use; new against returning visits; revenue per class or teacher.

Not known: which figures TUBA's manager and accountant actually use today. That decides which of these matter.
