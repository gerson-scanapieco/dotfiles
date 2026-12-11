# Writing principles

How to write sentences, paragraphs and sections that a reader understands on the first pass. Each principle says what to do, why, and when it bends.

## Write for one reader

Before writing, picture one specific reader from the audience: their role, what they already know, what they want from this document, and how much time they will give it. Write to that person.

| Audience | They know | They want | Write like this |
|---|---|---|---|
| Engineers on the team | The codebase, the stack, the jargon | Precise mechanics, edge cases, where to look | Real names of modules and services, short code excerpts when they explain more than prose, `path:line` references |
| Engineers elsewhere | Programming, not this system | A mental model of this system | Define this system's terms, show the big picture before details |
| Product, design, support | The product and its users, not the code | What it does for users, what is possible, what the limits are | User-facing language, scenarios, no code, technical detail in collapsible sections |
| Leadership | The business, not the details | The decision, the impact, the risk, the cost | Conclusion and recommendation first, numbers, one page if possible |
| Customers | Their own goals | How to get something done | Second person ("you"), steps, outcomes, no internal names |

A mixed audience gets the non-technical document with technical depth in collapsible sections, never two documents interleaved.

## Lead with the answer

Use the inverted pyramid: the conclusion comes before the reasoning, at the top of the document, at the top of each section and at the start of each paragraph. Readers skim, and many stop after the first lines. If they stop early, they should leave with the most important thing.

- **The 15-second test**: the first paragraph holds the core answer, the system summary or the conclusion. Within 15 seconds a reader knows whether they are in the right document and what it says.
- **Informative headings**: headings carry the message. "How authentication tokens expire" or "Search is slow because it scans every note" tells the reader something; "Details", "Overview" or "Search performance" does not. Read in order, the headings form a table of contents that tells the story on its own.
- **Front-loaded paragraphs**: the first sentence of every paragraph states its point, and the rest supports it. A skimmer who reads only first sentences still absorbs every takeaway.

Bends for: tutorials and guides, where the order of steps is the structure. Even then, say what the reader will achieve before step one.

## Focus on the present

Describe how things are now. Readers act on the current state; the path that led there is usually noise.

- Write "Orders are stored in Postgres", not "We migrated orders from Mongo to Postgres last year".
- Leave out earlier versions, abandoned approaches and who changed what, unless they explain a constraint the reader will hit today. Then mention them in one sentence and move on.
- In decision records, the context section may cover what led to the decision, briefly. The decision and its consequences are still written in the present.

Bends for: post-mortems, changelogs, retrospectives and anything the developer explicitly asks to be historical.

## Plain words

Use the simplest word that is accurate.

- **Jargon**: for non-technical readers, replace technical terms with what they mean ("the server checks your password" instead of "the auth middleware validates the credential"). If a term is unavoidable, define it inline in a few words the first time, and consider a short glossary in a collapsible section when there are more than three.
- **Internal names**: names of services, teams, tickets and code modules mean nothing outside the team. For non-technical readers describe what the thing does ("the service that sends emails"). For technical readers, name it and say what it does on first mention.
- **Acronyms**: spell out on first use unless the audience uses the acronym more than the full form (API for engineers, URL for everyone).
- **Strict terminology**: pick one term for each concept and never vary it for stylistic flair. If an entity is a "workspace" in the first section, it is not a "project" or "tenant" in the third: readers assume different words mean different things. Repetition is a feature here, not a flaw.
- **Minimizing words**: delete "simply", "just", "easily", "obviously" and "clearly". When a step breaks for the reader, these words add friction and make the document feel condescending.
- **Filler words**: cut "basically", "very", "quite", "really". They add length without meaning.

## Short and active

- **Sentences**: aim for under 25 words. One idea per sentence. Split sentences joined by "and", "which" or semicolons when each half stands alone.
- **Paragraphs**: one point per paragraph, three to four lines at most as rendered. A longer paragraph is a wall of text: split it, or turn it into a list or a table.
- **Visual rhythm**: change medium every two to three paragraphs. Alternate short paragraphs with diagrams, concrete examples, bullet lists for unordered items, numbered lists for sequential steps, and tables for comparisons across several variables, so the page never shows a solid block of prose.
- **Active voice and direct verbs**: name the actor performing the action. "The load balancer routes traffic to Region B" instead of "Traffic is routed by the load balancer". Readers need to know who does what. Passive is fine only when the actor is unknown or irrelevant.
- **Verbs over nouns**: "We decided" instead of "A decision was made"; "configure" instead of "perform the configuration of".
- **Positive form**: "Keep the key private" instead of "Do not fail to keep the key private".

## Concrete before abstract

Pair every abstract rule or conceptual claim with a concrete example. Abstractions are easier to accept once the reader has seen one instance, and one good example often replaces three paragraphs of prose.

- Choose the example by audience: a real payload or code snippet for technical readers, a user scenario for everyone else ("When Ana uploads a 2 GB video, ...").
- Use examples from this project or product, not foo/bar or generic users.
- Use real numbers with units and context: "about 3 seconds for a 10 000-note account", not "slow for large accounts".
- One good analogy can unlock a concept for non-technical readers. Use at most one per concept, make sure it does not mislead on the point that matters, and drop it if the plain explanation already works.

## Show the shape

Readers understand structure faster than they read prose. When the information has a shape (a sequence, a comparison, a hierarchy, a flow), show the shape with the right component instead of describing it. `structure.md` maps shapes to components; `visuals.md` covers diagrams.

## Be honest about certainty

- State facts plainly. Do not hedge what you verified.
- Mark what you could not verify, and what is an estimate, an assumption or an opinion: "We estimate", "Assuming traffic stays flat", "Recommendation".
- In trade-off analyses, give every option its real strengths. A strawman makes the recommendation less credible.
- Never invent numbers, quotes, owners or dates.

## Tone

Confident, direct, warm, never salesy. Write the way a respected colleague explains something at a whiteboard: no throat-clearing ("In this document we will explore..."), no hype ("powerful", "seamless", "robust"), no filler conclusions ("In summary, as we have seen..."), no emoji in prose. Address the reader as "you" in guides; use "we" for the team's own decisions.

## Cut

After writing, remove everything that does not serve the reader's purpose: sentences that repeat a heading, paragraphs that restate the summary, caveats nobody needs, background the reader already has. A shorter document gets read.
