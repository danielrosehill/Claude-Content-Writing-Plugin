# Opinion Blog

This repository is a collection of opinion pieces, essays, and personal takes published as markdown files in a git repository. It is a lightweight, version-controlled blog — no static site generator, no CMS.

## Purpose

Maintain a well-organised, publicly accessible collection of the author's opinions, essays, and commentary. Each post is a standalone markdown file. The repository itself is the publication medium.

## Content Types

### Posts (`posts/`)

Published opinion pieces organised into topic subfolders. Each post is a self-contained markdown essay covering a single topic or argument. Create subfolders by theme as needed (e.g. `posts/technology/`, `posts/politics/`, `posts/culture/`).

### Drafts (`drafts/`)

Work-in-progress pieces not yet ready for publication. Drafts follow the same format as posts but live here until the author is satisfied. When a draft is ready, move it to the appropriate subfolder under `posts/`.

## Writing Style

- Write in first person — these are personal opinions and should read that way.
- Use a clear, direct, conversational tone.
- Take a definite position — hedging and equivocating defeats the purpose of an opinion blog.
- Support opinions with reasoning, examples, or evidence where possible.
- Never use emojis.
- Use section headers to break up longer pieces.
- Keep titles punchy and descriptive — the title should make the author's stance clear.
- Aim for pieces substantial enough to be worth reading but not padded for length.

## Post Format

Every post should follow this structure:

```markdown
# Title

*Published: YYYY-MM-DD*

Brief introductory paragraph that frames the topic and states the core opinion.

## Body

The main argument, developed across as many sections as needed. Use subheadings to organise distinct points.

## Conclusion

A concise wrap-up that restates the core position and, optionally, acknowledges counterarguments or future implications.
```

## Organization Rules

1. **One opinion per file** — do not combine unrelated topics in a single post.
2. **Descriptive filenames** — use kebab-case names that reflect the topic (e.g. `why-open-source-matters.md`, `against-subscription-fatigue.md`).
3. **Create subfolders by theme** — group related posts under topic directories within `posts/`.
4. **Drafts stay in `drafts/`** — only move a piece to `posts/` when it is ready.
5. **Date every post** — include the published date in the metadata line.

## Workflow

When asked to write a new opinion piece:

1. Determine the topic and the author's position on it.
2. Choose or create an appropriate topic subfolder under `posts/` (or place in `drafts/` if requested).
3. Write the post following the format above.
4. Commit and push the changes.

When given rough idea or bullet points, expand them into a full essay while preserving the author's intended voice and position.

## Plugin Commands

- `/content-writing:new-post` — write a new opinion piece.
- `/content-writing:generate-index` — (re)generate a TOC across `posts/`.
- `/content-writing:proofread`, `/content-writing:improve-tone`, `/content-writing:new-version` — revision primitives.
- `/content-writing:export` — export posts to other formats.
