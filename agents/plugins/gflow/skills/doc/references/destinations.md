# Destinations

How to publish to each destination. The content and the house style stay the same; only the syntax changes. When a destination's own rules (an MCP server's instructions, a markdown spec) conflict with this file, the destination's rules win.

## Before publishing anywhere

- Resolve the exact target: a parent page, a team and project, a folder, a file path. If it is ambiguous, ask.
- Check whether a document on the same topic already exists there. If it does, ask whether to update it, replace it or create a new one.
- Get approval before posting to a shared destination (see Phase 6 in `SKILL.md`).
- Keep the title out of the body when the destination has its own title field.
- Mentions of people and dates: use the destination's native mention syntax when it has one, and only for people the developer named.

## HTML file

1. Copy `assets/template.html` to the output path and replace the example content inside `<main>`. Keep the page wrapper, the empty `<aside class="toc">`, and the `<style>` and `<script>` blocks intact: the script sets the light or dark theme and its toggle, builds the "On this page" rail from the H2 and H3 headings, and wires up diagram cards and tabs. Add document-specific CSS only when a component is missing, using the existing tokens.
2. Output path: the path the developer gave; otherwise the harness scratchpad or the system temp directory, named `<kebab-case-title>.html`. Never inside a repository unless asked.
3. Self-contained: no external fonts, scripts, stylesheets or images. Inline SVG for diagrams; embed bitmaps as data URLs only if they are small.
4. HTML-escape everything that came from source material (code, ticket text, names).
5. Open it in the default browser (`open` on macOS, `xdg-open` on Linux) when the environment allows, and check both themes (with the toggle), every diagram's controls, and phone width if a browser tool such as `agent-browser` is available.

To host it, ask where: a GitHub Gist, a static site, an internal file share. Do not upload to a public host without explicit approval.

## Notion

1. Before writing content, read the Notion-flavored markdown spec from the Notion MCP (`notion://docs/notion-flavored-markdown-spec`) and follow it exactly. Do not invent syntax.
2. Map the house style: Summary and other callouts to native callouts with the kind's icon and color; collapsible sections to toggles; diagrams to `mermaid` code blocks; tables to native tables. For documents longer than three sections, add a table of contents block after the summary if the spec supports one.
3. Put the title in the page's title property, not the content. Set the page icon to a single emoji that fits the topic, or none.
4. Parent: the page or database the developer named. Without one, follow the Notion server's instructions (a private draft) and offer to move it.
5. For large pages, create the page and then append sections in follow-up updates if a single request is too large.
6. Fetch the page back and confirm the callouts, toggles, tables and diagrams rendered.

## Linear

Decide between an issue and a document:

| Use | When |
|---|---|
| Linear document (in a project or initiative) | The document stands alone: an explainer, decision record, proposal, trade-off analysis |
| Issue description | The document defines work to be done, or the developer named an issue |
| Issue comment | The document is a response or an update on an existing issue |

Syntax:
- Callouts: a blockquote starting with the icon and bold label (`> 💡 **Summary** ...`).
- Collapsible sections: a line `>>> <title>`, the content, then a line `>>>` on its own.
- Diagrams: `mermaid` code blocks. If one does not render, render it to PNG and upload it with the Linear file upload tool, then embed the returned markdown.
- Use real newlines, not escaped `\n`.
- When updating an existing issue description or document, use a patch for partial edits instead of resending everything, and show the change first.

Fetch the result back and confirm it rendered.

## Google Docs

1. If a Google Workspace skill is available (for example `anthropic-skills:google-workspace`), load it before the first Google connector call and follow it.
2. Google Docs has no collapsible sections or Mermaid: move collapsible content to an "Appendix" section with H3 items, and render diagrams to PNG images.
3. Callouts become one-cell tables shaded in the kind's color, starting with the bold label.
4. Use real heading styles (Title, Heading 2, Heading 3), not bold paragraphs, so the outline works.
5. Ask which folder to use, and whether to share it with anyone. Never change sharing without approval.

## GitHub (README, docs folder, PR, issue, wiki)

- GitHub-flavored markdown: alerts (`> [!NOTE]` and friends, mapped as in `styleguide.md`), `<details><summary>` for collapsible sections, `mermaid` code blocks for diagrams.
- For files in a repository, follow the repository's existing docs conventions (location, front matter, heading style) where they differ from the house style, and commit only if asked.
- For PRs and issues, use `gh`.

## Markdown file

Same as GitHub-flavored markdown. Write it to the path given, or to the scratchpad. If the developer will paste it somewhere specific, ask where and target that renderer.

## Confluence, Slack, email and others

For any other destination:
1. Find out what it renders: look for an MCP server or CLI for it and read its instructions or docs; check for a markup spec.
2. Map each house-style element to the closest native equivalent using the table in `styleguide.md`. Where an element is missing: callouts become a bold label at the start of a paragraph, collapsible sections become an appendix, diagrams become images, tables become short sections if tables are unsupported.
3. For chat destinations such as Slack, the document is usually too long: post the summary and a link to the full document published elsewhere, unless the developer wants the full text.
4. If there is no tool to publish there, write the document in the closest format (HTML or markdown) to a local file and tell the developer how to paste or upload it.
