---
title: "Two years of bookkeeping in one day: what companies say AI did for them this month, and what they leave out"
date: 2026-12-16 08:00:00 +0300
categories: [stories]
tags: ["Business", "AI agents", "Claude", "ChatGPT", "Gemini"]
excerpt: "An accountant, a bank and a software company reported big results from AI agents in December. Here are their stories, and three numbers from the same weeks that tell the other half."
toc: true
toc_label: "In this story"
header:
  teaser: /assets/images/teaser-story-companies.png
  og_image: /assets/images/teaser-story-companies.png
---

![What companies say AI did for them this month](/assets/images/teaser-story-companies.png)

Every December launch came with customer stories. I read them the way I would read adverts, because that is what they are. But they are also the most concrete picture we have of what agents do inside real companies. So here are four desks, and then the numbers that did not make it into the launch posts.

<!--more-->

## Desk one: the accountant with a backlog

Anyone who has worked near an accounting office knows the worst kind of job: books that are years behind.

On 8 December, Intuit and Anthropic launched QuickBooks inside Claude, for now only in the US. The plugin can read and write a company's accounts. It sorts transactions, matches the books to bank statements, and drafts reminders for unpaid invoices.

Rahul Jain of Jain & Company, one of the accountants quoted at the launch, says he did two years of back bookkeeping in a single day with it. Another early user, Ashley Springer of a business called Fierce Cheer, says she moved her books over in two days ([Anthropic](https://claude.com/resources/articles/intuit-quickbooks-in-claude)).

The important design choice is small. Claude proposes each change and the owner approves it before it is saved. Every change keeps a link to the conversation it came from. An accountant can still answer the question "why is this number here?"

## Desk two: the bank's legal team

BNY is one of the oldest banks in the US. Its legal team signs more than 3,000 agreements with suppliers every year, and each one has to be checked against the bank's own policies and against regulations that keep changing.

According to OpenAI's enterprise report on 15 December, an agent now does the first comparison. It reads the contract terms and flags where they differ from policy. BNY reports that legal review time fell by 75% ([OpenAI](https://openai.com/index/enterprise-ai-in-2027/)).

Notice what kind of work this is. The rules are written down. The documents are similar. A person can check each flag without rereading the whole contract. That is the profile of almost every success story I found.

## Desk three: the migration nobody wanted

Asana makes software for managing work. Its engineers had an old testing system that made the rest of the code hard to update. At their previous pace they expected the replacement to take about five years.

The same report says they ran up to four coding agents in parallel and finished in about two weeks.

Five years to two weeks sounds impossible until you look at the task. A migration like this is a long list of small, similar changes, and each one has a test that says pass or fail. It is boring for people and ideal for agents.

## Desk four: the new teammate with an inbox

Logitech, the company that probably made your mouse, is trying something that sounds strange. It gives Google's small agents, called minis, their own inboxes and seats in team chats, and brings them into a team the way it would a new employee ([Google](https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/)).

In the same announcement, AirAsia Next says it connected Gemini to its data, code and documents in a few days, so that live data turns into fixes and reports.

There are no numbers for these two, only descriptions. I include them because they show the direction: the agent is being treated less like software and more like staff.

## The pattern

| Company | Task | Reported result | Why it suits an agent |
|---|---|---|---|
| Jain & Company | Late bookkeeping | Two years of books in a day | Clear rules, owner approves each change |
| BNY | Contract review | 75% less review time | Written policies, quick to check |
| Asana | Replacing a test system | Five years of work in two weeks | Many small changes, each with a pass or fail |
| Logitech | Team coordination | No number given | Repeated routine work |

Every row has the same two features. The work is **repetitive**, and the result is **easy to check**.

## What the launch posts leave out

All four stories were published by the company selling the product. Nobody outside verified the numbers. And in the same two weeks, three other numbers appeared.

**99%.** In a survey of 1,754 leaders at large organisations, almost all said an AI agent had done something unintended in the past year, counting cases caught in time. Only 6% can monitor, detect and undo agent actions across most of their agents. Meanwhile 21% already let agents start financial transactions ([EY](https://www.ey.com/en_gl/newsroom/2026/12/ey-survey-organizations-with-connected-ai-agent-controls-more-likely-to-report-greater-savings-and-to-reinvest-in-growth)).

**15 out of 15.** A research lab gave three leading models $1,000 each to start real businesses. Fifteen companies were launched. All fifteen lost money ([The Decoder](https://the-decoder.com/three-leading-ai-models-each-got-1000-to-start-a-business-and-all-15-companies-lost-money/)).

**8.1 times.** OpenAI's own report says the most active tenth of companies now use AI 8.1 times more per employee than typical companies, up from 4.9 times in May. The winners in the stories above are not typical. They are the top of a widening gap.

## How I read it

Agents are very good employees for work that has rules and a way to check the answer. Books, contracts, tests.

They are not yet good founders. Deciding what to sell, finding the first customer, noticing that the target itself is wrong: that is still ours. I wrote about one such moment in [the Mazda story](/stories/mazda-and-the-nose-panel-that-made-the-car-worse/).

For a student about to enter the job market, I think that is useful to know. The tasks an intern is usually given are exactly the repetitive, checkable ones. The way to stay valuable is to be the person who knows what to check.

{% include your-turn.html question="Which task at your job or internship is repetitive and easy to check? Would you hand it to an agent?" %}
