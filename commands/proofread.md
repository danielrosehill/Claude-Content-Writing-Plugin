# Proofread Current Draft

Launch the `proofreader` agent to fix errors in the current draft while preserving voice.

This command will:

1. Ask which file to proofread (default: latest `-v*.md` in the working directory).
2. Ask what type of edits are wanted (typos only, grammar, clarity, all).
3. Create a new version with only the requested corrections.
4. Preserve tone, style, and voice.
5. Report what was changed.

Usage: `/proofread [file]`
