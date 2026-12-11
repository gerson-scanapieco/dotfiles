# House style

Every document this skill produces follows these rules, whatever the destination, so a reader recognizes them and knows where to look. The destination changes the syntax, never the style.

## Text conventions

| Element | Rule | Example |
|---|---|---|
| Title | Sentence case, no trailing period, no emoji | How a refund reaches the customer's bank |
| Headings | Sentence case, statements or questions, no numbering, no emoji | Refunds wait for the nightly bank batch |
| Metadata line | Directly under the title, muted, fields separated by ` · ` | For: Support team · Owner: Payments · 11 Dec 2026 · Draft |
| Dates | Day, short month, year | 11 Dec 2026 |
| Numbers | Digits for 10 and above and for anything with a unit; thin grouping for thousands; always a unit | 3 seconds, 12 000 notes, 40 ms |
| Bold | Only for the key term in a sentence or the label at the start of a list item, at most once per paragraph | **Retries** happen three times. |
| Italics | Only for introducing a term being defined | A *webhook* is a message one system sends another when something happens. |
| Inline code | Only for literal names a technical reader will type or search for | `RefundWorker`, `config/billing.yml` |
| Links | Descriptive text, never "here" or a bare URL | See the [refund runbook](https://example.com) |
| Emoji | Only as callout icons and status badges. Never in headings or prose | |
| Status | One of a fixed set, shown as a badge or bold label | `Draft`, `Proposed`, `Accepted`, `Superseded`; `On track`, `At risk`, `Off track` |

## Callouts

Five kinds, always with the same label, icon and color, so readers learn them once. At most one per screen.

| Kind | Use for | Icon | Color |
|---|---|---|---|
| Summary | The answer at the top of the document. Exactly one per document | 💡 | Blue |
| Note | Context worth knowing that is not part of the main argument | 📝 | Gray |
| Decision | A decision that was made, or the recommendation | ✅ | Green |
| Warning | Something that will surprise or trip up the reader | ⚠️ | Yellow |
| Risk | Something that can cause harm, data loss, cost or an outage | 🚩 | Red |

The callout's first word is its label in bold, then the content: **Summary** Refunds reach the bank the next business day.

## Tables

- Header row in bold (or the destination's header style), first column names the item.
- Cells: a phrase or one sentence, no paragraphs, no lists inside cells.
- Use the status vocabulary above for verdict columns, or short verdicts in words ("Fast: 40 ms").
- No empty cells: write "None" or "Not applicable".

## Collapsible sections

- Title pattern: `<Kind>: <what is inside>`, where kind is one of Technical details, Evidence, Example, Glossary, Background, Reference. Example: "Technical details: how retries are scheduled".
- Content inside follows all the same rules.
- When the destination has no collapsible element, move the content to an "Appendix" section at the end, with each item as an H3, and link to it from where it would have been.

## Diagrams

All diagrams follow `visuals.md`: same palette, same shapes for the same kinds of thing, a caption under each one that states its takeaway in one sentence, and left-to-right flow for processes.

### Diagram palette

The same colors in Mermaid, SVG and the HTML design system:

| Role | Use for | Fill | Stroke | Text |
|---|---|---|---|---|
| `primary` | The subject of the document, the thing being explained | `#EEF2FF` | `#4F46E5` | `#1E1B4B` |
| `neutral` | Other parts of our system | `#F4F4F5` | `#71717A` | `#18181B` |
| `external` | Things outside our system (third parties, users, other teams) | `#FFFFFF` | `#A1A1AA` dashed | `#3F3F46` |
| `store` | Databases, queues, files, caches | `#ECFDF5` | `#059669` | `#064E3B` |
| `danger` | Failure paths, errors, risks | `#FEF2F2` | `#DC2626` | `#7F1D1D` |

Standard Mermaid class definitions, appended to every flowchart:

```
classDef primary fill:#EEF2FF,stroke:#4F46E5,color:#1E1B4B,stroke-width:2px
classDef neutral fill:#F4F4F5,stroke:#71717A,color:#18181B
classDef external fill:#FFFFFF,stroke:#A1A1AA,color:#3F3F46,stroke-dasharray:4 3
classDef store fill:#ECFDF5,stroke:#059669,color:#064E3B
classDef danger fill:#FEF2F2,stroke:#DC2626,color:#7F1D1D
```

## How each element maps to each destination

Exact syntax lives in `destinations.md`; this table is the intent.

| Element | HTML | Notion | Linear | GitHub / markdown | Google Docs |
|---|---|---|---|---|---|
| Summary and other callouts | `.callout` with kind class | Native callout with the kind's icon and color | Blockquote starting with icon and bold label | GitHub alert (`[!IMPORTANT]` Summary, `[!NOTE]` Note, `[!TIP]` Decision, `[!WARNING]` Warning, `[!CAUTION]` Risk); plain blockquote with label elsewhere | One-cell table shaded in the kind's color, with bold label |
| Collapsible section | `<details>` | Toggle block | `>>>` collapsible | `<details><summary>` | Appendix section |
| Diagram | Inline SVG | Mermaid code block | Mermaid code block, image if it does not render | Mermaid code block | Rendered PNG image |
| Status badge | `.badge` with status class | Bold label (or a select property in a database) | Bold label | Bold label | Bold label |
| Metadata line | `.meta` under the title | Muted paragraph under the title | Paragraph under the title | Italic paragraph under the title | Gray paragraph under the title |
| Stat | `.stat` card | Callout or table cell | Table cell | Table cell | Table cell |
| Animation | `.stepper` or CSS animation | Static diagram plus numbered steps | Static diagram plus numbered steps | Static diagram plus numbered steps | Static image plus numbered steps |
