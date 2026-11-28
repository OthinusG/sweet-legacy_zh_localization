# Project instructions

This repository tracks the Simplified Chinese fan translation of Sweet Legacy.
The project uses Python 3 and JSON/JSONL data. Keep source extracts in
`data/source/`, translations in `data/translation/`, reference exports in
`data/reference/`, translation references in `analysis/`, and historical
documentation in `docs/`.
The tracked files in `tmp/` contain the initial recovery snapshot.

Follow `localization_project_plan.md` for the active translation workflow.
Cross-check every batch against `analysis/glossary.json` before translating
and during review. Use `glossary_notes.md` and `glossary_candidates.json`
under `analysis/` to resolve ambiguous names or terms against the Japanese
context. Use the approved glossary for established wording.

Review matching IDs in `analysis/editorial_overrides.json` before editing
affected entries. Reconcile suggestions with the source and surrounding
dialogue. For system text, consult the editorial changes and QA reports in
`analysis/`. Log adopted corrections and unresolved conflicts in
`localization_modification_index.md`.

Keep original IDs, source fields, offsets, and byte capacities intact. Edit
only `target` for dialogue and `translation` for system text. Limit dialogue
to 18 visible characters per line and keep the original page structure and
CP932 byte budget. Keep a single writer per translation file.

For data changes, validate the JSON/JSONL and follow the batch acceptance
checks in the localization plan. Screen configuration and runtime records for
credentials before publishing. Keep durable workflow decisions in `MEMORY.md`.
