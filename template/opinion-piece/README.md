# Opinion Blog

A collection of opinion pieces, essays, and personal takes — published as markdown in a git repository. No static site generator, no CMS.

## Directory Structure

```
opinion-blog/
├── CLAUDE.md
├── README.md
├── posts/                 # Published opinion pieces, by topic
│   ├── technology/
│   ├── culture/
│   └── ...
└── drafts/                # Work-in-progress pieces
```

## Usage

### Writing a new post

Use `/content-writing:new-post` and describe the topic and position. The assistant will write a full opinion piece based on the provided direction — a detailed brief or a one-sentence hot take both work.

### Browsing

Posts are organised into topic subfolders under `posts/`. Run `/content-writing:generate-index` to create a navigable table of contents in `INDEX.md`.

### Exporting

`/content-writing:export` to produce PDF, HTML, or a combined document.

## Post Format

| Section | Purpose |
|---------|---------|
| Title | A clear, opinionated headline |
| Published date | `*Published: YYYY-MM-DD*` |
| Introduction | Frames the topic and states the core opinion |
| Body | Develops the argument with reasoning and evidence |
| Conclusion | Restates the position and wraps up |

## Plugin

Commands come from the [`content-writing` plugin](https://github.com/danielrosehill/content-writing-plugin).

## License

This repository is licensed under CC-BY-4.0 (Attribution 4.0 International).
See <https://creativecommons.org/licenses/by/4.0/> for details.
