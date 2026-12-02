# Agent layer: AI-native on top of the baseline

**Status:** two options kept open, no choice made · **Date:** 2026-12-02 (first version 2026-12-01)
**Baseline:** `docs/features.md` and rows 1 to 8 of the design canvas. Nothing there is changed by this document.
**Canvas:** row 10 (option B, current) and row 9 (first attempt, replaced), https://claude.ai/artifact/D3uGzGLt9KQJD98PM9vMvh (version 133)

## 0. Two options, kept live (2 December 2026)

Albert judged the first agent layer (row 9, sections 3 onward below) clunky. Both options stay drawn until he chooses.

| | Option A: AI bolted in | Option B: AI native |
|---|---|---|
| Canvas | Rows 1 to 8 | Row 10 |
| Who does the work | Staff, on classic screens | Tend, which brings staff what needs a person |
| Where the AI is | An assistant inside the inbox and the email designer | One input on Today and a side panel on every page |
| Extra screens | None | Today, the side panel, one instructions page |
| Shared | Same sidebar, same pages, same studio settings | Same |

### Why row 9 was clunky

- **Sized for the wrong volume.** TUBA gets about 40 to 60 customer requests a month, about two a day (`email-scope-analysis`, 28 November). Row 9 had a queue with tabs and filters, plus four pages (approvals, autonomy, rulebook, activity).
- **Rules shown as code.** Rule ids (P-1, C-3) and when / then / unless blocks. TUBA's real rules are judgment: 17 of 19 requests for more time were granted "exceptionally, as it is the first time".
- **A second product beside the first.** Its own sidebar and pages, so staff had to choose where to work.

### What option B takes from other products

Sources are listed in [`ai-native-ux-research.md`](ai-native-ux-research.md) (official help pages of ChatGPT, Claude, Grok, Lovable, Intercom Fin, Shopify Sidekick, Linear, opened 2 December 2026).

| Pattern | Seen in | In option B |
|---|---|---|
| One input, no mode to choose | Claude, ChatGPT, Sidekick | One box on Today; the same box in a side panel on every page |
| The AI lives inside the workbench and knows the page | Sidekick, Fin, Linear | Ask from the member page (10.3) |
| The result is the real object, changes highlighted | Sidekick, Claude artifacts | The pack or subscription with new values in purple |
| Approval inline, two or three choices | Claude, ChatGPT, Grok | Send, Change, and a "more" menu on the item itself |
| Progress folded to one line | ChatGPT, Lovable, Fin | "Checked 3 things" |
| Change by telling it, or edit directly | Fin, Claude, Lovable | 10.2 |
| Gate by what cannot be undone | Lovable, Claude | Refunds, health, complaints, access, refusals always come to a person |
| Rules as plain sentences | Fin, Sidekick, Linear | One instructions page (10.5), replaces the rulebook and autonomy pages |
| No separate log page | (inference from the six products) | "Done for you today" on Today, with undo |

### Boards in row 10

10.1 Today · 10.2 changing a proposal · 10.3 asking from the member page (desk and phone) · 10.4 done for you, with undo · 10.5 instructions in plain sentences · 10.6 the owner's phone · 10.7 sidebar (baseline plus Today).

Not drawn yet in option B: the pause with a doctor's note, teacher pay review, a teacher ill, a question about the studio answered with a chart, and what staff see when Tend is paused.

---

The sections below describe the first attempt (row 9). The jobs table in section 2 and the risks in section 6 still apply to option B.

## 1. Definition

The agent does the work and staff supervise. Screens exist mainly to review, approve and handle exceptions.

Three autonomy levels per job:

| Level | Meaning |
|---|---|
| Suggest | The agent proposes with its reasoning. A person does the work. |
| Act with approval | The agent prepares the whole action and the reply. A person approves, edits or rejects in one click. |
| Act alone | The agent acts inside a written rule, logs it, and it can be undone for 24 hours. |

## 2. Jobs, agent role and starting level

Jobs J1 to J8 are from the Orvys jobs map (`orvys/docs/admin-ux-analysis.md`). J9 to J11 were added during the redesign.

| Job | What the agent does | Starting level | What stays with a person |
|---|---|---|---|
| J1 Progress a person in front of me | Prepares the member's situation and the likely next step (pass ending, unpaid invoice, class to book) | Suggest | The conversation and the sale. A person is at the desk, so the agent assists. |
| J2 Get the next class out the door | Reminders, waitlist promotion, no-show made final after the delay, penalties applied by rule | Act alone | Roll call, and correcting a wrong absence |
| J3 Cover a class | Finds teachers trained for the class type, asks them, proposes the swap, tells members, payroll follows | Search: act alone. Swap: act with approval | Approving the swap; choosing when nobody says yes |
| J4 Resolve a membership request | Reads the request on any channel, applies the rules, acts or proposes, replies on the same channel | By request type, see section 4 | Refunds, exceptions, health, complaints |
| J5 Put a class on the timetable | Proposes changes from fill and waitlist data | Suggest | Creating and changing classes |
| J6 Grant access to a human | Flags unused accounts | A person only | Everything. Access is a security decision. |
| J7 See what needs me this morning | Replaced by the approval queue: the agent brings the items, sorted | Act alone | Reading and deciding |
| J8 Close money and pay teachers | Prepares payroll, invoices and the accountant export; retries and reminds on failed payments | Prepare: act alone. Send and pay: act with approval | Approving the run; refunds |
| J9 Decide what is sold (catalog) | Proposes price or offer changes with the numbers | Suggest | All catalog changes |
| J10 Keep members coming (marketing) | Drafts the email and the group for members who drift away; automations run by themselves | Act with approval | Approving each send |
| J11 Understand the studio's health | Turns report findings into proposals in the queue | Suggest | Deciding |

## 3. Screens

| Screen | Change | Type |
|---|---|---|
| Approvals (9.1) | The core screen: what waits for a person, with reasoning, and what the agent did alone | Addition |
| One request, intake to resolution (9.2) | The inbox conversation with every agent step and the rules it applied | Duplicated screen with agent layer (from 3.3) |
| Autonomy (9.3) | Level and limits per job, record of the last 30 days, pause the agent | Addition |
| Rulebook (9.4) | Every rule as when / then / unless, with an id, and a way to try a case | Addition |
| Activity (9.5) | One log of agent and staff actions, with the rule, the approver and undo | Addition |
| Sidebar, agent version (9.6) | Approvals first; agent status; classic pages still reachable | Duplicated screen (from the shared sidebar) |

Baseline screens that become review screens when the agent layer is on: inbox, failed payments, payroll, reports overview, members to contact, classes to review, online orders.

Baseline screens that stop being used day to day, but stay as the manual path: notifications (the queue replaces the bell), log a request (the agent logs desk and phone notes), saved replies (they become tone examples for the agent).

Still needed and not drawn: phone intake (call or voicemail to text), desk intake (staff speak or type one line and the agent files it), the substitution proposal in detail, the payroll and accountant pack, the performance proposal, and the queue on a phone.

## 4. Member requests, from intake to resolution

Eight stages, shown on 9.2: received, who it is, what she wants, the rules, decision, action, reply, closed.

| Stage | What happens | If it fails |
|---|---|---|
| Received | Email, WhatsApp, Instagram and Messenger arrive by themselves; phone as text; desk as a one-line note by staff | — |
| Who it is | Matched by address, number or handle | The agent asks her who she is, once, then hands over |
| What she wants | One or several requests, dates, the class meant | The agent asks one clarifying question, then hands over |
| The rules | Each rule that applies is listed with its id and pass or fail | A rule that is missing sends the request to a person and is reported as a gap |
| Decision | Act alone, ask a person, or hand over | — |
| Action | The same action staff would take, logged | Any error stops the chain and hands over |
| Reply | On the channel she used, in her language | — |
| Closed | Logged with rules, approver and undo | — |

Three cases:

| Request | Agent acts alone when | Asks a person when | Hands over when |
|---|---|---|---|
| Pause | Inside the allowance, no overdue payment, dates valid | Overdue payment, allowance exceeded, medical reason | Complaint attached |
| Cancel | Never at the start. The member can do it herself in the app. | Always: applies the notice, offers a pause or a smaller plan first | Dispute about the commitment |
| Lost credit | The studio was at fault (class cancelled, booking error) | First exception in 90 days with a reason given | Second request inside 90 days is refused; the refusal itself is approved by a person at the start |

## 5. Where the baseline is AI-enabled, not AI-native

| Baseline design | Why it is AI-enabled | Option proposed |
|---|---|---|
| Inbox assistant drafts and suggests; staff press every button | The person still executes each step | Keep it as the manual path. With the layer on, routine requests never reach the inbox as work. |
| A fixed line: the assistant never acts on pauses, cancellations or money | Contradicts "act alone inside a rule" for the most frequent request | Replace the fixed line with a level per job. Only refunds, access, health and complaints stay locked. This is the one real conflict; it needs a decision. |
| Rules written as settings and help text | The agent cannot cite or explain them | The rulebook: the same settings, each with an id. Settings pages stay as the way to change values. |
| Staff type a reason for every action | Made for people doing the work | The agent's reason is the rule. A person types a reason only when overriding. |
| Notifications bell | Staff must go and look | The approval queue brings items with the action attached |
| Reports the manager reads and interprets | Insight without action | Findings arrive as proposals; the reports stay for when she wants to look |
| Teacher cover in one tap | Staff still find the substitute | The agent finds and asks; staff approve the swap |
| Email assistant in the designer | A chat that helps write | Kept. The agent-native part is the proposal "these 14 members are drifting: send this email?" |

## 6. Risks to decide on

- **The product must still work with the agent off.** A wrong pause, a failed model call or a provider outage cannot stop a studio from operating. The classic back office stays complete; the agent is the default path, not the only one. This is a deliberate limit on "it should feel broken without it".
- **Wrong actions on money.** Starting levels keep refunds, cancellations and exceptions behind approval. Levels rise per job on the record shown in Autonomy.
- **Automated decisions about people.** Refusing a request or applying a fee without a person may fall under data-protection rules on automated decisions. Not checked; to confirm with a lawyer.
- **Channels.** WhatsApp and Meta need business accounts and approval; phone needs speech to text. None of this exists yet.
- **Scope.** The original gate was "TUBA leaves BSport". The agent layer is a second product on top. It should be built after the baseline runs, job by job, starting with member requests.
