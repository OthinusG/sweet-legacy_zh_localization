# Sweet Legacy localization guidelines

## Project files

This repository tracks the Simplified Chinese fan translation of Sweet Legacy.
The Japanese script is `data/source/script_text.jsonl`. The working files are
`data/translation/script_text.jsonl` and `data/translation/system_text.json`.
Keep reference exports in `data/reference/`, translation references in
`analysis/`, and historical documents in `docs/`. Follow
`localization_project_plan.md` and `localization_modification_index.md` for
active work. The original handoff is obsolete.

Put TSV exports, review tables, and TSV drafts in `tsv/`. Put temporary
extracts, scratch work, and intermediate dumps in `tmp/`. The tracked
files in `tmp/` contain the initial recovery snapshot.

## Translation and review

Compare the translation with the Japanese source and adjacent lines. Preserve
character voice, forms of address, recurring jokes, register, and the meaning
of branching choices. Correct literal machine translation, flipped negation,
speaker or referent errors, and inconsistent terminology.
Cross-check every batch against `analysis/glossary.json` before translating
and during review. Use `glossary_notes.md` and `glossary_candidates.json`
under `analysis/` to resolve ambiguous names or terms against the Japanese
context. Use the approved glossary for established wording.

Review matching IDs in `analysis/editorial_overrides.json` before editing
affected entries. Reconcile suggestions with the source and surrounding
dialogue. For system text, consult the editorial changes and QA reports in
`analysis/`. Log adopted corrections and unresolved conflicts in
`localization_modification_index.md`.

## Data invariants and verification

- Edit only `target` in the script table and `translation` in the system
  table. Keep all other fields, IDs, row order, source text, offsets, and
  original control tokens intact. Keep one writer per translation file.
- Check that the 35,356 script rows align one-to-one with the Japanese
  source and that the system table retains its 82 entries, including their
  placeholders and line counts. Compare the diff with the batch boundaries.
- Limit dialogue lines to 18 visible characters and preserve the original
  page boundaries and line grouping. Check script `capacity_bytes` and
  system `max_bytes` against the output of the target CP932 encoding and
  font mapping. Record checks blocked by a missing font map, encoder, or
  target runtime.
- Prefer Python 3 standard-library checks for JSON/JSONL parsing, ID
  alignment, and structural diffs. Check configuration and runtime records
  for credentials before publishing.

## Batch execution and delivery

1. Work from the checklist in `localization_project_plan.md`. Each script
   batch follows the original order, respects script and block boundaries,
   and contains at most 1,000 entries. Use its first and last entry IDs and
   row range to confirm scope before editing.
2. Once a batch has passed its acceptance checks, mark it `[x]` and record
   its ID range, number of changed entries, corrections, open issues, and
   verification results in `localization_modification_index.md`.
3. Commit the batch's translation changes, plan checkoff, and index entry
   together. Push each accepted batch to `origin/main` and verify the remote
   commit before starting the next batch.
4. When the user sets a milestone as the stopping point, finish and push its
   accepted tasks, then stop at that milestone. Keep durable workflow
   decisions in `MEMORY.md`.
