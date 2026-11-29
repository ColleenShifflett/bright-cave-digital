# Bright Cave content agents

Claude Code subagents for two jobs: the Resources library on brightcavedigital.com, and LinkedIn posts. Both draw from one ideas inbox.

## Install

Copy everything into the root of the bright-cave-digital repo:

```
.claude/agents/   resource-planner, resource-researcher, resource-writer,
                  voice-editor, seo-editor, fact-checker, resource-publisher,
                  linkedin-angles, linkedin-editor
.claude/commands/ new-resource, linkedin, idea
docs/content/ideas.md            your inbox
docs/resources/brand-brief.md    beliefs, offers, anecdotes
docs/resources/voice-guide.md    voice rules and samples
docs/linkedin/linkedin-guide.md  what works on LinkedIn, graphic style
```

Fill the `[COLLEEN: ...]` placeholders, especially your voice samples and your G-02-A graphic prompt.

## The inbox

`docs/content/ideas.md` has **Ideas** (one-line topics) and **Thoughts** (raw notes in your words). Add to it:

- in Claude Code: `/idea fewer events, not more #analytics` or `/idea thought <anything>`
- from your phone: edit the file in the GitHub app or on github.com
- by hand in any editor

Agents read it, reuse your Thoughts wording, and move used items to **Used**. They never delete anything.

## Resources articles

```
/new-resource <topic>      or just /new-resource for suggestions
```

Planner, researcher, writer, voice editor, SEO editor, fact checker, publisher. You approve after the brief, after the fact check, and before publishing. Working files: `docs/resources/pipeline/<slug>/`.

## LinkedIn posts

You write the posts. The agents get you started and polish what you wrote.

```
/linkedin <topic>               3 angles with hooks and a skeleton
/linkedin                       angles from your inbox
/linkedin from <article path>   repurpose a Resources article
/linkedin edit                  hooks, light tightening, checks, graphic prompt
```

Each post is one file in `docs/linkedin/posts/`. Write your draft under `## Draft`, then run `/linkedin edit`.
