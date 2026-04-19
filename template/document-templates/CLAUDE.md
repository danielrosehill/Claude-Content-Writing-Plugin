# Document Templates Library

This repository is a curated library of reusable document templates (briefs, one-pagers, contracts, proposals, memos, etc.) used as starting points for future documents.

## Purpose

- Collect and maintain a set of reusable document templates.
- Keep them in a single, version-controlled place.
- Enable quick spin-up of new documents by copying a template and filling it in.

## Directory Structure

```
templates/      # The master templates. One subdirectory per template family.
exports/        # Optional: rendered outputs (PDF, HTML) — typically gitignored.
images/         # Shared images used across templates (logos, banners).
CLAUDE.md       # This file.
README.md       # Human-facing overview.
```

## Template Conventions

Each template lives in `templates/<template-name>/` and contains:

- `template.md` — the template content, with `{{PLACEHOLDERS}}` for values that vary per use.
- `README.md` — short description of when to use this template and what placeholders it expects.
- Optional: sample filled-in version at `example.md`.

## Placeholders

Use double-brace `{{UPPER_SNAKE_CASE}}` placeholders for any field that changes per use. Examples:

- `{{CLIENT_NAME}}`, `{{DATE}}`, `{{PROJECT_TITLE}}`, `{{AUTHOR}}`.

## Workflow

When the user asks to create a new document from a template:

1. Identify the template family (ask if ambiguous).
2. Copy `templates/<name>/template.md` to the target location outside this repo (or to a `drafts/` subfolder inside it).
3. Prompt for all `{{PLACEHOLDERS}}` and fill them in.
4. If the user wants a rendered version, use `/content-writing:export` to produce PDF/HTML.

When the user adds a new template:

1. Create `templates/<name>/`.
2. Write `template.md` with clearly marked placeholders.
3. Write a short `README.md` describing when to use it.

## Plugin Commands

- `/content-writing:draft` — draft a document from a template by filling placeholders.
- `/content-writing:proofread`, `/content-writing:improve-tone`, `/content-writing:new-version` — revision primitives.
- `/content-writing:export` — render a filled document to PDF/HTML.
