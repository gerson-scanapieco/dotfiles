# Structure and components

Two decisions shape a document: its skeleton (which sections, in what order) and, inside each section, the component that carries each piece of information. This file covers both.

## Every document starts the same way

1. **Title**: says what the document is about in plain words. A statement or a question is fine ("How a refund reaches the customer's bank").
2. **Metadata line**: audience, owner or author, date, and status when it matters (`Draft`, `Proposed`, `Accepted`). One line, muted.
3. **Summary** (callout `Summary` in the house style): one to three sentences that answer the reader's main question, state the decision, or say what the document helps them do.
4. **Optional "At a glance"**: a small table or a single diagram that gives the whole picture before the details. Use it when the subject has several parts.

Then the body, built from the skeleton for the document type. Every document ends when the content ends: no "Conclusion" that repeats the summary. A "Next steps", "Open questions" or "Further reading" section is fine when it has real content.

## Skeletons by document type

Skeletons are starting points. Drop sections with nothing to say, and rename headings to carry the section's message.

### Explainer: how code, architecture or a product works

| Section | Content |
|---|---|
| The big picture | One diagram of the main parts and how they connect, with two or three sentences |
| The parts | One subsection or table row per part: what it does, what it depends on |
| How it flows | A walkthrough of the main scenario end to end, as a numbered sequence or sequence diagram, using a concrete example |
| Edges and limits | What can fail, what it does not do, known constraints, in a table |
| Where to look (technical readers) | Entry points in the code, dashboards, owners, in a table or collapsible |

### Concept

| Section | Content |
|---|---|
| The idea in one sentence | The definition, in plain words |
| An example | A concrete instance from this project, before any generalization |
| How it works | The mechanics, with a diagram if it has moving parts |
| Why it matters here | What it lets us do, or what goes wrong without it |
| Common confusions | What it is often mixed up with, and the difference, as a table |

### Decision record

| Section | Content |
|---|---|
| Decision | The decision in one or two sentences, with status and date |
| Context | The problem and the constraints that forced a choice. Brief |
| Options considered | A comparison table (see trade-off analysis) |
| Why this option | The deciding criteria, and the evidence |
| Consequences | What changes, what gets easier, what gets harder, what we accept |
| Revisit when | The conditions that would reopen it |

### Trade-off analysis

| Section | Content |
|---|---|
| Recommendation | The option you recommend and the one-line reason, or "No recommendation" with what is missing |
| What matters | The criteria, with their weight or priority, agreed before scoring |
| The options | One short paragraph per option: what it is, in plain words |
| Comparison | A table: options as columns, criteria as rows, with a short verdict per cell, not just checkmarks |
| Risks and unknowns | What could change the answer, per option |
| Details | Benchmarks, cost math and evidence, in collapsible sections |

### Proposal or RFC

| Section | Content |
|---|---|
| Proposal | What we want to do and the outcome, in two or three sentences |
| Problem | Who is affected, how, and how we know (evidence, numbers) |
| Approach | How it works, with a diagram |
| Alternatives | Briefly, as a table, with why not |
| Cost and risks | Effort, dependencies, risks with mitigations |
| Rollout | Phases and how we will know it worked |
| Open questions | Decisions still needed, each with an owner if known |

### Status report

| Section | Content |
|---|---|
| Headline | Where things stand in one sentence, with a status (`On track`, `At risk`, `Off track`) |
| Progress | What moved since the last report, as a short list or table |
| Risks and blockers | Each with impact and what is needed, and from whom |
| Next | What happens before the next report |

### Guide or how-to

| Section | Content |
|---|---|
| What you will achieve | The outcome, and how long it takes |
| Before you start | Prerequisites, as a checklist |
| Steps | Numbered, one action per step, with the expected result after each |
| Check it worked | How to verify |
| Troubleshooting | Problem and fix, as a table or collapsible sections |

### Anything else

Pick the closest skeleton, or build one from the questions the reader will ask in the order they will ask them. Each question becomes a heading.

## Choosing components

Choose by the shape of the information, not by habit.

| The information is | Use | Not |
|---|---|---|
| A few short, parallel items (up to about seven, each one line) | Bulleted list | A table with one column |
| Steps that happen in order | Numbered list, or a flow diagram when there are branches | Prose with "then... then..." |
| Items that each need explaining | One subsection per item, with a heading, or a table when the explanations share attributes | A bulleted list of paragraphs |
| Items that share attributes (options, components, endpoints, roles, plans) | Table: one row per item, one column per attribute | Repeated paragraphs or nested lists |
| Two or more approaches, protocols or states compared across several criteria (throughput, durability, operational overhead) | Always a table, with options as columns and criteria as rows, so readers scan both ways | Prose paragraphs or pros and cons lists per option |
| Relationships, flows, architecture, state changes, timelines | Diagram (see `visuals.md`) | A paragraph describing boxes and arrows |
| Detail that only some readers need: deep tangents such as full JSON schemas, mathematical proofs, legacy compatibility notes, technical internals, evidence, edge cases, glossary, raw data | Collapsible section with a descriptive title (progressive disclosure) | Inline text that every reader must wade through |
| The same content in parallel variants (request and response, one example per language or platform, per-plan settings) | Tabs in HTML; one collapsible per variant elsewhere | Repeating near-identical blocks one after another |
| A warning, a key fact or a decision the reader must not miss | Callout, at most one per screen | Bold text in the middle of a paragraph |
| A number that tells the story | Large stat or a table cell, with its unit and comparison | A number buried in a sentence |
| Code, commands, config | Code block with language, short excerpt only (technical readers) | Inline code longer than a few words; code for non-technical readers |
| A term definition | Inline, on first use; a glossary table in a collapsible when there are many | Footnotes |

### Lists

- Use lists for short items only. When an item needs more than one line, it needs a section or a table row.
- Keep list items grammatically parallel (all start with a verb, or all are nouns).
- Never nest lists more than one level. A deeper hierarchy is a table or a set of sections.

### Tables

- Every table has a header row. The first column names the item.
- Keep cells short: a phrase or one sentence. Longer content belongs in a section.
- Order rows by what matters to the reader (importance, sequence, frequency), not alphabetically, unless the table is a lookup reference.
- For comparisons, say the verdict in words ("Fast: under 50 ms") rather than only checkmarks or ratings.
- More than about six columns does not fit on a page; split or transpose it.

### Rhythm

Change medium every two to three paragraphs: follow prose with a diagram, a concrete example, a list or a table. Three dense paragraphs in a row is the limit; four is a wall.

### Collapsible sections

- Default to collapsed for anything the main audience can skip without losing the argument.
- The title says what is inside and who it is for: "Technical details: how the retry queue works", "Evidence: benchmark results".
- Never hide the conclusion, a risk or a required action in a collapsible.
- The document must read completely with every section collapsed.

### Callouts

Use the house callout kinds from `styleguide.md`. One per screen at most, or they stop standing out.

### Headings

- Two levels in the body (H2 and H3), rarely a third. A deeper hierarchy means the document should be split.
- Headings are statements or questions, not labels ("How authentication tokens expire", not "Details" or "Overview"), except for the fixed sections of a skeleton (Summary, Open questions).
- Read alone and in order, the headings tell the document's story like a table of contents. If they do not, fix the headings or the order of the sections.
- A section with fewer than two paragraphs under an H2 probably belongs inside a neighbouring section.

## Length

The right length is the shortest one that serves the purpose.

| Type | Typical length |
|---|---|
| Status report, decision record | One page |
| Concept, guide | One to three pages |
| Explainer, trade-off analysis, proposal | Two to five pages, plus collapsed detail |

When a document grows past five pages, split it into an overview plus linked deep dives.
