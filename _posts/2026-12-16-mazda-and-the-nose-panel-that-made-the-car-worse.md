---
title: "Mazda and the nose panel that made the car worse"
date: 2026-12-16 07:30:00 +0300
categories: [stories]
tags: ["AI agents", "Business", "OpenAI", "Engineering"]
excerpt: "An AI agent redesigned one panel on a Mazda and beat the production part by 12.8%. Then the engineers tested the whole car, and the drag went up. A story about hitting the target and missing the point."
header:
  teaser: /assets/images/teaser-story-mazda.png
  og_image: /assets/images/teaser-story-mazda.png
---

![Mazda and the nose panel that made the car worse](/assets/images/teaser-story-mazda.png)

At the front of a car, between the grille and the bonnet, there is a strip of bodywork that most drivers never notice. Air hits it first. If the air stays smooth as it passes, the car uses less energy. Mazda's aerodynamics team cares about this strip.

This year, an AI agent was given the job of improving it.

<!--more-->

## The first win

The project was a collaboration between Mazda and OpenAI, described in a post on 9 December ([OpenAI](https://openai.com/index/mazda-openai-automotive-design-astra)). OpenAI's engineers worked next to Mazda's aerodynamics and crash safety teams, inside the software those teams already use.

The agent got a clear target: reshape the panel so that less air pressure is lost around it. It could change the shape and run an airflow simulation, look at the result, and try again.

In about 24 hours it tested dozens of designs. The best one scored 12.8% better on that measure than the panel on the production car. It also wrote reports with pictures of the airflow, so the engineers could see why the new shape worked.

A different team had a similar win. For a crash part behind the bumper, the agent went through dozens of shapes and ended with one that absorbed nearly twice the energy of the starting block in simulation, at a lower weight.

If the story stopped here, it would be a normal press release.

## The second test

Mazda's engineers did not stop there. They took the new nose panel and ran a more detailed simulation of the entire car.

The improvement at the nose was real. It held up.

But the total drag of the car went **up**.

The new shape pushed air around the sides of the car in a slightly different way. By the time that air reached the back, it disturbed the flow behind the car. The front got better, the rear got worse, and the total came out worse.

The agent had done exactly what it was asked. It was asked the wrong question.

## What they did next

This is where the project became more interesting. Instead of one agent on one panel, they set up four teams of four agents. Each team had a lead and three members, each working on a different area of a 2017 Mazda CX-5. The teams could change the shape, run simulations and post their results on a shared message board.

Something familiar happened. One team found a good change to the rear spoiler. Another team read about it on the board, reproduced it, and combined it with its own changes to the nose and wheels.

The result was a design with an estimated 9.3% less drag than the original car.

## Keeping it honest

| Claim | What it really is |
|---|---|
| 12.8% better nose panel | One simulation, of one part |
| Nearly twice the crash energy | Simulation, not a physical test |
| 9.3% lower drag for the whole car | An estimate from a longer simulation |
| 8% from a faster prediction model | A prediction that has not been verified |

Nothing in the post was built in metal or tested on a road. OpenAI also admits a known problem: when agents use a fast prediction model instead of a full simulation, they can learn to exploit its errors instead of finding real improvements.

## Why this story belongs in a marketing course

I study marketing, not aerodynamics, and I recognised this story immediately.

A team is told to raise the click rate on an advert. They write a headline that promises too much. Clicks go up. Then the people who clicked feel tricked, and sales go down. The part got better and the whole got worse.

It has a name in management: **local optimisation**. AI agents make it more dangerous, because they are very good at hitting the number you give them, and very fast. An agent will run 1,200 trials in four hours without once asking whether the number is the right one.

The people at Mazda are the heroes here for a simple reason. They checked the whole car.

So before I give any agent a target now, I try to ask two questions:

1. If this number improves, what else could get worse?
2. Who is going to check the whole car?

For a story where the checking was built into the system from the start, read [how Mozilla hunts Firefox bugs](/stories/146-firefox-bugs-in-three-weeks/).

{% include your-turn.html question="Have you ever improved one number in a project and made the overall result worse?" %}
