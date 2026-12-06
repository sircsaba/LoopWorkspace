# FreeStyle Libre 3 / 3 Plus in Loop 3.14.11 (branch libre3)

Loop's dev version reads Libre 3 / 3 Plus sensors directly with LoopKit's **LibreLoop** CGM
plugin. This branch adds it to the frozen Loop 3.14.11:

- `LibreLoop` submodule (https://github.com/LoopKit/LibreLoop) at `cd0ec89` (2026-11-01), the
  last version before LoopKit's delegate and deletion calls became `async` (Loop 3.14.11 has the
  older ones). It uses RoundWhiteDiscKit (Swift package, pinned in Package.resolved).
- Added to `LoopWorkspace.xcworkspace` and built by the LoopWorkspace scheme
  (`LibreLoopPlugin.loopplugin`), so it shows in Loop under Add CGM as "FreeStyle Libre 3 / 3+".
- `libreloop_loop3.patch` fits it to Loop 3.14.11's LoopKit:
  - glucose values as `HKQuantity` (3.14.11 has no `LoopQuantity`),
  - no warm-up / inoperable fields in the CGM status,
  - no "sensor issue" CGM event (written to LibreLoop's log instead),
  - the short unit text from 3.14.11's `shortLocalizedUnitString()`.
  - backfill samples without the `isBackfill` flag, and the older alert acknowledgement call.
- Loop 3.14.11 already has the NFC capability and NFC text that pairing needs.

Only one app can read a sensor at a time: to move a sensor between Loop and MG Libre Reader, use
the same Receiver ID (Recover existing sensor).

`libre3_compile.yml` compiles this branch without signing on every push (nothing is uploaded).
