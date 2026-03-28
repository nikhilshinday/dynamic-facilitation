# Product Draft - Facilitator Co-Pilot

## Status

Draft spec for an AI co-facilitator that supports, but does not replace, a human facilitator.

## Product thesis

The most credible near-term AI application is not autonomous Dynamic Facilitation for groups. It is a co-pilot for a skilled human facilitator.

This fits both:

- Robert's feedback
- the research finding that DF depends heavily on reflection, live meaning-organization, and embodied judgment

([[Dynamic Facilitation - Robert Working Draft]], [[Dynamic Facilitation - Web Research]])

## Core role

The co-pilot should help the facilitator:

- hear more
- track more
- remember more
- reflect more cleanly
- maintain the method's structure under pressure

It should not try to:

- take over the room
- make key relational judgments on its own
- decide when conflict is safe
- impersonate human attunement it does not have

## Target user

- Robert
- trained DF practitioners
- facilitators working in adjacent methods who want stronger live support
- mediators / coaches experimenting with DF-like structures

## Primary jobs to be done

When I am facilitating a difficult session, help me keep the whole picture visible, suggest useful reflections, and avoid losing the thread while I stay present with the people in the room.

## Core UX model

The facilitator runs the session. The AI listens in the background and provides a private support interface.

Possible devices:

- laptop beside the facilitator
- tablet / iPad on a stand
- earbud + companion screen later, but not first

The key principle is:

- **private guidance to the facilitator**
- **visible structure for the session**
- **human remains accountable**

## Main interface

### Live session map

A continuously updated structure with:

- Questions / problem statements
- Solutions / ideas
- Concerns / objections
- Data / viewpoints
- emerging outcomes / "of courses"

This should be editable by the facilitator in real time. ([[Dynamic Facilitation - Web Research]])

### Reflection suggestions

The co-pilot proposes things like:

- "It sounds like she is saying X, but with more grief than anger."
- "This concern has appeared three times in different language."
- "There is a contradiction between his proposed solution and his stated fear."
- "The room may be converging too quickly."
- "This may be a fatigue-based closure, not real agreement."

### Process alerts

Examples:

- one person's concern is being repeatedly bypassed
- all new content is piling into "solutions" and nothing deeper is emerging
- the facilitator has not returned to a high-intensity thread in some time
- there may be an off-stage power structure affecting the room

### Suggested next moves

Examples:

- reflect a participant's statement more fully
- ask the room to stay with a contradiction
- separate a concern from a judgment
- revisit the core problem statement
- check whether a proposed agreement feels real or merely acceptable

## Where the AI is actually valuable

### 1. Structural memory

Human facilitators can be very present or very accurate, but it is hard to maximize both at once in a live session. The AI can hold more structure than the human can keep consciously active.

### 2. Pattern detection

The system can notice:

- repeated concerns
- drift toward compromise
- latent contradictions
- themes that have not yet been named directly

### 3. Quiet drafting

The system can rapidly draft:

- reflection language
- concise restatements
- end-of-session summaries
- between-session continuity notes

### 4. Training support

Over time, the co-pilot could become a way for newer facilitators to learn the method more effectively.

## Where the AI should be constrained

### 1. No automatic speaking to the room

Not in the first versions. The facilitator should choose whether and how to use any suggestion.

### 2. No claim to detect safety or harm with confidence

The AI may flag concerns, but a human must judge escalation, relational rupture, or whether a participant is no longer safe enough to continue.

### 3. No hidden manipulation

If the AI is steering the process, the facilitator must know how and why.

## Feature set

### MVP

- live transcription
- four-list structure
- AI-generated reflection suggestions
- contradiction / repetition detection
- manual note-taking and editing by facilitator
- post-session summary

### V2

- facilitator-configurable prompting modes
- one-on-one vs group mode
- intensity timeline
- client / group continuity across sessions
- searchable archive of prior sessions

### V3

- training mode with post-session review
- comparative view of "what I said" vs "what the AI suggested"
- emerging pattern library across many sessions

## Risks

### 1. Cognitive overload

If the interface is too busy, it will make the facilitator worse.

### 2. Loss of presence

If the facilitator starts reading the screen instead of the room, the tool fails.

### 3. False authority

If the AI sounds overconfident, facilitators may trust weak suggestions too much.

## Success metrics

- Robert says the tool helps him stay more present, not less
- high-quality post-session summaries
- facilitators accept / reuse suggested reflections often enough to matter
- better continuity across sessions
- facilitators report catching missed threads earlier

## Why this is strategically strong

This is likely the best bridge between research and product:

- the human keeps responsibility
- the software expresses the DF structure
- the system can learn from real sessions
- it can support one-on-one work first and group work later
