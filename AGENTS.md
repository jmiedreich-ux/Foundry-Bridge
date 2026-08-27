# Foundry Bridge development instructions

## Startup

Before changing this repository, read:

1. `AGENTS.md`
2. `ai/handoffs/current.md`
3. `tracker/assignments.json`
4. `PROJECT_STATUS.md`
5. The active feature records under `docs/features/`, when one exists

## Working rules

- Preserve the mechanical-only boundary in `docs/charter.md`. Do not infer product intent or redesign a UI.
- Browser discovery is evidence about rendered behavior, not authority to rewrite ambiguous source.
- Every conversion reports its confidence, source mapping, preserved behavior, validation command, and untouched ambiguous cases.
- A conversion may change source only after an approved mapping contract exists for that control type.
- Keep analysis, browser capture, source edits, and validation independently inspectable.
- Do not add runtime dependencies or choose a browser/source-parser stack until the related design decision is recorded.
- Update the handoff with established facts and one exact next action before stopping.

