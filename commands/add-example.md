Add a new annotated writing example to an examples/style-guide collection.

Use in any workspace that maintains an `examples/` directory — typical for the `general-writing` variant when building a style library.

Ask the user for:

1. **Source** — URL, file path, or pasted text.
2. **Classification** — format/subtype, author, publication, date.
3. Any known stylistic notes they want captured.

Steps:

1. Create `examples/` if it does not exist. Organise into subfolders by source / subgenre / theme if the collection is large.

2. Convert the sample to clean markdown, preserving original structure and formatting choices.

3. Format the file:

```markdown
<!-- Source: [publication/author], [date], [URL if applicable] -->

**Title:** ...
**Author/Source:** ...
**Date:** ...
**Format/Subtype:** ...

---

<full text>

## Annotations

- <structural choices>
- <voice characteristics>
- <notable techniques>
```

4. Save with a descriptive kebab-case filename including source and date (e.g. `source-name-topic-YYYY-MM-DD.md`).

5. If an examples index table exists in `README.md` or `INDEX.md`, update it.

Never editorialise about quality — describe what the example does, not whether it is good. Attribute all examples.

Usage: `/add-example`
