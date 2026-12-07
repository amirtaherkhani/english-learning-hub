# Native quiz control boundary (v4)

Use interactive quiz controls only when the current ChatGPT/Codex interface actually exposes them and their behavior is verified. Never infer support from a skill document or promise GenUI, buttons, hidden state, or instant navigation that the current interface does not provide.

Check whether the host automatically reveals solutions after mistakes. If it does, disclose that limitation before starting and seek consent for an alternative. Use the [Quiz controls](../../golden-rules-quiz/SKILL.md) for five-item sets, level and format selection, retry and accessible colors.

When verified controls are available, their behavior must match `references/text_quiz.md`: answer keys remain hidden until grading, Reset preserves the exact current set and clears grading, and New Set creates new questions with the selected settings. Keep all exercise text in English, make feedback accessible without color alone, and do not persist learner answers, scores, or progress.

When controls are unavailable or uncertain, use the [text flow](text_quiz.md) if chat is allowed. For interactive-only requests, explain the limitation and wait for permission to switch formats as described in the [Quiz skill](../../golden-rules-quiz/SKILL.md).
