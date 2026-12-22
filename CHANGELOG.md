# Changelog — Paddle Rush

## 2.0.0-falconhub.1 — 2026-12-21
- Save export/import JSON (download + file/paste import, validated, reloads after import) for `paddle-rush-v1`
- Validated save merge: loaded save fields are type-checked before merging — coins must be a finite non-negative number, themes/paddles arrays of strings, diff an integer 0–2, muted/seenHelp booleans; invalid fields fall back to defaults instead of poisoning state (existing theme/paddle/length checks kept)

## v1 — original upload

- As uploaded; see README for the original description.
