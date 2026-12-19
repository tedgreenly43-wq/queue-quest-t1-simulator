# Walkthrough guide

*Queue Quest: T1 Simulator — simulated practice. All clients, companies, credentials, and cases are fictional.*

## Your first case, from queue to report

1. **Read the queue like a shift lead.** First time in? Open the New Player Guide tab for the rules and the five-move quick start. The game clock starts paused — press Play when you are ready, and SLA timers only age while you play. Note priority and SLA timers, channel (call, email, alert, walk-up), and the difficulty badge. A P1 with a breaching timer outranks a comfortable Warm-up — but for your very first case, a Warm-up is a fine place to learn the tools.

2. **Open the case and check the CRM first.** Who is calling, from which company and site, under what SLA? What does the topology say — subnet, gateway, DNS, printers, devices? Which required fields are missing and highlighted? Those gaps are part of your job today.

3. **Open the chat and do intake.** Greet, capture name, company, and callback number, then verify scope in plain language: who is affected, since when, what changed, what still works. Match your language to the caller's technical level.

4. **Check your instruments before guessing.** SolarWinds already monitors every node; Kaseya is already on every computer and server. Look there for status and history, and use the CRM's flags and previous tickets.

5. **Troubleshoot one step at a time.** In the Troubleshoot tool, state each step and read what happened. If you need the user's workstation, ask permission in chat and state your method first. Servers and network devices need no permission — the SLA covers them.

6. **Use resources like a professional.** Stuck or looping? Search the KB or web with precise terms — error text, device name, protocol. Still stuck, or the case smells beyond Tier 1? Message Alex in Tier 2 with a clear, simple summary: scope, what you tested, results, what you need.

> **First-case tip:** Do not chase a perfect score. Chase the loop: intake, scope, one step at a time, notes as you go. The report will name the one habit to fix next, and early scores stay in your progression story as the honest baseline.

## Close it, learn from it, show it

7. **Build the ticket as you go.** Problem description in your own clear words, every step with its result, and next steps. Fill the missing CRM fields — people details from the caller, technical details verified in SolarWinds or Kaseya — and save them. The case will not close with required gaps.

8. **Resolve or escalate — decisively.** Resolved: confirm with the caller, mark Completed, and a new scenario is prepared. Beyond Tier 1: escalate with the full handoff and tell the caller honestly what happens next.

9. **Read the report before the next case.** Real issue, best resolution, best questions, section scores, missed information. Pick one habit to carry into the next case — that loop is where the score climbs.

## The portfolio fills itself in

| Section | What a recruiter sees |
|---|---|
| Header / profile | Name, target role, cert in progress, 30-second summary |
| Progression story | First score vs current average, trend, cases, challenge level — honest baseline kept |
| Metrics dashboard | All 10 targets as actual vs goal, locked or unlocked |
| Case studies | Best archive cases: issue, scope check, questions, steps, outcome, score, lesson (pin your favorites) |
| Skills matrix | CompTIA Network+ domains and Tier 1 competencies, rated only from graded evidence |
| Resume / LinkedIn | Project text and bullets from your actual numbers, always saying "simulated," with copy buttons |
| How it works | The realism rules and grading, written for an employer audience |

**When an outage hits mid-shift:** take the first report as the master ticket, declare the outage, calm each caller and filter the noise, brief Alex so Tier 2 engages the NOC and opens the bridge behind you, keep logging filtered updates, and close the master ticket once Tier 2 reports resolution and the fix. The outage drill button lets you rehearse this on demand. See [outage-mode.md](outage-mode.md).

Downloads are real files from live data: the full portfolio PDF, a one-page LinkedIn outline, the ticket-archive export, a single ticket-plus-report export for interview talking points, and the complete-package ZIP. With no graded cases yet, the portfolio shows honest empty states — finish a case and watch it update.

## Verify it before you play seriously

After building your own copy (see [`../prompts/`](../prompts/master-prompt.md)), check:

- [ ] Queue: difficulty badges, priorities, SLA timers
- [ ] Channels mixed; new + status-check tickets
- [ ] Separate Chat, Troubleshoot, Ticket, CRM, Tier 2, KB, Web tools
- [ ] Client exaggerates; mood shifts with your progress
- [ ] CRM gaps highlighted; case cannot close until captured
- [ ] Workstation connection blocked without permission + method; server access needs none
- [ ] Precise searches beat vague ones; some results outdated
- [ ] Saved report: real issue, best resolution, best questions, /100 with momentum-aware resources
- [ ] Archive, adaptive level, and targets after five straight 70+
- [ ] Portfolio: all seven sections, numbers matching your reports
- [ ] Every download opens as a real file of its stated type
- [ ] Outage drill floods the queues; first report becomes the master ticket; call-control meter reacts
- [ ] New Player Guide tab and queue banner cover rules, tools, outage playbook, grading
- [ ] Clock starts paused; SLA timers age only while playing; pause/close freezes them; SLA reset works
- [ ] Everything survives closing and reopening Queue Quest

Missing something? Paste the matching phased prompt naming that feature (see [`../prompts/phased-build-route.md`](../prompts/phased-build-route.md)). Grading inflated? "Grade honestly against the report criteria; do not soften scores. Re-grade my last case." Client giving away answers? "Clients must never volunteer the root cause; hints only when I ask well or loop. Regenerate the queue."
