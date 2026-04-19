# Blog Manager Workspace

"Chat with your CMS" — a Claude Code workspace for conversational blog management.

## Overview

Work on drafts in this repository. When a post is ready, ask Claude to publish it via your configured CMS MCP (Contentful, Ghost, WordPress, etc.). Published posts are archived locally in `published/` for reference.

## Directory Structure

```
drafting/     # Work on drafts here
published/    # Archive of published posts
CLAUDE.md     # Workspace configuration and voice/tone
README.md     # This file
```

## Workflow

1. Create a new draft: `/content-writing:new-post`
2. Proofread and iterate: `/content-writing:proofread`, `/content-writing:new-version`.
3. Publish: `/content-writing:publish` — guided flow that pushes via the configured CMS MCP.
4. The published version is moved to `published/` automatically.

## CMS MCP

Before `/content-writing:publish` works you need the relevant MCP server configured and authenticated for your platform — Contentful, Ghost, WordPress, Strapi, etc.

## Plugin

Commands come from the [`content-writing` plugin](https://github.com/danielrosehill/content-writing-plugin).
