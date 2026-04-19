# Draft

Draft a new piece of writing from a topic, outline, or rough notes.

Ask the user (if not clear from `$ARGUMENTS` or context):

1. **What kind of piece?** Essay, blog post, opinion piece, long-form article, chapter, one-off.
2. **Topic / working title.**
3. **Position or angle**, if applicable (required for opinion pieces).
4. **Target length** (approximate word count or "short / medium / long").
5. **Tone / voice** notes, if any constraints from CLAUDE.md aren't already clear.
6. **Where does it live?** Default to `working/draft-v1.md` for a general-writing workspace, or `drafting/<slug>.md` / `drafts/<slug>.md` if the workspace uses that layout.

Then:

1. Re-read the workspace's `CLAUDE.md` for project context, voice constraints, and any existing status notes.
2. If the user supplied bullet points or rough notes, expand them into a full draft while preserving the user's voice and stated position.
3. Write the draft to the chosen path using `-v1` suffix (or workspace convention).
4. Report: file path, approximate word count, and any places you had to infer intent that the user should sanity-check.

Never overwrite an existing file. If the target exists, use the `version-manager` agent pattern and bump the version.

Usage: `/draft [topic or notes]`
