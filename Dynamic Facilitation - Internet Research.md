# Dynamic Facilitation - Internet Research

This note is a research synthesis built from the local corpus indexed in [[dynamic-facilitation-research/Source Index]].

German-language findings below are translated into English by me unless the phrasing is obviously already English in the source.

## Main takeaways

### 1. The canonical method is more explicit and structured than the transcripts alone suggested

The transcript-based draft you and I made was directionally right on the stance of the facilitator, the welcoming of emotion, and the search for real alignment. What the official and practitioner sources add is that classic Dynamic Facilitation is not just a vibe or posture. It usually has a visible artifact structure:

- Problems / Problem Statements
- Solutions / Ideas
- Concerns / Objections
- Data / Information / Perspectives
- and often a fifth list for Outcomes / Choices / “Of courses”

The facilitator is supposed to treat every contribution as an asset and keep the room inside a reflective, self-organizing process rather than a linear agenda. [[dynamic-facilitation-research/sources/en-03-dynamicfacilitation-how-it-works]], [[dynamic-facilitation-research/sources/en-04-dynamicfacilitation-choice-creating]], [[dynamic-facilitation-research/sources/de-08-partizipation-method-dynamic-facilitation]]

### 2. Jim Rough's original framing matches Robert closely on the deepest points

The strongest overlap with Robert is:

- difficult problems are not solved by positional debate
- emotion is not a bug in the process
- progress comes through shifts, breakthroughs, and new possibilities
- unanimous outcomes are supposed to arise without compromise politics

The official terminology for the desired mental state is *Choice-Creating*. The sources describe it as the quality of thinking that appears when people drop roles, speak authentically, include feelings, and become capable of “win/win” outcomes better than anyone expected at the start. [[dynamic-facilitation-research/sources/en-04-dynamicfacilitation-choice-creating]], [[dynamic-facilitation-research/sources/de-02-dynamicfacilitation-org-origin]]

### 3. Dynamic Facilitation and Wisdom Council / Bürger:innenrat are tightly linked, not separate worlds

The public-facing large-scale application is the Wisdom Council process, often translated in the German-speaking world as *Bürger:innenrat*. The recurring pattern is:

- random selection of a small group
- one-and-a-half to two days of Dynamic Facilitation
- a shared statement or recommendations
- a public presentation or café
- a follow-up group, resonance group, or implementation step

That architecture matters for product design because the “room” is only one part of the process. The handoff into public interpretation, response, and implementation is part of the method's real-world effect. [[dynamic-facilitation-research/sources/en-06-dynamicfacilitation-large-scale]], [[dynamic-facilitation-research/sources/de-03-dynamicfacilitation-org-buergerrat]], [[dynamic-facilitation-research/sources/de-09-partizipation-method-buergerrat-wisdom-council]]

### 4. The German-speaking world is not incidental here; it looks like one of the method's main institutional homes

There is a dedicated German Dynamic Facilitation association and network. Their own network page explicitly points to successful Bürger:innenrat work in Vorarlberg, Baden-Württemberg, and Bayern. [[dynamic-facilitation-research/sources/de-04-dynamicfacilitation-org-network]]

The Austrian / Vorarlberg side appears especially important. Two independent German-language sources describe the “Vorarlberg model” as an established civic format inspired by Jim Rough's Wisdom Council and supported by Dynamic Facilitation. The sources differ slightly on start date:

- one source says DF-based citizen councils in Vorarlberg have been implemented since 2011 [[dynamic-facilitation-research/sources/de-03-dynamicfacilitation-org-buergerrat]]
- another says the Vorarlberg model has been used there since 2006 and was anchored in the state constitution in 2013 [[dynamic-facilitation-research/sources/de-09-partizipation-method-buergerrat-wisdom-council#Abwandlung: das Vorarlberger Modell]]

I would treat the safe conclusion as: Vorarlberg has institutionalized this family of processes for well over a decade, and bottom-up initiation by citizens is part of the design. The Partizipation method page says 1,000 signatures can trigger a council from the population side. [[dynamic-facilitation-research/sources/de-09-partizipation-method-buergerrat-wisdom-council#Abwandlung: das Vorarlberger Modell]]

### 5. There is evidence of broader German-speaking and German federal use, not just one Austrian region

The source corpus shows live use in several places:

- Vorarlberg care-work citizen council with policy follow-through [[dynamic-facilitation-research/sources/de-07-partizipation-care-arbeit]]
- Tirol regional climate councils in 2023, using Dynamic Facilitation during the working weekend [[dynamic-facilitation-research/sources/de-06-partizipation-tiroler-klimaraete]]
- German federal environmental-program citizen councils: six councils in six German cities for the Integrated Environmental Programme 2030, followed by public forums and online participation [[dynamic-facilitation-research/sources/de-11-partizipation-germany-iup2030]]

So the German-speaking adoption story looks real, not anecdotal.

### 6. The research literature adds an important nuance: Dynamic Facilitation is strong, but not universally best on every metric

The Magdeburg comparison is the most useful reality check I found. The 2023 *Journal of Deliberative Democracy* paper compares three mini-publics on the same urban question using:

- self-organization
- a multi-method process
- Dynamic Facilitation

The paper and RIFS press summary suggest:

- Dynamic Facilitation helped ensure that all participants contributed
- quieter participants were drawn in because the facilitator followed up
- the range of perspectives voiced was perceived as widest in the DF group
- participants in the DF group reported higher learning than the self-organized group
- but the mixed-method group reported the highest readiness to stay active in later city-shaping work

That is a very useful design warning. If you build software around “pure DF,” you may gain inclusion, depth, and perspective diversity, but there may still be tradeoffs relative to hybrid civic-process designs that optimize more explicitly for later activation or collaborative planning. [[dynamic-facilitation-research/sources/de-10-rifs-magdeburg-press]], [[dynamic-facilitation-research/sources/de-05-dynamicfacilitation-org-magdeburg-study]], [[dynamic-facilitation-research/sources/pdf-03-von-schneidemesser-2023-diversity-in-facilitation.pdf#page=9]]

### 7. Independent method pages add practical constraints that are directly relevant to an app

The strongest practical details I found outside the official Jim Rough site were:

- ideal group size for a classic DF session is roughly 8 to 20 participants [[dynamic-facilitation-research/sources/de-08-partizipation-method-dynamic-facilitation#Allgemein]]
- if time is too constrained, the process may fail to reach a genuine creative breakthrough, and conventional decision-making may still be required at the end [[dynamic-facilitation-research/sources/de-08-partizipation-method-dynamic-facilitation#Zu beachten]]
- all participants should stay present for the entire process [[dynamic-facilitation-research/sources/de-08-partizipation-method-dynamic-facilitation#Zu beachten]]
- the process depends on visible writing on the four charts, which both slows the room down and helps people feel that nothing is being lost [[dynamic-facilitation-research/sources/de-08-partizipation-method-dynamic-facilitation#Ablauf]], [[dynamic-facilitation-research/sources/de-09-partizipation-method-buergerrat-wisdom-council#Ablauf]]

Those details did not come through clearly in the transcript alone, and they seem important if the app is meant to be faithful to the method rather than merely inspired by it.

## What this changes in the product framing

### The app probably needs explicit equivalents of the four charts

If the system only produces generic summaries or debate moderation, it is not really implementing Dynamic Facilitation. A faithful design probably needs persistent, visible buckets for:

- problems / questions
- solutions / ideas
- concerns / objections
- information / perspectives
- plus emergent outcomes

The artifact model seems to be part of the cognition of the method, not just an implementation detail. [[dynamic-facilitation-research/sources/en-03-dynamicfacilitation-how-it-works]], [[dynamic-facilitation-research/sources/de-08-partizipation-method-dynamic-facilitation#Ablauf]]

### The app may need two layers: small-group DF and large-group civic wrapper

The sources point to two related but distinct design problems:

1. helping a facilitator or group do the small-group DF process well
2. wrapping that process in a larger civic or organizational flow with presentation, response, and implementation follow-up

That second layer includes the public café / community reflection / resonance group pattern that shows up repeatedly in the German-speaking material. [[dynamic-facilitation-research/sources/de-03-dynamicfacilitation-org-buergerrat]], [[dynamic-facilitation-research/sources/de-07-partizipation-care-arbeit]], [[dynamic-facilitation-research/sources/de-09-partizipation-method-buergerrat-wisdom-council]]

### A faithful system should not optimize for speed alone

Several sources emphasize that DF works by letting nonlinear movement happen and by not prematurely collapsing the room into a decision. That suggests the app should be suspicious of:

- instant voting
- premature clustering
- aggressive summarization that erases emotional nuance
- “best next answer” behavior that over-determines the room

The app should probably be optimized more like a reflective instrument than a decision engine. [[dynamic-facilitation-research/sources/en-03-dynamicfacilitation-how-it-works]], [[dynamic-facilitation-research/sources/en-04-dynamicfacilitation-choice-creating]], [[dynamic-facilitation-research/sources/de-01-dynamicfacilitation-org-what-is-df]]

### A realistic first product is still an AI co-facilitator, not a replacement facilitator

The outside research reinforced the same conclusion as the transcript work. A first system could likely help with:

- real-time charting into the four buckets
- reflecting a participant's view back in cleaner language
- tracking what concerns attach to which solutions
- noticing when some voices have not really entered the process
- packaging results for the public or the resonance group

But the sources do not make me think a text-only model has already solved the deepest human part of the job: creating the unconditional safety, timing the intervention, and recognizing when the group is actually on the edge of breakthrough rather than just exhausted. [[dynamic-facilitation-research/sources/de-01-dynamicfacilitation-org-what-is-df]], [[dynamic-facilitation-research/sources/en-04-dynamicfacilitation-choice-creating]], [[dynamic-facilitation-research/sources/pdf-03-von-schneidemesser-2023-diversity-in-facilitation.pdf#page=10]]

## Questions I would now ask Robert

- Does he use the classic four-chart structure literally, or has he evolved away from it?
- Does he think the app should implement “pure DF,” or his own variant that is influenced by DF?
- Does he care about the Wisdom Council / Bürger:innenrat wrapper, or only about the in-room facilitation core?
- Does he want the app to support implementation follow-through, such as resonance groups and public presentation?
- Does he agree that the German-speaking world, especially Austria / Vorarlberg, is the strongest real-world institutional test bed for this method family?
- How much of the product vision is about consensus / alignment, and how much is about inclusion, perspective diversity, and long-term democratic legitimacy?

## Short source-by-source notes

- [[dynamic-facilitation-research/sources/en-02-dynamicfacilitation-history]] is the cleanest source for Jim Rough's origin story inside Simpson Timber and the emergence of the method.
- [[dynamic-facilitation-research/sources/en-03-dynamicfacilitation-how-it-works]] and [[dynamic-facilitation-research/sources/de-08-partizipation-method-dynamic-facilitation]] are the best operational descriptions of the method itself.
- [[dynamic-facilitation-research/sources/en-04-dynamicfacilitation-choice-creating]] and [[dynamic-facilitation-research/sources/de-02-dynamicfacilitation-org-origin]] are the best sources for the philosophical core of the method.
- [[dynamic-facilitation-research/sources/de-09-partizipation-method-buergerrat-wisdom-council]] is the best single source for how the German-speaking civic adaptation is structured.
- [[dynamic-facilitation-research/sources/de-07-partizipation-care-arbeit]] is the most useful live case for seeing policy uptake after the room.
- [[dynamic-facilitation-research/sources/pdf-03-von-schneidemesser-2023-diversity-in-facilitation.pdf]] is the most useful source for non-hagiographic tradeoffs.
