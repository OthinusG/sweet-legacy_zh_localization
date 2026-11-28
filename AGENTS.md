# Project instructions

This repository tracks the Simplified Chinese fan translation of Sweet Legacy.
The project uses Python 3 and JSON/JSONL data. The localization dataset lives in
the local workspace, with active translations under `zh/`. See
`README.local.md` for the original handoff and tooling requirements.

Keep source text, game assets, translation tables containing source text,
response caches, and logs out of public commits. Review the staged file list
and diff before pushing.

Keep original IDs, source fields, offsets, and byte capacities intact. Edit
only `target` for dialogue and `translation` for system text. Limit dialogue
to 18 visible characters per line and keep the original page structure and
CP932 byte budget. Keep a single writer per translation file.

For data changes, validate the JSON/JSONL and use the text QA workflow when
the external tools are available. Keep translation progress and durable
workflow decisions in `MEMORY.md`.
