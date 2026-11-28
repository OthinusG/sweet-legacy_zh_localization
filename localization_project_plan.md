# Sweet Legacy Localization Project Plan

## Workspace migration

- Use the source, translation, reference, analysis, documentation, and
  temporary-file conventions from the Majo Hyaku localization repository.
- Move every available workspace artifact, preserve its bytes, and update the
  project configuration to point to the new locations.
- Keep the existing handoff as a historical record. Its commands refer to the
  original external toolchain.
- Before publishing, screen runtime records and configuration for credentials,
  compare file hashes before and after the moves, parse the JSON/JSONL data,
  verify source-to-translation alignment, and compare the remote tree with the
  local commit.

## Localization

1. Review the twelve pending editorial overrides and reconcile them with the
   translation and glossary.
2. Resume dialogue translation in the original toolchain. Keep the request
   controller paused until a translation run is ready.
3. Validate the byte budget, dialogue line limits, and page structure before
   inserting translated text. Use one shared font map for insertion and fonts.
4. Build and verify the resulting patch in the target game environment.
