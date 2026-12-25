---
title: "Code Got Cheap. Customers Didn't. A 12-Week Roadmap Into Technical Sales for Engineers."
description: "AI made building faster, but someone still has to work out what a customer needs and prove it works for them. What solutions engineers and forward deployed engineers do, what the hiring data says, and a 12-week plan to try the work without quitting your job."
pubDate: 2026-12-25
tags: ["engineering", "ai", "career"]
draft: false
image: "/blog-posters/One.png"
---

An engineer is demoing an API product. They spend 25 minutes on how the caching layer keeps latency low. It's a good explanation, and all of it is true.

The VP of Operations on the call has one question, and never gets to ask it: "Will this stop our Friday billing run from falling over?"

The answer was yes. Nobody said it.

There's a job for the person who would have. It has several names: sales engineer, solutions architect, forward deployed engineer. Most software engineers never consider it, because it has "sales" somewhere near it. I think it's one of the more interesting directions an engineer can explore right now, and you can test it in 12 weeks without leaving your current job.

## Why now

I wrote earlier that [AI made writing code cheap](/blog/code-review-bottleneck) and moved the bottleneck to review. That's the downstream half. There's an upstream half too: someone has to work out what the customer needs, and whether the thing you built works in their environment, with their data.

AI products make that harder. A normal SaaS demo shows you roughly what you'll get. An AI demo shows you what happened once, on data the vendor picked. Getting from there to production means integrations, permissions, evals, and a lot of conversations about what "good" means.

You can see it in hiring:

- [Revelio Labs](https://www.reveliolabs.com/news/tech/forward-deployed-engineer-jobs-salary) counted fewer than 150 new forward deployed engineer postings in January 2025, and more than 7,500 globally in October 2026.
- [Lightcast data reported by Fortune](https://fortune.com/2026/09/03/forward-deployed-engineers-fast-growing-six-figure-silicon-valley-job-integrate-ai-with-customers-tech-careers-palantir/) shows postings up more than 1,000% between January and August 2026 against the same months a year earlier. The broader tech job market grew 13%.
- Of the people moving into these roles, Revelio found 17% came from software engineering and about 3% from solutions architect roles.

Now the caveats. [KDnuggets](https://www.kdnuggets.com/forward-deployed-engineer-ais-hottest-new-career-or-consulting-with-a-better-title) points out that growth estimates vary wildly by source, that "a 5,000% increase from a small base can still describe a small market," and that some companies are just renaming their consultants. Its conclusion is the one I'd bet on: the title may be a fad, the skill set isn't.

So don't chase the title. Learn the skill set.

## What the jobs actually are

The titles overlap, and every company draws the lines differently. Roughly:

| Role | What you do | Fits you if |
|---|---|---|
| **Sales / solutions engineer** | Pair with an account executive (AE). Run technical discovery, demos and proofs of concept | You like live problem-solving and explaining things |
| **Solutions architect** | Design how the product fits the customer's systems, security and compliance included | You have depth in cloud, data or security |
| **Forward deployed engineer** | Embed with a customer and ship production code in their environment | You want to keep building, much closer to the user |
| **Technical account manager** | Own the technical relationship after the sale: adoption, issues, expansion | You prefer long relationships to new deals |

In a startup, one person may do all four.

For a concrete example, look at Anthropic's posting for an [Applied AI Architect](https://job-boards.greenhouse.io/anthropic/jobs/5192805008). The person partners with account executives and guides customers from discovery to deployment. They also "ship working code," build proofs of concept and develop eval frameworks. One of the two backgrounds it accepts is three or more years as a software engineer "with some customer-facing exposure."

That last phrase is the gap. The rest of this post is about closing it.

## What you already have

**You can debug.** Good discovery is debugging. You have a symptom, you don't trust the first explanation, and you ask questions until you find the cause.

**You can build the proof.** When a customer asks "would this work with our setup?", you can answer with a working prototype. With coding agents, that prototype can be ready while the conversation is still warm.

**You can say "no, it won't do that".** Technical buyers have sat through plenty of demos. An honest limit, explained clearly, earns more trust than another feature.

## What will trip you up

**Explaining how instead of why.** This is the demo at the top of this post. We're proud of the mechanism, so we lead with it. The buyer wants to know what changes for them.

**Avoiding the money conversation.** Price, budget and contract terms feel like someone else's job. They're part of the requirements.

**Thinking sales means persuasion.** Much of it is qualification: finding out whether there's a real problem worth solving. "This isn't a fit" is a good result if you reach it in week one instead of month four.

**Hiding in the code.** Paul Graham described this one in [Do Things that Don't Scale](https://www.paulgraham.com/ds.html). Founders avoid recruiting users by hand partly from "a combination of shyness and laziness. They'd rather sit at home writing code than go out and talk to a bunch of strangers and probably be rejected by most of them."

He was writing about founders. It describes most engineers I know, me included.

## You may have done this already

In my post on [growing an MVP to 7k daily users](/blog/mvp-to-7k-dau), I mentioned a client who asked for their own dedicated database. Internally, it was turning into a project.

Instead of designing it, I went back to our contact there. I asked what they needed it for, and we talked through what it would do to the price. They said "not needed."

I filed that under "things we refused to build." Looking back, it was a discovery call. One conversation about the requirement and the cost saved us a large, permanent piece of infrastructure.

You probably have a few of these. Write them down now. You'll need them in week 11.

## The 12-week roadmap

This assumes about five hours a week next to your normal job, and a company with customers and someone who sells to them. If you don't have that, use an open source project or a friend's startup.

Each week has one thing to do and one thing to have at the end of it.

### Weeks 1 to 4: learn to see the problem

**Week 1: translate features into outcomes.** Take your product's top five technical features. For each one, write who cares, what it costs them today, and what changes. Give it to someone non-technical and fix whatever they can't repeat back to you.
*You end with:* a two-page feature-to-value table.

**Week 2: set up three users by hand.** Stripe's founders were known for this. When someone agreed to try the product, they didn't send a link. They said "Right then, give me your laptop" and [set them up on the spot](https://www.paulgraham.com/ds.html). Do it with three new users or internal teams. Don't defend the product. Write down every place they hesitate.
*You end with:* a friction log.

**Week 3: listen to discovery calls.** Sit in on five, or watch recordings. Note the questions that made the customer talk longest. Then run a 15-minute mock call where you only ask questions. Aim to talk for about a third of it.
*You end with:* ten discovery questions of your own.

**Week 4: rebuild your demo.** Pick one problem and show only what solves it. Say what you're about to fix, show it, then say what it changes for them. Record it in ten minutes or less.
*You end with:* a demo that doesn't start at the login screen.

### Weeks 5 to 8: learn the commercial side

**Week 5: collect objections.** Ask your sales team for the ten technical objections they hear most. For each, write an honest answer with proof: a diagram, a benchmark, a doc. If the honest answer is "we can't do that," write that down too.
*You end with:* an objection playbook your sales team will want a copy of.

**Week 6: do the maths.** Build a small calculator for the value of your product, using numbers the customer gives you. If four engineers each lose three hours a week to failed jobs, that's 12 hours a week, or about 600 a year. Now you can talk about price without flinching.
*You end with:* a one-page business case.

**Week 7: learn the pipeline.** Get read access to the CRM and follow five live deals. What stage is each one in, what's the evidence, and what's blocking it? Think of it as an issue tracker where half the tickets depend on people outside your company.
*You end with:* notes on five deals and the main risk in each.

**Week 8: fix one handoff.** Things get lost between the AE, the engineer and the team that takes over after the sale. Write a short template: who decides, what hurts, their stack, what the proof of concept must show.
*You end with:* a handoff doc someone else has used.

### Weeks 9 to 12: do it for real

**Week 9: lead, with backup.** Run the technical part of up to three real calls, with someone senior in the room. Ask them for one thing to change after each.
*You end with:* honest feedback from someone who does this for a living.

**Week 10: put AI on the paperwork.** With the customer's consent to record, use transcripts to pull out requirements, open questions and objections, and to draft the follow-up. Check every line before it goes out. A made-up commitment in a customer email is much worse than a slow one.
*You end with:* a follow-up workflow that's faster and still accurate.

**Week 11: build the portfolio.** Put your demo, calculator, discovery questions and a sample evaluation plan in one repo. Strip out anything confidential. For an AI role, make the evaluation plan the centrepiece (my [evals cheatsheet](/blog/ai-evals-cheatsheet) is a starting point).
*You end with:* something to show instead of something to claim.

**Week 12: decide.** Do a mock interview with someone who hires for these roles. Then ask yourself the real question: which weeks did you look forward to?

## Three scripts to steal

### For discovery

[SPICED](https://winningbydesign.com/spiced/), a framework from Winning by Design, stands for Situation, Pain, Impact, Critical Event and Decision. As an engineer, read it as an incident review:

- **Situation:** "Walk me through how a deployment gets to production today."
- **Pain:** "Where does it go wrong most often?"
- **Impact:** "When it does, who has to stop what they're doing, and for how long?"
- **Critical event:** "Is there a date this needs to be fixed by? What happens if it isn't?"
- **Decision:** "Who needs to be convinced, and what would they need to see?"

When they name the first pain point, you'll want to pitch. Don't. Ask the next question.

### For opening a demo

> "Last time you told me failed jobs cost the team most of Friday. I'm not going to tour the product. I'll show you the one workflow that deals with that, and you can stop me whenever you want to see what's underneath."

### For objections

Acknowledge it, find out if it's the only blocker, then answer with evidence:

> "That's a fair concern, moving a data pipeline always gets security's attention. If we can satisfy them, is there anything else that would stop this? Okay. Here's the architecture, and here's exactly where your data goes."

If the evidence doesn't exist, say so. Never promise a roadmap item to save a call. Some engineer will have to build it, and you know how that feels.

## Getting hired

**Reframe your experience, don't inflate it.** "Reduced payment API latency by 150ms" is fine for an engineering role. For this one, add who it was for and what it changed: "Cut payment API latency by 150ms after finding that slow checkouts were our largest client's top complaint." Only if it's true. If you don't know the business result, go and ask. That's the job anyway.

**Bring stories, not adjectives.** Have a few ready:

1. A time you explained something complex to someone non-technical, and they made a decision because of it.
2. A time you helped a customer through an outage.
3. A quick, manual fix that taught you what to build.
4. A request you talked someone out of.

**Ask how the role is measured and paid.** Part of the pay is often variable. [Salesforce's guidance](https://www.salesforce.com/blog/compensation-plan-for-sales-engineers/) for sales engineers is a split "somewhere between a 60/40 and 80/20" of base to variable. Ask what the variable part depends on, how many people hit it last year, and how much travel there is.

**Ask what happens to what you learn.** When you hit the same product gap at three customers, does anyone on the product team hear about it? If not, it may be consulting with a better title.

## When this isn't for you

Be honest about the trade. Your calendar belongs to other people. You'll switch context all day, and your systems depth will fade unless you protect it. You'll do excellent work on deals that die for reasons that have nothing to do with you.

If your best days are eight quiet hours inside one hard problem, stay there. That work isn't going away, and someone has to build the thing being sold.

Even then, I'd still do weeks 1 to 4. An engineer who can run a good discovery conversation builds fewer wrong things, whatever their title says.

## Start this week

You don't need permission for the first step. Ask someone in sales if you can listen to one customer call. Stay on mute. Write down every problem the customer describes, in their words.

Then compare that list with your backlog.

Agents can write more of the code every month. They can't sit with a customer who's asking for the wrong thing, notice it, and ask one more question. That part is still open, and engineers are better prepared for it than they think.
