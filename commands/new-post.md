Write a new opinion or blog post based on the topic or position provided.

Steps:

1. Ask the user for topic and position if not already clear from context. If a single sentence of direction has been provided, proceed.

2. Determine destination:
   - `opinion-piece` variant: `posts/` (published) or `drafts/` (work in progress). Default to `posts/` unless the user asks for a draft.
   - `blog` variant: `drafting/`.
   - Other variants: ask where it should live.

3. For `opinion-piece`: choose or create an appropriate topic subfolder under the destination. Use short, kebab-case folder names (e.g. `posts/technology/`, `posts/culture/`, `posts/work-life/`).

4. Write the post:
   - Descriptive kebab-case filename reflecting the opinion (e.g. `why-remote-work-is-here-to-stay.md`).
   - Punchy, opinionated title.
   - `*Published: YYYY-MM-DD*` date line with today's date.
   - Clear introductory paragraph stating the core position.
   - Develop the argument across well-structured body sections.
   - Concise conclusion.
   - First person, direct, conversational tone.
   - Take a definite position — do not hedge or equivocate.

5. If the user provided bullet points or rough notes, expand them into a full essay while preserving the intended voice and position. Do not soften or dilute the opinion.

6. Commit the change with a message like "Add post: [brief description]" and push to the remote if one is configured.

7. Confirm to the user what was written and where it was saved.

Usage: `/new-post [topic + position]`
