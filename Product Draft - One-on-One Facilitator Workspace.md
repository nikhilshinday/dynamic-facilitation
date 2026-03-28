# Product Draft - One-on-One Facilitator Workspace

## Status

Draft spec for a tool Robert can use while doing one-on-one sessions.

This is narrower than the general co-pilot. That is deliberate.

## Product thesis

The best first product may be a workspace built specifically around Robert's one-on-one practice.

Why this is promising:

- Robert already believes the method works one-on-one
- the facilitator remains present and responsible
- the software can support the structure and memory of the process
- the learning loop is tight because a real practitioner can use it immediately

## Product promise

Help Robert do better one-on-one Dynamic Facilitation-inspired work by giving him:

- a live structured thinking surface
- AI support for reflection and synthesis
- continuity across sessions
- better capture of breakthroughs, unresolved tensions, and next steps

## Distinction from the general co-pilot

The general co-pilot is a category.

This workspace is a specific implementation for Robert's real practice.

That means it can include things like:

- Robert's preferred prompt styles
- Robert's language for reflections
- Robert's preferred note structure
- Robert's session prep and debrief workflow

## User

Primary user:

- Robert, during one-on-one facilitation / coaching sessions

Secondary future users:

- similar practitioners who work one-on-one on emotionally charged, breakthrough-oriented problems

## Session model

### Before session

The workspace helps Robert review:

- prior sessions with this person
- unresolved tensions
- prior breakthroughs
- open concerns
- possible themes to listen for

### During session

The workspace helps Robert:

- transcribe the conversation
- separate material into Questions, Ideas, Concerns, and Data
- draft clean reflections
- track contradictions
- notice intensity shifts
- capture emerging "of course" moments

### After session

The workspace helps Robert produce:

- a session summary
- a breakthrough statement, if one emerged
- unresolved material
- suggested follow-up questions for next time
- a continuity note for the next session

## Interface concept

### Main screen

Four visible lanes:

- Questions
- Ideas
- Concerns
- Data

Plus two additional panels:

- Live transcript
- Robert's private reflections / AI suggestions

### Optional right-side panel

- emerging themes
- contradictions
- likely "deeper issue" candidates
- possible reflections Robert could try

## AI behaviors

### Live reflection drafting

The system turns messy user speech into candidate reflections Robert can use or adapt.

Examples:

- "What I'm hearing is not only X, but also a fear that Y."
- "It sounds like part of you wants A, but another part believes B."
- "You keep returning to this question, even when the solutions change."

### Structural classification

The system suggests where each piece of material belongs:

- problem
- solution
- concern
- data

This matters because the method appears to depend on not collapsing those categories together too early. ([[Dynamic Facilitation - Web Research]])

### Tension mapping

The system identifies:

- recurring contradictions
- emotionally charged clusters
- abandoned threads that might still matter
- possible core splits

### Post-session synthesis

The system drafts a summary in Robert's preferred style:

- what mattered
- what shifted
- what remains unresolved
- where to start next time

## Example workflow

1. Robert opens the client record before the session.
2. He reviews the last unresolved tensions and prior "of course" moments.
3. During the session, the AI captures the live transcript and proposes categorizations and reflections.
4. Robert ignores most suggestions and uses the best ones.
5. After the session, the workspace produces a concise summary and continuity note.

## Why this product is attractive

### 1. It is close to the real work

No hypothetical consumer behavior required.

### 2. It can generate method understanding

If used consistently, this workspace could reveal:

- what patterns recur in one-on-one work
- what kinds of reflections actually help
- what breakthrough signals are real

### 3. It can become the foundation for later products

This workspace could later power:

- a more general facilitator co-pilot
- a training environment for other practitioners
- pieces of a one-on-one direct-to-user product

## Risks

### 1. It may overfit Robert

That is acceptable at first, but should be watched.

### 2. It could distract him mid-session

The UI must support glancing, not screen immersion.

### 3. The AI may flatten nuance

Reflections must stay editable and clearly optional.

## MVP

- session records
- live transcript
- four-list workspace
- AI reflection suggestions
- post-session summary
- continuity notes

## Strong signal that this MVP is working

- Robert says the tool helps him do sessions better
- he reuses it voluntarily
- the continuity notes become part of his actual practice
- he starts trusting it as a thinking surface, not just a recorder

## Strategic value

This is probably the lowest-risk way to turn the research into a real product experiment while staying faithful to Robert's latest feedback.
