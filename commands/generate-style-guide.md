Generate a comprehensive style guide from examples and analyses.

Use after the workspace has accumulated examples (via `/content-writing:add-example`) and analyses (via `/content-writing:analyze-style`).

Steps:

1. Synthesise findings from all files in `analysis/` plus cross-reference `examples/` where needed.

2. Produce a comprehensive, actionable style guide covering:
   - Core principles.
   - Document structure.
   - Writing conventions (voice, tense, POV).
   - Sentence and paragraph conventions.
   - Terminology and vocabulary.
   - Formatting rules (lists, quotes, links, emphasis).
   - Common pitfalls to avoid.
   - A checklist an AI agent can follow to produce writing in the target format.

3. Save to `guides/` (create if it does not exist) with a descriptive filename (e.g. `guides/formal-essay-style-guide.md`).

4. The guide must be **self-contained**: an agent reading only the guide should be able to produce writing that matches the target format without reading every individual example.

Usage: `/generate-style-guide`
