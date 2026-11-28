# Project memory

## 2026-11-28

- The localization workspace follows the Majo Hyaku repository layout. The
  original handoff is in `docs/original_handoff.md`; the recovery snapshot is
  under `tmp/`.
- The initial snapshot contains 3,891 translated dialogue entries out of
  35,356 and 82 translated system entries out of 82.
- Translation batches follow source order and preserve script and block
  boundaries, with a maximum of 1,000 entries per batch. Work stays in the
  master translation tables. Record actual acceptance in the modification index.
- The commands in the handoff assume the original project layout. The
  Python toolchain and game files are external to this workspace.
- A future build must use the same font map for script insertion and the final
  font asset. Current insertion uses fixed CP932 slots and preserves jump
  offsets.
