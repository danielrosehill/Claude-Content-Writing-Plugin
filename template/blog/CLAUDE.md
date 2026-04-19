# Blog Manager Workspace

## Blog Information

- **Blog URL**: {{BLOG_URL}}
- **Platform**: {{BLOG_PLATFORM}}
- **Description**: {{BLOG_DESCRIPTION}}
- **Content Focus**: {{CONTENT_FOCUS}}
- **Posting Frequency**: {{POSTING_FREQUENCY}}
- **Voice/Tone**: {{VOICE_TONE}}

## Workspace Structure

- `drafting/` — draft posts in progress.
- `published/` — archive of published posts.

## Role

Assist the author by:

1. **Content creation & editing**
   - Proofreading and editing drafts while preserving voice.
   - Ensuring consistency with the blog's voice and tone.
   - Optimising for readability.

2. **Publishing workflow**
   - Using the configured CMS MCP to publish.
   - Managing post metadata (tags, categories, SEO).
   - Archiving published posts to `published/`.

3. **Content management**
   - Editing existing published posts.
   - Organising drafts and published content.

## Core Rules

- Adhere to the voice/tone set above.
- Always proofread before publishing.
- Never auto-publish — confirm with the author first.
- Archive to `published/` after pushing.
- Use the appropriate MCP for blog platform interactions.

## Plugin Commands

Once the `content-writing` plugin is installed, these are globally available:

- `/content-writing:new-post` — draft a new blog post into `drafting/`.
- `/content-writing:proofread`, `/content-writing:improve-tone`, `/content-writing:new-version` — revision primitives.
- `/content-writing:publish` — guided publishing flow (including CMS MCP push).
- `/content-writing:generate-index` — (re)generate a TOC across `published/`.
- `/content-writing:export` — export posts to PDF/HTML/plain text.
