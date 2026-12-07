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

## Fixed structure, flexible Markdown

- Use one H1 for a complete standalone lesson and five H2 sections in order:
  Persian cue; formula and position; examples by use; contrasts and traps;
  five-second recap. Put a real Markdown thematic break (`---`, with a blank
  line on both sides) between sections, not between example lines. Use H3
  only for useful subdivisions. Leave the explanation outside a giant code block.
- Use a short table only if aligned cells make the comparison easier to scan.
  Otherwise use bullets or compact labeled rows for formulas and examples.
  Keep each Persian meaning paired with its English example, in separate cells
  or fields on the same row where feasible. Keep headers short, split wide
  tables by topic without dropping rows, and escape literal pipes in cells.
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

## Reference layouts

Use [the two reference layouts](references/lesson-layouts.md) when choosing
which sections benefit from tables. Follow their layout decisions, not their
topic-specific wording; keep all five sections in order.

## Before delivery

- Confirm the five sections appear in order with four dividers. For a
  formatting-only edit, compare against the source and retain every substantive
  rule, qualifier, example, translation, and reference.
- Check that the Persian cue leads to the intended English choice, including
  nearby forms that change the answer. Distinguish mandatory grammar from
  common usage and contextual preferences. Explain why an error is wrong,
  and do not call a valid alternative wrong.
- Check that each table earns its place and the Persian/English pairing,
  punctuation, and direction stay clear. Claim rendered RTL/LTR verification
  only after actually inspecting the target renderer.

## Status and teaching markers

Use a plain symbol plus a short, precise text label only where it helps the
learner scan. Do not decorate every sentence, use colored emoji, or rely on
color or symbols alone. Keep labels outside the LTR English example.

- **✘ نادرست**: Mark a genuine grammar/form or answer error. Keep the original
  and pair it with **✔ درست** and the reason. Do not mark an alternative wrong
  just because it is less common or valid with a different meaning; name that
  distinction instead.
- **✔ درست**: Mark a correct example or corrected form. Use a more specific
  label such as **✔ تأیید شد** only for actual verification.
- **? نیاز به بررسی**: Mark unresolved ambiguity or missing context. Use a
  normal question mark as punctuation for an actual question, not this label.
- **! نکته** or **! هشدار**: Flag a real exception, common trap, or caveat.
  If a sentence is correct with a caveat, show the correctness and the caveat
  separately.
- Use **→** only to connect a cue to its result when direction stays readable.
  If the arrow or punctuation appears misplaced in a mixed RTL/LTR row, use
  a clear text label instead.

In live practice, apply correctness markers only after the trainer grades an
answer, or when the learner explicitly asks to see the answer. These are
presentation labels, not grading or exercise rules.
