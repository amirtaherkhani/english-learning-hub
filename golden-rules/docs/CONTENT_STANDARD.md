# Golden Rule lesson contract

This standard applies to complete Golden Rules lessons and explicitly requested
lesson notes, not to Grammar in Use book units or short answers. Keep the stable
`GR-NNN` ID, Persian and English titles, category and estimated CEFR level.
Use five sections, in this order, separated by Markdown horizontal rules
(`---` with blank lines around it). Do not shorten content to improve layout.

## 1. Persian cue

Start with natural Persian wording and identify the speaker's intended meaning.
Map each relevant intent to the English structure: “If you mean X, use Y.”
Give a memorable Persian cue, qualified where it is not universal. Treat it as
a recognition aid, not a literal translation rule.

---

## 2. Formula and position

Specify the grammatical pattern and word order, including verb forms
(V1/V2/V3/V-ing) and prepositions where relevant. Cover positive, negative,
interrogative and relevant tense or situational variants only when they clarify
how to use or choose the form. Label mandatory grammar, common usage and
choices that depend on meaning, situation or register. Do not treat a preference
as a rule.

---

## 3. Examples by use

Give at least four natural Persian–English examples for a complete lesson.
Group them by situation, meaning or time; use everyday and work contexts when
useful. Keep each Persian meaning and English example clearly separated and
paired. Use separate table columns if side-by-side comparison adds clarity;
otherwise use compact labeled rows or bullets. Where forms compete, include a contrastive pair
in the same situation. Change only the target construction and any necessary
grammar so the effect on meaning or tone is clear.

---

## 4. Contrasts and traps

Check which other English forms express the same Persian cue in a different
context. Teach each alternative that changes the learner's choice using its
Persian cue, meaning, position and a comparative example (for example, `yet`
alongside `still` for «هنوز»). Link to related lessons for peripheral material
instead of expanding the lesson's scope. Explain material exceptions and why
each trap matters: incorrect position, incorrect form, wrong construction for
the intended meaning, or a valid sentence that expresses something different.

---

## 5. Five-second recap

Give compact “if you mean X → choose Y” cues. Follow Recognize → Decide →
Apply → Exception Check so the learner can choose and place the right form
in a new example, not merely recall its name.

## Presentation and authoring boundaries

- Keep Persian RTL and English examples and formulas LTR; keep punctuation,
  parentheses and numbers with their own text. Isolate English examples inline
  in table cells. If a table is unreadable, use compact labeled Persian and
  English fields, preserving all content. Verify the rendered layout before
  claiming RTL or visual QA passed.
- Keep the catalog current. Do not duplicate lessons or renumber existing IDs.
  Verify ambiguous grammar. Do not copy copyrighted book units.
- Keep the practice offer after teaching unless declined or the user requests
  explanation only. Use the trainer's existing native/text exercise contract;
  do not embed practice questions, answer keys or attempts in the lesson file.

## Required GitHub synchronization

**Every new or updated Golden Rule must be committed and pushed to GitHub immediately after the lesson is authored or edited**, including related catalog and skill changes. Do not wait for a batch or request extra approval. Confirm the remote commit; if publishing fails, explicitly flag it as unsynced. See [Publishing Policy](../../docs/PUBLISHING_POLICY.md).

Book lessons follow a different rule: **publish only after that individual lesson is complete and explicitly approved by the user**.
