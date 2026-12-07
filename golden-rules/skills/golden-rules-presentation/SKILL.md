---
name: golden-rules-presentation
description: Format existing or newly prepared Golden Rules (GR-NNN) lessons and notes in Persian–English Markdown, with readable comparison tables, RTL/LTR separation. Use for lesson presentation only; the trainer owns grammar, practice, and grading.
---

# Golden Rules Presentation

Use the [content standard](../../docs/CONTENT_STANDARD.md) and the lesson or
draft supplied by the trainer. This skill controls presentation, not lesson
content or grading. For a formatting-only request preserve every section,
rule, qualification, exception, example, translation, and reference. Compare
the result against the source; do not silently shorten, replace, or merge away
content. Keep short explanations short when no complete lesson was requested.

## Default: table-first Markdown

- Use one H1 for a complete standalone lesson and five H2 sections in order:
  Persian cue; formula and position; examples by use; contrasts and traps;
  five-second recap. Put a real Markdown thematic break (`---`, with a blank
  line on both sides) between sections, not between example lines. Use H3
  only for useful subdivisions. Leave the explanation outside a giant code block.
- Use short tables for formulas, matched Persian–English examples, and direct
  contrasts. Use one row per example or comparison, with separate Persian and
  English cells on the same row. Keep headers short and split an unwieldy
  table by topic without dropping rows. Escape literal pipes in cells.
- Use bold sparingly for decision cues. Use inline code for English forms and
  formulas and, when it stays readable, English examples. Use brief lists for
  condition-to-choice summaries. Use visible labels such as «قاعدهٔ الزامی»،
  «الگوی رایج»، «استثنا» and «دام» rather than color or decorative emoji.
  Reserve a block quote for a short callout, not as an example container.
- Keep Persian RTL and complete English spans LTR. Keep their punctuation,
  numbers, quotes and parentheses together. A code span or separate table cell
  does not guarantee direction. Check the actual rendering of mixed-direction
  samples and narrow widths before declaring visual QA passed. If the table
  is unsupported or unreadable, use compact labeled rows with both languages
  on the same row where feasible, preserving the same information.
- Use Markdown only. Do not generate HTML artifacts, browser previews, scripts,
  or simulated buttons. Do not wrap English and Persian together to force direction.
