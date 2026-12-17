---
layout: post
title: "A Skill Issue"
subtitle: "Agents can build the foundations. They can't build the judgement to use them."
categories: [Agentic-Extreme-Programming]
tags: [extreme programming, lean, DORA, Agentic Engineering]
icon: seedling
description: "You can give an agent a skill that slices every story into thin vertical slices. If the engineers driving it don't understand why, they'll ask it for one big pull request anyway."
# TODO: banner image
# image-desc: ""
# image: "/images/banners/"
# image-desc-link: "/images/banners/"
---
Picture a team that's done everything right. They've read about small batches, they believe in them, and they've written it down where their agents will see it: a skill telling every agent to break work into thin vertical slices, each one small enough to review in minutes and valuable enough to release on its own.

The agent takes it to heart. Asked to let customers pause their subscription, it comes back with three tidy pull requests. The first lets a customer pause for exactly one month, and billing skips their next invoice. The second lets them choose how long to pause for. The third resumes their subscription automatically and emails them a reminder the week before. Each one is useful to a customer the day it ships.

And the engineer who asked for the feature looks at them and says: "I can't review this in pieces. Can you just do it all in one PR, so I can see the whole thing?"

The agent, being an agent, happily obliges.

The skill is perfect. It just isn't the agent that needs it.

## Yes, use the agents

After I published [Mind the Plumbing]({% post_url 2026-11-23-mind-the-plumbing %}), an acquaintance raised a question: *do your practices have to mature before you can adopt AI, or can adopting AI help them mature?*

My instinct is that it's the latter. Agents are one of the best tools you'll ever have for building the foundations you're missing.

Some of the things I've seen agents do, quickly and well:

* Wrap characterisation tests around legacy code nobody dares touch, with mutation testing to prove those tests actually catch a change in behaviour.
* Turn a runbook only one person understands into a pipeline anyone can run.
* Bring a whole legacy system up in a dev container, fighting through every missing dependency so nobody else has to.
* Move production credentials from a config file into the password manager, so using them takes a person's fingerprint.
* Keep a team's glossary of domain terms honest, flagging new code that calls the same thing a "customer" in one place and a "client" in another.
* Build three throwaway versions of a screen, so the team can put them in front of a customer the same afternoon.

Some of that used to take me days. With an agent, it can take minutes.

But every one of those is a *practice*, and the story at the top is what happens when you hand a practice to an agent before the people using that agent understand the practice themselves.

## Every guardrail can be walked around

In my experience, any protection you build can be worked around, and the people most likely to work around it are the ones who don't understand what it's protecting them from.

**Thin slices** are the example I started with. An agent can slice work beautifully. But thin slices exist so you can work *iteratively*: each slice is a complete, working version of the feature that you can learn from, and the next one evolves it. Without that understanding, it's easy to hear *incrementally* instead, building the feature in parts that only make sense together. Then a stack of small pull requests feels like fragments rather than evolution, and when things feel fragmented, the instinct is to put them back together. So you ask for the big one. If you don't understand why you're doing a practice, you won't keep doing it.

**Tests** go the same way. An agent can write characterisation tests around legacy code in an afternoon. They pin down what the code does today, right or wrong, so when one fails it isn't telling you that you broke something. It's asking whether you meant to change that. Say you're adding subscription pausing, and a test around how invoices are prorated starts failing. Maybe pausing should change proration. Maybe it shouldn't. Answering that means understanding how billing is supposed to work, while updating the test to the new numbers takes a minute. If you don't know what the test is for, the minute wins, and the question never gets asked.

**Feature flags** are a gift to a team that knows how to use them, and a trap for one that doesn't. An agent will happily wrap every change in a flag. A team that doesn't understand gradual rollout will switch it on for every customer at once, and a team that doesn't understand flags as a debt will still have them all in the code two years later.

**Checks** are only as good as the response to them. An agent can flag the code that suddenly starts calling customers "clients". An engineer on a deadline can add a comment telling the check to ignore it.

Even the **fingerprint** has a person on the other end of it. If approving production access becomes a reflex, the sensor is just a slower way of saying yes.

None of this is the agent's fault. It does exactly what it's asked, and the asking is still done by people.

## You can't install the why

It's tempting to think the answer is better skills. Write them more carefully, make them stricter, have them refuse to produce a big pull request. And sometimes that's worth doing. But it misses something.

A skill can carry the *what*. It can't carry the *why*, and the why is the part that does the work when something unexpected happens. A team that understands why thin slices matter will slice well in situations no skill anticipated. A team that's only following the skill will stop the moment the skill gets in their way.

There's a practical problem, too. From what I'm seeing, skills and instructions are surprisingly weak against what a model gravitates towards from its training: *instructions nudge, but training pulls*. A rule that nobody on the team really believes in won't hold up for long against an agent's habits, or a person's.

And there's no single right answer to encode. The right slice for a team shipping software as a service isn't the right slice for one shipping packaged software that customers install themselves. The right amount of process for a regulated business isn't the right amount for a startup. A skill freezes one team's answer to one context. Judgement is what lets you find a new answer when the context changes.

So whatever you encode, the people using it still need to understand it. Otherwise you haven't built a practice. You've built a suggestion.

## Invest in the people

None of this means agents can't help here. It means they're helping with a different job: not replacing understanding, but building it.

**Make the why part of the work.** When an agent produces five small pull requests, that's a conversation, not a chore. Why is the first one invisible to users? What would go wrong if it shipped with the last one? Pairing is the best place for that conversation, because it happens while the decision is being made, not in a review three days later.

**Use the agent as a tutor, not just a builder.** Agents are endlessly patient. Ask one *why* a slice is cut where it is, why a test pins down behaviour that looks wrong, what a flag is protecting. Kent Beck has written about [being coached by the genie](https://newsletter.kentbeck.com/p/augmented-coding-coached-by-the-genie) while he learns. The same goes for teams learning practices they've only ever read about.

**Write the skills together.** If your agents follow a skill about slicing, the team should have argued about what goes in it. A skill the team wrote is a working agreement made executable. A skill someone dropped into the repo is a rule waiting to be worked around.

**Notice when someone walks around a guardrail.** The engineer asking for one big pull request isn't being difficult. They're telling you something about what they don't yet understand, or about what their review process rewards. Both are worth knowing, and both are fixed by people, not prompts.

## The agent was never the problem

Go back to the team at the start. They don't have a tooling problem. Their skill works perfectly, and their agent did exactly what it was told, twice.

What they have is a gap between the practice they'd written down and the understanding of the people using it. No agent can close that gap for you. But an agent can give your team the time, the examples and the patient explanations to close it themselves.

Give the agent the skills. Give your people the reasons.
