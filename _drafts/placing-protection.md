---
layout: post
title: "Placing Protection"
subtitle: "Using AI to build the foundations it depends on"
categories: [Agentic-Extreme-Programming]
tags: [extreme programming, lean, DORA, Agentic Engineering]
icon: seedling
description: "Agents can build the foundations your team is missing, but which ones, and when? Like a lead climber, you place protection as you go, with a partner holding the rope. Climbing solo is for Alex Honnold."
image-desc: "The Leader and the Second"
image: "/images/banners/placing-protection.png"
---
{% assign skill_issue = site.posts | where: "title", "A Skill Issue" | first %}

A lead climber doesn't start a route with the protection already in place. They tie into the rope, climb a few metres, and place a piece of gear into a crack. That's their protection. They clip the rope through it, and climb on. If they fall, they fall as far as that last piece, not all the way to the ground.

Every piece they place is what makes the next stretch worth attempting. And the further a climber goes above their last piece, the longer and harder any fall becomes.

Nobody waits at the bottom of the cliff until every piece of protection is in place. That isn't how you get up a route. But nobody sensible climbs a hundred metres without placing any, either. Unless they're Alex Honnold, who really shouldn't be the role model for your release process.

## Which piece, and when

In [A Skill Issue]({{ skill_issue.url }}), I wrote that agents are one of the best tools you'll ever have for building the foundations your team is missing, and that those foundations only hold if the people using them understand why they're there. What I left open is *which* foundations to build, and *when*.

It's tempting to treat that as a speed limit: build all the foundations first, and only then start using agents in earnest. But that's waiting at the bottom of the cliff. The foundations are what let you go faster without falling off, and the agents are how you build them. So my answer is the same as the climber's — climb, and place protection as you go.

## Pitch by pitch

In [Mind the Plumbing]({% post_url 2026-11-23-mind-the-plumbing %}), I mapped out the *confidences* a team needs against the degree of agency they can afford to hand over to an agent. From autocomplete at the centre to autonomous agents in the cloud at the edge.

![The confidences placed on five rings of agentic engineering, from autocomplete at the centre to agents in the cloud at the edge, each on the ring where agents start to depend on it](/images/2026/11/mind-the-plumbing-agentic.svg)

It's easy to read that diagram as a set of gates: collect the right confidences, and only then are you allowed out to the next ring. That's on me. A map of what each level depends on says nothing about how you get there, and the answer is that **you can get there by using the ring you're already on**.

Read those rings as pitches on a climb instead. Each pitch is a level of adoption you can work at safely, given the protection below you. Each one is where you place the protection you'll need to climb the next. You can choose to climb above your gear, as far as your risk appetite takes you.

The route below is *a* route, not *the* route. It's based on the route my teams, and colleagues' teams, have taken. Your rock face is different to mine, and so is your gear, so you should pick your own route.

### First pitch: autocomplete and chat

{% capture risk_first %}
On this pitch, you're handing over the typing, and some of the asking. The risk is small, but real: a plausible suggestion gets accepted without being read, a confident answer gets believed without being checked, and every question you ask the agent is one you didn't ask the room, which chips away at [how knowledge spreads through a team]({% post_url 2022-02-20-remote-isnt-distributed %}). Reach for the agent by default a hundred times a day, and quickly what began as a shortcut becomes the team's habit.
{% endcapture %}
{% include highlight.html label="What you're handing over" content=risk_first %}

**Use AI to build a shared understanding**. Picture a pair working on a piece of legacy billing code that neither of them has touched before. They ask the agent to walk them through it. Part of the answer sounds a bit off, and they're not sure why, so they ask the room. Someone turns round: "Oh, cancelled customers still pay. In billing, 'cancelled' means their subscription won't renew, not that they've left already." No agent was going to tell them that, but an agent can help them make sure nobody has to ask again. The pair has it draft an Architecture Decision Record on the spot, and add "cancelled" to the team's glossary of domain terms. That glossary is the kind of artefact teams have always started and never kept up: keeping it true to the code was simply too much manual effort. For now, the check runs on their own laptops: a Git hook, or a skill their agent follows, that flags any new code using a term the glossary doesn't know, or a known one to mean something else. Later, once agents run on their own, the same check moves into CI.

Instead of carrying the answer in their heads, the pair used the agent to build it into the system, where it keeps working for the whole team.

*Protection placed:* ["We all know why it works this way"]({% post_url 2026-11-23-mind-the-plumbing %}#we-all-know-why-it-works-this-way).

### Second pitch: an agent in the IDE

{% capture risk_second %}
This is where it gets riskier: you're handing over the writing. The agent proposes whole changes, and with them, decisions: how to structure the code, which edge cases matter, what *done* means. They arrive fluent and plausible, [which makes us more inclined to accept the agent's lean]({% post_url 2026-11-08-whose-decision-was-that-anyway %}). Making it worse, an agent only sees the part of the system you've pointed it at. Start it in one repository, and it has no way of knowing its change breaks something in another.
{% endcapture %}
{% include highlight.html label="What you're handing over" content=risk_second %}

This is a big pitch, and a huge step forward on its own. An agent that writes whole changes already transforms how a pair works, and it's also the agent you'll use to place more protection than on any other pitch.

Start with a safety net. The billing code is barely tested, so before anyone changes it, the pair has an agent write characterisation tests that pin down what it does today, with mutation testing to prove those tests actually catch a change in behaviour.

Then a map. The pair has an agent trace the billing flow and mark where one part of the system ends and another begins. As with the glossary, the value is in keeping that map true, and the check starts the same way: a hook or agent skill on the laptop that flags any change crossing one of those lines, moving into CI later. Either way, when the accounts code, where "cancelled" means the customer has gone, reaches into billing's data, where it means their subscription won't renew, it gets caught. Same word, two meanings, and now the team knows exactly where the line between them belongs.

Then the deploy. Billing still ships from a runbook, and only one person knows which steps are safe to skip. So the pair sits down with them and has the agent turn it into a pipeline, asking about every step it doesn't understand. (I've had agents build pipelines like this in minutes; it used to take me days.) The pair decides what the pipeline has to guarantee, because a pipeline nobody understands is just a faster runbook nobody understands.

And finally, the credentials. As befits a legacy system, billing still expects them in a config file on the laptop. Rather than rebuild it, the agent moves them into the password manager, behind the laptop's fingerprint reader, with a small shim so the old scripts don't notice. Anything reaching for production now needs a person's touch. Agents, conveniently, don't have fingers.

Notice who did most of that work, and what the agent still isn't doing. It wrote the tests, drew the map, turned the runbook into a pipeline and locked the credentials behind a fingerprint, but the pair ran them. It's building the protection that will let you hand it the tools on the next pitch.

*Protection placed:* ["I can change this without fear"]({% post_url 2026-11-23-mind-the-plumbing %}#i-can-change-this-without-fear), ["I can hold a whole change in my head"]({% post_url 2026-11-23-mind-the-plumbing %}#i-can-hold-a-whole-change-in-my-head), ["Whatever I finish today can go live today"]({% post_url 2026-11-23-mind-the-plumbing %}#whatever-i-finish-today-can-go-live-today) and ["Nothing I do reaches production by accident"]({% post_url 2026-11-23-mind-the-plumbing %}#nothing-i-do-reaches-production-by-accident).

### Third pitch: an agent that runs your tools

{% capture risk_third %}
Now you're handing over the doing. The agent stops suggesting and starts acting: it runs the scripts, the commands and the tools connected to your systems, and every one of them can change something, in your name. It also reads as it acts, and logs, tickets and error messages can steer it somewhere you never intended. And given the run of the place, agents wander: you asked for a bug fix, and got the fix, three refactored files and a dependency upgrade, in one confident push.
{% endcapture %}
{% include highlight.html label="What you're handing over" content=risk_third %}

The pair wants to start letting the agent run things: tests, scripts, migrations. The trouble is where it would run them. Billing is notoriously hard to set up locally, so most people test against the shared staging environment, and nobody wants an agent experimenting there.

So the first job they give it is to build somewhere safe to work: the whole billing system, running in a dev container on the laptop. With the credentials now behind a fingerprint, the agent can't reach anything beyond the laptop unless one of them touches the sensor, so they can let it loose: starting Docker, installing what's missing, running migrations, failing and trying again.

Most of what scrolls past is familiar. The agent hits the same walls everyone hits setting billing up. The difference is that every fix gets written down. When it discovers that billing won't start without the old message queue running, that goes straight into the container setup instead of into someone's memory.

By the end of the afternoon, anyone on the team, and any agent, can bring up a full copy of billing in minutes, with its own database, its own queues and test data shaped like production. From now on, when the agent runs something, it runs it there.

Instead of everyone fighting the same setup, the pair watched the agent fight it once, and built what it learned into the system.

*Protection placed:* ["I can spin up the whole system in minutes"]({% post_url 2026-11-23-mind-the-plumbing %}#i-can-spin-up-the-whole-system-in-minutes).

### Fourth pitch: agents in the background

{% capture risk_fourth %}
Here, you're handing over your attention. Several agents work in parallel while the pair gets on with something else, and problems surface after the fact, if at all. Kent Beck has [pointed out](https://newsletter.kentbeck.com/p/features-and-options-revisited) that left to themselves, agents favour features over the optionality that keeps a system easy to change. With several working in the background, the features pile up and the options drain away where nobody is looking.
{% endcapture %}
{% include highlight.html label="What you're handing over" content=risk_fourth %}

This is another big pitch, and an inflection point. Until now, you've been working with an agent; from here, you're managing several, and you're no longer watching what they do.

The pair tries it on their next feature: letting customers pause their subscription. Instead of building it together with one agent, they'll hand it to three running in the background, and come back to review what they've done. That raises questions they've never had to answer, because until now they were watching every step.

**How do you split the work?** Three agents on one big change will trip over each other, and produce a pull request nobody can review. So first, agents build three throwaway versions of the pause screen, and the pair takes them to a customer that afternoon. What they learn shapes the slices: pause for a month, then choose how long, then resume automatically. The pair argues about those slices before anything is built, because that argument is how they learn why the slices are cut where they are. Each slice becomes a job for one background agent, and a change small enough to review properly when the pair gets back to it.

**How do you know if something's gone wrong?** Nobody is watching the agents, so problems will surface in production, not on screen. The agents wrap each slice in a feature flag and add monitoring for what billing actually cares about: invoices issued, payments taken, subscriptions paused and resumed. If paused customers start getting charged, an alert says so before support does.

**And how do you get back?** When that alert fires, whoever's on call never saw the change being written, so undoing it can't depend on understanding it. Switching off the flag has to be enough, so it gets tested as carefully as switching it on. Before each slice goes live, an agent runs it in the containerised copy of billing from the last pitch, with the flag on and with it off, and checks that either way, every test passes and the spans show up properly in observability.

One more agent gets a standing job: every week, it reads the change history and brings the pair a shortlist of the places that are getting harder to change. The pair decides what to tidy, and when.

Instead of watching every change, the pair built ways to split the work, spot trouble and back out of it into the system, so they can let the agents run and still sleep at night.

*Protection placed:* ["If I'm wrong, I can undo it in minutes"]({% post_url 2026-11-23-mind-the-plumbing %}#if-im-wrong-i-can-undo-it-in-minutes) and ["If we're off track, we'll find out fast"]({% post_url 2026-11-23-mind-the-plumbing %}#if-were-off-track-well-find-out-fast).

### Fifth pitch: agents in the cloud

{% capture risk_fifth %}
And finally, you hand over the whole loop. Agents take work from request to production with less and less supervision, so a change can reach your customers before any person has looked at it, in someone's name.
{% endcapture %}
{% include highlight.html label="What you're handing over" content=risk_fifth %}

Which changes can agents ship without a person looking? Teams draw that line in very different places: one lets agents ship changes to its billing engine, another keeps them to button colours and copy. Both can be right, as long as the line is drawn on purpose. Agents can help draw it with evidence rather than gut feel: have one read your incident history and failed changes, and draft a map of where changes tend to hurt.

Holding that line takes surprisingly little that's new. The protection placed on the lower pitches does the same job it always did; the difference is that nobody's watching when it does it.

Take a change an agent writes at 3am: a banner on the checkout page, nudging new customers towards an annual plan. It passes every test and touches nothing on the wrong side of the line, so the pipeline sends it out behind a flag to a handful of customers. But the agent doesn't walk away. For the next half hour it watches the observability, and annual sign-ups do tick up, but sign-ups overall are falling: faced with the bigger number, some people are leaving without buying anything. So it switches the flag off, watches sign-ups recover, and leaves the pair a note to find with their morning coffee.

Instead of deciding release by release whether to trust the agents, the team drew the line on purpose, and let the protection they'd already placed hold it.

*Protection placed:* all of the above, kept in good repair.

## Practise the hard moves close to the ground

Each pitch is a little more exposed than the last, but that doesn't make it a sequence you have to follow. Climbers will often rehearse a route's hardest moves close to the ground, where it's safe. Do the same. Being able to undo a change in minutes, or knowing nothing can reach production by accident, matters however you release software, whoever or whatever wrote it. If that's where your team is weakest, start there. Place the protection your context needs most, not the one the route above suggests next.

## Don't climb too far above your gear

Wherever you start, one rule holds. **Never climb too far above your last piece of protection.**

A team that hands background agents its delivery before it can roll back in minutes is a long way above its last piece. So is a team running agents with production credentials because setting up proper access felt like a chore. They may get away with it for a while. Climbers often do, right up until they don't. But when they fall, they fall a long way, and the fall takes things with it.

The good news is that you rarely need to stop climbing to place protection. Almost every piece I've described can be placed *with* the agents you're already using. That's the whole point: your AI adoption doesn't have to be capped by the maturity of your practices, if you use it to mature them.

Just remember that a piece placed without understanding is a piece that pulls out of the rock when you fall on it. That was the point of [A Skill Issue]({{ skill_issue.url }}). The agent can place the gear, but the team has to know why it's there.

## Someone has to hold the rope

An autonomous agent isn't so different from an autonomous engineer. The protection that lets you trust one is largely the protection that lets you trust the other.

There's one important difference, though, and it's the reason none of this can be handed over entirely. It's captured in a line [attributed to a 1979 IBM training slide](https://simonwillison.net/2025/Feb/3/a-computer-can-never-be-held-accountable/): *"A computer can never be held accountable, therefore a computer must never make a management decision."* You can't hold an agent accountable. When an agent makes a decision in the cloud, it makes it in someone else's name, and if you're the most senior person in the room, that someone is you. In recent years, I've often been the most senior person in the room, and that's the lens I look at all of this through.

**Nobody should climb alone.** In XP, the belayer is your pair: the person watching the piece you've just placed and saying "I wouldn't put my weight on that." An agent can carry the rack all day, but it can't hold the rope.

**Some protection only people can place.** For two of the confidences on my map, "I can say when something's wrong" and "We'll be better next week than we were last week", I haven't found anything an agent can do to help build them, and I'm not sure I'd want it to either. They rest on trust and psychological safety, and those are built between people, slowly, by how they treat each other. If anything, they matter more as agents do more, because they're how a team notices when the agents are leading it astray. The most an agent can do is support them. Wire one up to your observability, your bug reports, your board and your Slack, and a team can ask it questions in the middle of a retro instead of arguing from memory. It sharpens the conversation; it doesn't have it for you.

So place protection as you climb, and let the agents carry the gear. They can help you place it, and help keep it there. But every route is different rock, and someone has to look at the rock in front of them and decide where each piece goes. That's judgement, and I wouldn't delegate it if I were you.

Climb on.
