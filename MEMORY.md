# Project memory

## 2026-11-28

- The localization workspace follows the Majo Hyaku repository layout.
  The original handoff is obsolete. The localization plan governs active
  work, and every batch must be checked against the references in `analysis/`.
- The initial snapshot contains 3,891 translated dialogue entries out of
  35,356 and 82 translated system entries out of 82.
- Translation batches follow source order and preserve script and block
  boundaries, with a maximum of 1,000 entries per batch. Work stays in the
  master translation tables. Record actual acceptance in the modification index.
- The Grisaia workflow governs batch delivery. Commit and push the accepted
  batch, checklist update, and modification record together. Stop at the
  milestone specified by the user.
- A future build must use the same font map for script insertion and the final
  font asset. Current insertion uses fixed CP932 slots and preserves jump
  offsets.

## 2026-12-02

- Completed full Simplified Chinese translation and M4 corpus verification
  (`M1-01` through `M3-38`, all 35,356 rows of `data/translation/script_text.jsonl`
  and 82 entries of `data/translation/system_text.json`). All script rows align
  1:1 with `data/source/script_text.jsonl`, are non-empty, `<= 18` characters,
  and free of control characters or leftover kana.
