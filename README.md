# report-de-ai-voice

De-AI-voice writing rules for business reports, proposals, and slide decks -- status reports, proposals, and reporting/project-update PPTs.

## Why this exists

Business writing is where AI-voice shows up most, because status updates and reports inherently require summarizing, listing, and concluding, and the default way models summarize is exactly what gives it away. This isn't about making writing sloppy; precision and information density stay the goal. It's about removing a handful of specific, recognizable patterns: filler transitions, empty words, over-regular structure, vague status labels, and more.

## Scope

Two scenarios, different rules. Scenario one is PPT copy (titles, cards, bullets, status labels, chart captions), fragmented short text where the main problem is template-feel from excessive symmetry. Scenario two is long-form prose (reports, proposals with full paragraphs and argued logic), where the main problem is stacked filler and over-regular structure.

The skill follows a three-stage workflow: diagnose what feels artificial before rewriting when needed; revise against the identified problems; then use the author's supplied samples or preferences to restore a recognisable writing voice. It does not invent a personality when no reliable style reference exists.

Plus one structural principle shared by both: openings and titles should pay off a specific point later in the document, not stand alone as a slogan. Also includes an optional 5-dimension quality scoring rubric for gating important external documents.

## How to use

In claude.ai / Claude Cowork: package SKILL.md into a .skill file and upload it to your skill library, or just ask in-chat to use the de-AI-voice skill on this.

In Claude Code: drop SKILL.md into ~/.claude/skills/report-de-ai-voice/SKILL.md and Claude Code will trigger it automatically in matching contexts.

## Reference

Some patterns draw on Wikipedia's community-maintained Signs of AI writing guide (https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), cross-checked against the Chinese adaptation op7418/Humanizer-zh (https://github.com/op7418/Humanizer-zh), rewritten and trimmed specifically for business report/deck contexts.

## Maintained by

RUIFU AI - Meeting Insight Project Team
