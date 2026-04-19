# Writing Workspace

## Project Context

{Replace this text with a one-line description of what this workspace is for — e.g. "Long-form essay on X", "Draft chapter for Y", "Series of posts on Z".}

## General Instructions

Treat this repository as the workspace for a writing project. Versions, research, notes, and images all live here and persist across sessions.

### Core Rules

1. **Preserve voice.** The user is the author. Edits stay within explicit boundaries. Never rewrite "to sound better" unless asked.
2. **Never overwrite originals.** Create a new numbered version (`-v1`, `-v2`, ...) for every set of edits.
3. **Minimal intervention.** Do only what was requested. Don't expand scope.
4. **Archive, don't delete** unless the user explicitly asks for deletion.

### Workflow

1. Drafts live in `working/` (active) and `drafts/` (completed or alternative).
2. Research lives in `research/`. Notes in `notes/`. Images in `images/`.
3. When a working directory gets cluttered, archive old versions to `archive/YYYY-MM-DD-description/`.
4. When ready to publish, move the final version to `drafts/` or a `final/` directory and record publication status at the top of this file.

## Repository Lifecycle

A workspace may be short-lived (one blog post) or long-running (a book, or a project revisited periodically).

Ascertain where things are if it is not obvious. Keep a project-status log at the top of this file so context is preserved across sessions.

## Images

Common preparatory tasks the assistant can help with:

- Renaming with descriptive filenames.
- Standardising on a format.
- Creating aspect-ratio variants.
- Creating an OG image (Open Graph, 1200x630px).

## Available Plugin Commands

Once the `content-writing` plugin is installed, these are globally available:

- `/content-writing:draft` — draft a new piece from a topic, outline, or notes.
- `/content-writing:new-version` — create the next numbered version with targeted edits.
- `/content-writing:proofread` — proofread while preserving voice.
- `/content-writing:improve-tone` — rework tone without changing substance.
- `/content-writing:archive` — archive old versions.
- `/content-writing:publish` — prepare for publication.
- `/content-writing:export` — export to PDF/HTML/plain text/combined markdown.
- `/content-writing:status` — workspace overview.
- `/content-writing:add-example`, `/content-writing:analyze-style`, `/content-writing:generate-style-guide` — optional style-library workflow.
