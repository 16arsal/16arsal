# Muhammad Arsal

**Product engineer · AI workflows, analytics and operational tools**

I'm a product engineer with a background in product management and computer engineering. I build tools that help people follow a long-running process, whether they're waiting on a coding agent or reviewing an inspection.

## Selected work

**Run Progress | A timing board for coding agents**

I built a macOS window that shows what Claude Code or Codex is working on, how long each step has taken, and when the agent adds an unexpected step. The standalone demo lets you watch a sample run before installing the skill. [Try the demo](https://github.com/16arsal/run-progress#try-the-demo) · [Install Run Progress](https://github.com/16arsal/run-progress#install) · [Session and recovery tests](https://github.com/16arsal/run-progress/blob/main/tests/test_progress.py)

**Axiom Bee | Industrial inspection**

My final-year project as product lead and primary builder. The prototype takes an image or phone capture through crack detection, evidence review and PDF reporting. [Follow one inspection from input to report](https://16arsal.github.io/axiom-bee-product-case-study/) · [Case study](https://github.com/16arsal/axiom-bee-product-case-study)

## When yesterday’s report stopped showing its numbers

While testing an analytics product after an engine update, I reopened a report I’d generated the day before. Every figure said “Restricted.” My test account still had permission to read it.

The reader was treating a change in software version as a change in who could see the data. I fixed that check, rebuilt the engine twice, and tried two test accounts. Both could read their own reports again, and an account outside Finance still couldn’t read Finance’s report. A later check with two engine versions confirmed the saved figures stayed identical. The fix shipped in a subsequent deployment.

## Analytics, policy and AI evaluation

| Project | What you can try or check |
| --- | --- |
| Signal Rehearsal · analytics | [Replay a week of overdue orders](https://16arsal.github.io/signal-rehearsal/) and see which rule would page the operator. In the wider analytics product, a currency field looked filled in while it was empty. [See what I changed after usability testing](https://github.com/16arsal/signal-rehearsal#what-a-usability-test-changed). |
| Evidence Desk · policy review | [Review two drafts](https://16arsal.github.io/evidence-desk/) and see which wording each decision covers. The [case study](https://github.com/16arsal/evidence-desk) also describes my work designing what happens when a clinician can't find a policy. |
| Codex prompt experiment · evaluation | I tested three prompt tones on the same two coding tasks. Across 15 main runs, frustrated prompts used about 29% more time and output tokens than calm prompts. Hidden-test scores were close to the ceiling in all three groups. [Explore the results](https://16arsal.github.io/codex-frustration-study/findings.html) · [Inspect the methods](https://github.com/16arsal/codex-frustration-study/blob/main/docs/METHODS.md) |

## Tools I've shipped

- [Midnight Oil](https://github.com/16arsal/midnight-oil/releases/latest) is a Swift menu bar app that tracks active work after bedtime.
- [Handoff Doc](https://github.com/16arsal/handoff-doc) turns a product decision into a developer brief and test cases.

I also worked on the public website for [Zeplar](https://thezeplar.com/), a textile sourcing company.

Earlier projects cover [bakery inventory planning](https://github.com/16arsal/bakery-inventory-planning), [retail analytics](https://github.com/16arsal/retail-analytics-dashboard), and [event-driven systems](https://github.com/16arsal/datahive-event-pipeline).

[LinkedIn](https://www.linkedin.com/in/muhammadarsal16/) · [Email](mailto:muhammadarsal28@gmail.com)
