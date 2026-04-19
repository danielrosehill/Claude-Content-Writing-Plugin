Export posts or drafts from the current workspace in various formats.

Ask the user what to export and in what format if not already specified.

**Scope:**

- A single file (specify by filename).
- All files in a topic subfolder.
- All posts/drafts in the entire workspace.

**Format:**

- **HTML** — convert markdown to standalone HTML using pandoc (if available) or a simple fallback.
- **PDF** — convert via pandoc or typst with a readable layout.
- **Combined markdown** — concatenate multiple files into one document, separated by horizontal rules, with a TOC at the top.
- **Plain text** — strip markdown formatting.

Steps:

1. Determine scope and format from the user's request.
2. Create an `exports/` directory if it does not already exist.
3. Perform the export:
   - Single-file: name the output after the source with the appropriate extension.
   - Bulk: create a subfolder under `exports/` named `<format>-YYYY-MM-DD/`.
   - Combined: name the output descriptively (e.g. `exports/all-posts-YYYY-MM-DD.md`).
4. If the requested tool (pandoc, typst) is not installed, fall back to the best available method and inform the user.
5. Report what was exported, where it was saved, and total count.

Do not commit export output to the repository unless the user explicitly asks. Exports are typically for local use or sharing outside git.

Usage: `/export [scope] [format]`
