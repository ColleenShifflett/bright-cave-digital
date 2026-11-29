---
description: LinkedIn post helper. "/linkedin" or "/linkedin <topic>" for angles; "/linkedin edit <post file>" to polish your draft; "/linkedin from <article path>" to repurpose a Resources article
argument-hint: [topic] | edit <post file> | from <article path>
---

Arguments: $ARGUMENTS

- If the arguments start with `edit`, run the **linkedin-editor** subagent on that post file. If no file is named, use the newest file in `docs/linkedin/posts/` that has text under `## Draft`.
- If the arguments start with `from`, run **linkedin-angles** with that Resources article as the source.
- Otherwise, run **linkedin-angles** with the arguments as the topic (or the inbox if empty).

Then show me the result in a few lines and stop. I write the post myself. Don't write a full post unless I ask for one. Never use em dashes.
