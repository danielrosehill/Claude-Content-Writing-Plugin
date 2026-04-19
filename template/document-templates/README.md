# Document Templates Library

A curated, version-controlled library of reusable document templates.

## Directory Structure

```
templates/       # Master templates (one subdir per template family)
exports/         # Rendered outputs (PDF, HTML)
images/          # Shared images (logos, banners)
CLAUDE.md        # Library conventions and workflow
README.md        # This file
```

## Adding a Template

1. Create `templates/<template-name>/`.
2. Add `template.md` with `{{UPPER_SNAKE_CASE}}` placeholders for any field that varies per use.
3. Add a short `README.md` describing when to use it and what placeholders it expects.

## Using a Template

- `/content-writing:draft` — start a new document from a template; the assistant will prompt for each placeholder.
- `/content-writing:export` — render a filled document to PDF or HTML.

## Plugin

Commands come from the [`content-writing` plugin](https://github.com/danielrosehill/content-writing-plugin).
