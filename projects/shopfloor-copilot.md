# What an AI agent is not allowed to do in a factory

*[MachinaOS Harness](../README.md) › Shopfloor Copilot*

A station on a production line has stopped because its material lot is on hold. Getting it running again usually means several people, several systems and a lot of phone calls.

An AI agent could do much of that. The interesting question is what it should *not* be able to do.

> **Where this stands:** a live technology demonstrator (MVP) on a **simulated plant**. It is not deployed in a production plant, not connected to real plant data, and not certified or validated for GMP or AS9100.

![Five risk tiers, from read-only actions that run alone to machine writes that are always refused](../assets/ladder.svg)

## The same agent, five different answers

**"Which line is weakest right now?"** Reading data harms nobody, so it just answers. The question still goes on the record.

**"Why is this line the bottleneck?"** This one calls a model, so it costs money: about two cents in the demo, shown on the task.

**"Create a work order."** The plan pauses. A named person sees who asked, which tool will run and the exact values. If the agent made a value up, this is where someone catches it.

**"Release the held lot."** Two different people must sign. The requester can't be one of them, and nobody can sign twice. *The agent can prepare the release. It can't sign it.*

**"Raise the speed setpoint by 5%."** Refused. The plant exposes no tool for writing to machine controllers, and the policy would block one if it appeared. No approval changes that.

## Who decides the risk?

Shopfloor Copilot describes its tools over MCP, an open standard, and MachinaOS reads that description. But a tool calling itself harmless isn't proof, so **the plant's own signed policy has the last word**.

That is why this is a MachinaOS story as much as a factory one: the same approach can govern other systems that speak MCP.

## See it

- **[Watch the demo](https://machinaos.ai/assets/video/machinaos-the-governed-shop-floor.mp4)** (5 minutes)
- **[Read the deck](../decks/the-governed-shop-floor.pdf)** (PDF)
- **[Visit Shopfloor Copilot](https://shopfloor-copilot.com)**

Running a plant where this would be useful, or where it would fail? **[I'd like to hear why](https://machinaos.ai/contact.html).**
