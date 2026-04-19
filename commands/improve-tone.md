# Improve Tone

Rework a draft to better match a specified tone, without changing the substance of the argument.

Ask the user (if not clear from `$ARGUMENTS`):

1. **Which file?** Default to the latest `-v*.md` in the working directory.
2. **Target tone.** Examples: more conversational, more formal, punchier, less hedged, more technical, more accessible.
3. **Any lines or sections to leave untouched?**

Then:

1. Read the current version.
2. Create the next version (e.g. `draft-v2.md` → `draft-v3.md`) with the tone adjustments applied.
3. **Do not** change the author's position, factual claims, structure, or examples. Only rework phrasing and register.
4. Report what was changed at a summary level (e.g. "tightened opening two paragraphs, removed three hedging qualifiers, swapped passive voice for active in the middle section").

Preserve idiosyncratic style choices (fragments for effect, unusual punctuation, specific rhythm) unless the user has explicitly asked to normalise them.

Usage: `/improve-tone [file] [target tone]`
