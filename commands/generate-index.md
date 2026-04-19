Generate or update a table of contents index for all posts in the repository.

Steps:

1. Scan the posts directory recursively for markdown files. The posts directory is `posts/` for the `opinion-piece` variant and `published/` for the `blog` variant. Ask if ambiguous.

2. For each post, extract the title (first `# ` heading) and the published date (from a `*Published: YYYY-MM-DD*` line or frontmatter).

3. Organise the index by topic subfolder (or flat by date if no subfolders). Within each topic, sort newest first.

4. Write the index to `INDEX.md` in the repository root:

```markdown
# Index

A table of contents for all posts, organised by topic.

*Last updated: YYYY-MM-DD*

## Topic Name

| Date | Title |
|------|-------|
| YYYY-MM-DD | [Post Title](posts/topic/filename.md) |
```

5. Top-level (un-nested) posts go under a "General" heading.

6. Include a summary count near the top: "**X posts** across **Y topics**."

7. Commit the updated index with a message like "Update index (X posts)" and push if a remote is configured.

8. Confirm completion to the user.

Usage: `/generate-index`
