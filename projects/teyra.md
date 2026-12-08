# From a good prompt to a process people can trust

*[MachinaOS Harness](../README.md) › Teyra*

Someone on your team has a prompt that works. They paste in a document, get a useful review and pass it on. Then they go on holiday, and nobody knows which version they used, what it read, or who agreed with the result.

[Teyra](https://teyra.it) turns that habit into a workflow: visible, versioned, and able to stop and ask.

> **Where this stands:** Teyra is a working product at MVP stage, and still evolving. Behind sign-in, workflows really run; the [public demo](https://teyra.it/demo) is an illustration. Per-workspace roles are on the roadmap.

![Example workflow: a new release is checked against team documents, assessed for risk, and sent to a person if the risk is high](../assets/teyra.svg)

## An example: reviewing a release

A team publishes a new software version. Teyra can start on its own, then:

1. **Retrieve** the team's own guidelines and notes
2. **Assess** the change with an AI agent
3. **Branch** on the risk it found
4. **Pause** for a person if the risk is high
5. **Export** the result, with the evidence behind it

Each step is a node on a canvas. There are nine types, including a *refine* loop that improves a draft against a rubric until it passes or runs out of tries.

## What makes it trustworthy

**Drafts can't fire.** Workflows move from draft to review to published. Automatic triggers run only published versions, so an experiment can't start itself.

**Answers show their sources.** Chat searches the workspace's documents and cites them. Looking at the public web is a switch you turn on.

**Runs can be inspected.** Inputs, outputs, steps and approvals are kept together in a bundle you can download.

## Where the harness fits

Teyra is where people *design* governed work; the MachinaOS Harness is where mine *runs*. They meet at the approval: when the harness needs a decision, I can give it from Teyra.

**[Read the deck](../decks/teyra.pdf)** (PDF) · **[See the illustrated demo](https://teyra.it/demo)** · **[Back to the harness](../README.md)**
