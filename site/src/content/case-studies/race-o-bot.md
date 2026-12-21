---
title: "Race-o-Bot: an AI handicapper for Derby week"
description: "A retrodiction-tuned AI handicapper that ran live on the big screen at the Louisville Thoroughbred Society for four days of Derby week, built so first-time bettors had a pick they could trust."
client: "Louisville Thoroughbred Society"
clientUrl: "https://ltsociety.com"
industry: "Hospitality / private club"
pubDate: 2026-12-21
role: "Founder & engineer"
variant: "B"
color: "blue"
duration: "Derby week 2026, four race days"
tags: [applied-ai, prompt-engineering, retrodiction, horse-racing, louisville]
heroQuote: "Horses don't read the training data."
heroQuoteAttribution: "Jay Smith"
metrics:
  - value: "+10.9%"
    label: "trifecta-box ROI across 43 graded races"
  - value: "10 yrs"
    label: "of race history, about 30,000 results"
  - value: "4"
    label: "race days live: dry run, Thurby, Oaks, Derby"
stack: [Python, Anthropic Claude, Supabase, TheRacingAPI, ElevenLabs, Lovable]
heroImage: "/case-studies/race-o-bot.png"
draft: false
---

## The brief

Derby week fills a private club with people who love the event and have no idea how to bet it.

Don, co-founder of Digital Impact Marketers, and Erica Outlaw, CEO of the [Louisville Thoroughbred Society](https://ltsociety.com), saw the problem from the floor. Guests wanted in on the action. Plenty of them didn't know which horse to pick, and asking the regulars felt like admitting it. So they hesitated at the window, or skipped it.

Their idea: give the room an experience to rally around. An AI handicapper on the big screen, posting a pick for every race on the card, going head to head with the published experts and a live human handicapper. A nervous first-timer could look up, see three opinions side by side, and place a bet without asking anyone.

We built it. It ran for four days: a Wednesday dry run, then Thurby, Oaks Day and the Kentucky Derby.

## The thesis

> Horses don't read the training data.

Any model that predicts living things borrows its confidence from somewhere. Ours borrowed it from the betting public. Where AI earns its place at a racetrack is with the person holding the ticket: it makes a hard decision feel approachable.

## How we built it

**The problem: one prompt is a guess.** Type "pick the Derby" into a chatbot and you get an answer with no track record. Nobody can say whether it's any good, or whether yesterday's version was better. We needed a pick the club could stand behind.

So we built a lab before we built the screen. The retrodiction harness runs a candidate prompt against past races where the finish is already known, scores the result, keeps the change if the score improves and reverts it if not. Then it asks the model to propose one new change and runs again. The model proposing changes only ever sees the score, never the answers. We borrowed the shape of the loop from Karpathy's autoresearch pattern and pointed it at prompts instead of model weights.

**The problem: accuracy is the wrong scoreboard.** Picking the favorite to finish top three is easy and pays almost nothing. We scored every prompt on trifecta ROI: what a real bet on its top three would have returned, using the actual payouts from each race. Top-three accuracy only breaks ties.

**The counting rules.** Ten years of race history, about 30,000 results. Each round of tuning drew a fresh random batch of 200 races, so the prompt couldn't memorize a field. Races with fewer than four horses were left out. Separate test sets were held back the whole time and used only to check the result, never to tune it.

**The problem: race day doesn't wait.** On the day, TheRacingAPI supplied the card, the winning prompt generated picks with a confidence score and reasoning, and Supabase stored every pick against its race. The screen showed the picks without the reasoning, so the room got a clean scoreboard. The reasoning was saved for the post-race breakdown. An ElevenLabs voice agent read the bot's own race narratives. Odds came from the morning line, because refreshing live odds through the day added more moving parts than it was worth. Scratches were adjusted by hand.

**Stack at the surface.** Python with no outside dependencies in the tuning loop, Anthropic Claude as the only model, Supabase for storage, TheRacingAPI for race cards, ElevenLabs for the voice, and a Lovable dashboard for the operator.

## What it shipped

- Posted a top-three pick with a confidence score for every race on four full race days.
- Put the AI's picks next to the published experts and a live human handicapper on the big screen in the club.
- Read the bot's race narratives aloud through a voice agent.
- Stored every pick, its reasoning and the result for the post-race breakdown.
- Left behind a tuning lab that can grade any new prompt against ten years of real payouts on demand.

## What it changed

The bot held its own against the experts. It hit some races nobody in the room expected, and a few guests who took its picks cashed significant tickets. Across 43 graded races, the tuned prompt returned **+10.9%** on the trifecta-box bet, measured against real payouts. Not every bet type cleared: the exacta box did not.

The bigger change happened in the room. Guests who would have stood back had something to bet on and something to cheer for. That was the brief.

## What we'd still tell you

The post-race analysis surprised us. Despite ten years of training data and instructions to reason from it, the agent kept deferring to the published morning-line odds. It had quietly adopted the market's favorite as its own starting point. That makes sense once you see it: the odds already price in everything the public knows, and the model found them the strongest signal in the prompt. It also means much of the edge belonged to the crowd.

So here is the advice we'd give anyone tempted to build the same thing. AI predicts well when the inputs and outputs are hard and deterministic. Once horses or humans are involved, drop the idea of an AI brain that calls outcomes. Use it to make the experience better and the decision easier, and grade it honestly against the past so you know exactly what you have.

The sample is small. The edge varies by bet type. The odds did a share of the work. We'd still build it again, for the room.
