---
description: Run the Bright Cave Resources pipeline (plan, research, write, edit, SEO, fact check, publish) for one article
argument-hint: [topic idea, or leave blank for suggestions]
---

Create one Bright Cave Resources article using the agent team. Topic: $ARGUMENTS

Run these subagents in order. Pass each one the slug and pipeline folder `docs/resources/pipeline/<slug>/`. Wait for each to finish before starting the next.

1. **resource-planner**. If no topic was given, show me its 5 suggestions and wait for my pick. Then show me the brief's title, one idea, and outline, and wait for my OK or edits before continuing.
2. **resource-researcher**. If it reports a premise problem, stop and tell me.
3. **resource-writer**.
4. **voice-editor**.
5. **seo-editor**.
6. **fact-checker**. If the status is `NEEDS COLLEEN`, show me the flagged claims and any `[COLLEEN: ...]` placeholders, and wait.
7. Show me a summary: title, word count, the voice editor's and SEO editor's main changes, fact check status, and open placeholders. Ask whether to publish as draft, publish live, or revise.
8. **resource-publisher**, only after I say to publish.

Keep your own messages between steps short. Never use em dashes.
