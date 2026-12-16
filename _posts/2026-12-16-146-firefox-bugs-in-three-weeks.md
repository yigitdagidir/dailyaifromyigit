---
title: "146 bugs in three weeks: how Mozilla put an AI agent to work on Firefox, and who checks the agent"
date: 2026-12-16 07:00:00 +0300
categories: [stories]
tags: ["Security", "AI agents", "Business", "OpenAI"]
excerpt: "Mozilla let an AI agent hunt for security holes in Firefox. The number of bugs is impressive. The way they stopped the agent from fooling them is the better story."
header:
  teaser: /assets/images/teaser-story-firefox.png
  og_image: /assets/images/teaser-story-firefox.png
---

![146 bugs in three weeks](/assets/images/teaser-story-firefox.png)

Firefox has millions of lines of code, and somewhere in them are mistakes that an attacker could use. Finding those mistakes before attackers do is a full-time job for a team at Mozilla. This year that team got a new kind of colleague.

<!--more-->

## The setup

Mozilla built a workflow around GPT-6 Cyber, a security version of OpenAI's model. Brian Grinstead, a senior engineer at Mozilla, describes it in a case study published with OpenAI on 11 December ([OpenAI](https://openai.com/business/customer-stories/mozilla-firefox-security)).

It works like a small detective office.

First, someone has to decide where to look. Mozilla picks targets from parts of the code that handle content from the web, from recent changes, and from patterns that caused bugs in the past.

Each target gets its own sealed virtual machine with the Firefox source code and Mozilla's testing tools. An agent is placed inside. It reads the code, forms a theory about what could go wrong, and tries to prove it.

## The rule that makes it trustworthy

Here is the detail I like most.

The agent is not allowed to simply say "I found a bug". It has to produce proof: a test case that actually crashes Firefox. No crash, no finding.

But an agent that is rewarded for crashes could cheat. It could quietly change the code so that a crash appears. So Mozilla added a second agent whose only job is to check the first one. It asks whether the finding is real, whether the first agent edited the code to create the crash, and how serious the problem is.

Only then does the pipeline draft a fix.

And only then do people enter. A browser engineer checks the evidence and asks a harder question than the agent did: does this patch fix the real cause, or only the one crash that was shown? After that, a second engineer reviews the fix. What the engineers write in their reviews is fed back into the agent's instructions, so next week's agent has read this week's corrections.

## The numbers

| | |
|---|---|
| Live testing time | About three weeks |
| Bugs found | 146 |
| Rated high severity | 17 |
| A second scan, based on bugs fixed in 2023 | 14 new bugs, 3 of them high severity |

Mozilla also says its whole security programme found and fixed roughly eight times as many bugs in 2026 as in 2025. That number covers everything the team does, not only this agent.

One more finding surprised the team. The model found ways around protections that Firefox already had. Some bugs that had been filed as low risk turned out to be serious.

## What changed for the people

The case study does not describe anyone being replaced. It describes the work moving.

As I read it, the engineers spend less time searching and more time judging: is this evidence good, is this fix deep enough, is the same pattern somewhere else too? That is harder work, not easier. It needs someone who knows the browser.

## What I would be careful about

This is a customer story on OpenAI's own website, written with Mozilla. The numbers are their own and nobody outside has verified them.

It also leaves things out. It says the rate of false alarms is extremely low but gives no number. It does not say how many of the 146 bugs have a fix that reached users, or what the whole thing cost.

## The lesson I take from it

Mozilla did not trust the agent. It built a system where trust is not needed.

- A claim must come with proof that a machine can run.
- A second agent checks the first.
- Two humans check the result.
- Corrections go back into the instructions.

I think this is a good model for any of us who use AI for real work. When I ask an AI to analyse data for a report, the equal of "crash Firefox" is "show me the rows". If it cannot show me, it is not a finding.

For the opposite kind of story, where the agent did exactly what it was asked and the result got worse, read [the Mazda nose panel](/stories/mazda-and-the-nose-panel-that-made-the-car-worse/).

{% include your-turn.html question="When an AI gives you a result, what proof do you ask for before you use it?" %}
