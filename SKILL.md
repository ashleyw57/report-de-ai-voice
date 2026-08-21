---
name: report-de-ai-voice
description: "De-AI-voice writing rules for business reports, decks, and proposals. Applies when the user asks to make this sound less AI-generated, make it sound more human, polish this, or when writing status reports, project updates, proposals, or slide decks. Covers two distinct scenarios with different rules -- short PPT copy (titles, cards, bullets, status labels) versus long-form prose (reports, proposals, executive summaries). Also applies when the user uploads an existing document or deck and asks for a tone/wording pass."
---

# Report De-AI-Voice

Business writing is where AI-voice shows up most, because status updates, reports, and proposals inherently require summarizing, listing, and concluding, and the default way models summarize is exactly what gives it away. This isn't about making writing sloppy. Precision and information density stay the goal; the point is removing a handful of specific, recognizable patterns.

Identify the scenario first, then apply the matching rules, since PPT copy and long-form report text break down differently. Fragmented text in short phrases, labels, or cards such as titles, bullets, status tags, and chart captions should use Scenario 1: PPT Copy. Full sentences in paragraphs with an argument such as reports, proposals, exec summaries, and status updates should use Scenario 2: Long-Form Prose.

## Workflow: Diagnose, Rewrite, Then Restore Voice

Removing AI voice is not simply making every sentence sound less like AI. Locate the problem first, rewrite with intent, then preserve or restore the author's own way of writing. Follow these steps unless the user explicitly asks for only one.

### Step 1: Diagnose

When the user is unsure what feels off, asks for an AI-voice check, or wants editing advice, diagnose before rewriting the full piece. Using the applicable scenario below, identify the exact text, problem type, and impact. Prioritize empty information, template-like structure, unverifiable status language, filler, and unnatural rhythm. Return a concise “issue — source text — editing direction” list, and state which material is already clear and does not need changes.

### Step 2: Rewrite

When the user asks to polish, de-AI, or rewrite the text, revise from the diagnosis. Preserve the underlying facts, position, figures, and uncertainty. Do not invent specificity or turn professional writing into casual writing merely to sound human. Return the rewritten version directly unless the user asks for an explanation.

### Step 3: Restore Authorial Voice

Check whether the result is merely clean, but still does not sound like someone in particular would say it. If the user supplies prior writing, stated preferences, or a target audience, use them to guide word choice, sentence length, degree of assertion, and rhythm. Without reliable examples, do not invent a performative personality; keep the writing clear, natural, and restrained. Voice should serve information, not mask weak content with jokes, emotion, or forced colloquialism.

Both scenarios share one core principle: specific beats abstract. Can the reader verify or reproduce the claim? Connected the knowledge base to the reporting workbench is verifiable. Significantly improved technical capability is not. Substituting evaluation for fact is the core symptom of AI-voice.

There is also a subtler shared principle: openings and titles should pay off a specific point later in the document, not stand alone as a slogan. AI-voice shows up structurally too, in a title or opening line that could exist independently of the content, disconnected from anything specific that follows. Test it by pulling the line out on its own. If it would work equally well in any similar document, it is an empty slogan that needs to be tied to something this particular piece actually proves. Human writing tends to plant a hook early that pays off later, so the reader hits a specific point downstream and thinks that is what the opening meant.

Examples: a deck cover or title slide should not use a generic tagline, it should preview the most specific claim or number inside. A report first page subtitle should not say a productive week, it should point at the actual handful of things that happened. An executive summary opening line should already contain the shape of the specific claim the following paragraphs prove, not a broad statement that gets unpacked afterward. Section headings should echo the most specific conclusion in that section, not describe what category of content is inside.

A third shared principle: go easy on em dashes. This one is easy to miss and gives writing away fast, since models default to em dashes for asides that could just as easily be a period, a comma, or a parenthetical, and a paragraph with two or three of them starts to read as mechanical. Self-check: look at every em dash on its own and ask whether it could become a full stop, a comma, or just get deleted with the two halves merged into one sentence. Most of the time the answer is yes. The legitimate use is a genuine pause-then-the-point-lands emphasis, and even then, at most once per paragraph, not once per clause.

---

## Scenario 1: PPT Copy (titles / cards / bullets / status labels / chart captions)

PPT copy is short, fragmented, meant to be scanned at a glance. The AI-voice here isn't usually too wordy, it's template-feel from excessive symmetry, plus abstract words standing in for specifics.

### Common problems and fixes

**Titles that sloganeer instead of informing.**
Bad: A Week of Strong Momentum / Comprehensively Advancing Product Capability.
Good: Three Deliverables Confirmed Plus One New Project Kicked Off.
A title should tell the reader what specific thing this slide covers without reading the body.

**Cards and bullets piling on adjectives instead of actions and numbers.**
Bad: Deeply engaged in technical discussions, significantly improving team collaboration efficiency.
Good: Joined 3 technical design discussions; settled on the knowledge-base direct-connect interface approach.
Cut important, key, core, holistic, multi-faceted modifiers. If something genuinely matters, the content itself will show it.

**Status labels too vague to verify.**
Bad: Steadily progressing / Actively coordinating / Underway.
Good: Delivered / Pending review / Kicked off.
The whole point of a status label is letting someone see progress at a glance; a vague word is the same as no label.

**Every card or bullet the same length, structure, and part of speech.**
Four cards that are all verb-plus-two-word-noun titles, every description exactly two lines, every one following the same context-action-result pattern, reads as template-generated. Let some cards run longer, some shorter; let some use full sentences and others fragments.

**Evaluative adjectives inside tables or charts.**
Tables exist for scanning facts. Significant, substantial, and solid are especially jarring in a table cell. Table and chart labels should be facts and numbers only.

**Next-steps or to-dos written as generic filler.**
Bad: Continue advancing / Keep following up / Deepen implementation.
Good: Follow up on the download feature Shurui committed to building.
A generic sentence works for any project, which means it carries no information.

---

## Scenario 2: Long-Form Prose (reports / proposals, full paragraphs, argued logic)

Long-form AI-voice mostly comes from stacked filler phrases and over-regular structure. This kind of writing needs transitions and argument, but the model's default transitions are exactly what gives it away.

### Common problems and fixes

**Filler transitions.**
First, second, finally, it's worth noting that, notably, in conclusion, to summarize, it should be pointed out that: these words carry no information, they just pad the sentence.
Bad: First, we completed the knowledge-base integration; second, we launched the unified insight workbench.
Good: Completed the knowledge-base integration. The unified insight workbench shipped alongside it.
Just cut them and let the content establish its own order.

**Empty or inflated words.**
Empower, holistic, multi-faceted, deeply engaged, further improve, significantly enhance, strongly support, actively promote: these sound like they're saying a lot, but carry zero real information.

| Empty word | Replace with |
|---|---|
| Empower | The specific tool, permission, or data actually provided |
| Holistic / multi-faceted | List the actual specific aspects, or cut the modifier entirely |
| Significantly improve | How much, specifically, or what state it changed from and to |
| Actively promote / strongly support | Who did what, specifically |

**Summary-sandwich structure.**
Opening with this week we mainly worked on the following areas, closing with in summary, this week's work went smoothly: state the conclusion up front, the ending doesn't need to restate it.

**Paragraph rhythm that never varies.**
Every paragraph follows the same state-the-situation-then-judge-it-then-recommend three-beat pattern, and sentence length barely varies. It reads as too even, which paradoxically makes it feel less human. Real writing naturally mixes short and long sentences. Deliberately break the regularity.

**Every paragraph opening with a bolded keyword, matching in length and part of speech.**
Occasional use is fine. When every single paragraph opens with an aligned X-Delivered, X-Launched, X-Shipped bold keyword, it gives itself away.

**Scripted empathy or pleasantries.**
I completely understand how you feel, or that's a great question: business writing rarely needs this, give the conclusion directly. If a human touch is genuinely called for, use something specific instead of a stock phrase.

**Stacked passive voice.**
The issue was successfully resolved becomes Fixed the issue, or more specifically, fixed that bug.

**Overusing connective phrases to imply significance.**
This means, this reflects, this shows that: if the content holds up on its own, it doesn't need a phrase telling the reader this matters.

**False range.**
From strategy down to execution, or from vision to detail: an X-to-Y structure where X and Y aren't actually on the same scale, manufacturing an illusion of comprehensive coverage.
Bad: This proposal accounts for everything from top-level strategy down to execution details, covering every angle from vision to specifics.
Good: The plan has three steps: sign the partnership, run the pilot, scale based on results.

**Over-hedging.**
This could potentially have some degree of impact on the outcome: stacking multiple hedges in a single sentence until it reads as too tentative to commit to anything.
Bad: This may, to some extent, help improve overall efficiency.
Good: This cuts processing time by a third. If it's genuinely uncertain, say still needs to be validated directly, one clear hedge, not five stacked ones.

**Synonym cycling.**
Referring to the same subject with a rotating cast of near-synonyms, the expert, the speaker, this individual, the other party, to avoid repeating a word. But reusing the same word for the same subject is completely normal in real writing.
Bad: The expert shared clinical experience. The speaker then added dosing details. This individual also mentioned follow-up outcomes.
Good: The expert shared clinical experience, dosing details, and follow-up outcomes.

**Generic upbeat conclusion or catch-all closer.**
The future looks bright, steadily moving in the right direction, promising outlook: a closing line so generic it would fit any document, with no actual content.
Bad: In summary, the project is progressing well, the future looks bright, and the team will keep working hard toward the goal.
Good: Next stage: validate the liposome clinical data, initial results expected by end of August.

**Corporate stock phrases -- not AI-voice exactly, but the same failure in disguise.**
Move the needle, boots on the ground, circle back, synergy, low-hanging fruit, north star, best-in-class: these aren't things models invented, they're pre-existing office jargon, often older than the writer. The danger is that they sound specific, they have a concrete image attached, so they slip past the specific-beats-abstract test, but they function exactly like empower or holistic: a load-bearing-sounding phrase standing in for actually saying who did what.
Bad: We need to move the needle on this by leveraging our synergies and going after the low-hanging fruit first.
Good: Cut the backlog in half by fixing the three easiest tickets first.
This applies to Scenario 1 as well, maybe more so: Empowering X and Building the Next-Gen Y Paradigm titles are the deck-title version of the same problem.

---

## Self-Check

**PPT copy:** Is the title specific information, not a slogan? Do cards or bullets pile on adjectives, or could they be verb plus number instead? Are status labels verifiable, or generic filler like steadily progressing? Is every card suspiciously uniform -- deliberately break the pattern on one or two. Any corporate stock phrases in the titles, like empowering X or next-gen Y?

**Long-form prose:** Any first, second, it's worth noting -- cut it. Any unverifiable inflated words like empower, holistic, significant -- replace with a specific number or action. Does the opening and closing repeat the same statement -- cut one of them. Is the paragraph rhythm too regular, sentence lengths too similar -- break it up. Is the status description verifiable -- if not, replace it with a concrete fact. Count the em dashes: more than one per paragraph means check whether each could become a period, comma, or just get deleted. Any corporate stock phrases like move the needle, synergy, circle back? They sound specific but function as filler, say who did what instead.

## Quality Scoring (optional, for gating important documents)

For important external proposals or report decks, score against this table after editing to decide whether another pass is needed.

| Dimension | Standard | Score |
|---|---|---|
| Specificity | Facts and numbers, or evaluative filler? 10 = entirely verifiable facts; 1 = entirely significant/holistic-type filler | /10 |
| Rhythm | Does sentence or bullet length vary? 10 = mixed long and short; 1 = every line the same length and shape | /10 |
| Payoff | Does the title or opening tie to a specific claim? 10 = the opening hook pays off later; 1 = the opening is a slogan that would fit any similar document | /10 |
| Restraint | Any filler, stacked hedges, em-dash overuse, or corporate stock phrases? 10 = clean and direct; 1 = every sentence wrapped in filler or has its own em dash | /10 |
| Information density | Would removing this sentence cost the reader information? 10 = every sentence carries information; 1 = large chunks could be deleted without losing meaning | /10 |
| Total | | /50 |

40+ is generally ready to finalize. 30 to 40 means there's still obvious room to tighten. Below 30, run back through the scenario rules.

## Reference

The long-form patterns draw on Wikipedia's community-maintained Signs of AI writing guide (https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), cross-checked against the Chinese adaptation op7418/Humanizer-zh (https://github.com/op7418/Humanizer-zh), rewritten and trimmed for business report and deck contexts specifically. The source guide targets general text, including patterns like emoji decoration, curly quotes, and chatty pleasantries, that don't come up in business reporting, so those were left out.

## How to Use

Determine whether the input is PPT-style short copy or long-form prose, then whether the request is diagnosis, rewriting, or voice work. By default, follow diagnose → rewrite → restore voice: diagnose first when the user is unsure what is wrong; rewrite directly when the user clearly requests a revision; use a supplied writing sample or preference to guide voice. Return the rewritten version directly without explaining each change unless asked. If the original is already clean, don't force changes just to demonstrate effort.
