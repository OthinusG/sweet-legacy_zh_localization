# Project instructions

This repository tracks the Simplified Chinese fan translation of Sweet Legacy.
The project uses Python 3 and JSON/JSONL data. Keep source extracts in
`data/source/`, translations in `data/translation/`, reference exports in
`data/reference/`, analysis in `analysis/`, and handoff notes in `docs/`.
The tracked files in `tmp/` contain the initial recovery snapshot.

Keep original IDs, source fields, offsets, and byte capacities intact. Edit
only `target` for dialogue and `translation` for system text. Limit dialogue
to 18 visible characters per line and keep the original page structure and
CP932 byte budget. Keep a single writer per translation file.

For data changes, validate the JSON/JSONL and use the text QA workflow when
the external tools are available. Screen configuration and runtime records
for credentials before publishing. Keep durable workflow decisions in
`MEMORY.md`.
