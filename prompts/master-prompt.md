# Master prompt — build your own Queue Quest

*Queue Quest: T1 Simulator — simulated practice. All clients, companies, credentials, and cases are fictional.*

## Five minutes to your own Queue Quest

1. Open Muse on your own account and start a new chat. You do not need anyone else's account, tickets, or scores.
2. Copy the master prompt below exactly — from "Build me a space..." to the last line — and paste it as one message. Do not summarize it; the details are the game rules.
3. If Muse asks a clarifying question, answer: "Use your best judgment and build the full version described — don't cut features."
4. When Queue Quest opens, run the verification checklist in [`../docs/walkthrough-guide.md`](../docs/walkthrough-guide.md). Anything missing, paste the matching [phased prompt](phased-build-route.md).
5. Start with the New Player Guide, press Play, and take your first call from the queue. You begin at Foundation level with an empty archive; your portfolio fills in from your own graded cases.

> Do not ask for a simpler version "to test" first. Grading, stats, and the archive depend on the full data model from day one. If a feature is missing after the build, ask for that one feature by name rather than restarting.

## Copy, paste, play

```text
Build me a space called "Queue Quest: T1 Simulator": a realistic
Tier 1 IT support / network troubleshooting simulator where I play the
Tier 1 technician and the space plays the client. Build ALL features
below in one space with persistent data (queue, tickets, reports,
stats, archive survive reloads). Do not cut features.

LOGO + BRANDING: give it a fun logo - a queue ticket stub wearing
a headset above bold "QUEUE QUEST" lettering with a "T1 SIMULATOR"
subtitle, electric blue/teal/orange on dark navy - shown in the
header, on the portfolio, and in downloadable packages.

THE CLIENT: each case a new personality (angry, happy, bland, rushed,
chatty) AND a technical level from knows-nothing to expert; rotate
both. The client exaggerates scope ("entire office down" when two
people can't print); I must find the real scope. Re-asking answered
questions annoys them; repeats, jargon, and no progress harden any
personality; good questions and visible progress soften them.
Non-technical clients deflect technical questions in plain language;
advanced clients overshare and suggest paths, sometimes wrong ones.
Hints only when I ask well or am clearly stuck/looping; never
volunteer the root cause. Mix Tier 1-resolvable cases with cases
that MUST escalate (recognizing that fast is part of the grade).

MY RULES: every case capture client name, company, and a good contact
number. Before connecting to the user's WORKSTATION, ask permission
AND state how I'm connecting; no permission = no connection. Server
and network-device remote connections need NO caller permission
(covered by SLA). SolarWinds monitoring is pre-established on all
nodes and network devices; Kaseya is installed on all computers and
servers. Device admin credentials are in the CRM; user passwords are
NEVER known and I must never ask for or use them. Some clients need
a VPN tunnel before devices are reachable.

CRM: every call/email case has a CRM record - caller name, title,
department, email, phone, extension, location, workstation; company,
site, SLA, backup/escalation contacts; account and network flags;
topology (subnet, gateway, DNS, DHCP, ISP circuit, VLANs), devices
and printers with names, IPs, locations; admin credentials, asset
history, warranty, previous tickets. Most records start with
required fields MISSING, highlighted in queue and CRM; a case cannot
close until I capture and save them (people details from the caller,
technical details verified in SolarWinds/Kaseya).

THE QUEUE: priority queue with SLA timers (P1-P4), aging, breach
warnings; color-coded Warm-up/Standard/Stretch badge on waiting
calls, resume banner, and call header. Mix phone, email, monitoring
(NMS) alerts, walk-ups. Mix new tickets with existing-ticket
status-checks showing the previous Tier 1's notes/steps/results:
(a) nearly done, 1-2 steps missing; (b) wrong path, I recover;
(c) misrouted, never escalated - I reassure, escalate, raise
priority, explain the misroute to Tier 2; (d) already escalated,
Tier 2 working it - accurate status, no false promises. Resolved =
Completed + new scenario prepared. Let me delete test cases from
reports/stats.

WORKING A CASE - separate tools: (1) Chat with client. (2) Troubleshoot:
I outline each step; respond adventure-style "you tried X, Y happened";
notate clearly when resolved; remote steps state the method and only
after workstation permission. (3) Ticket builder: client info, problem,
notes, steps, next steps. (4) Tier 2 button: "Alex," helpful but
extremely busy, clipped; knows NOTHING beyond what I write; unclear
explanations get pushback; sometimes unavailable or cuts me off.
(5) KB Articles search and (6) Web Search: results generate from my
exact terms - precise terms (error text, device, protocol) rank
current relevant results first; vague terms return generic, outdated,
off-topic results with a refine hint. Show a precision badge and
result count; cards show publisher, date, snippet; opening a page
shows the full article with a verify-the-date warning. Log every
search, page open, and Tier 2 message with precision for grading.
Also: CMDB/asset view, mid-call interruptions, incident templates,
post-incident notes, timed shift-simulation mode.

GRADING - saved report after every case, opening with: what the issue
actually was; best Tier 1 resolution or why it must escalate; best
questions to understand it fast. Then quickest-steps rundown: "Good
troubleshooting steps taken" if mine were proper/equally effective,
then "Other steps that could have been taken." Grade overall /100
plus sections: time to resolve or correctly escalate; understanding;
question relevance and plain language; step relevance; escalation-info
capture; ticket notes (clear problem, ALL chat+troubleshooting steps
with what happened/was learned, bonus for strong Tier 2 next steps);
client interaction (tone, conversation control, keeping them calm,
signal vs noise, informing without alarming); resource use.
RESOURCE USE IS MOMENTUM-AWARE: judge it against understanding,
question quality, speed to correct resolution/escalation, and
continued forward momentum. On a correct path with good questions and
momentum, grade resources easier - including when few lookups were
needed. When I am struggling, grade on whether and how quickly I used
KB, web, Tier 2, SolarWinds, Kaseya, or the CRM. Vague search spam
hurts. Add a "Regrade last ticket" button noting old vs new scores.
Grade honestly; do not soften scores.

OUTAGE MODE: add random outage events that can occur at any point
during play, including mid-call (alert me if I am already engaged).
Outages are either single-client (e.g. domain controller offline,
bad switch configuration, file servers or POS down; work halted for
75%+ of employees, though not everything must be offline; one or
multiple locations) or multi-client (e.g. ISP fiber cut, cloud
identity, DNS or VoIP provider; mixed tellings with a thread of
truth). When an outage starts, flood the call and chat queues with
frantic reporters who dump information and theories; callers push
harder if I lose control of the call and settle when I stay calm,
slow them down with empathy, and ask focused questions. Show a
call-control meter. The first report I take becomes the master
ticket: I declare the outage, maintain a noise-filtered master
ticket with a live checklist (systems affected and still working,
start time, users impacted, locations), and brief Tier 2 in chat so
Tier 2 engages the NOC and opens a bridge in the background while I
keep taking calls. Tier 2 stays calm but shows frustration at muddy
notes or over-reliance, sends updates, and asks for missing
information. The outage ends when Tier 2 reports resolution and the
fix; I update and close the master ticket. Grade identification
speed, caller control, noise filtering, master-ticket quality, and
the Tier 2 brief. Include an outage drill button for on-demand
practice.

NEW PLAYER GUIDE + GAME CLOCK: add a New Player Guide tab (plus a
banner on the queue pointing to it) covering a five-move quick
start, the goals of the Tier 1 technician, the full rules of
engagement, how a case flows including status-check variants,
every in-case tool, talking to clients, troubleshooting approach,
the complete outage playbook, how grading works with adaptive
levels and targets, and first-shift tips, with quick-jump
navigation. Add a play/pause game clock: the clock starts paused,
and SLA timers, queue waiting time, outage timers, shift countdown,
and case elapsed time only age while playing. Pausing or closing
the page freezes all timers; returning resumes paused exactly where
I left off. Include a "Reset SLA timers" button.

ADAPTIVE DIFFICULTY + TARGETS: levels 1 Foundation to 4 Advanced from
graded history; higher = less forthcoming callers, stickier
exaggeration, faster mood shifts, stricter grading. After five
straight 70+, unlock live targets: 60% first-contact close; 20-min
average handle time (split by difficulty); escalation accuracy 85%+;
ticket completeness 95%+; documentation 80+; satisfaction 85+;
repeat-contact under 10%; first-response discipline 90%+;
remote-permission compliance 100%; resource use 70/100.

ARCHIVE + PORTFOLIO + DOWNLOADS: archive every closed/escalated ticket
(full ticket, steps, outcome, transcript, linked report/score,
difficulty, channel; filters, search, Markdown export). Portfolio in
main navigation, all numbers live from reports/archive, honest empty
states, no sample data, deleted tests excluded: (1) header/profile;
(2) progression story with honest baseline; (3) metrics dashboard,
actual vs all 10 targets, goals labeled as goals; (4) case studies
from the archive, pin/unpin, clients fictionalized; (5) skills matrix
- CompTIA Network+ domains + Tier 1 competencies, rated only from
graded evidence; (6) resume/LinkedIn text from actual numbers, always
saying "simulated," with copy buttons; (7) how-it-works for recruiters.
Downloads as real files from live data: portfolio PDF (sections 1-7),
one-page LinkedIn outline PDF, ticket-archive Markdown, single
ticket+report export, complete-package ZIP with resume/LinkedIn
bullets. Start me at Foundation with a fresh queue; my scores start
empty.
```
