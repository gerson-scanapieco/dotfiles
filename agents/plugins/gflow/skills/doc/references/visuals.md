# Diagrams, illustrations and animations

A good visual replaces paragraphs. A bad one adds a puzzle. Use visuals when the information has a shape that prose hides, and make every one follow the same visual language.

## When to use a visual

Use one when the reader needs to hold several things in mind at once and see how they relate. Skip it when a sentence or a table says the same thing.

| The reader needs to understand | Visual | Mermaid type |
|---|---|---|
| The parts of a system and how they connect | Architecture diagram: boxes and arrows | `flowchart LR` |
| Steps with decisions or branches | Flowchart | `flowchart LR` or `TD` |
| Who talks to whom, in what order, over time | Sequence diagram | `sequenceDiagram` |
| The states something moves through (an order, a subscription) | State diagram | `stateDiagram-v2` |
| How data entities relate | Entity diagram, only the entities that matter | `erDiagram` |
| A plan or schedule | Timeline or Gantt | `timeline`, `gantt` |
| Options placed on two criteria | Quadrant chart | `quadrantChart` |
| Part of a whole, a trend, a comparison of numbers | Chart (follow the `dataviz` skill when available) | `pie` (sparingly), `xychart-beta` |
| A concept that has no natural boxes and arrows (a metaphor, before and after, a mental model) | Illustration: hand-made SVG | None |

Rules of thumb:
- An explainer has a big-picture diagram near the top. A concept with moving parts has one. A decision or trade-off rarely needs one beyond a comparison table.
- One job per diagram: it shows one idea at one level of abstraction. Do not mix levels, such as services next to the classes inside one of them, or user steps next to database tables. Show another level in a separate diagram.
- If a diagram needs more than about seven nodes, split it into an overview and zoomed-in diagrams, or group nodes into labelled subgraphs.
- Every diagram is introduced by the text before it and followed by a caption that states its takeaway ("Every refund passes through the bank batch, which runs once a night"), never a label ("Figure 1: Refund flow").

## The visual language

Consistency lets readers transfer what they learned from one diagram to the next.

| Thing | Shape | Role color (see `styleguide.md`) |
|---|---|---|
| A service, component or step in our system | Rounded rectangle | `primary` for the subject, `neutral` for the rest |
| A person or user | Stadium (pill) or a simple person icon in SVG | `external` |
| A third-party or other team's system | Rectangle, dashed border | `external` |
| A database, queue, file or cache | Cylinder | `store` |
| A decision | Diamond, labelled as a question | `neutral` |
| A failure or error path | Any shape, dashed red arrow into it | `danger` |

- **Direction**: processes and data flow left to right; hierarchies top to bottom.
- **Labels**: sentence case, short, in the reader's vocabulary. For non-technical readers, "Payment service" or "Sends receipts", not `PaymentSvc`.
- **Arrows**: label every arrow with a verb phrase describing the data flow or control flow ("sends webhook", "queries read replica", "sends receipt"). No unlabelled lines. Use protocol names only when the audience is technical and the protocol matters.
- **Color means something**: use color only for the roles above. If color carries any other meaning, add a legend. Never rely on color alone: pair it with shape, line style or a label.
- **Highlight the point**: when a diagram shows a whole system but the document is about one path, color that path `primary` and leave the rest `neutral`.
- **No decoration**: no shadows, gradients, 3D, clip art or icons that do not carry meaning.

## Making diagrams

### Mermaid (default for markdown destinations)

Write Mermaid for Notion, Linear, GitHub and markdown files. Append the class definitions from `styleguide.md` to flowcharts and assign each node a role. Keep node IDs short and labels in quotes:

```mermaid
flowchart LR
  user(["Customer"]):::external -->|"asks for refund"| app["Support app"]:::neutral
  app -->|"creates refund"| refunds["Refund service"]:::primary
  refunds -->|"queues"| batch[("Nightly bank batch")]:::store
  batch -->|"next business day"| bank["Customer's bank"]:::external
  classDef primary fill:#EEF2FF,stroke:#4F46E5,color:#1E1B4B,stroke-width:2px
  classDef neutral fill:#F4F4F5,stroke:#71717A,color:#18181B
  classDef external fill:#FFFFFF,stroke:#A1A1AA,color:#3F3F46,stroke-dasharray:4 3
  classDef store fill:#ECFDF5,stroke:#059669,color:#064E3B
```

Check the syntax before publishing: render it locally with `npx -y @mermaid-js/mermaid-cli -i diagram.mmd -o diagram.svg` when available, or re-read it carefully. A diagram that fails to render is worse than none.

### Inline SVG (default for HTML)

HTML documents embed diagrams as inline SVG so they stay self-contained, sharp at any size and themable:
- For flowcharts, sequences and state diagrams, write Mermaid first and render it to SVG with the Mermaid CLI, then inline the SVG. If the CLI is not available, hand-write the SVG.
- For illustrations, hand-write the SVG. Use the `.dg-*` classes from `assets/template.html` (`dg-primary`, `dg-neutral`, `dg-external`, `dg-store`, `dg-danger`, `dg-arrow`, `dg-head`, `dg-label`, `dg-sub`, `dg-edge`, `dg-lifeline`, `dg-flow`) instead of hard-coded colors, so the diagram follows the light and dark themes.
- Give every SVG a `viewBox`, `role="img"`, a `<title>` and an `aria-label` that says what the diagram shows. Wrap it in `<figure>` with a `<figcaption>` stating the takeaway.
- Lay out on a grid (multiples of 8), align nodes, keep at least 24 px between them, and keep text at 14 px or larger.

### Images (Google Docs and destinations without Mermaid)

Render the Mermaid or SVG to PNG at 2x scale (`npx -y @mermaid-js/mermaid-cli -i diagram.mmd -o diagram.png -s 2 -b white`) and upload it as an image. Keep the source next to the document or in a collapsible section so it can be edited later.

## Illustrations

Use an illustration for a concept that is easier to see than to read: an analogy (a sorting office for a queue), a before and after, a mental model, a comparison of sizes or proportions.

- Draw simple flat shapes in the diagram palette. Abstract beats realistic.
- One idea per illustration; label the parts that matter directly on the drawing rather than with a legend.
- Make sure the analogy does not mislead on the point that matters. If it needs a disclaimer, choose another.

## Animations (HTML only)

Animation is for change over time: a request moving through services, a state machine advancing, data being transformed, a before and after. Never for decoration.

Animated diagrams live in a **diagram card**: the `.diagram` component in the template. The card has a title bar, the SVG, an optional caption, and an ordered list of captions (`.steps`). The script adds the controls, a hint, a full-screen button and a caption panel. Without JavaScript, and in print, the captions show as a plain numbered list under the diagram.

| Use | Pattern | Markup |
|---|---|---|
| A process with distinct steps the reader should follow one at a time (a request across services, a sequence diagram) | **Steps**: Back, Next and an optional Play button. The current step's arrow animates and its caption shows in the panel; later steps are dimmed | Wrap each step's arrow and label in `<g data-step="N">`, and add one `<li data-caption>` per step, in order |
| Alternative paths through the same diagram (normal flow and a failure, before and after) | **Scenarios**: a segmented switch. Parts not involved in the selected scenario are dimmed | `data-scenarios="key:Label\|key2:Label 2"` on the card, `data-scenario="key"` (space-separated for several) on the SVG groups that belong to a scenario, and one `<li data-caption="key"><strong>Label:</strong> ...</li>` per scenario |
| Something continuous (data flowing along a path, a queue draining) | **Flow**: a dashed line moving along the arrow | Add `dg-flow` to the arrow path (`dg-flow danger` for failure paths) |

Rules:
- The reader controls the pace. Play is a button the reader presses, it stops at the last step, and nothing animates on its own except flow lines.
- Every animation must make sense as a still frame, and the document must make sense without it: the steps also appear as text.
- Respect `prefers-reduced-motion`: the template turns animations off for those readers. Keep it that way.
- Animate with CSS and a few lines of plain JavaScript. No libraries, no external requests.
- Animate one thing at a time; motion competes for attention.
- Keep it subtle: opacity, color, position along a path. No bouncing, spinning or flashing.

For other destinations, replace the animation with the static diagram and a numbered list of the steps.
