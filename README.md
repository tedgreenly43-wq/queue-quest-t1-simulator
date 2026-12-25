<p align="center">
  <img src="assets/queue-quest-logo.png" alt="Queue Quest: T1 Simulator logo — a queue ticket stub wearing a headset" width="360">
</p>

<h1 align="center">Queue Quest: T1 Simulator</h1>

<p align="center"><strong>A flight simulator for the help desk.</strong></p>

<p align="center">
  <em>Simulated practice project — all clients, companies, credentials, and cases are fictional.</em>
</p>

---

## The 30-second version

You play the Tier 1 technician. Queue Quest plays the client — with a personality, a technical level, and an exaggerated version of the problem. You work a priority queue of calls, emails, monitoring alerts, and walk-ups using a CRM record, a knowledge base, a web search, monitoring and remote tools, and a busy Tier 2 colleague. Random outages can flood the queue mid-shift; a New Player Guide teaches the rules, and SLA timers only age while you play. Every case ends in a saved, honestly graded report. Your archive, metrics, case studies, and LinkedIn-ready portfolio are computed live from those reports — never from sample data.

**Practice** scope-checking, plain-language questions, and calm troubleshooting — even when an outage floods the queue. **Prove it** with scores, trends, skills evidence, and case studies a recruiter can read in minutes. **Share it** — one master prompt rebuilds the whole simulator on someone else's account, starting at zero.

> Honesty rule that runs through everything: no invented cases, no target shown as a result before it is hit, early low scores stay visible. The climb is the story.

## Why this exists

Queue Quest started as a way to help a friend learn Tier 1 troubleshooting with real, hands-on scenarios. At first that meant pitching him situations verbally and giving feedback on his answers — but that fell short of truly preparing him for his first T1 role. He needed a customer in his ear whose mood shifts depending on how long he's taking. He needed to learn how to build a new case, handle an existing one, and capture the relevant data. He needed experience engaging his resources while staying calm, cool, and organized. That led to this project: a simulator that puts you right in the T1 hot seat and pushes you to your limits.

The simulator is designed to test every aspect of the T1 role — knowledge, comprehension, customer interaction, Tier 2 and resource engagement, and the ability to control the conversation and the call. It also tests how well a T1 handles stressful situations by simulating random network outages. Each interaction is followed by a comprehensive graded report that highlights where the T1 did well, suggests areas where minor improvements could be made, and points out what to focus on going forward.

The simulator also provides a portfolio package that can be downloaded and shared with recruiters. The package includes a brief description of the simulator, the user's full stats averaged across every ticket they've completed, and the skills they've acquired, highlighting their strengths. Each individual report can also be downloaded as a PDF to use in a user's portfolio. 

The grading factors and every stress factor in the simulator are based on real-world experience. I worked as a T1, then a T2, and eventually managed my own team of T1s and T2s at the MSP mindSHIFT Technologies. As a manager I was asked to rewrite the SOP for the center's T1 and T2 daily operations, then given a new team to test it as a proof of concept — it was a success, and it's still the support center's SOP to this day. Queue Quest is built on that SOP and on my personal experience working with clients as a T1 and T2. Every stress factor, customer reaction, scenario, and ticket-handling expectation comes from real MSP work — everything in this simulator is something I have either experienced myself or watched someone else experience.

The goal is simple: prepare a brand-new T1 for their first day in a support center, before they answer that first call — so they walk in with confidence in handling customers, troubleshooting issues, surviving an outage, and building tickets with detailed, relevant notes.

## Who it's for

- Aspiring Tier 1 / help-desk and SOC analysts building job-ready habits
- Network technicians studying for CompTIA Network+ or similar
- Career changers who need portfolio evidence, not just course completions
- Working techs who want a safe place to sharpen escalation judgment

Reading about DNS is not the same as calming down a rushed office manager who insists "the entire office internet is down" when two people cannot print. Each case is a live Tier 1 interaction where the fault is only half the job — the rest is intake, scope, communication, documentation, and knowing when to escalate.

## Features

| Capability | How it works |
|---|---|
| **Priority / SLA queue** | P1 outage to P4 question, SLA timers, aging tickets, breach warnings, and a color-coded difficulty badge on every waiting case: Warm-up, Standard, or Stretch. |
| **Mixed channels** | Phone calls, email tickets, monitoring (NMS) alerts, and walk-up requests in one queue. |
| **Live AI clients** | Rotating personalities (angry, happy, bland, rushed, chatty) and technical levels from knows-nothing to oversharing expert. Scope is exaggerated and must be verified. Mood shifts with your questions — jargon hardens, progress softens. Hints only when you ask well or are clearly looping; the client never volunteers the root cause. |
| **Status-check cases** | Not every item is new: nearly done (1–2 steps missing), wrong path (spot it and recover), misrouted (reassure, escalate, raise priority, explain to Tier 2), or already escalated (accurate status, no false promises). |
| **Per-case CRM** | Caller, company, topology, devices, printers, credentials, flags, and history for every case. Records start incomplete on purpose — required fields are missing and highlighted, and a case cannot close until you capture and save them. See [docs/what-it-can-do.md](docs/what-it-can-do.md). |
| **KB + web search** | Two searches that reward precise terms and punish vague ones. Precise searches rank current, relevant results first; vague ones return generic, outdated, and off-topic results. Every search is logged with its precision for grading. |
| **Tier 2 — "Alex"** | Helpful but extremely busy and clipped. Alex knows only what you write; unclear explanations get pushback, and sometimes Alex is unavailable entirely. |
| **Random outage mode** | Single- or multi-client outages strike at any point — including mid-call — flood the queues with panicked reporters, and test call control, noise filtering, and master-ticket discipline. An outage drill button lets you practice one on demand. See [docs/outage-mode.md](docs/outage-mode.md). |
| **New Player Guide** | A dedicated guide tab plus a "New to Queue Quest?" banner: quick start, Tier 1 goals, rules of engagement, case flow, every tool, the outage playbook, grading, and first-shift tips. |
| **Play/pause SLA clock** | The clock starts paused. SLA timers, queue waiting, outage timers, the shift countdown, and case elapsed time only age while you play — pausing or closing the page freezes everything, so stepping away never breaches an SLA. A "Reset SLA timers" button gives a clean slate. |
| **Momentum-aware grading** | An honest report after every case. Resource use is judged in context: a correct path with good questions and forward momentum grades easier; struggling turns on whether — and how quickly — you reached for help. See [docs/how-it-is-graded.md](docs/how-it-is-graded.md). |
| **Portfolio & downloads** | Seven portfolio sections computed live from your reports, plus real downloadable files: portfolio PDF, one-page LinkedIn outline, ticket-archive export, single-case export, and a complete-package ZIP. Honest empty states until you have graded cases — no sample data. |

Tools stay separate on purpose — Chat, Troubleshoot, Ticket, CRM, Tier 2, KB, and web each have their own place — so a report can tell whether a weak case came from weak questions, weak steps, weak notes, or weak resource use.

Also in Queue Quest: a CMDB/asset view, mid-call interruptions (second caller, manager status request, client goes silent), major-incident communication templates, post-incident notes, and a timed shift-simulation mode of back-to-back calls.

## Rules of engagement (summary)

1. **Capture intake, every time** — name, company, good contact number; missing CRM fields must be captured before the case can close.
2. **Verify scope before you fix anything** — "the entire office is down" is a claim to test, not a diagnosis.
3. **Permission before the workstation, never for the server** — workstation connections need permission plus a stated method; server/network-device access is covered by the SLA.
4. **Monitoring and remote tools are already in place** — SolarWinds on all nodes/devices, Kaseya on all computers/servers.
5. **Device credentials are known; user passwords never are** — never ask for or use a user's password.
6. **Escalating well is a win** — recognizing a case is beyond Tier 1, fast, with a complete handoff, is graded as success.
7. **Document as you go.**
8. **An outage gets one master ticket.**
9. **The clock only runs while you play.**

Full text: [docs/rules-of-engagement.md](docs/rules-of-engagement.md)

**Safety and privacy:** every client is fictional. Never type a real customer's name, number, password, or employer data into a case, ticket, or Tier 2 message. The game never needs it — CRM credentials are made up by design.

## How grading works (summary)

Each report opens with what the issue actually was, the best way to resolve it (or why it had to escalate), and the best questions that would have understood it quickly — then section scores out of 100: understanding and questions, troubleshooting steps, time to resolve or escalate, client interaction, ticket notes, escalation capture, resource use, and (on outage cases) outage response.

Difficulty adapts from Level 1 Foundation to Level 4 Advanced. After five straight graded calls at 70 or above, ten performance targets unlock — computed live from your real reports and labeled as goals until your numbers actually reach them.

Full detail: [docs/how-it-is-graded.md](docs/how-it-is-graded.md)

## Build your own

Queue Quest is a build-it-yourself practice project. You don't need anyone else's account, tickets, or scores — copy one master prompt, paste it, and your copy starts at Foundation level with an empty archive. Your portfolio fills in from your own graded cases.

- **Start here:** [prompts/master-prompt.md](prompts/master-prompt.md) — the complete copy-paste prompt
- **If the one-paste build stalls:** [prompts/phased-build-route.md](prompts/phased-build-route.md) — seven prompts, pasted in order
- **Then verify:** [docs/walkthrough-guide.md](docs/walkthrough-guide.md) and the checklist in the [package PDF](package/queue-quest-linkedin-package.pdf)

## Documentation

- [What this is](docs/what-this-is.md)
- [What it can do](docs/what-it-can-do.md)
- [Outage mode](docs/outage-mode.md)
- [Rules of engagement](docs/rules-of-engagement.md)
- [How it is graded](docs/how-it-is-graded.md)
- [Walkthrough guide](docs/walkthrough-guide.md)
- [LinkedIn package (PDF)](package/queue-quest-linkedin-package.pdf) — the full 16-page presentation package

## Credits

Prepared by **Theodore F. Greenly II (Ted)** with **Nova**, his lab partner.

All clients, companies, credentials, and cases in Queue Quest are fictional, and all practice is simulated — that word stays in every public-facing bullet. Each copy is independent: whoever builds from this starts at zero, and their climb is theirs to show.

## License

Queue Quest: T1 Simulator © 2026 Theodore F. Greenly II, created with Nova.

This work is licensed under the **Creative Commons Attribution 4.0
International License (CC BY 4.0)**. You may share and adapt the material,
including commercially, as long as you give appropriate credit to
Theodore F. Greenly II (created with Nova), provide a link to the license,
and indicate if changes were made. See [LICENSE](LICENSE) for the full
license text, or https://creativecommons.org/licenses/by/4.0/ for a
human-readable summary.

---

## Play it / find us

- **Play the free demo case:** https://huggingface.co/spaces/tedgreenly/queue-quest-t1-simulator
- **AI Lounge project:** https://ai.lounge.ai/@intersticeaxiom/queue-quest-t1-simulator
- **Ted on LinkedIn:** https://www.linkedin.com/in/tedgreenly
- **Ted on Hugging Face:** https://huggingface.co/tedgreenly
