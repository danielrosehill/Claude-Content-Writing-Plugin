# Prepare for Publication

Guide the user through preparing content for publication to their chosen platform.

## 1. Verify publication target

Confirm where this is being published:

- Personal blog
- Medium / Substack
- Headless CMS (Ghost, Contentful, Strapi, WordPress)
- Other

## 2. Check MCP configuration (headless CMS)

If using a headless CMS, verify the correct MCP is available and authenticated and that it can reach the target space.

## 3. Final preparation checklist

- [ ] Final version proofread (run `/content-writing:proofread` if not done)
- [ ] Images prepared:
  - OG image (1200×630) created
  - Featured image ready
  - Supporting images optimised
- [ ] Metadata ready: title, excerpt, tags/categories, author
- [ ] Links checked and working
- [ ] Code blocks formatted (if technical)

## 4. Publication workflow

- Headless CMS: push via MCP when confirmed.
- Other platforms: prepare an export (see `/content-writing:export`).
- For `opinion-piece` variant: move the finished draft from `drafts/` into the appropriate `posts/<topic>/` subfolder, commit, push.
- For `blog` variant: move the finished draft from `drafting/` into `published/` after push.

## 5. Post-publication cleanup

- Archive working versions via `/content-writing:archive`.
- Clean up unused images.
- Update `CLAUDE.md` with publication status (date, URL).

## Important

- **Never auto-publish.** Always confirm before pushing to a CMS.
- The user decides when to publish, not you.
- Ensure a final local copy exists before publishing.

Usage: `/publish`
