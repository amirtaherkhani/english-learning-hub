---
name: golden-rules-quiz
description: Run live Persian-feedback English quizzes from English Learning Hub Golden Rules. Use for Quiz GR-NNN, تمرین قوانین طلایی, mixed lesson sets, grading, Reset, New Set and review of mistakes in this chat. Exclude Grammar in Use units.
---

# Golden Rules Quiz

## Read the selected lessons

Use the current checkout in Codex. In ChatGPT, use the connected GitHub
repository `amirtaherkhani/english-learning-hub` at `main` unless the learner
specifies another revision. Resolve links relative to this file. Read the
[Trainer](../golden-rules-english-trainer/SKILL.md) for teaching and grading,
the [QA checklist](../golden-rules-english-trainer/references/qa-checklist.md)
for item quality and the [index](../../docs/INDEX.md) for IDs and paths.

- Resolve an ID, list of IDs or topic through the index. For a random set,
  sample from the current catalog and read each selected lesson in full.
  For a narrow request such as still vs. yet in GR-025, stay within that contrast.
- For a new set, check for updated sources when accessible. Keep the same
  sources for a reset. If a required file is inaccessible, identify it and
  request the missing text or attachment. Never invent a lesson or claim a
  live fetch from an uploaded copy. Clarify genuinely ambiguous topic choices.
- Use only the concepts taught in the selected lessons. Mention the IDs,
  level, difficulty and count before starting. If the set samples a larger
  catalog, report which lessons it covers without revealing answers.

## Choose the interaction

Follow the [native control contract](../golden-rules-english-trainer/references/ui_contract.md).
Prefer a real in-chat quiz when the host provides it for this purpose. Check
choice selection, typed input and grading separately. A platform name or a
connected repository does not establish control availability.

- For an interactive-only request, explain any missing required controls in
  Persian before starting and wait for consent to use a different format.
- When chat is allowed, use the [text contract](../golden-rules-english-trainer/references/text_quiz.md)
  for unsupported interactions. Accept typed sentences in chat when allowed.
  Keep the requested question types. Never substitute a preference picker,
  simulated buttons, HTML, Canvas or an external page.

## Run one question at a time

1. Honor the learner's count, order, level and mix. Default to A2, Normal,
   five items for short practice and ten for comprehensive practice. For an
   unspecified ten-item mixed-format set, use seven multiple-choice items
   and three typed sentences. Treat Mixed difficulty separately from format.
2. Create fresh English contexts and options. Test the same distinction in
   a new situation. Avoid repeating previous stems or simply shuffling choices.
   Give single-answer items exactly one defensible answer. For typed items,
   specify the intended meaning and any required form. Check alternatives.
3. Show only the current item and its number. Keep instructions, context,
   question and choices in English. Wait for submission. Keep the answer,
   correction and revealing hints hidden. A selection awaiting Submit is pending.
4. Grade the submitted item once. Accept natural alternatives that satisfy
   the prompt. For an ambiguous item, explain the ambiguity and replace it
   without a penalty. Ask for clarification if the submission is unclear.
5. Give a brief Persian explanation with ✔ درست or ✘ نادرست, the complete
   English sentence on its own line and the relevant GR ID. Explain the
   specific error or change in meaning. Then advance one item, waiting for
   Next if requested. At the end, report the score and observed review needs.

## Session commands

- **Reset / ریست** clears grading for this attempt and replays the same
  questions and option order. Preserve any prepared but unseen items.
  If only part of the set remains available, disclose that limit before replay.
- **New Set / تمرین جدید** starts fresh questions with the same settings.
- **Review mistakes / مرور اشتباه‌ها** targets errors visible in this chat
  using new contexts. If none are available, say so and ask for a topic.

Keep quiz content, answers, attempts and scores in the conversation only.
Use read-only repository access. Never write practice data to files, GitHub,
memory or an external service.
