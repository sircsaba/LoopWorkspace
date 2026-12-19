# MG Libre in Loop (branch `mglibre`)

Loop with the FreeStyle Libre 3 / 3 Plus CGM (LibreLoop, see LIBRE3.md) plus the extras of the
MG Libre Reader app, from `custom_patches/mglibre_in_loop.patch` (applied after
`libreloop_loop3.patch`).

In Loop › Settings › CGM (shown as "MG Libre · FreeStyle Libre 3 / 3+"), section **MG Libre**:

- **Actions**: large buttons: Replace sensor, Recover existing sensor (with its Receiver ID),
  Hand the sensor to MG Libre Reader / Take it back, Reconnect now, Upload now, Snooze alarms,
  Copy the Bluetooth log, Delete sensor.
- **Sensor history**: every sensor read in Loop: started, ended, how, time worn, log.
- **Extra upload sites**: up to 2 Nightscout-style sites (Nightscout, bg.inforap.com), sent
  directly by the reader, separately from Loop's own services: every reading (1 a minute),
  the last 24 h when turned on, catch-up after an outage, Sensor Start and Sensor Stop.
- **Alarms**: urgent low, low, high, no reading (phone notifications from Loop).
- **Glucose source**: a Nightscout-style site (and a backup site) Loop reads when it doesn't hold
  the sensor (handed to MG Libre Reader, or no sensor), and optionally when the sensor has been
  silent 10 minutes. While reading the site, Loop doesn't upload that glucose back and asks the
  pump for its heartbeat, like the Nightscout CGM. No CGM change in Loop when handing over.
- **New sensor**: with Replace sensor, the sensor being worn keeps giving Loop readings while
  the new one warms up. When the new one gives readings, the old one is kept as a backup for a
  set time (Glucose source › Then keep it: 0 to 12 h, or until it ends, 12-hour grace included),
  with notifications at the start of the countdown, 10 min before and at release ("you can
  remove it"). While kept: Use the old sensor (Loop takes its readings, e.g. the new one bleeds),
  Keep it longer, Release now. Loop also takes the old one's readings whenever the new one has
  had none for 6 minutes.

Also: connect requests are rate-limited with a 2–60 s backoff after a failed connect (the
"Device is invalid" loop that crashed MG Libre Reader 0.1.7).

## Sensor connected but silent

- Some sensors stop sending readings while Bluetooth stays connected and the saved keys are
  still accepted. Loop drops the link after 6 min of silence and reconnects. If the sensor is
  still silent after the reconnect, Loop raises a "Sensor not sending readings" alert.
- Fix: Actions › Re-scan this sensor (NFC scan of the same sensor with its saved Receiver ID:
  new keys, no warm-up, nothing to type).
- The Recover screen now fills in the last sensor's Receiver ID, and the Recover existing
  sensor button on the scan screen is a full-size button away from Start pairing.

## Sensor error vs signal loss

- Sensor error: the sensor is connected and sends its packet every minute, but with no glucose
  value (not displayable). Loop's pill shows "Sensor Error", the sensor bar "Sensor error · Check
  again in 10 min", and the MG Libre header "Sensor error: check again in 10 minutes", like the
  Libre app. It clears by itself; no re-scan.
- Signal loss: no packets at all (Bluetooth out of range or dropped).

## Moving the sensor between MG Libre Reader and Loop (same phone, no scan)

Both apps share a private keychain group (`TEAMID.com.inforap.mglibre.shared`, from
`mglibre_loop_app.patch` for Loop and MG Libre Reader's entitlements), so the app that lets go
of the sensor leaves its keys there and the other takes it without NFC or a Receiver ID.

- MG Libre Reader → Loop: MG Libre Reader › Actions › Hand the sensor to Loop. In Loop, add the
  CGM "MG Libre · FreeStyle Libre 3 / 3+": the first screen offers "Take the sensor" (or, with
  the CGM already there: CGM settings › Actions › Take the sensor from MG Libre Reader).
- Loop → MG Libre Reader: Loop CGM settings › Actions › Hand the sensor to MG Libre Reader. In
  MG Libre Reader: Actions › Take the sensor from Loop. Set Loop's CGM back to Nightscout if
  Loop should keep looping.
- Without the shared group (older builds): Recover existing sensor with the Receiver ID shown.

## Build

Actions › 4. Build Loop Manual › branch `mglibre`. Compile check (unsigned): "Libre 3 compile
check" runs on each push to `mglibre`.
