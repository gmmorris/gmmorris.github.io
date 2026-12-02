---
layout: post
title: "Placing Protection"
subtitle: "Using AI to build the foundations it depends on"
categories: [Agentic-Extreme-Programming]
tags: [extreme programming, lean, DORA, Agentic Engineering]
icon: seedling
description: "Do your practices have to mature before you can adopt AI, or can adopting AI help them mature? Like a lead climber, you place protection as you go, with a partner holding the rope. Climbing solo is for Alex Honnold."
image-desc: "The Leader and the Second"
image: "/images/banners/placing-protection.png"
---
A lead climber doesn't start a route with the protection already in place. They tie into the rope, climb a few metres, and place a piece of gear into a crack. That's their protection. They clip the rope through it, and climb on. If they fall, they fall as far as that last piece, not all the way to the ground.

Every piece they place is what makes the next stretch worth attempting. And the further a climber goes above their last piece, the longer and harder any fall becomes.

Nobody waits at the bottom of the cliff until every piece of protection is in place. That isn't how you get up a route. But nobody sensible climbs a hundred metres without placing any, either. Unless they're Alex Honnold, who really shouldn't be the role model for your release process.

## Not a speed limit

After I published [Mind the Plumbing]({% post_url 2026-11-23-mind-the-plumbing %}), an acquaintance raised a question: *do your practices have to mature before you can adopt AI, or can adopting AI help them mature?*

My instinct is that it's the latter, as I suggested at the time: point AI at the foundations you're shortest on. Some of the best uses of coding agents I've seen have been in *bolting the climbing route*: using agents to build the foundations a team is missing. The conversation around AI has a habit of sorting every opinion into "for" or "against", and caution tends to get filed under "against". But diverting your spend from shipping new feature to setting the foundations isn't meant to slow anyone down. These foundations are what lets you go faster without falling off.

So my answer is simple: climb, and place protection as you go.

## Pitch by pitch

In the last post, I mapped the *confidences* a team needs against how much it hands to agents, from autocomplete at the centre to autonomous agents in the cloud at the edge.

![The confidences placed on five rings of agentic engineering, from autocomplete at the centre to agents in the cloud at the edge, each on the ring where agents start to depend on it](/images/2026/11/mind-the-plumbing-agentic.svg)

It's easy to read that diagram as a set of gates: collect the right confidences, and only then are you allowed out to the next ring. That's on me. A map of what each level depends on says nothing about how you get there, and the answer is that you get there by using the ring you're already on.

If you read those rings as pitches on a climb. Each pitch is a level of adoption you can work at safely, given the protection below you. Each one is where you place the protection you'll need to climb the next. You can choose to climb above your gear, however far your risk apetite takes you.

The route below is *a* route, based on the route I've taken with my teams, or seen colleagues take: your rock is different from mine, and so is your gear, so you should pick your own route.

### First pitch: autocomplete and chat

{% capture risk_first %}
On this pitch, you're handing over the typing, and some of the asking. The risk is small, but real: a plausible suggestion gets accepted without being read, a confident answer gets believed without being checked, and every question you ask the agent is one you didn't ask the room, which chips away at [how knowledge spreads through a team]({% post_url 2022-02-20-remote-isnt-distributed %}). Reach for the agent by default a hundred times a day, and quickly what began as a shortcut becomes the team's habit.
{% endcapture %}
{% include highlight.html label="What you're handing over" content=risk_first %}

Use AI to build a shared understanding. Picture a pair working on a piece of legacy billing code that neither of them has touched before. They ask the agent to walk them through it. Part of the answer sounds a bit off, and they're not sure why, so they ask the room. Someone turns round: "Oh, cancelled customers still pay. In billing, 'cancelled' means their subscription won't renew, not that they've left already." No agent was going to tell them that, but an agent can help them make sure nobody has to ask again. The pair has it draft an Architecture Decision Record on the spot, and add "cancelled" to the team's glossary of domain terms. That glossary is the kind of artefact teams have always started and never kept up: keeping it true to the code was simply too much manual effort. For now, the check runs on their own laptops: a Git hook, or a skill their agent follows, that flags any new code using a term the glossary doesn't know, or a known one to mean something else. Later, once agents run on their own, the same check moves into CI.

Instead of carrying the answer in their heads, the pair used the agent to build it into the system, where it keeps working for the whole team.

*Protection placed:* "We all know why it works this way".

### Second pitch: an agent in the IDE

{% capture risk_second %}
This is where it gets riskier: you're handing over the writing. The agent proposes whole changes, and with them, decisions: how to structure the code, which edge cases matter, what *done* means. They arrive fluent and plausible, [which makes us more inclined to accept the agent's lean]({% post_url 2026-11-08-whose-decision-was-that-anyway %}). Making it worse, an agent only sees the part of the system you've pointed it at. Start it in one repository, and it has no way of knowing its change breaks something in another.
{% endcapture %}
{% include highlight.html label="What you're handing over" content=risk_second %}

This is a big pitch, and a huge step forward on its own. An agent that writes whole changes already transforms how a pair works, and it's also the agent you'll use to place more protection than on any other pitch.

Start with a safety net. The billing code is barely tested, so before anyone changes it, the pair has an agent write characterisation tests that pin down what it does today, with mutation testing to prove those tests actually catch a change in behaviour.

Then a map. The pair has an agent trace the billing flow and mark where one part of the system ends and another begins. As with the glossary, the value is in keeping that map true, and the check starts the same way: a hook or agent skill on the laptop that flags any change crossing one of those lines, moving into CI later. Either way, when the accounts code, where "cancelled" means the customer has gone, reaches into billing's data, where it means their subscription won't renew, it gets caught. Same word, two meanings, and now the team knows exactly where the line between them belongs.

Then the deploy. Billing still ships from a runbook, and only one person knows which steps are safe to skip. So the pair sits down with them and has the agent turn it into a pipeline, asking about every step it doesn't understand. (I've had agents build pipelines like this in minutes; it used to take me days.) The pair decides what the pipeline has to guarantee, because a pipeline nobody understands is just a faster runbook nobody understands.

And finally, the credentials. As befits a legacy system, billing still expects them in a config file on the laptop. Rather than rebuild it, the agent moves them behind the laptop's fingerprint reader, with a small shim so the old scripts don't notice. Anything reaching for production now needs a person's touch. Agents, conveniently, don't have fingers.

Notice who did most of that work, and what the agent still isn't doing. It wrote the tests, drew the map, turned the runbook into a pipeline and locked the credentials behind a fingerprint, but the pair ran them. It's building the protection that will let you hand it the tools on the next pitch.

*Protection placed:* "I can change this without fear", "I can hold a whole change in my head", "Whatever I finish today can go live today" and "Nothing I do reaches production by accident".

### Third pitch: an agent that runs your tools

{% capture risk_third %}
Now you're handing over the doing. The agent stops suggesting and starts acting: it runs the scripts, the commands and the tools connected to your systems, and every one of them can change something, in your name. It also reads as it acts, and logs, tickets and error messages can steer it somewhere you never intended. And given the run of the place, agents wander: you asked for a bug fix, and got the fix, three refactored files and a dependency upgrade, in one confident push.
{% endcapture %}
{% include highlight.html label="What you're handing over" content=risk_third %}

That fingerprint is what makes this pitch safe. With production out of reach, the pair can let the agent loose on the laptop: starting Docker, installing what's missing, running migrations, trying again and again to bring the whole billing system up in a dev container. They watch every command as it scrolls past. Most of it is the agent hitting the same walls everyone hits setting up billing, except this time each fix gets written down: "oh, it needs the old queue running first" goes straight into the container setup. By the end, anyone can bring up a full copy of billing in minutes, with its own database, its own queues, and seeded data in the shape of production.

Instead of everyone fighting the same setup, the pair watched the agent fight it once, and built what it learned into the system.

*Protection placed:* "I can spin up the whole system in minutes".

### Fourth pitch: agents in the background

{% capture risk_fourth %}
Here, you're handing over your attention. Several agents work in parallel while the pair gets on with something else, and problems surface after the fact, if at all. Kent Beck has [pointed out](https://newsletter.kentbeck.com/p/features-and-options-revisited) that left to themselves, agents favour features over the optionality that keeps a system easy to change. With several working in the background, the features pile up and the options drain away where nobody is looking.
{% endcapture %}
{% include highlight.html label="What you're handing over" content=risk_fourth %}

This is another big pitch, and an inflection point. Until now, you've been working with an agent; from here, you're managing several, and you're no longer watching what they do. So the protection that matters most is the kind that still works after the fact.

Start with the slices. Agents are good at something people find surprisingly hard: slicing work small. Before anything gets built, the pair has an agent break the story into steps that can each go live on their own, then argues about whether the slices make sense. Each slice becomes a piece one background agent can take, and small changes are easy to review, whoever wrote them.

Then a way back. Agents are good at the instrumentation most teams never quite get right. They wrap new work in feature flags, add observability tied to how the business actually behaves, and rehearse rollback in that copy of billing from the last pitch until it's boring.

Then a way to stay changeable. Agents are also good at noticing where a system is getting harder to change: have one go through the change history for the files that change most and break most, and bring the pair a shortlist. The pair decides what to tidy, and when.

And finally, a way to learn. Some of the spare capacity goes into finding out what customers actually want. Agents build three throwaway versions of the new invoicing screen, and the pair takes them to a customer that afternoon.

Instead of watching every change, the pair used the agent to build a way back and a way to learn into the system, so they can let the agents run and still sleep at night.

*Protection placed:* "If I'm wrong, I can undo it in minutes" and "If we're off track, we'll find out fast".

### Fifth pitch: agents in the cloud

{% capture risk_fifth %}
And finally, you hand over the whole loop. Agents take work from request to production with less and less supervision, so a change can reach your customers before any person has looked at it, in someone's name.
{% endcapture %}
{% include highlight.html label="What you're handing over" content=risk_fifth %}

Knowing what's going out, and how. Teams will draw this line in very different places: one lets agents ship changes to its billing engine, another keeps them to button colours and copy. Both can be right, as long as the line is drawn on purpose. Agents can help draw it with evidence rather than gut feel: have one read your incident history and failed changes, and draft a map of where changes tend to hurt. They can build the machinery, too: rules that send anything touching the risky areas to a person, whoever wrote it; rollouts that start with a handful of customers and roll themselves back when the numbers move the wrong way; and a plain note with every release saying what changed, why, and who asked for it. This is also where the earlier protection pays off: the glossary and map checks that started life as hooks on the pair's laptops now run in CI on every change, catching the code that crosses a line or misuses a word before any person would have looked. The team decides where the line sits, and moves it as the evidence builds.

Instead of deciding release by release whether to trust the agents, the team used them to build the rules and the evidence into the system, so the line is drawn once, and everyone can see it.

*Protection placed:* all of the above, kept in good repair.

## Practise the hard moves close to the ground

Each pitch is a little more exposed than the last, but that doesn't make it a sequence you have to follow. Climbers will often rehearse a route's hardest moves close to the ground, where it's safe. Do the same. Being able to undo a change in minutes, or knowing nothing can reach production by accident, matters however you release software, whoever or whatever wrote it. If that's where your team is weakest, start there. Place the protection your context needs most, not the one the route above suggests next.

## Don't climb too far above your gear

Wherever you start, one rule holds. **Never climb too far above your last piece of protection.**

A team that hands background agents its delivery before it can roll back in minutes is a long way above its last piece. So is a team running agents with production credentials because setting up proper access felt like a chore. They may get away with it for a while. Climbers often do, right up until they don't. But when they fall, they fall a long way, and the fall takes things with it.

The good news is that you rarely need to stop climbing to place protection. Almost every piece I've described can be placed *with* the agents you're already using. That's the whole point: your AI adoption doesn't have to be capped by the maturity of your practices, if you use it to mature them.

## The gear doesn't place itself

This is the part I most want to land, because without it, everything above becomes another confident prescription: **We can't use agents to force teams to mature their practices.**

None of this works on its own. 

**A practice without the why doesn't hold.** You can have an agent default to short-lived branches, but if the team doesn't understand why short-lived branches matter, they'll work around them the first time it's inconvenient. A piece of protection placed without understanding is a piece that pulls out of the rock when you fall on it.

**Agents don't police themselves.** It's tempting to think you could encode your practices in skills and instructions and let the agents keep everyone honest. From what I'm seeing in practice, and hearing from colleagues in the AI security space, those instructions are surprisingly weak against what a model gravitates towards from its training. *Instructions nudge, but training pulls.*

**And there's no single right way to enforce.** If there were one objectively right way to build software, we'd have converged on it decades ago. We haven't, and not because we're stupid: different contexts call for different practices, and sometimes even for different goals. "Ship it today" means something very different for packaged software than for SaaS, and a regulated business may keep a heavyweight change-approval process that [DORA's research](https://dora.dev/capabilities/streamlining-change-approval/) says hurts delivery, because it produces a result the business can defend in front of a regulator, and staying in business means staying aligned with the regulator. That team isn't doing it wrong; it's optimising for something different. Hand the enforcing to the tools, and you quietly adopt someone else's defaults, shaped for nobody's context in particular.

## Someone has to hold the rope

An autonomous agent isn't so different from an autonomous engineer. The protection that lets you trust one is largely the protection that lets you trust the other.

There's one important difference, though, and it's the reason none of this can be handed over entirely. It's captured in a line [attributed to a 1979 IBM training slide](https://simonwillison.net/2025/Feb/3/a-computer-can-never-be-held-accountable/): *"A computer can never be held accountable, therefore a computer must never make a management decision."* You can't hold an agent accountable. When an agent makes a decision in the cloud, it makes it in someone else's name, and if you're the most senior person in the room, that someone is you. In recent years, I've often been the most senior person in the room, and that's the lens I look at all of this through.

**Nobody should climb alone.** In XP, the belayer is your pair: the person watching the piece you've just placed and saying "I wouldn't put my weight on that." Pairing (and code reviews, I suppose) is how the *why* gets questioned, explained and passed on while the work is happening. An agent can carry the rack all day, but it can't hold the rope.

**Some protection only people can place.** For two of the confidences on my map, "I can say when something's wrong" and "We'll be better next week than we were last week", I haven't found anything an agent can do to help build them, and I'm not sure I'd want it to either. They rest on trust and psychological safety, and those are built between people, slowly, by how they treat each other. If anything, they matter more as agents do more, because they're how a team notices when the agents are leading it astray. The most an agent can do is support them. Wire one up to your observability, your bug reports, your board and your Slack, and a team can ask it questions in the middle of a retro instead of arguing from memory. It sharpens the conversation; it doesn't have it for you.

So yes, adopting AI can help your practices mature, and it's one of the best tools you have for doing it. Agents can help you place the protection, and help keep it there. But every route is different rock, and someone has to look at the rock in front of them and decide where each piece goes. That's judgement, and I wouldn't delegate that if I were you.

Climb on.
