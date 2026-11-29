# Voice review: information-transformation-model

Reviewed 2026-11-29.

## Counts

- Word count: about 1,540 before, about 1,530 after. Both are estimates, because no word count tool was available in this session. They count the visible text, including tables and headings, and leave out frontmatter and `{/* src: */}` comments. Both are inside the 1,200 to 1,600 target.
- Em dash count: 0 before, 0 after. A grep for em dashes, en dashes, and spaced double hyphens found no matches. "Brightcave" also has 0 matches.

## Title

- Original: "The funnel describes what customers do. The information transformation model describes what changes in them."
- New: "Plan your pages around what changes in the customer"
- Why: it's shorter, it tells the reader what to do, and it echoes Colleen's "what changes within the customer" without calling the model new or first.

## Biggest changes

1. **Restored Colleen's control line word for word.** The draft had trimmed "This is particularly important because" from her inbox wording. Her full two sentences now open "You no longer own the whole journey", where "This" points back to the stand-alone-page point at the end of the section before.
2. **Cut down the "it's not X, it's Y" pattern.** "It isn't validated research. It's a planning tool" became one sentence ("It's a planning tool, not validated research"). "The clearest sign isn't AI traffic. It's people reading AI answers" became "The clearest sign of that shift is people reading AI answers instead of clicking." The honest "Search isn't going away" framing stays, because research.md asks for it.
3. **Removed the bold lead-ins from both bullet lists.** In the transformation list, each bullet now opens with Colleen's statement in quotes, punctuation unchanged. In the frameworks list, each bullet opens with a plain sentence that credits the person or framework by name. The weak Messy Middle line ("That loop is the same non-linear reality") now says what the research actually covers (the choice and its biases). The Gartner bullet now ties decision confidence to "I can make a confident decision", as research.md suggests.
4. **Brought one claim back in line with research.** "Either way, the people who do click arrive further along" became "many of the people who do click have already read a summary." Neither Pew nor Google measured how far along visitors are. Also, "AI is good at getting people to..." became "AI helps people get to...", which matches research.md's wording.
5. **Small trims.** Cut "Here's the worksheet", "Here's what a page has to do", "That's the pattern", and "None of this comes from nowhere". Joined two short sentences in the visitor example.

## Checked and left alone

- Colleen's five statements in the table and the worksheet, her opening line, and her non-sequential lines are exactly as they are in ideas.md.
- First person appears once ("a model I've been building from my years of analytics and UX data work"). Every other "I" is inside the customer's statements.
- All `{/* src: */}` comments, figures, and links are unchanged. The internal links go only to published pages: /resources/fixing-it-in-public, /web-strategy, and /contact.

## For Colleen

- Time-sensitive figures (Pew, Ahrefs 0.46%, G2, Gartner, the ChatGPT and AI Overviews user counts, Google's Q3 2026 query growth) need a re-check within 30 days of publishing, per the brief.
- "Fifteen minutes per page is plenty" in the close is our advice, not a researched figure. Keep it only if it matches what you see in audits.
- The background line says "my years of analytics and UX data work". If you want the brand-brief figure in there, you could swap in "10 years".
- No placeholders are left open.

## Fact check

Checked 2026-11-29. Colleen's five transformation statements, her inbox wording, and her own advice ("Fifteen minutes per page") were treated as her claims and not checked.

| # | Claim (short) | Verdict | Source | Fix |
|---|---|---|---|---|
| 1 | Lavidge and Steiner (1961) hierarchy: awareness, knowledge, liking, preference, conviction, purchase | verified | https://doi.org/10.2307/1248516 (resolves to Journal of Marketing 25(6), 1961; publisher page blocked fetching, so this was confirmed from the standard citation) | None |
| 2 | GOV.UK plans around user needs written the way a real user would say them | verified | https://guidance.publishing.service.gov.uk/writing-to-gov-uk-standards/plan-manage-content/identify-user-needs/ ("in language that a user would recognise and use themselves") | None. The page has no date, so "long" rests on general knowledge (GOV.UK has used user needs since about 2012). |
| 3 | Pirolli and Card, information foraging, "information scent" | verified | https://doi.org/10.1037/0033-295X.106.4.643 (Psychological Review 106(4), 1999; the APA page didn't render, so this was confirmed from the standard citation) | None |
| 4 | Pew 2025, US adults: 8% vs 15% clicks, 1% inside the summary | verified | Pew, July 22, 2025. Based on 900 US adults' browsing data from March 2025. | None |
| 5 | Google: organic clicks stable, "clicks from AI Overview pages are higher quality" | overstated | https://blog.google/products/search/ai-search-driving-more-queries-higher-quality-clicks/ (Liz Reid, Aug 6, 2025) | The post says total organic click volume is "relatively stable year-over-year" and "average click quality has increased" across Search. It doesn't make that claim about AI Overview pages specifically. **Fixed in draft:** "...relatively stable year over year and average click quality has gone up." |
| 6 | Google's fastest query growth in five years, Q3 2026 | verified | Alphabet Q3 2026 CEO remarks: "year-over-year query growth rate is the highest it's been in the last five years" | None |
| 7 | AI Overviews over 2.5B monthly users | verified | Sundar Pichai, I/O, May 19, 2026: "over 2.5 billion monthly active users" | None |
| 7a | "...a count that includes anyone shown one" | unsupported | Google doesn't define the metric, and coverage only infers that it counts exposure. | **Fixed in draft:** "though it doesn't say how it counts a user." Now supported. |
| 8 | ChatGPT has 1.2B weekly users | verified (with caveat) | OpenAI DevDay recap, Sept 29, 2026: "our collective 1.2B weekly users" | Left as is. "Collective" is a little ambiguous, but the context is ChatGPT. The last widely reported figures were 900M (Feb 2026) and 1B (mid-2026), which fits. Re-check before publishing. |
| 9 | Ahrefs: 0.46% AI assistants vs 27.55% search, 118,670 sites, Oct 2026 | verified | https://ahrefs.com/benchmarks/ai-vs-search (updated Nov 27, 2026) | None. This is a monthly benchmark, so re-check the month before publishing. |
| 10 | AI-influenced visits likely show up as direct or branded search | opinion, hedged | No source | Acceptable as our reasoning because it says "likely." It doesn't need a source. |
| 11 | G2: 51% of B2B software buyers start with an AI chatbot more often than Google | verified | G2 via PR Newswire, Apr 15, 2026. Survey of 1,076 buyers, March 2026. | None |
| 12 | Gartner: 45% of B2B buyers used GenAI in a recent purchase, mainly for vendor and product info | verified (primary) | Gartner release, May 20, 2026, read on Gartner's own mirror at gcom.pdo.aws.gartner.com, since www.gartner.com still returns 403: "45% said they used GenAI, primarily to gather information on vendors and products." Survey of 645 B2B buyers, Aug to Sep 2025. | None. This is no longer secondary-only. |
| 13 | Gartner: 69% prefer to validate AI insights with a sales rep | verified (primary) | Same release: "Sixty-nine percent of B2B buyers prefer to validate AI-generated insights with sales reps." | None |
| 14 | Gartner: "only about 11% of shoppers will let AI make the purchase decision" | overstated | Gartner release, May 27, 2026 (Gartner mirror): willingness "topped out at 11% across lower-stakes categories," among US consumers | **Fixed in draft:** "at most 11% of US consumers were willing to let AI make the purchase decision, and that was in lower-stakes categories." |
| 15 | JTBD: Christensen and colleagues define a job as progress in a particular circumstance | verified | HBR, Sept 2016 (Christensen, Hall, Dillon, Duncan). The fetched page is paywalled, so the definition was confirmed from the article's well-known text. | None |
| 16 | Moesta and Spiek's four forces explain switching | verified | https://jobstobedone.org/the-four-forces/ | None |
| 17 | Kuhlthau ISP: thoughts and feelings per stage, early information can raise uncertainty | verified | Rutgers Kuhlthau site: "information commonly increases uncertainty in the early stages" | None |
| 18 | Messy Middle: Rennie and Protheroe, shoppers loop between exploration and evaluation, focus on choice and biases | verified | Think with Google, July 2020 | None |
| 19 | Gartner buying jobs get revisited; sense-making centers on decision confidence | verified (partly secondary) | www.gartner.com still blocks fetching. Sense-making is confirmed on Gartner's mirror ("increase customers' confidence in information"). Looping across buying jobs is confirmed by search snippets of Gartner pages ("Ninety percent of all buyers reported revisiting, or looping back, to at least one job"). | **Added in draft:** a second src comment, https://www.gartner.com/en/sales/insights/sense-maker-seller. The wording is already moderate, so no softening was needed. |
| 20 | McKinsey 2009 consumer decision journey replaced the funnel with a loop | verified | McKinsey Quarterly, June 2009 (Court, Elzinga, Mulder, Vetvik). The cited page timed out, but the article's details were confirmed via search results. | None |
| 21 | Google's 2011 ZMOT named the research moment that moved to search | verified, source replaced | The original src (business.google.com/us/.../2011-winning-zmot-ebook/) now returns **404**. Replacement: Wharton interview with Google's Jim Lecinski, Aug 5, 2011. | **Fixed in draft:** src now points to https://knowledge.wharton.upenn.edu/article/googles-jim-lecinski-on-what-the-zero-moment-of-truth-means-for-marketers/ |
| 22 | Kaushik's See-Think-Do-Care groups audiences by intent, with content and metrics per group | verified | kaushik.net See-Think-Do post | None. The cited post calls the fourth stage "Coddle" and notes a later rename to "Care". Colleen could link Kaushik's newer Care post instead, but that's optional. |
| 23 | AI gets people to "options"; fit, confidence, and value are where they look for a trusted source | interpretation | Fits #12 and #13 | It's an inference, and it's worded as our view. It's fine. |

Notes:
- All the edits are minimal wording or src changes: #5, #7a, #14, #19, #21. No em dashes were added.
- The time-sensitive figures (#6 to #9, #11 to #14) are all from 2025 to 2026. Pew (#4) and the Google click-quality post (#5) are older than 12 months. Neither has a newer replacement from the same source, and the draft presents both as dated, so they stand.

**READY**
