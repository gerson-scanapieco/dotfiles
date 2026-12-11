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

Put the conclusion before the reasoning: at the top of the document, at the top of each section and at the start of each paragraph. Readers skim, and many stop after the first lines. If they stop early, they should leave with the most important thing.

- The document opens with a summary of one to three sentences that answers the reader's question or states the decision.
- Each section's first sentence is its point. The rest supports it.
- Headings carry the message: "Search is slow because it scans every note" tells the reader something; "Search performance" does not.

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
- **One term per concept**: pick one name for each concept and use it everywhere. Switching between "workspace", "account" and "organization" for the same thing makes readers think there are three things.
- **Weasel words**: cut "basically", "simply", "just", "obviously", "clearly", "very", "quite", "really". They add length and, for "simply" and "obviously", make readers who find it hard feel stupid.

## Short and active

- **Sentences**: aim for under 25 words. One idea per sentence. Split sentences joined by "and", "which" or semicolons when each half stands alone.
- **Paragraphs**: one point per paragraph, two to four sentences, five at most.
- **Active voice**: "The job retries failed payments" instead of "Failed payments are retried by the job". Readers need to know who does what. Passive is fine when the actor is unknown or irrelevant.
- **Verbs over nouns**: "We decided" instead of "A decision was made"; "configure" instead of "perform the configuration of".
- **Positive form**: "Keep the key private" instead of "Do not fail to keep the key private".

## Concrete before abstract

Explain an idea with a real example first, then generalize. Abstractions are easier to accept once the reader has seen one instance.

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
