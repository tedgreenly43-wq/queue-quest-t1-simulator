# What it can do

*Queue Quest: T1 Simulator — simulated practice. All clients, companies, credentials, and cases are fictional.*

## One queue, every tool a real Tier 1 touches

| Capability | How it works |
|---|---|
| **Priority queue** | P1 outage to P4 question, SLA timers, aging tickets, breach warnings, and a color-coded difficulty badge on every waiting case: Warm-up, Standard, or Stretch. |
| **Mixed channels** | Phone calls, email tickets, monitoring (NMS) alerts, and walk-up requests in one queue. |
| **Status-check cases** | Not every item is new. Some are existing tickets with a previous Tier 1's notes: nearly done (1–2 steps missing), wrong path (spot it and recover), misrouted (reassure, escalate, raise priority, explain to Tier 2), or already escalated (give accurate status, no false promises). |
| **Chat with client** | Back-and-forth conversation where question quality drives the caller's mood and what they reveal. |
| **Troubleshoot** | Adventure-style: state each step, get "you tried X, which made Y happen." A resolving step is notated clearly. |
| **Ticket builder** | Client info, problem description, notes, steps taken, and next steps — graded for clarity and completeness. |
| **CRM record** | Caller, company, topology, devices, printers, credentials, flags, and history for every case (below). |
| **KB + web search** | Two searches that reward precise terms and punish vague ones (below). |
| **Tier 2 — "Alex"** | Helpful but extremely busy and clipped. Alex knows only what you write; unclear explanations get pushback, and sometimes Alex is unavailable entirely. |
| **Random outage mode** | Single- or multi-client outages strike at any point, flood the queues with panicked reporters, and test call control, noise filtering, and master-ticket discipline. An outage drill button lets you practice one on demand. See [outage-mode.md](outage-mode.md). |
| **New Player Guide** | A dedicated guide tab, plus a "New to Queue Quest?" banner on the queue: quick start, Tier 1 goals, rules of engagement, case flow, every tool, the outage playbook, grading, and first-shift tips. |
| **Play/pause game clock** | The clock starts paused. SLA timers, queue waiting, outage timers, the shift countdown, and case elapsed time only age while you play — pausing or closing the page freezes everything, so stepping away never breaches an SLA. A "Reset SLA timers" button gives a clean slate. |

Tools stay separate on purpose. Chat, troubleshooting, ticket, CRM, Tier 2, KB, and web each have their own place, so the report can tell whether a weak case came from weak questions, weak steps, weak notes, or weak resource use — and so can you.

## The CRM, the searches, and the record you keep

### CRM reference for every call and email case

Each case carries a client record you work from: caller name, title, department, email, phone, extension, location, and workstation; company, site, SLA, and backup and escalation contacts; account and network flags; and the topology that matters — subnet, gateway, DNS, DHCP, ISP circuit, VLANs, devices and printers with names, IP addresses, and locations, plus device admin credentials, asset history, warranty, and previous tickets.

Records start incomplete on purpose. Most cases have required fields missing, highlighted in the queue and the CRM, and a case cannot close until you capture and save them — ask the caller for the people details; verify the technical ones in SolarWinds or Kaseya. Capturing missing data is part of the grade, because it is part of the job.

### Knowledge base search

Results generate from your exact terms. Precise searches — error text, device names, protocol names — rank current, relevant articles first. Vague searches return generic, outdated, and off-topic results, with a hint on how to refine.

### Web search

A Google-style outside-resources search with the same rules: publisher, date, and snippet on every card, a precision badge and result count, and a verify-the-date warning when you open a page. Some results are deliberately outdated or misleading, like the real web.

Every search and page open is logged with its precision for grading, so good search habits count — and vague search spam hurts.

### Archive and reports

Every closed or escalated ticket is archived with steps, outcome, transcript, linked report and score, difficulty, and channel — filterable, searchable, exportable. Test cases can be removed so practice-button tests never count against you.

### Portfolio and downloads

Seven portfolio sections in the main navigation and real downloadable files: portfolio PDF, one-page LinkedIn outline, ticket-archive export, single-case export, and a complete-package ZIP — all generated from your live data at download time. See the [walkthrough guide](walkthrough-guide.md) for what each portfolio section shows.

Also in Queue Quest: a CMDB/asset view, mid-call interruptions (second caller, manager status request, client goes silent), major-incident communication templates, post-incident notes, and a timed shift-simulation mode of back-to-back calls.
