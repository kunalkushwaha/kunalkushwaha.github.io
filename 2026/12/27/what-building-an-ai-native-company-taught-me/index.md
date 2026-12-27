# What Building an AI-Native Company Taught Me

> Four lessons from my work as Head of AI: start with context, bring AI to where people work, let everyone build, and choose carefully. With one thing to try for each.

- Author: Kunal Kushwaha (https://kunalkushwaha.github.io/about/)
- Published: 2026-12-27
- Tags: ai-native, ai-strategy, leadership, agents, organizations
- Canonical: https://kunalkushwaha.github.io/2026/12/27/what-building-an-ai-native-company-taught-me/

![Above, the wins people feel. Below, the stones they do not see.](https://kunalkushwaha.github.io/2026/12/27/what-building-an-ai-native-company-taught-me/hero.jpg)

Building an AI-native organization taught me many things this year. Most of them were not about models. They were about how AI reaches people, who can build with it, and how to choose what to build.

I want to share four of those lessons here. Every company is different, so take what fits yours.

## Where I started

I joined this year as Head of AI for a sports entertainment division. The brief I was given was simple, and it had two parts. If something can be done by AI, it should be done by AI. And everyone, including people who are not technical, should be able to use AI well.

So what can be done by AI? To me, it is the work that can be checked. In an AI-native company, agents do that work, and people keep the work that needs judgment. The two work side by side, and everyone knows which is which.

<figure><div class="fig-card"><picture><source media="(max-width: 640px)" srcset="work-1-who-does-what-mobile.svg"><img src="work-1-who-does-what.svg" alt="Three everyday examples. The agent takes the part that can be checked. A person keeps the part that needs judgment." loading="lazy" decoding="async"></picture></div><figcaption>Three everyday examples. The agent takes the part that can be checked. A person keeps the part that needs judgment.</figcaption></figure>

This is already how we work. AI agents are part of our daily work, next to people. One gives the first review of code. One sorts incoming bug reports. One watches the specs and asks the owner about gaps. Many of them suggest, and a person takes the next step. Some run on their own, within clear limits.

One rule helped me all year. I call it **one stone, one win**: lay a piece of the foundation, and give people something they can feel. I will come back to it after the four lessons.

## 1. Look for missing context before missing tools

Before building, we sat down with every team and asked the same questions. What slows you down? Where does AI help? Where does it let you down?

I expected to hear about missing tools. What I found was missing context. Knowledge lived in chats, documents, tickets and heads. AI could not see most of it, and it could not tell a draft from a decision. Many people were already good with AI, but they were good alone.

<figure><div class="fig-card"><picture><source media="(max-width: 640px)" srcset="work-2-same-question-mobile.svg"><img src="work-2-same-question.svg" alt="Alone, AI finds four versions of the answer. With shared context, it finds the decision." loading="lazy" decoding="async"></picture></div><figcaption>Alone, AI finds four versions of the answer. With shared context, it finds the decision.</figcaption></figure>

So we built one place that knows what the company has decided. I had carried that idea for a long time, and now the teams had named the need for it.

I also learned that more context is not always better. It can even make answers worse. Good context is chosen, not poured in.

**Try this:** Ask your AI tool about one thing your company has already decided. Count how many different answers it finds. That will show you where to start.

## 2. Bring AI to where people work

We improved the quality of the answers and measured it. They were much better, but people did not ask more. The idea was right. What I had to learn was the right way to give access.

First, we opened it in our chat tool. It was close to people, but they still had to stop and ask. Then we connected it to the agents people were already using, through MCP, a standard way to link AI agents to tools and data. That brought much better use.

Another agent taught me the same thing. Its first version waited for questions, and people were busy with their work, as they should be. So the next version watched the work instead. When a spec changed, it looked for gaps and asked the owner one short question. People acted on what it found.

Now I think AI should not only wait to be asked. It is better to offer the answer, or a few options to choose from.

<figure><div class="fig-card"><picture><source media="(max-width: 640px)" srcset="work-3-where-ai-shows-up-mobile.svg"><img src="work-3-where-ai-shows-up.svg" alt="A portal waits for people to visit. A comment inside the spec offers two answers to choose from." loading="lazy" decoding="async"></picture></div><figcaption>A portal waits for people to visit. A comment inside the spec offers two answers to choose from.</figcaption></figure>

> People do not visit agents. Agents should come to the work.

**Try this:** Take one AI tool that people have to visit. Put it inside something they already have open, and let it offer help first.

## 3. Help one person, then make it possible for everyone

I have been an engineer for more than twenty years, and I still build. The first assistant was one I built for myself, a chief of staff agent. I did not ask anyone to adopt it. People saw it working, and soon leadership asked if another team could have one too.

I also sat with colleagues every week, on their own work. We started from one real task that annoyed them, not from training.

This is a good way to start, but it does not scale. Too much went through me. The best advice I got was to stop building tools for one person at a time, and build what lets everyone build.

So we built a place where anyone can describe a tool in plain words, see a plan, and publish it to the team. Sign-in, storage, access and history are already there. Tools go through automatic checks and a review by a person before they are published.

<figure><div class="fig-card"><picture><source media="(max-width: 640px)" srcset="work-4-inbox-to-platform-mobile.svg"><img src="work-4-inbox-to-platform.svg" alt="First, requests came to my inbox. Now a colleague describes a tool, checks the plan and sends it to be published." loading="lazy" decoding="async"></picture></div><figcaption>First, requests came to my inbox. Now a colleague describes a tool, checks the plan and sends it to be published.</figcaption></figure>

A colleague who had never built software used it to build a tool for their own weekly work. It felt daunting at first. Now they enjoy it. For me, that is what the second part of the brief looks like.

**Try this:** Sit with one colleague and solve one task that annoys them. Then ask what they would need to do the next one without you.

## 4. Choose carefully, because building is now easy

Building an agent is cheap now. That makes choosing the real work. The brief told me what AI could do. It did not tell me what to do first.

Before we build anything, I ask four questions:

1. Is it a pain someone has named?
2. Is there an owner outside the AI team?
3. Is there one number it should move?
4. Where in their existing work will it show up?

<figure><div class="fig-card"><picture><source media="(max-width: 640px)" srcset="work-5-ideas-review-mobile.svg"><img src="work-5-ideas-review.svg" alt="The same four questions for every idea, and a date for everything we build. The ideas are examples." loading="lazy" decoding="async"></picture></div><figcaption>The same four questions for every idea, and a date for everything we build. The ideas are examples.</figcaption></figure>

Stopping is part of choosing. This year we retired one agent, paused one tool, and dropped another before it shipped. The one we retired was meant to act like an engineering manager. But the work was waiting on people, so a worker was more useful than another manager. A chief of staff kind of agent took its place. The third question would have shown me this earlier: the number we cared about was time spent waiting on people, and a manager agent does not move it.

I do not count that as waste. It is how the things that stayed earned their place.

> An experiment you cannot stop is not an experiment. It is a commitment.

**Try this:** Before the next experiment starts, write down its owner, its one number, and the date you will decide to keep it or stop it.

## The rule that connects them

A foundation is hard to love. Nobody thanks you for an AI gateway. If you only build foundations, people stop believing while they wait. If you only ship tools, people are happy for a month. Then every tool has its own keys, its own rules, and its own idea of what the company knows.

So I try to do both, in small steps: one stone, one win.

<figure><div class="fig-card"><picture><source media="(max-width: 640px)" srcset="work-6-stone-and-win-mobile.svg"><img src="work-6-stone-and-win.svg" alt="What people felt is above the line. What we laid is below it." loading="lazy" decoding="async"></picture></div><figcaption>What people felt is above the line. What we laid is below it.</figcaption></figure>

The win does not have to come from the same stone. What matters is the rhythm. Confidence in AI does not come from a vision. It comes from last week, when it helped.

## What to put in your foundation

These are the six stones in ours: what AI may never decide, shared context, one AI gateway, guardrails, measurement, and a feedback loop. You do not need all of them on day one.

<figure><div class="fig-card"><picture><source media="(max-width: 640px)" srcset="work-7-one-request-mobile.svg"><img src="work-7-one-request.svg" alt="One simple request, and the six stones it passes." loading="lazy" decoding="async"></picture></div><figcaption>One simple request, and the six stones it passes.</figcaption></figure>

Three things are easy to miss.

**What AI may never decide.** Agree on this early and write it down. It felt slow when we did it. It made everything after it faster, because nobody had to argue it again.

**Guardrails for each app.** One rule for everyone is too loose for some apps and too strict for others. So we set them for each app. An app that touches sensitive data should not have the same limits as one that drafts a meeting note.

**Measurement and feedback, together.** When agents work next to people, people need an easy way to tell them what is working and what is not. Every agent also needs a checker who is not its builder. At first, each of our agents had its own way to collect feedback and measure results. Now one shared framework does both for all of them.

When a new agent joins, it gets three things, a little like a new colleague: a workflow ID, its own LLM key, and a feedback setup. People can give feedback on the web, in chat or by email, and we can measure the agent's KPIs from it.

<figure><div class="fig-card"><picture><source media="(max-width: 640px)" srcset="work-8-new-agent-kit-mobile.svg"><img src="work-8-new-agent-kit.svg" alt="Every new agent gets the same three things. People respond where it suits them, and one shared loop turns that into KPIs." loading="lazy" decoding="async"></picture></div><figcaption>Every new agent gets the same three things. People respond where it suits them, and one shared loop turns that into KPIs.</figcaption></figure>

If I started again, I would change the order. We shared context first, and put [one door in front of the models](https://kunalkushwaha.github.io/2026/10/24/the-clock-has-changed/) after. I would build the door first.

## What I want to think about in 2027

Security, and one question in particular.

I think we have to accept that there will be breaches. Things will keep breaking, because attackers have powerful AI tools too. Keeping everyone out cannot be the only plan.

So the question I ask is: if someone does get in, what can they do with what they find? I want to build systems where the answer is nothing. Even if the data gets out, it should be of no use to them.

> Design for the day someone gets in.

I already worked on this kind of system in 2026, starting with agents. An agent that runs on its own needs [a room of its own](https://kunalkushwaha.github.io/2026/10/17/give-every-agent-its-own-room/), with only the access its job requires. And its limits have to live outside the agent, where no text can talk them away.

In 2027, I want to work on this at a larger scale: not only for one agent, but for the whole system around it. I do not have the full answer yet, and it is the design question I most want to think about.

## One question for the new year

If every agent in your company were switched off tomorrow, which ones would people miss?

Start there. Lay one stone. Help one person. Repeat.
