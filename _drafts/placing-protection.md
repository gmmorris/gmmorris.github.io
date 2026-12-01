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

After I published [Mind the Plumbing]({% post_url 2026-11-23-mind-the-plumbing %}), an acquaintance raised a question. I'd touched on in this in post, but clearly hadn't expanded on enough: *do your practices have to mature before you can adopt AI, or can adopting AI help them mature?*

My instinct is that it's the latter, as I suggested at the time: point AI at the foundations you're shortest on. Some of the best uses of AI I've seen have been in bolting the route: using agents to drill in the very anchors that let the whole team climb higher. The conversation around AI has a habit of sorting every opinion into "for" or "against", and caution tends to get filed under "against". But setting the foundations isn't meant to slow anyone down. They're what let you go faster without falling off.

So my answer is simple: climb, and place protection as you go.

## Pitch by pitch

In the last post, I mapped the confidences a team needs against how much it hands to agents, from autocomplete at the centre to autonomous agents in the cloud at the edge.

![The confidences placed on five rings of agentic engineering, from autocomplete at the centre to agents in the cloud at the edge, each on the ring where agents start to depend on it](/images/2026/11/mind-the-plumbing-agentic.svg)

It's easy to read that diagram as a set of gates: collect the right confidences, and only then are you allowed out to the next ring. That's on me. A map of what each level depends on says nothing about how you get there, and the answer is that you get there by using the ring you're on.

Read those rings as pitches on a climb. Each pitch is a level of adoption you can work at safely, given the protection below you. And each one is also where you place the protection you'll need for the next. You can choose to climb above your gear, however far as your risk apetite takes you.

Two words of warning before the route description. It's *my* route: your rock is different from mine, and so is your gear. The order isn't a rule, it's entirely context dependent.

### First pitch: autocomplete and chat

**What you're handing over:** the typing, and some of the asking. The agent suggests the next few lines, or answers a question you might once have asked the room, and the pair decides what to keep.

**What gets riskier:** compared with writing every line yourselves, not much, which is why it's the place to start. But risk creeps in. A suggestion that looks right is easy to accept without reading, and a confident answer in a chat is easy to believe without checking. And every question you ask an agent is one you didn't ask the room. Asking the room is how knowledge spreads through a team, how you make unexpected discoveries, and gain context. [Osmotic communication is invaluable]({% post_url 2022-02-20-remote-isnt-distributed %}), and is easy to lose when you reach for an agent by default. Do that a hundred times a day, and what started as a shortcut becomes the team's habit.

**Placing protection:** shared understanding. Picture a pair working on a piece of legacy billing code that neither of them has touched before. They ask the agent to walk them through it. Part of the answer sounds a bit off, and they're not sure why, so they ask the room. Someone turns round: "Oh, cancelled customers still pay. In billing, 'cancelled' means they're leaving, not that they've left." No agent was going to tell them that, but an agent can make sure nobody has to ask again. The pair has it draft an Architecture Decision Record on the spot, and add "cancelled" to the team's glossary of domain terms. That glossary is the kind of artefact teams have always started and never kept up: keeping it true to the code was simply too much manual effort. Now an agent can do it as part of CI, flagging new code that uses a term the glossary doesn't know, or uses a known one to mean something else. The flags pile up on a list, and once a week the team spends twenty minutes on it. Is this a new term we need? A second name for something we already have? Or are two parts of the system using "cancelled" to mean different things? That last one is a boundary waiting to be drawn, and that's a conversation only the team can have.

*Protection placed:* "We all know why it works this way".

### Second pitch: an agent in the IDE

**What you're handing over:** the writing. The agent proposes a complete change, often across several files, and the pair reads every line of it before it goes anywhere.

**What gets riskier:** with autocomplete, you make every decision; the machine just types faster. Once an agent writes whole changes, it starts making decisions for you: how to structure the code, which edge cases matter, what *done* means. Those decisions arrive fluent and plausible, and [we're inclined to accept an agent's lean]({% post_url 2026-11-08-whose-decision-was-that-anyway %}). Reading every change only protects you if you understand the system well enough to spot a wrong decision, and you're comfortable saying so. That's the protection you began to place on the first pitch.

There's more: an agent only sees the part of the system you've pointed it at. Start it in one repository, and it has no way of knowing that its change will break something in another. People find that confusing; for an agent, it's invisible, unless you give it access to everything and have it read the lot, which you'll pay for in context and tokens.

**Placing protection:** a safety net, and a fence. That billing code is legacy: years old and barely tested. So before the pair asks an agent to change it, they have it write characterisation tests that pin down what the code does today, with mutation testing to prove those tests actually catch something. Only then do they start changing it. No agent marks its own homework, so a different one writes the tests from the one making changes. They have the agent audit who, and what, can reach production, and tighten it, so the agent plays by the same rule as everyone else: no more access than the work needs, and no production credentials. And once, on purpose, they point an agent at the whole system and have it map what depends on what — documenting as it goes. The surprises in that map are where they draw clearer boundaries, with contracts and tests holding each side to them, so a change in one place can't unexpectedly break another.

Notice who did most of that work. The agent did the digging; the pair decided what mattered. These are the jobs every team knows it should do and never finds time for, and they're exactly what this pitch is for.

*Protection placed:* "I can change this without fear", "Nothing I do reaches production by accident" and "I can hold a whole change in my head".

### Third pitch: an agent that runs your tools

**What you're handing over:** the doing. The agent runs the tests, scripts and commands itself, inside the guardrails you've built, and the pair reviews what it did rather than every step of how.

**What gets riskier:** the agent stops writing and starts acting. Once it can run a whole process end to end (write the code, commit it, push it), it also tends to go well beyond the scope of what you asked for. You wanted a bug fixed; you got the bug fixed, three files refactored and a dependency upgraded, all in one confident push. Each extra change is one more decision nobody asked for, and the bigger the change, the harder it is to see what's in it.

**Placing protection:** a path to production nobody has to babysit. The billing service still deploys from a runbook, and the one person who knows which steps are safe to skip. The pair has the agent turn it into a pipeline, containerise the whole system with everything it needs to run (its own database, its own queues, no shared staging server everyone tiptoes around), generate seeded data in the shape of production, and write the smoke tests. (I've had agents build pipelines like this in minutes; it used to take me days.) But the pair decides what the pipeline must guarantee, and reads every gate the agent adds, because a pipeline nobody understands is just a faster runbook nobody understands. And they make small the default: one change, one commit, straight to trunk, so an agent's "while I was in there, I also…" sticks out like a sore thumb.

*Protection placed:* "Whatever I finish today can go live today" and "I can spin up the whole system in minutes".

### Fourth pitch: agents in the background

**What you're handing over:** your attention. Several agents work on separate pieces in parallel while the pair gets on with something else, and you look at the results afterwards.

**What gets riskier:** you're no longer watching. Problems surface after the fact, and some don't surface at all. Kent Beck has [pointed out](https://newsletter.kentbeck.com/p/features-and-options-revisited) that left to themselves, agents focus on features and quietly spend the optionality that keeps a system easy to change. With one agent in front of you, you can catch that. With several working in the background, the features pile up, and the options drain away where nobody is looking.

**Placing protection:** a way back, and a way to learn. Now that the pair isn't watching every change, they make sure they can undo any of them: the agents wrap new work in feature flags, add the observability that shows when something's off, and make rollback boring. The spare capacity goes into learning, too. Agents build three throwaway versions of the new invoicing screen, and the pair takes them to a customer that afternoon. But the pair decides when to stop adding features and start tidying; agents will happily do the tidying, they just never think to. And the Friday retro gains a new question: which of our agent workflows actually helped this week? Be clear about who's doing the work there, though. Learning from your mistakes is a human practice, built on trust and psychological safety, and no agent is going to make your team better at it. What an agent can do is sharpen the conversation: wire one up to your observability, your bug reports, your board and your Slack, and the team can ask it questions in the middle of the retro, instead of arguing from memory.

*Protection placed:* "If I'm wrong, I can undo it in minutes", "If we're off track, we'll find out fast", and "We'll be better next week than we were last week".

### Fifth pitch: agents in the cloud

**What you're handing over:** the whole loop. Agents take a piece of work from request to production, in the cloud, with less and less supervision along the way.

**What gets riskier:** a change can reach your customers before any person has looked at it. Everything that could go wrong on the earlier pitches can now go wrong in production, at machine speed, in someone's name.

**Placing protection:** knowing what's going out, and how. Teams will draw this line in very different places. One will happily let agents ship changes to its billing engine; another will keep them to button colours and copy. Both can be right. What matters is that the line is drawn on purpose, and that everyone can see it. The pair maps the system by how much damage a change could do, and agents earn autonomy area by area, starting where mistakes are cheap. Anything touching the risky areas still comes to a person, automatically, whether or not the agent thinks to ask. And nothing goes out quietly: every agent change arrives with a plain account of what changed, why, and who asked for it, rolls out to a handful of customers first, and rolls itself back when the numbers move the wrong way.

*Protection placed:* all of the above, kept in good repair.

## Ordered by risk, not by prerequisite

The pitches come in an order, so it's worth being clear about what that order means. It's an order of risk. Autocomplete is about the lowest-risk way there is to use AI; an autonomous agent making decisions in the cloud is about the highest. Each confidence sits on the pitch where that level of risk starts to depend on it.

That isn't the same as saying you have to place them in that order. If you're leading a team from autocomplete to autonomous agents, step by step, this is roughly the order I'd tackle them in. But in your context, a confidence further up the route might matter more than one lower down, and there's often a good case for tackling it first. The high-risk confidences aren't only about AI. Undoing a change in minutes, or knowing nothing reaches production by accident, matters every time you release software, whoever, or whatever, wrote it. Place that protection early, and it pays off long before an agent ever needs it.

In fact, an autonomous agent isn't so different from an autonomous engineer. The protection that lets you trust one is largely the protection that lets you trust the other. There's one important difference, and it's captured in a line [attributed to a 1979 IBM training slide](https://simonwillison.net/2025/Feb/3/a-computer-can-never-be-held-accountable/): *"A computer can never be held accountable, therefore a computer must never make a management decision."* You can't hold an agent accountable. When an agent makes a decision in the cloud, it makes it in someone's name, and if you're the most senior person in the room, that someone is you. In recent years, I've often been the most senior person in the room, and that's the lens I look at all of this through.

## Don't climb too far above your gear

The order matters less than the rule underneath it. **Never climb too far above your last piece of protection.**

A team that hands background agents its delivery before it can roll back in minutes is a long way above its last piece. So is a team running agents with production credentials because setting up proper access felt like a chore. They may get away with it for a while. Climbers often do, right up until they don't. But when they fall, they fall a long way, and the fall takes things with it.

The good news is that you rarely need to stop climbing to place protection. Almost every piece I've described can be placed *with* the agents you're already using. That's the whole point: your AI adoption doesn't have to be capped by the maturity of your practices, if you use it to mature them.

## The gear doesn't place itself

This is the part I most want to land, because without it, everything above becomes another confident prescription: **We can't use agents to force teams to mature their practices.**

None of this works on its own. 

**A practice without the why doesn't hold.** You can have an agent default to short-lived branches, but if the team doesn't understand why short-lived branches matter, they'll work around them the first time it's inconvenient. A piece of protection placed without understanding is a piece that pulls out of the rock when you fall on it.

**Nobody should climb alone.** In XP, the belayer is your pair: the person watching the piece you've just placed and saying "I wouldn't put my weight on that." Pairing (and code reviews, I suppose) is how the *why* gets questioned, explained and passed on while the work is happening. An agent can carry the rack all day, but it can't hold the rope, because it can't be held accountable for dropping you.

**Some protection only people can place.** For two of the confidences on my map, "I can say when something's wrong" and "We'll be better next week than we were last week", I haven't found anything an agent can do to help build them, and I'm not sure I'd want it to either. They rest on trust and psychological safety, and those are built between people, slowly, by how they treat each other. If anything, they matter more as agents do more, because they're how a team notices when the agents are leading it astray.

**Agents don't police themselves.** It's tempting to think you could encode your practices in skills and instructions and let the agents keep everyone honest. From what I'm seeing in practice, and hearing from colleagues in the AI security space, those instructions are surprisingly weak against what a model gravitates towards from its training. *Instructions nudge, but training pulls.*

**And there's no single right way to enforce.** If there were one objectively right way to build software, we'd have converged on it decades ago. We haven't, and not because we're stupid: different contexts call for different practices, and sometimes even for different goals. "Ship it today" means something very different for packaged software than for SaaS, and a regulated business may keep a heavyweight change-approval process that [DORA's research](https://dora.dev/capabilities/streamlining-change-approval/) says hurts delivery, because it produces a result the business can defend in front of a regulator, and staying in business means staying aligned with the regulator. That team isn't doing it wrong; it's optimising for something different. Hand the enforcing to the tools, and you quietly adopt someone else's defaults, shaped for nobody's context in particular. So yes, adopting AI can help your practices mature, and it's one of the best tools you have for doing it. Agents can help you place the protection, and help keep it there. But every route is different rock, and someone has to look at the rock in front of them and decide where each piece goes. That's judgement, and it's exactly where I want to go next.

Climb on.
