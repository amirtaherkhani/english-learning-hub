---
name: golden-rules-presentation
description: Format existing or newly prepared Golden Rules (GR-NNN) lessons and notes in Persian–English Markdown, with readable comparison tables, RTL/LTR separation, and an optional tested interactive HTML preview. Use for lesson presentation only; the trainer owns grammar, practice, and grading.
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
- Do not rely on raw HTML, collapsible blocks, scripts, or simulated buttons
  in chat Markdown. Do not wrap English and Persian together to force direction.

## Optional: interactive HTML preview

Use only when the user requests interactive presentation or the agreed
presentation materially benefits from it (e.g. section navigation or expandable
comparisons), and the current Codex surface has a usable browser preview.
[OpenAI's Codex guide](https://cdn.openai.com/pdf/8a9f00cf-d379-4e20-b06f-dd7ba5196a11/OAI_WhitePaper_Codex-maxxing26.pdf#page=25)
documents HTML artifacts in the in-app browser; this is distinct from chat
rendering and does not prove that a particular session supports it.

- Use a separate self-contained local HTML artifact with no external assets,
  network requests, accounts, or persistent state. Keep Markdown available as
  the canonical readable output. Do not turn this into a deployed site.
- Use `lang="fa" dir="rtl"` for Persian and `lang="en" dir="ltr"` for English
  blocks or isolated inline spans. Use semantic headings and tables, meaningful
  labels, native keyboard-accessible controls, and visible focus. Keep the core
  lesson available even if optional controls fail.
- Open the preview in the supported browser and verify section navigation or
  disclosure, keyboard use, narrow-width reading, and one or more mixed-direction
  examples with numbers and punctuation. If the preview or controls are
  unavailable or unverified, deliver Markdown and say so. Never claim inline
  chat controls are available merely because a browser preview can run them.
- This presentation mode does not implement quizzes, collect answers, grade,
  or save learner data. Do not bundle live exercises or answer keys into
  a repository artifact.
