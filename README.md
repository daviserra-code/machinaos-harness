# MachinaOS Harness

**AI agents that do the routine work, stop before the risky work, and leave a record of both.**

![Models reason, tools act, events remember, humans approve](assets/hero.svg)

I run a portfolio of ten AI products and publications alone. Each one needs links checked, dependencies updated, search problems fixed and servers watched. None of that is hard. All of it is endless.

So I built a harness inside [MachinaOS](https://machinaos.ai) and gave it the routine. I kept the decisions.

> **Where this stands:** MachinaOS is an MVP with a live demo, looking for pilot partners. The harness is my own working setup, not a customer deployment. The source code is private; this repository holds the story.

## One week, from its own records

30 November to 6 December 2026:

| | |
|---:|:---|
| **160** | runs started, 157 completed |
| **27** | times it stopped and asked me; I approved all 27 |
| **1,715** | model calls, every one on local hardware |
| **$0** | cloud spend on the harness's own reasoning |
| **13,139** | ledger entries, with the hash chain verified |

The $0 covers agent reasoning only. Electricity isn't free, and some content tools around the harness do use cloud models.

## How a job runs

![A job moves from trigger to queue, agent, policy guard, ledger and report; risky actions pause for a person](assets/loop.svg)

Most of the 44 scheduled jobs need no model at all. A script can tell whether a link is broken. Models are for the parts that need judgement, and even then **the model often picks the change and ordinary code writes it**.

Take a dependency update:

1. A scheduled check finds an outdated package.
2. An agent picks the update; code builds the exact edit.
3. The edit is tried in a scratch copy. If it breaks there, I never see it.
4. A second agent gives its opinion, objections included.
5. I see the change and approve or deny it.
6. An approved edit becomes a *draft* pull request. I merge it.

While the run waits for me, it is paused, not lost. When I answer, it resumes from its journal without repeating the model calls or actions already recorded.

## Four rules it lives by

**It asks before it acts.** Reading, checking and drafting run unattended. Writing to a repository or spending money waits for a person. An approval nobody answers expires after seven days, as a *no*.

**Local first, and never silently elsewhere.** Work runs on my own hardware when there is room. Cloud is allowed only if that agent permits it and the run has budget. Otherwise the job waits.

**The machine is still mine.** When I need the GPU, the harness gives it back in about five seconds.

**Every step leaves a receipt.** Actions and decisions go into an append-only ledger in which each entry is hashed with the one before. Change an old entry and the chain no longer verifies.

## What it will not do

- Merge a pull request
- Push straight to a live branch
- Write to a repository I haven't listed
- Reach a website that isn't on its allowlist
- Spend beyond a run's budget

## The projects behind it

The harness watches nine projects besides MachinaOS itself. Two have their own story here:

| Story | The question it answers |
|---|---|
| **[Shopfloor Copilot](projects/shopfloor-copilot.md)** | What should an AI agent *not* be allowed to do in a factory? |
| **[Teyra](projects/teyra.md)** | How do you turn a good prompt into a process people can trust? |

And the rest:

| Project | What it is |
|---|---|
| [Tokenometer](https://tokenometer.cloud) | Meters AI spend at the request, not the invoice *(MVP, live demo)* |
| [AI-Radar](https://ai-radar.it) | Observatory for local models and AI hardware |
| [AI-Portable](https://ai-portable.com) | Briefings on wearable and on-device AI |
| [FantacalcioAI](https://fantacalcioai.it) | Fantasy football analytics |
| [Viamuseo](https://viamuseo.it) | Virtual museum visits with an AI guide |
| [Civiko](https://civiko.it) | Italian bureaucracy, made simpler |
| [MyIA](https://myia.machina-intelligence.com) | A personal agent that asks before acting |

## Still missing

- A hash chain shows that history was edited, but not on its own that its newest entries were cut off. Closing that gap needs a copy of the latest hash kept elsewhere.
- I approved 27 requests out of 27. That may mean the proposals are good, or that I should be harder to please. One week can't tell.
- It has one operator: me. The next test is someone else's work.

## Try it, or put it to work

- **[Try the MachinaOS demo](https://demo.machinaos.ai/demo/start)**
- **[Read the short deck](decks/machinaos-harness.pdf)** (PDF)
- **[Talk to me about a pilot](https://machinaos.ai/contact.html)**, especially if your team has repetitive work that is too risky to automate blindly
