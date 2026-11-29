# LinkedIn guide for Bright Cave

The LinkedIn agents read this file. Colleen edits it as she learns what works.

## Roles

- **Colleen writes the posts.** Agents find angles, sharpen hooks, tighten drafts, and write graphic prompts. They do not hand over finished posts unless she asks for one explicitly.

## What works

- Challenge hooks (confronting a common belief) beat question hooks and framework hooks.
- First-person observations from real audit work earn the best engagement (saves and reactions).
- Analytics-first framing. Her audience follows her for analytics, so adjacent topics need an analytics angle.
- Tone empowers and moves forward. Never dark, snarky, or critical of clients or colleagues.
- Midday posting beats evening.
- Benchmark on the median (about 680 impressions, about 2% engagement), not the mean. The August 2025 AI-frustration posts are outliers.

## Strong hook patterns

- "If your content only works on your website, it doesn't really work."
- "Bad data plus AI just gets you to bad decisions faster."
- "Most businesses spent 20 years building their website for the wrong machines."
- "They ask for X. The real issue is Y."

## Rules

- Never use em dashes.
- "Bright Cave", two words.
- No hashtag walls. Zero to three hashtags, at the end.
- No invented numbers or stories. Use `[COLLEEN: ...]` where her experience belongs.
- Keep it simple. Colleen flags over-engineering quickly.

## Graphic style

Match the "Web Analytics Tag Testing Framework" look (reference prompt below). Prompts use named slots, in her design language (not hex codes):

- Eyebrow kicker
- Title
- Lede
- Main design element (default: three numbered cards)
- Optional support strip (dashed rules strip)
- Tinted footer band

Paste the previous graphic into Claude Design alongside the prompt for style consistency.

## Reference prompt: Web Analytics Tag Testing Framework

The standard to match. Written from the finished graphic, so new prompts should follow this structure and level of detail. Swap the content, keep the style.

```
Square 1080x1080 LinkedIn graphic. Warm off-white background, generous margins,
clean sans-serif type, flat style with soft rounded corners and light shadows.
Teal is the accent color; warm amber and a dark charcoal are used sparingly.

EYEBROW KICKER: "WEB ANALYTICS · TAG TESTING", small, letter-spaced, teal caps.

TITLE: "Web Analytics Tag Testing Framework", very large, heavy, near-black.

LEDE: "Seeing a tag fire when it should in the debugger is where testing starts.
It fires when it should, doesn't when it shouldn't, and shows up correctly in
reporting." Two lines, medium gray.

COMPARISON PAIR: two side-by-side boxes with dashed borders.
- Left, soft cream tint, amber label "LOOKS TESTED": Saw it in the debugger /
  Clicked it once / Checked it on launch day
- Right, soft teal tint, teal label "ACTUALLY TESTED": Expected result written
  first / Negative cases too / Traced to the report

MAIN DESIGN ELEMENT, two columns:
- Left, a soft teal panel with a vertical dotted flow line starting at a teal
  dot: six white pill rows, each with a thin line icon, a bold label, and a teal
  check: Browser dataLayer, Tag Manager, Network Request, Debug View, Reports,
  Warehouse. Small gray italic caption under the panel: "A pass in the browser
  says nothing about the report."
- Right, four stacked white numbered cards, each with a solid teal circle number,
  bold title, gray one-line description:
  1 Test when it should fire / Right action, right moment, right values.
  2 Test when it shouldn't / Failed actions, refreshes, double clicks, denied consent.
  3 Write the expected result first / Then record what actually happened, with proof.
  4 Follow the trail to reporting / Every stop, browser to dashboard.

SUPPORT STRIP: full-width dark charcoal bar. Yellow circle with "5", bold white
"Duplicates are failures too", then lighter gray text "A second fire is a fire
that shouldn't have happened."

TINTED FOOTER BAND: full-width soft teal band, teal outline question-mark icon,
bold teal "A quick test:" then dark text "if you can't say when a tag should NOT
fire, you haven't tested it yet."

PERSONAL TOUCH (optional): a pink sticky note held with gray tape, slightly
tilted, overlapping the top-right corner of the "Actually tested" box and the
first card, handwritten: "Customize this framework to your common use cases!"
```

Pieces that can be reused in other graphics, besides the default slots above: the looks-vs-actually comparison pair, a step flow with checks, a dark callout bar for the "one more thing" point, and the handwritten sticky note.
