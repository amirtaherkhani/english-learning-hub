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

## Set up five exercises

Offer Level, Difficulty and Format together before the first set. Preselect
A2, Normal and Mixed formats. Honor settings already supplied. Let the learner
start with defaults or change them. Keep settings across sets in this chat.

- **Level** — A1, A2 or B1. Adapt vocabulary, sentence complexity and context.
  Use B1 extensions only when supported by the selected material. Flag a
  mismatch between a requested level and a lesson before starting.
- **Difficulty** — Easy, Normal, Hard or Mixed within that level. Vary
  scaffolding and distractor similarity while keeping each item unambiguous.
- **Format** — Multiple Choice, Select All, Fill in the Blank, Typed Sentence,
  Word Order, Error Correction, Sentence Transformation or Mixed. Allow a
  subset. For Select All, explicitly ask for all valid options. For Word Order,
  accept a typed sequence if permitted. For transformations specify the target
  form and preserve meaning. For correction include an actual error.
- **Mixed** — include a choice item and a typed sentence plus three other
  suitable tasks. Vary the order and formats across sets. Respect single-format
  requests and rotate contexts within the chosen format.

## Run one question at a time

1. Generate five exercises per set. Split longer requests into groups of five.
   Honor an explicitly shorter pilot or final remainder. Show the set number,
   item position and actual total. Wait at the end of each set.

2. Create fresh English contexts and options. Test the same distinction in
   a new situation. Avoid repeating previous stems or simply shuffling choices.
   Give single-answer items exactly one defensible answer. For typed items,
   specify the intended meaning and any required form. Check alternatives.
3. Show only the current item and its number. Keep instructions, context,
   question and choices in English. Wait for submission. Keep the answer,
   correction and revealing hints hidden. A selection awaiting Submit is pending.
4. Accept valid alternatives. Clarify uncertain submissions and replace
   ambiguous items without penalty. Preserve the learner's original input.
   Count the first graded attempt once per item. Ignore duplicate submissions.
5. Mark a correct response green with **✔ درست**. Mark an incorrect response
   red with **✘ نادرست** on the submitted choice or text. Give a brief Persian
   reason referencing the relevant GR ID. Keep the solution hidden after a
   mistake, including in hints, option highlighting and the final summary.
   Never auto-fill the correction. Use amber **! نکته** for a non-revealing cue.
   When colors are unavailable retain symbols and labels.
6. Wait for Try Again, Show Answer or Next after an error. On a successful
   retry acknowledge the correction separately. After the last item show
   first-attempt correct / total, retry successes and concepts to review.
   Reviewing an answer or retrying cannot increase the first-attempt score.

## Controls and session commands

Use real supported buttons for these actions. Expose only applicable actions
and keep English control labels separate from Persian explanations.

- **Settings / Start** selects the level, difficulty and formats. Apply changed
  settings to the next set so a current attempt keeps its original settings.
- **Submit** grades a nonempty response. Keep input editable until submission.
- **Hint** gives a progressive clue without identifying the answer.
- **Try Again** reopens the same missed item without changing the key or order.
- **Show Answer** requires a submitted attempt and an explicit request. Show
  the correct construction in English and explain it briefly in Persian.
- **Next** advances one graded item. **Previous** reviews a submitted item
  without regrading it or revealing hidden solutions. **Finish** opens the
  summary after the final item. **Continue** starts the next requested batch.

- **Reset / ریست** clears grading for this attempt and replays the same
  questions and option order. Preserve any prepared but unseen items.
  If only part of the set remains available, disclose that limit before replay.
- **New Set / تمرین جدید** starts five fresh questions with the same settings.
- **Review mistakes / مرور اشتباه‌ها** targets errors visible in this chat
  using new contexts. If none are available, say so and ask for a topic.

Keep quiz content, answers, attempts and scores in the conversation only.
Use read-only repository access. Never write practice data to files, GitHub,
memory or an external service.
