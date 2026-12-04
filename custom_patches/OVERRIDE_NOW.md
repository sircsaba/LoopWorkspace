# Override now

`loop_override_now.patch` (applied to `Loop` by `.github/workflows/build_loop.yml`, right after the
shared food list patch).

## Why

Turning on an override only changed Loop's settings and redrew the screens. Insulin changed at the
next loop, and Loop loops at most once every 4.2 minutes, on a new CGM reading
(`DeviceDataManager.cgmManager(_:hasNew:)` and `refreshCGM()`). With Nightscout data every minute,
a new override waited up to 5-6 minutes before any temp basal or automatic bolus changed.

## What it does

In `Loop/Managers/DeviceDataManager.swift` only:

- Watches Loop's settings (the `.preferences` update Loop already sends).
- When an override is turned on, changed or cancelled, or pre-meal is turned on, it waits 2 seconds
  (so several quick taps give one loop), fetches the newest reading from Nightscout, then loops
  right away through the normal path (pump status check first, then the loop).
- Works the same for an override set in Loop, from the watch, from Siri, or remotely
  (Nightscout / MG Plus). Loop is kept awake 25 s for that when it is in the background.
- The regular rhythm continues from there (next loop about 4.2 minutes later).

Not changed:

- Pre-meal being turned off does not loop early: Loop turns pre-meal off itself when carbs are
  saved, just before a bolus is given, and an extra loop there is not wanted.
- Loop's own safety checks stay: no dosing when Closed Loop is off, when the newest reading is too
  old, or during crash recovery.

In Loop's log (Settings › Issue Report) look for `Override now:`.
