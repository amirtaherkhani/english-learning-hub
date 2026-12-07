# English Learning Hub — project instructions

This is a Persian-first English learning repository, not an application.
Read [README.md](README.md) and the requested module before working. These
instructions are shared by Codex and Claude Code. Keep project rules here;
do not duplicate them in tool-specific files.

## Choose the correct module

| Request | Start here |
|---|---|
| Golden Rule explanation, correction, or review | [Index](golden-rules/docs/INDEX.md), the canonical lesson, and the [Golden Rules Trainer](golden-rules/skills/golden-rules-english-trainer/SKILL.md) |
| Golden Rule authoring or content revision | Above, plus the [Content Standard](golden-rules/docs/CONTENT_STANDARD.md) and [Publishing Policy](docs/PUBLISHING_POLICY.md) |
| Golden Rule note, layout, or Markdown formatting | [Presentation skill](golden-rules/skills/golden-rules-presentation/SKILL.md) and its [reference layouts](golden-rules/skills/golden-rules-presentation/references/lesson-layouts.md) |
| Golden Rules exercise or grading | [Quiz skill](golden-rules/skills/golden-rules-quiz/SKILL.md) for lesson selection and interaction, Trainer for grammar and grading. Keep practice live. |
| Basic Grammar in Use unit | [Edition 04 guide](grammar-in-use/basic/edition-04/README.md) and the [Publishing Policy](docs/PUBLISHING_POLICY.md); do not use the Golden Rules Trainer as the book-unit workflow |

Read the applicable skill file directly if the current tool does not discover
it automatically. Keep the existing Codex discovery links under
`.agents/skills/`. The canonical skill instructions live in
`golden-rules/skills/`; do not copy them into a second tool-specific package.

## Golden Rules workflow

- Use the canonical lesson and stable GR-NNN ID. Check neighboring forms
  that affect the learner's choice. Distinguish rules from usage tendencies
  and contextual preferences. Do not silently duplicate or renumber lessons.
- For a complete lesson or note, use the Content Standard's five sections in
  order. The Presentation skill governs when to use tables, labeled rows,
  and lists. Keep Persian and English readable and directionally separate.
  Formatting-only work preserves rules, examples, exceptions, and references.
  Do not add HTML, browser previews, or simulated controls.
- Answer a teaching or review request without editing unless the user
  requests repository changes. For a batch edit, reconcile the tracked lesson
  inventory with the index, record an outcome for each lesson, and continue
  unaffected work when a particular lesson is blocked.

## Boundaries and release

- Keep the two curricula separate. For Basic Grammar in Use, use the numbered
  directories directly under the correct edition. Do not copy protected
  textbook content without appropriate rights. A book lesson requires explicit
  approval of that individual finished unit before commit or push.
- Keep live questions, keys, attempts, scores, and learner progress out of the
  repository. Do not recreate the removed practice or vocabulary directories.
- Check Git status and worktrees before edits. Preserve concurrent work and
  unrelated changes. Use the repository's publishing policy for authorized
  edits; obey branch protections and any user instruction to hold publication.
- Run `git diff --check` and
  `python3 golden-rules/skills/golden-rules-english-trainer/scripts/validate_skill.py`
  after relevant edits. Check changed links and scope. Do not claim rendered
  RTL/LTR, native controls, CI, or remote publication without direct evidence.
  Report what changed, what passed, and what remains blocked or unverified.
