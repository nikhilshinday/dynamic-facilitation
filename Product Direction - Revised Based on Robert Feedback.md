# Product Direction - Revised Based on Robert Feedback

This note reframes the product direction after Robert's feedback:

> The first product should probably not be "an app that does Dynamic Facilitation for a group."
>
> More plausible near-term directions are:
> - a one-on-one product a person can use on their phone
> - a co-facilitator
> - a tool Robert can use while he does one-on-one sessions

This is consistent with the research so far:

- Dynamic Facilitation depends heavily on reflection, live meaning-organization, and visible separation of problems, ideas, concerns, and data. ([[Dynamic Facilitation - Web Research]], [[Dynamic Facilitation Sources/03 - How Dynamic Facilitation Works]], [[Dynamic Facilitation Sources/08 - Austria Method Page - Partizipation]])
- The method appears more realistic for software when the AI is **supporting** facilitation, rather than replacing the embodied human facilitator in a heated room. ([[Dynamic Facilitation - Robert Working Draft]], [[Dynamic Facilitation - Web Research]])
- Taiwan / Audrey Tang material suggests a useful adjacent frame: AI can help with **broad listening**, uncommon ground, and facilitation support, without needing to fully automate the human relational layer. ([[Dynamic Facilitation - Taiwan Lead]], [[Dynamic Facilitation Sources/17 - Audrey Tang - Great Simplification transcript notes]], [[Dynamic Facilitation Sources/18 - Audrey Tang - AI Objectives Institute SayIt notes]])

## Revised thesis

The near-term opportunity is not "AI Dynamic Facilitator for groups."

The near-term opportunity is:

- **AI support for one-on-one breakthrough work**
- **AI support for a human facilitator**
- **AI tooling that externalizes the Dynamic Facilitation structure without pretending to replace the human relationship**

## The three viable draft directions

### 1. One-on-One Phone Product

This is the most direct translation of Robert's feedback.

Core idea:

- a person opens an app on their phone when they are stuck in a charged, confusing, seemingly impossible problem
- the app listens, reflects, organizes, and helps them work toward a breakthrough
- the app does not behave like a generic chatbot therapist or advice machine
- it behaves more like a Dynamic Facilitation-inspired reflective process for one person

Why it is attractive:

- large potential user surface
- no need to solve group-room dynamics first
- fits a consumer mental model
- can be used often and privately

Why it is hard:

- one-person DF may drift into therapy, coaching, journaling, or self-help unless the method is made very explicit
- safety and expectation-setting matter a lot
- the app has to produce real breakthroughs, not just elegant summaries

See: [[Product Draft - One-on-One Phone Companion]]

### 2. Facilitator Co-Pilot

Core idea:

- a human facilitator remains fully in charge
- the system listens during a live session and helps the facilitator see what is happening
- it suggests reflections, tracks the four-list structure, flags unresolved contradictions, and records the evolution of the session

Why it is attractive:

- aligns strongly with the research
- keeps the human facilitator in the loop
- avoids pretending AI can handle all embodied, relational, and escalation-management tasks
- could work for both one-on-one and eventually group settings

Why it is hard:

- facilitator UX has to be excellent
- live assistance must be fast and non-distracting
- bad prompts at the wrong time would be worse than no prompts

See: [[Product Draft - Facilitator Co-Pilot]]

### 3. Robert's One-on-One Session Workspace

Core idea:

- a specialized tool designed around Robert's own practice
- it supports him before, during, and after one-on-one sessions
- it acts like a structured thinking surface plus AI reflection engine

Why it is attractive:

- fastest path to learning from real practice
- no need to solve general distribution or consumer onboarding first
- tight feedback loop with a real practitioner
- likely the best way to discover what the method actually requires in software

Why it is hard:

- narrower initial market
- may feel like "just a tool for Robert" unless designed as a generalizable facilitator workflow

See: [[Product Draft - One-on-One Facilitator Workspace]]

## Recommended sequencing

My current recommendation is:

1. **Start with Robert's one-on-one facilitator workspace**
2. **Evolve that into a broader facilitator co-pilot**
3. **Only then decide whether to spin out a direct-to-user phone product**

Why this order makes sense:

- It keeps Robert in the loop while the method is still being translated into product form.
- It generates the clearest learning about what the AI is actually good at.
- It avoids prematurely packaging a still-understood method into a consumer app.
- It respects Robert's current skepticism that AI can yet handle the full group process on its own.

## What is explicitly deprioritized

Not first:

- fully autonomous group facilitation
- "drop the phone in the middle of a room and let it run the session"
- public claims that AI can replace a skilled Dynamic Facilitator

Those may become future research directions, but they should not determine the first build.

## Decision criteria for choosing among the three

Questions to resolve next:

- Does Robert want the first build to optimize for learning his method, or for end-user reach?
- Does he want the system to be invisible support, or visible participant?
- Does he want to start with his own one-on-one practice, or with a direct-to-user product people can try without him?

My current bias is that the best first product is the one that learns from Robert's real one-on-one work without forcing the whole method into a consumer shape too early.
