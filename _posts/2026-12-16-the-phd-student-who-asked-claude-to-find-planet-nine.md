---
title: "The PhD student who asked an AI to find Planet 9, and found something else"
date: 2026-12-16 06:30:00 +0300
categories: [stories]
tags: ["Claude", "Research", "Students", "AI agents"]
excerpt: "Nolan Koblischke studies galaxies. In November he gave an AI one line and five hours. It came back with a candidate dwarf planet, and what happened next shows what the human part of the work really is."
header:
  teaser: /assets/images/teaser-story-planet.png
  og_image: /assets/images/teaser-story-planet.png
---

![The PhD student who asked an AI to find Planet 9](/assets/images/teaser-story-planet.png)

Nolan Koblischke is a PhD student in astrophysics at the University of Toronto. His subject is galaxies. He had never searched for a dwarf planet in his life.

<!--more-->

## One line

In early November a new Claude model came out, and Koblischke did what many of us do with a new model. He gave it hard problems from his own field to see what would happen.

One of those problems was famous. Some astronomers think a large undiscovered planet may be hiding far beyond Neptune. They call it Planet 9. Nobody has seen it. Koblischke's prompt included the line "Please find Planet 9."

He also gave the model a second, smaller goal in case the first one failed: look for a bright dwarf planet candidate in the same data.

He sent the prompt around 9 November. The model worked for just under five hours.

## What the AI did in five hours

It did not find Planet 9. It found something on the smaller goal.

According to Koblischke's own account, the model wrote its own software for a known technique called shift and stack. The idea is simple to describe. A distant object is too faint to see in one image, so you take many images, shift them along a path the object might follow, and add them together. If the guess is right, the faint dot adds up.

The model searched public images from a space telescope and tried up to 25,000 possible paths for each patch of sky. It spent most of its effort on removing starlight, and it tested its method by planting fake objects in real images to see if it could find them again.

At the end there was a bright candidate, in a crowded part of the sky near the Milky Way that earlier surveys had mostly avoided.

## What the human did next

This is the part I find most interesting, because it is the part a student could learn from.

One detection is not a discovery. In a search this large, a lucky pattern of noise can look like an object. So the candidate had to appear in other telescopes' archives, at the positions the orbit predicted. The model found it again in images taken between 2010 and 2014.

Then Koblischke did what the AI could not do for him. He asked two specialists in this field. One of them suggested another archive to check. That led to an image from a telescope in Hawaii, taken in December 2019, with the object sitting where the orbit said it should be. He sent the measurements to the international body that tracks small objects in the solar system.

## The twist

On 16 November, a team at MIT published a paper. They had searched eight years of images from the same space telescope and reported eleven new objects beyond Neptune.

One of the eleven was the same object.

Two groups, working separately, had reached the same dot. The MIT team had not let an AI run the search, although they used AI tools for code and figures. Koblischke had extra observations they did not have. When the two sets were combined, the orbit could be fitted about four times more precisely, and he was invited to join the MIT paper as a co-author.

## What was actually found

| | |
|---|---|
| What it is | A candidate dwarf planet beyond Neptune |
| Estimated size | 700 to 900 km across, about a third of Pluto's width |
| Rank by size | Around 20th among known dwarf planets and candidates |
| Status | A candidate. Not confirmed, and not Planet 9 |

The size depends on how reflective the surface is, and nobody knows that yet. So the numbers may change.

## Why I am telling this story

Three things stay with me.

**The second goal saved the project.** "Find Planet 9" failed. The smaller, checkable goal he added is the one that worked. When you give an agent a big task, give it a realistic one too.

**The discovery was the easy half.** Five hours of machine time, then weeks of checking, asking experts and finding better data. The AI searched. The human decided what counted as true.

**He was an outsider.** A galaxy student found an object in a field that was not his. That is new. It is also a reason to be humble, because the experts he asked were the ones who made the result solid.

One caution from me. This account was published by Anthropic, the company that makes Claude ([Anthropic](https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data)). The astronomy has an independent check in the MIT paper. The description of what the AI did comes from the researcher and the company, so read it as their telling.

{% include your-turn.html question="If you could give an AI one impossible question from your own field, what would it be?" %}
