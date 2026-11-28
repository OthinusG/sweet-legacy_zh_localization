# Project memory

## 2026-11-28

- The public GitHub repository is initialized from the existing localization
  workspace. The original handoff is preserved locally in `README.local.md`.
- The initialization snapshot contains 3,891 translated dialogue entries out
  of 35,356 and 82 translated system entries out of 82.
- The workspace's legacy build and translation commands depend on tools and
  game data from the original project layout. The public repository starts
  with project documentation. It has no playable patch or bundled toolchain.
- A future build must use the same font map for script insertion and the final
  font asset. Current insertion uses fixed CP932 slots and preserves jump
  offsets.
